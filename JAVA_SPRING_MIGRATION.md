# Java Spring Boot Migration Guide

Full replacement of the Node.js/TypeScript backend with Spring Boot 3.x (Java 21).  
**Constraint:** Vue frontend (`frontend/`) stays unchanged — it uses `socket.io-client` v4, so the Java server must speak the Socket.IO protocol natively.  
**Driver:** Enterprise integration (Spring Security, LDAP/OAuth2, JPA ecosystem).

---

## Library mapping

| Node dependency | Java replacement |
|---|---|
| Express + Socket.IO server | `netty-socketio` 2.x + Spring Boot |
| `socket.io-client` (agent manager) | `io.socket:socket.io-client` (official Java client) |
| `@louislam/sqlite3` + Knex + redbean-node | `org.xerial:sqlite-jdbc` + Spring JDBC Template + Flyway |
| `jsonwebtoken` | `io.jsonwebtoken:jjwt` |
| `bcryptjs` | `spring-security-crypto` (`BCryptPasswordEncoder`) |
| `node-pty` | `org.jetbrains.pty4j:pty4j` |
| `croner` (10 s loop) | `@Scheduled(fixedDelay = 10000)` |
| `ts-command-line-args` / `dotenv` | `@ConfigurationProperties` + `application.properties` |
| `express-static-gzip` | Spring MVC `ResourceHttpRequestHandler` |

---

## Target module structure

```
backend-java/
├── pom.xml
└── src/main/java/com/dockge/
    ├── DockgeApplication.java
    ├── config/
    │   ├── SocketIOConfig.java          # netty-socketio server bean + origin check
    │   ├── SecurityConfig.java          # Spring Security, JWT filter, rate limiting
    │   └── WebConfig.java               # static Vue dist/, SPA fallback
    ├── model/
    │   ├── User.java
    │   ├── Agent.java
    │   └── Setting.java
    ├── repository/
    │   ├── UserRepository.java          # JDBC Template; mirrors R.findOne("user",...)
    │   ├── AgentRepository.java
    │   └── SettingRepository.java
    ├── service/
    │   ├── AuthService.java             # JWT sign/verify, login, setup, SHAKE-256 pwd hash
    │   ├── StackService.java            # docker compose CLI via ProcessBuilder
    │   ├── AgentManagerService.java     # per-session socket.io-client connections
    │   ├── TerminalService.java         # pty4j lifecycle + multi-client join/leave
    │   └── SettingsService.java         # 60 s TTL cache over setting table
    └── socket/
        ├── MainSocketHandler.java       # setup, login, loginByToken, changePassword, ...
        ├── DockerSocketHandler.java     # deployStack, startStack, stopStack, getStack, ...
        ├── TerminalSocketHandler.java   # mainTerminal, interactiveTerminal, terminalInput, ...
        ├── ManageAgentSocketHandler.java
        └── AgentProxyHandler.java       # three-way dispatch: local / remote agent / broadcast
```

---

## Database

Use **Spring JDBC Template + Flyway** — not Hibernate. The schema is 3 tables; existing code mixes raw SQL with the ORM anyway. No clean JPA boundary exists.

`application.properties`:
```properties
spring.datasource.url=jdbc:sqlite:${DOCKGE_DATA_DIR:/opt/dockge/data}/dockge.db
spring.datasource.driver-class-name=org.sqlite.JDBC
spring.flyway.locations=classpath:db/migration
```

Migrations (convert from `backend/migrations/*.ts`):
```
src/main/resources/db/migration/
├── V1__user_table.sql
├── V2__setting_table.sql
└── V3__agent_table.sql
```

SQLite tuning (run on startup):
```sql
PRAGMA journal_mode=WAL;
PRAGMA cache_size=-8000;
PRAGMA synchronous=NORMAL;
```

---

## Socket.IO server wiring

`netty-socketio` runs as an embedded Netty server alongside Spring Boot's Tomcat.

```java
// SocketIOConfig.java
@Bean
public SocketIOServer socketIOServer() {
    Configuration cfg = new Configuration();
    cfg.setPort(5001);
    cfg.setAuthorizationListener(data -> {
        // replicate origin == host check from DockgeServer.ts
        return true;
    });
    return new SocketIOServer(cfg);
}

@Bean
public SpringAnnotationScanner scanner(SocketIOServer server) {
    return new SpringAnnotationScanner(server);
}
```

Handlers register listeners in `@PostConstruct`. Ack callbacks:
```java
server.addEventListener("login", LoginData.class, (client, data, ackRequest) -> {
    // ...
    ackRequest.sendAckData(Map.of("ok", true, "msg", "Logged in"));
});
```

---

## Agent proxy — three-way dispatch

Browser always emits `agent(endpoint, eventName, ...args)`.  
`AgentProxyHandler` replicates `AgentProxySocketHandler.ts`:

```
agent event received:
  endpoint == ALL_ENDPOINTS  → broadcast to all agentSockets for this sessionId
  endpoint == "" or self      → call local DockerSocketHandler / TerminalSocketHandler
  else                        → AgentManagerService.emitToEndpoint(sessionId, endpoint, eventName, args)
```

`AgentManagerService` state:
```java
Map<String /*sessionId*/, Map<String /*endpoint*/, SocketIOClient /*remote*/>> sessions;
```

On browser disconnect → `cleanupSession(sessionId)` closes all remote `SocketIOClient` instances.

---

## PTY bridging (pty4j)

`TerminalService` wraps `pty4j`. Output thread feeds all joined sessions:

```java
PtyProcess pty = new PtyProcessBuilder(cmd).start();
new Thread(() -> {
    byte[] buf = new byte[4096];
    int n;
    while ((n = pty.getInputStream().read(buf)) != -1) {
        String chunk = new String(buf, 0, n, StandardCharsets.UTF_8);
        ringBuffer.add(chunk);  // LinkedList capped at 100 (same as LimitQueue.ts)
        joinedSessions.forEach(sid ->
            server.getClient(sid).sendEvent("agent", endpoint, "terminalWrite", name, chunk));
    }
}).start();
```

- `InteractiveTerminal` equivalent: `pty.getOutputStream().write(input.getBytes())`
- `MainTerminal` equivalent: spawn `bash` (Linux) or `cmd.exe` (Windows); gated by `enableConsole` config flag
- `Terminal.exec()` equivalent: `ProcessBuilder` (no PTY needed for non-interactive docker commands)

---

## Stack management

`StackService.java` mirrors `Stack.ts`:

- `getStackList()` — scan `stacksDir` for `compose.yaml` files, then parse `docker compose ls --all --format json` output to overlay running status
- `deploy/start/stop/restart/down/update` — `new ProcessBuilder("docker", "compose", "-p", name, command).start()`, stream output to a `Terminal` instance
- `getComposeOptions()` — build args array including `--env-file global.env` and `--env-file <stack>/.env` when present
- Status constants: `RUNNING=1, EXITED=2, UNKNOWN=3, CREATED_FILE=4, CREATED_STACK=5`

---

## Auth

`AuthService.java`:
- JWT signing: JJWT `Jwts.builder()` with HS256 and a stored secret from the `setting` table
- Token invalidation: embed `SHAKE-256(password)` in the JWT claim (same as `User.createJWT()` in TS) — changing the password invalidates all tokens
- `disableAuth` config flag: auto-login on socket connect (replicate TS behavior)

---

## Scheduled stack broadcast

```java
@Scheduled(fixedDelay = 10000)
public void broadcastStackList() {
    server.getAllClients().forEach(client -> {
        Long userId = client.get("userId");
        if (userId != null) {
            List<StackInfo> stacks = stackService.getStackList();
            client.sendEvent("agent", selfEndpoint, "stackList", stacks);
        }
    });
}
```

---

## Static file serving (Vue SPA)

```java
// WebConfig.java
@Override
public void addResourceHandlers(ResourceHandlerRegistry registry) {
    registry.addResourceHandler("/**")
        .addResourceLocations("classpath:/static/");  // frontend-dist/ copied here at build time
}

// Fallback: all unmatched GET → index.html
@GetMapping(value = "/**", produces = MediaType.TEXT_HTML_VALUE)
public Resource spa() {
    return new ClassPathResource("static/index.html");
}
```

---

## Dockerfile (Java)

```dockerfile
# Stage 1: build Vue frontend (unchanged)
FROM node:22 AS frontend-build
WORKDIR /app
COPY package*.json ./
COPY frontend ./frontend
RUN npm ci && npm run build:frontend

# Stage 2: build Spring Boot fat JAR
FROM maven:3.9-eclipse-temurin-21 AS backend-build
WORKDIR /app
COPY backend-java/pom.xml ./
COPY backend-java/src ./src
RUN mvn -q package -DskipTests

# Stage 3: runtime
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=backend-build /app/target/dockge-*.jar app.jar
COPY --from=frontend-build /app/frontend-dist src/main/resources/static
EXPOSE 5001
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## Implementation phases

### Phase 1 — Skeleton + auth + static serving
- `pom.xml` (netty-socketio, pty4j, jjwt, sqlite-jdbc, flyway, spring-security-crypto)
- `DockgeApplication`, `SocketIOConfig`, `WebConfig`
- `AuthService`, `UserRepository`, `SettingRepository`
- `MainSocketHandler` (setup, login, loginByToken, changePassword)
- Flyway SQL migrations
- Vue SPA static serving + SPA fallback

### Phase 2 — Stack management + Docker CLI
- `Stack` model + `StackService`
- `DockerSocketHandler`
- `SettingsService` (60 s cache)
- 10 s `@Scheduled` stack broadcast

### Phase 3 — Terminal/PTY + agent proxy
- `TerminalService` + `TerminalSocketHandler`
- `AgentProxyHandler`
- `AgentManagerService` + `socket.io-client` Java wiring
- `ManageAgentSocketHandler`

### Phase 4 — Enterprise integration + hardening
- Spring Security LDAP / OAuth2 / SSO
- Rate limiting with `Bucket4j`
- Graceful shutdown (`Runtime.addShutdownHook` or `SmartLifecycle`)
- Multi-arch Docker image (amd64 + arm64)

---

## Files removed / replaced

| Remove | Replace with |
|---|---|
| `backend/` (all TypeScript) | `backend-java/src/` |
| `backend/migrations/*.ts` | `src/main/resources/db/migration/V*.sql` |
| `package.json` start/dev scripts | `mvn spring-boot:run` |
| `docker/Dockerfile` (Node runtime stage) | Java Dockerfile above |

**Unchanged:** `frontend/`, `common/util-common.ts`, `compose.yaml`

---

## Risk register

| Risk | Mitigation |
|---|---|
| `netty-socketio` compatibility with `socket.io-client` v4 | Pin frontend to tested client version; validate handshake with integration test |
| `pty4j` native libs on arm64 | Include `linux-aarch64` native binaries; test in arm64 Docker |
| SQLite thread safety | `PRAGMA journal_mode=WAL`; JDBC pool max=1 (same assumption as TS code) |
| Per-session AgentManager state leak | `server.addDisconnectListener()` → `AgentManagerService.cleanupSession(sessionId)` |
| SHAKE-256 in Java | Available via `MessageDigest.getInstance("SHAKE256")` in Java 17+ |

---

## Verification checklist

- [ ] `mvn spring-boot:run` starts on port 5001; Vue SPA loads
- [ ] Setup → create user → login → JWT works end-to-end
- [ ] Deploy a compose stack; status updates every 10 s in the UI
- [ ] Open stack terminal; PTY input/output round-trips (ANSI escape codes intact)
- [ ] Add remote agent; proxy forwards events correctly
- [ ] `docker build` produces working multi-arch image
