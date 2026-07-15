# AWS Extension — Implementation Context

> **Purpose:** This file captures all codebase research and implementation decisions made during planning so the next session can skip exploration and implement directly.
> **Branch:** `refactor/aws`
> **Plan file:** `AWS_SUPPORT_PLAN.md` (read that first for the full plan)

---

## What we're building (summary)

1. **Phase 1A** — Fix `.env` persistence bug (1 line fix)
2. **Phase 1B** — Per-service `start.sh` editor → stored on disk, injected via `compose.override.yaml`
3. **Phase 1C** — Structured key/value variables panel (toggle Raw ↔ Table in the `.env` editor)
4. **Phase 2** — AWS ECS deploy + ALB + Security Groups (outlined, not implemented)

---

## Critical codebase findings

### Backend: `backend/stack.ts`

**Constructor** (line 37):
```typescript
constructor(server: DockgeServer, name: string, composeYAML?: string, composeENV?: string, skipFSOperations = false)
```

**`save()` method** (line 178) — writes compose YAML but **NEVER writes `.env` to disk** (confirmed bug):
```typescript
fs.writeFileSync(path.join(dir, this._composeFileName), this.composeYAML);
// <-- .env is never written here
```

**`getComposeOptions()` method** (line 408) — broken: injects `--env-file ./.env` ONLY when `global.env` exists:
```typescript
if (fs.existsSync(path.join(this.server.stacksDir, "global.env"))) {
    if (fs.existsSync(path.join(this.path, ".env"))) {
        options.splice(1, 0, "--env-file", "./.env");
    }
    options.splice(1, 0, "--env-file", "../global.env");
}
```

**`toJSON()` method** (line 54) — returns `{ name, status, composeYAML, composeENV, composeFileName, isManagedByDockge, endpoint, primaryHostname }`

**`composeENV` getter** (line 133) — lazy-reads `.env` from disk, returns `""` if missing.

**`path` getter** — returns `<stacksDir>/<name>`

**`isManagedByDockge` getter** (line 106) — returns `true` if stack dir exists on disk.

### Backend: `backend/agent-socket-handlers/docker-socket-handler.ts`

**`saveStack` helper** (line 336):
```typescript
async saveStack(server, name, composeYAML, composeENV, isAdd): Promise<Stack>
```
Creates `new Stack(server, name, composeYAML, composeENV)` and calls `stack.save(isAdd)`.

**Socket events** (current signature):
```
deployStack(name, composeYAML, composeENV, isAdd, callback)
saveStack(name, composeYAML, composeENV, isAdd, callback)
```

### Frontend: `frontend/src/pages/Compose.vue`

**`deployStack()` method** (line ~604):
```javascript
this.$root.emitAgent(
    this.stack.endpoint, "deployStack",
    this.stack.name, this.stack.composeYAML, this.stack.composeENV,
    this.isAdd,
    (res) => { ... }
);
```

**`saveStack()` method** (line ~647) — same signature.

**`stack` object** in `data()` — populated by `loadStack()` with `toJSON()` response shape. For new stacks (`isAdd`), initialized manually with `name`, `composeYAML`, `composeENV`, `isManagedByDockge`, `endpoint`.

**Editors** — both use `<code-mirror>` from `vue-codemirror6`, Dracula theme (`thememirror`), `lineNumbers()`. YAML editor uses `yaml()` from `@codemirror/lang-yaml`. ENV editor uses `python()` (no dedicated .env parser).

**Template structure** — two-column layout, no tabs. Left: Container cards + combined terminal. Right: YAML editor + ENV editor + Networks.

**`isEditMode`** — reactive boolean controlling which UI elements are shown.

### Frontend: `frontend/src/components/Container.vue`

Renders per-service card. Edit mode shows inline form with image, ports, volumes, restart policy, env vars, networks, depends_on. This is where `ServiceScriptEditor` goes.

Uses `name` prop for service name.

### Common: `common/util-common.ts`

```typescript
export const acceptedComposeFileNames = [
    "compose.yaml", "docker-compose.yaml", "docker-compose.yml", "compose.yml"
];
```
`compose.override.yaml` must NOT be added to this list.

---

## Exact changes needed per file

### `backend/stack.ts`

**Change 1 — Constructor signature** (line 37):
```typescript
// BEFORE:
constructor(server: DockgeServer, name: string, composeYAML?: string, composeENV?: string, skipFSOperations = false)
// AFTER:
constructor(server: DockgeServer, name: string, composeYAML?: string, composeENV?: string, serviceScripts?: Record<string, string>, skipFSOperations = false)
```
Store `this._serviceScripts = serviceScripts ?? {}` and add `protected _serviceScripts: Record<string, string> = {}` field.

**Change 2 — `save()` method** (after line ~195, after YAML write):
```typescript
// Write .env to disk (was never done before — bug fix)
fs.writeFileSync(path.join(dir, ".env"), this.composeENV);
if (process.env.PUID && process.env.PGID) {
    fs.chownSync(path.join(dir, ".env"), Number(process.env.PUID), Number(process.env.PGID));
}
// Write service scripts + generate override
await this.saveServiceScripts();
await this.generateComposeOverride();
```

**Change 3 — `getComposeOptions()`** (line ~408): replace with:
```typescript
if (fs.existsSync(path.join(this.server.stacksDir, "global.env"))) {
    options.splice(1, 0, "--env-file", "../global.env");
}
if (fs.existsSync(path.join(this.path, ".env"))) {
    options.splice(1, 0, "--env-file", "./.env");
}
```

**Change 4 — `toJSON()`**: add `serviceScripts: this.serviceScripts` to the returned object.

**New methods to add to Stack class:**

```typescript
private _scriptsLoaded = false;

get serviceScripts(): Record<string, string> {
    if (!this._scriptsLoaded && Object.keys(this._serviceScripts).length === 0) {
        this._loadServiceScriptsFromDisk();
    }
    return this._serviceScripts;
}

private _loadServiceScriptsFromDisk(): void {
    this._scriptsLoaded = true;
    try {
        const files = fs.readdirSync(this.path);
        for (const file of files) {
            const match = file.match(/^(.+)\.start\.sh$/);
            if (match) {
                this._serviceScripts[match[1]] = fs.readFileSync(path.join(this.path, file), "utf-8");
            }
        }
    } catch (_) { /* dir may not exist yet for isAdd */ }
}

private async saveServiceScripts(): Promise<void> {
    const dir = this.path;
    let existingScriptFiles: string[] = [];
    try {
        existingScriptFiles = fs.readdirSync(dir).filter(f => f.endsWith(".start.sh"));
    } catch (_) {}

    for (const [svc, content] of Object.entries(this._serviceScripts)) {
        const fp = path.join(dir, `${svc}.start.sh`);
        fs.writeFileSync(fp, content, { mode: 0o755 });
        if (process.env.PUID && process.env.PGID) {
            fs.chownSync(fp, Number(process.env.PUID), Number(process.env.PGID));
        }
    }

    // Remove scripts for deleted services
    for (const f of existingScriptFiles) {
        const svc = f.replace(/\.start\.sh$/, "");
        if (!(svc in this._serviceScripts)) {
            fs.unlinkSync(path.join(dir, f));
        }
    }
}

private async generateComposeOverride(): Promise<void> {
    const dir = this.path;
    const overridePath = path.join(dir, "compose.override.yaml");
    const svcsWithScripts = Object.entries(this._serviceScripts)
        .filter(([, content]) => content.trim().length > 0)
        .map(([svc]) => svc);

    if (svcsWithScripts.length === 0) {
        if (fs.existsSync(overridePath)) fs.unlinkSync(overridePath);
        return;
    }

    const overrideObj: Record<string, unknown> = { services: {} };
    const services = overrideObj.services as Record<string, unknown>;
    for (const svc of svcsWithScripts) {
        services[svc] = {
            volumes: [`${svc}.start.sh:/dockge-entrypoint.sh`],
            entrypoint: ["/bin/sh", "/dockge-entrypoint.sh"],
        };
    }

    fs.writeFileSync(overridePath, yaml.stringify(overrideObj));
    if (process.env.PUID && process.env.PGID) {
        fs.chownSync(overridePath, Number(process.env.PUID), Number(process.env.PGID));
    }
}
```

Note: `yaml` is already imported in `stack.ts` from the existing `yaml` package.

---

### `backend/agent-socket-handlers/docker-socket-handler.ts`

**`saveStack` helper** — add `serviceScripts` param and pass to `Stack` constructor:
```typescript
async saveStack(server, name, composeYAML, composeENV, serviceScripts, isAdd): Promise<Stack> {
    // ... existing type checks ...
    const stack = new Stack(server, name as string, composeYAML as string, composeENV as string, serviceScripts as Record<string, string>, false);
    await stack.save(isAdd as boolean);
    return stack;
}
```

**Both `deployStack` and `saveStack` event handlers** — insert `serviceScripts` arg with backward compat:
```typescript
agentSocket.on("deployStack", async (name, composeYAML, composeENV, serviceScriptsOrIsAdd, isAddOrCallback, callbackOrUndefined) => {
    checkLogin(socket);
    // Backward compat: old clients send (name, yaml, env, isAdd, cb) with no serviceScripts
    let serviceScripts: Record<string, string>;
    let isAdd: unknown;
    let callback: unknown;
    if (typeof serviceScriptsOrIsAdd === "boolean") {
        serviceScripts = {};
        isAdd = serviceScriptsOrIsAdd;
        callback = isAddOrCallback;
    } else {
        serviceScripts = (serviceScriptsOrIsAdd as Record<string, string>) ?? {};
        isAdd = isAddOrCallback;
        callback = callbackOrUndefined;
    }
    // ... rest of handler unchanged, pass serviceScripts to saveStack ...
});
```

---

### `frontend/src/pages/Compose.vue`

**In `data()` / new stack initialization** — add:
```javascript
serviceScripts: {},
envViewMode: 'raw',
```

**In the template** — replace the `.env` section with Raw/Table toggle:
```html
<!-- Toggle buttons -->
<div class="d-flex align-items-center mb-2">
  <h4 class="mb-0 me-3">.env</h4>
  <div class="btn-group btn-group-sm" v-if="isEditMode">
    <button class="btn" :class="envViewMode==='raw'?'btn-primary':'btn-normal'" @click="envViewMode='raw'">Raw</button>
    <button class="btn" :class="envViewMode==='table'?'btn-primary':'btn-normal'" @click="envViewMode='table'">Variables</button>
  </div>
</div>
<!-- Existing CodeMirror for .env -->
<div v-show="envViewMode === 'raw'" ...><!-- existing editor --></div>
<!-- New structured panel -->
<div v-show="envViewMode === 'table' && isEditMode" class="shadow-box big-padding mb-3">
  <EnvVarsPanel v-model="stack.composeENV" />
</div>
```

**Each `<Container>` tag** — add:
```html
:script-content="(stack.serviceScripts ?? {})[name] ?? ''"
@update-script="updateServiceScript"
```

**New method:**
```javascript
updateServiceScript(serviceName, content) {
    if (!this.stack.serviceScripts) this.stack.serviceScripts = {};
    if (content.trim() === '') {
        delete this.stack.serviceScripts[serviceName];
    } else {
        this.stack.serviceScripts[serviceName] = content;
    }
},
```

**`deployStack()` and `saveStack()` emit calls** — insert `serviceScripts` before `isAdd`:
```javascript
this.$root.emitAgent(
    this.stack.endpoint, "deployStack",
    this.stack.name, this.stack.composeYAML, this.stack.composeENV,
    this.stack.serviceScripts ?? {},   // NEW 4th arg
    this.isAdd,                         // was 4th, now 5th
    callback
);
```

**Add imports:**
```javascript
import EnvVarsPanel from "../components/EnvVarsPanel.vue";
// add to components: { EnvVarsPanel }
```

---

### `frontend/src/components/Container.vue`

**Add to props:**
```javascript
scriptContent: { type: String, default: '' },
```

**Add to emits:**
```javascript
'update-script'
```

**Inside edit-mode section, add:**
```html
<ServiceScriptEditor
  :service-name="name"
  :model-value="scriptContent"
  :is-edit-mode="isEditMode"
  @update:model-value="$emit('update-script', name, $event)"
/>
```

**Add imports:**
```javascript
import ServiceScriptEditor from "./ServiceScriptEditor.vue";
// add to components: { ServiceScriptEditor }
```

---

### `package.json`

Add to `dependencies` (or `devDependencies` — check existing `@codemirror/*` placement):
```json
"@codemirror/legacy-modes": "^6.4.2"
```

This provides `shell` mode for bash syntax highlighting in CodeMirror 6 via `StreamLanguage`.

---

### New file: `frontend/src/components/EnvVarsPanel.vue`

```vue
<template>
  <div class="env-vars-panel">
    <div v-for="(row, i) in rows" :key="i" class="d-flex gap-2 mb-2">
      <input v-model="rows[i].key" class="form-control form-control-sm font-monospace"
             placeholder="KEY" @input="serialize" />
      <input v-model="rows[i].value" class="form-control form-control-sm font-monospace"
             placeholder="value" @input="serialize" />
      <button class="btn btn-sm btn-outline-danger" @click="removeRow(i)">×</button>
    </div>
    <button class="btn btn-sm btn-normal mt-1" @click="addRow">+ Add Variable</button>
  </div>
</template>

<script>
export default {
  name: "EnvVarsPanel",
  props: { modelValue: { type: String, default: "" } },
  emits: ["update:modelValue"],
  data() { return { rows: [] }; },
  watch: {
    modelValue: {
      immediate: true,
      handler(val) {
        if (val !== this._lastSerialized) this.parse(val);
      },
    },
  },
  methods: {
    parse(raw) {
      // Simple dotenv-style parsing (handles KEY=value, KEY="value with spaces")
      this.rows = (raw ?? "").split("\n")
        .filter(line => line.includes("=") && !line.trimStart().startsWith("#"))
        .map(line => {
          const idx = line.indexOf("=");
          const key = line.slice(0, idx).trim();
          let value = line.slice(idx + 1).trim();
          if ((value.startsWith('"') && value.endsWith('"')) ||
              (value.startsWith("'") && value.endsWith("'"))) {
            value = value.slice(1, -1);
          }
          return { key, value };
        });
    },
    serialize() {
      const lines = this.rows
        .filter(r => r.key.trim() !== "")
        .map(r => {
          const needsQuote = /[\s#"'\\]/.test(r.value);
          return needsQuote
            ? `${r.key}="${r.value.replace(/\\/g, "\\\\").replace(/"/g, '\\"')}"`
            : `${r.key}=${r.value}`;
        });
      this._lastSerialized = lines.join("\n") + (lines.length > 0 ? "\n" : "");
      this.$emit("update:modelValue", this._lastSerialized);
    },
    addRow() { this.rows.push({ key: "", value: "" }); },
    removeRow(i) { this.rows.splice(i, 1); this.serialize(); },
  },
};
</script>
```

---

### New file: `frontend/src/components/ServiceScriptEditor.vue`

```vue
<template>
  <div v-if="isEditMode">
    <p class="form-text mb-2">
      Optional script injected as the container entrypoint via <code>compose.override.yaml</code>.
    </p>
    <div class="shadow-box mb-2 editor-box edit-mode" style="min-height: 120px;">
      <code-mirror
        :model-value="modelValue"
        :extensions="extensions"
        minimal wrap="true" dark="true" tab="true"
        :placeholder="`#!/bin/sh\n# runs before the default entrypoint\nexec \"$@\"`"
        @update:model-value="$emit('update:modelValue', $event)"
      />
    </div>
    <button v-if="modelValue && modelValue.trim()" class="btn btn-sm btn-outline-danger"
            @click="$emit('update:modelValue', '')">
      Clear Script
    </button>
  </div>
</template>

<script>
import CodeMirror from "vue-codemirror6";
import { StreamLanguage } from "@codemirror/language";
import { shell } from "@codemirror/legacy-modes/mode/shell";
import { dracula } from "thememirror";
import { lineNumbers } from "@codemirror/view";

export default {
  name: "ServiceScriptEditor",
  components: { CodeMirror },
  props: {
    serviceName: { type: String, required: true },
    modelValue: { type: String, default: "" },
    isEditMode: { type: Boolean, default: false },
  },
  emits: ["update:modelValue"],
  setup() {
    return {
      extensions: [dracula, StreamLanguage.define(shell), lineNumbers()],
    };
  },
};
</script>
```

---

## Files to create/modify (checklist)

- [ ] `backend/stack.ts` — fix `save()`, fix `getComposeOptions()`, extend constructor, add 3 new private methods, update `toJSON()`
- [ ] `backend/agent-socket-handlers/docker-socket-handler.ts` — update `saveStack` helper and both event handlers
- [ ] `frontend/src/pages/Compose.vue` — add `serviceScripts`/`envViewMode` to data, toggle UI, pass props to Container, update emit calls
- [ ] `frontend/src/components/Container.vue` — add `scriptContent` prop, `update-script` emit, `ServiceScriptEditor` integration
- [ ] `frontend/src/components/EnvVarsPanel.vue` — **NEW FILE**
- [ ] `frontend/src/components/ServiceScriptEditor.vue` — **NEW FILE**
- [ ] `package.json` — add `@codemirror/legacy-modes`
- [ ] `frontend/src/lang/en.json` — add i18n keys

---

## Key constraints to remember

- `compose.override.yaml` must NOT be in `acceptedComposeFileNames` (common/util-common.ts)
- The socket protocol change must be backward-compatible (type-check the 4th arg)
- `_serviceScripts` lazy-loads from disk (same pattern as `_composeENV`)
- `EnvVarsPanel` drops `# comments` on round-trip through table view — acceptable
- `ServiceScriptEditor` uses `@codemirror/legacy-modes` shell mode (no dedicated `@codemirror/lang-shell` exists in CM6)
- AWS credentials must never be sent over WebSocket or included in `toJSON()`

---

## Phase 2 — AWS ECS (future, see AWS_SUPPORT_PLAN.md)

Target: existing ECS cluster + ALB + Security Groups.
New classes: `AwsStack extends Stack`, `AwsSocketHandler`.
New settings: `awsAccessKeyId`, `awsSecretAccessKey`, `awsRegion`, `awsClusterArn` (in SQLite `setting` table).
New frontend: `AwsDeployPanel.vue`, new "AWS" settings section.
