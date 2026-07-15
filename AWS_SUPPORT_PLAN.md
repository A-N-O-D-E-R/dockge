# Dockge AWS Extension Plan

## Context

Dockge is a docker-compose stack manager (Node.js/TypeScript backend + Vue 3 frontend). The goal is to extend it toward easy AWS ECS deployment with ALB routing and Security Group configuration. **Phase 1** focuses on local foundations: fixing a `.env` persistence bug, adding a per-service `start.sh` script editor (injected as a container entrypoint via `compose.override.yaml`), and a structured key-value variables panel in the UI. **Phase 2** (outlined, not implemented now) will add the AWS ECS deployment path.

---

## Phase 1 — Local Foundations

### 1. Fix `.env` persistence bug

**File:** `backend/stack.ts` — `save()` method (~line 178)

Currently `save()` writes the compose YAML to disk but **never writes `_composeENV` to `.env`**. Add after the YAML write:

```typescript
fs.writeFileSync(path.join(dir, ".env"), this.composeENV);
if (process.env.PUID && process.env.PGID) {
    fs.chownSync(path.join(dir, ".env"), Number(process.env.PUID), Number(process.env.PGID));
}
```

Also fix `getComposeOptions()` (~line 408): decouple `.env` injection from `global.env` presence:

```typescript
if (fs.existsSync(path.join(this.server.stacksDir, "global.env"))) {
    options.splice(1, 0, "--env-file", "../global.env");
}
if (fs.existsSync(path.join(this.path, ".env"))) {
    options.splice(1, 0, "--env-file", "./.env");
}
```

---

### 2. Per-service `start.sh` script (backend)

**File:** `backend/stack.ts`

Add `protected _serviceScripts: Record<string, string> = {}` and extend the constructor:

```typescript
constructor(server, name, composeYAML?, composeENV?, serviceScripts?: Record<string, string>, skipFSOperations = false)
```

Add a lazy getter `serviceScripts` that scans disk for `<serviceName>.start.sh` files on first access (similar to how `composeENV` is lazy-loaded).

Add two new private methods called from `save()`:

- **`saveServiceScripts()`** — writes each `<stackDir>/<svc>.start.sh` (mode `0o755`), deletes orphaned ones (service removed from compose).
- **`generateComposeOverride()`** — builds and writes `<stackDir>/compose.override.yaml` for services that have a non-empty script:
  ```yaml
  services:
    <svc>:
      volumes: ["<svc>.start.sh:/dockge-entrypoint.sh"]
      entrypoint: ["/bin/sh", "/dockge-entrypoint.sh"]
  ```
  Deletes the file if no scripts remain.

Update `toJSON()` to include `serviceScripts: this.serviceScripts`.

> `compose.override.yaml` must NOT be added to `acceptedComposeFileNames` in `common/util-common.ts` — it is generated, not user-edited.

---

### 3. Socket protocol changes (backward-compatible)

**File:** `backend/agent-socket-handlers/docker-socket-handler.ts`

Insert `serviceScripts` as the 4th argument in both `deployStack` and `saveStack` events (before `isAdd`):

```
deployStack(name, composeYAML, composeENV, serviceScripts, isAdd, callback)
saveStack(name, composeYAML, composeENV, serviceScripts, isAdd, callback)
```

Use argument-type detection for backward compatibility: if the 5th arg is a `function`, it's the old protocol (no `serviceScripts`) — default to `{}` and shift the callback.

---

### 4. New component: `EnvVarsPanel.vue`

**New file:** `frontend/src/components/EnvVarsPanel.vue`

- Props: `modelValue: string` (raw `.env` string); emits `update:modelValue`
- Parses with `dotenv.parse()` into key/value rows
- Renders a table of `<input KEY> <input VALUE> <remove>` rows + "Add Variable" button
- Serializes back to `.env` format on every change, quoting values that contain spaces/special chars
- Uses a non-reactive `_lastSerialized` guard to break the watcher↔emit loop
- Note: `# comments` are dropped when round-tripping through the table view (dotenv.parse behavior)

---

### 5. New component: `ServiceScriptEditor.vue`

**New file:** `frontend/src/components/ServiceScriptEditor.vue`

- Props: `serviceName: string`, `modelValue: string`, `isEditMode: boolean`
- CodeMirror 6 editor using `StreamLanguage.define(shell)` from `@codemirror/legacy-modes/mode/shell` (bash/sh syntax highlighting)
- Emits `update:modelValue`
- Shows a "Clear Script" button when content is non-empty

**New dependency** to add to `package.json`:
```json
"@codemirror/legacy-modes": "^6.4.2"
```

---

### 6. Changes to `Compose.vue`

**File:** `frontend/src/pages/Compose.vue`

- Add `serviceScripts: {}` to the `stack` object initial state (add mode) and `envViewMode: 'raw'` to `data()`
- Add a **Raw / Variables** toggle above the `.env` CodeMirror editor:
  - Raw → existing CodeMirror editor
  - Variables → new `<EnvVarsPanel>` (both bind to `stack.composeENV`)
- Pass `scriptContent` prop and `@update-script` event to each `<Container>`
- Add method `updateServiceScript(serviceName, content)` that sets/deletes from `stack.serviceScripts`
- Update `deployStack()` and `saveStack()` emits to insert `stack.serviceScripts ?? {}` as new 4th argument

---

### 7. Changes to `Container.vue`

**File:** `frontend/src/components/Container.vue`

- Add prop `scriptContent: { type: String, default: '' }`
- Add `'update-script'` to `emits`
- Add `<ServiceScriptEditor>` inside the edit-mode config panel

---

### 8. i18n keys

**File:** `frontend/src/lang/en.json`

Add: `startupScript`, `startupScriptHelp`, `envVarsRaw`, `envVarsTable`, `addEnvVar`, `clearScript`

---

### Filesystem artifacts per stack

| File | Written by | Purpose |
|------|-----------|---------|
| `<stackDir>/.env` | `Stack.save()` (bug fix) | Environment variables |
| `<stackDir>/<svc>.start.sh` | `Stack.saveServiceScripts()` | Per-service entrypoint script |
| `<stackDir>/compose.override.yaml` | `Stack.generateComposeOverride()` | Injects entrypoint into compose |

---

### Verification

1. **`.env` bug fix** — create/edit a stack with `.env` content, verify file written to disk; confirm `docker compose` uses the vars inside the container.
2. **Script editor** — add a script, Save → verify `<svc>.start.sh` and `compose.override.yaml` exist on disk with correct content; Deploy → confirm container runs the script (check logs).
3. **Script removal** — clear the script, Save → verify `.start.sh` deleted and `compose.override.yaml` removed.
4. **Variables panel** — toggle Raw↔Table, edit rows both ways, verify round-trip consistency; values with spaces are quoted in raw output.
5. **Backward compat** — existing stacks with no scripts work identically; old agents handle new event args gracefully.

---

## Phase 2 — AWS ECS Deploy (outline)

Targets: deploy stacks to an **existing ECS cluster**, with ALB domain routing and Security Group management.

### Backend

- New `AwsStack` class extending `Stack`, overrides `deploy()`/`start()`/`stop()` to call AWS SDK:
  - `ecs.registerTaskDefinition()` → converts `compose.yaml` services to ECS task def
  - `ecs.createService()` / `ecs.updateService()` for deploy/update
  - `ecs.stopTask()` / `ecs.deleteService()` for stop/down
- AWS credentials stored server-side in the SQLite `setting` table (never sent over the socket)
- New `AwsSocketHandler` registering events: `deployToECS`, `getECSStatus`, `configureALB`, `configureSecurityGroup`
- ALB routing: `elbv2.createRule()` / `modifyRule()` per stack domain name → target group
- Security Groups: `ec2.authorizeSecurityGroupIngress()` / `revokeSecurityGroupIngress()` per stack

### Frontend

- New "AWS Deploy" tab in `Compose.vue` (visible only when AWS credentials configured in settings)
- `AwsDeployPanel.vue` — cluster selector, service→task mapping, ALB domain config, SG inbound rules
- New "AWS" section in `Settings.vue` for `accessKeyId`, `secretAccessKey`, `region`, `clusterArn`

### Security

- AWS credentials are stored server-side only, never included in `toJSON()` or transmitted over WebSocket
- IAM permissions scoped to minimum: `ecs:*`, `elbv2:*`, `ec2:DescribeSecurityGroups`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:RevokeSecurityGroupIngress`
