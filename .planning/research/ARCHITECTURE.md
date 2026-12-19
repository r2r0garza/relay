# Architecture Research

**Domain:** AI-native no-code Playwright test authoring platform, hybrid (central web server + local agent on each user machine)
**Project:** Relay
**Researched:** 2026-12-18
**Confidence:** MEDIUM-HIGH overall. Browser/Playwright/CLI facts were checked against vendor docs and the Playwright source (HIGH where noted). The replay-to-step design, the Codex MCP-in-exec behavior, and Safari/Firefox loopback behavior are the weak spots and are flagged as spikes.

Confidence tags used below: **[HIGH]** verified in official docs or upstream source this session; **[MED]** docs or reputable secondary sources, not hands-on verified; **[LOW]** inferred or single-source, must be spiked before committing.

---

## Standard Architecture

### System Overview

Three runtimes, two network channels, one source of truth (the `.spec.ts` file on the user's disk).

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  USER MACHINE (Win / macOS / Linux)                                          │
│                                                                              │
│  Browser tab (Chrome/Edge)            Relay Agent (Node process, 127.0.0.1)  │
│  ┌──────────────────────┐   ws://127.0.0.1:PORT   ┌───────────────────────┐  │
│  │ Relay Web UI (SPA)   │◄───────────────────────►│ Local Gateway         │  │
│  │ served by Server     │  Origin allowlist +     │  (Fastify + ws)       │  │
│  │ over HTTPS           │  pairing + signed       │  auth · RPC router    │  │
│  └─────────┬────────────┘  session; JSON + binary └──────────┬────────────┘  │
│            │                                                  │              │
│            │                      ┌───────────────────────────┼───────────┐  │
│            │                      │ Domain services           │           │  │
│            │                      │ ┌──────────┐ ┌───────────┴┐ ┌───────┐ │  │
│            │                      │ │Workspace │ │Spec Engine │ │Browser│ │  │
│            │                      │ │ + Git    │ │(ts-morph)  │ │Session│ │  │
│            │                      │ └──────────┘ └────────────┘ │Manager│ │  │
│            │                      │ ┌──────────┐ ┌────────────┐ └───┬───┘ │  │
│            │                      │ │Creds/Env │ │AI Provider │     │     │  │
│            │                      │ │(keychain)│ │ Adapters   │     │     │  │
│            │                      │ └──────────┘ └─────┬──────┘     │     │  │
│            │                      │ ┌──────────┐       │spawn       │     │  │
│            │                      │ │Runner    │       ▼            ▼     │  │
│            │                      │ │(pw test) │  claude -p /    Chromium │  │
│            │                      │ └──────────┘  codex exec /   (one     │  │
│            │                      │               copilot -p    shared   │  │
│            │                      │                  │          context) │  │
│            │                      │   MCP (127.0.0.1)│            ▲      │  │
│            │                      │   ┌──────────────┴────────────┘      │  │
│            │                      │   │ Playwright MCP + Relay MCP       │  │
│            │                      └───┴──────────────────────────────────┘  │
│            │                                   │ outbound WSS (agent dials)  │
└────────────┼───────────────────────────────────┼─────────────────────────────┘
             │ HTTPS (static SPA + REST + WS)    │
┌────────────▼───────────────────────────────────▼─────────────────────────────┐
│  RELAY SERVER (Docker)  Fastify + PostgreSQL                                  │
│  ┌────────────┐ ┌──────────────┐ ┌───────────┐ ┌───────────┐ ┌────────────┐  │
│  │ Agent      │ │ Catalog index│ │ Presence  │ │ Run       │ │ Scheduler  │  │
│  │ Registry   │ │ (metadata)   │ │ (advisory)│ │ Orchestr. │ │ + Reports  │  │
│  └────────────┘ └──────────────┘ └───────────┘ └─────┬─────┘ └────────────┘  │
└─────────────────────────────────────────────────────┼─────────────────────────┘
                                                      │ job dispatch over agent WSS
                          ┌───────────────────────────┴─────────────┐
                          ▼                                         ▼
              Execution Agent (same binary,              GitHub Actions
              `--runner`, on a runner box)               (workflow_dispatch, JSON report)
```

Hard rules the diagram encodes:
- Code, browser frames, and AI traffic travel **UI <-> local agent only**. The server never sees spec source, screenshots from live sessions, or prompts.
- The server and the agent never accept inbound connections from each other. The agent dials out. The only inbound listener on the user's machine is the loopback gateway.
- The `.spec.ts` on disk is the single source of truth. No sidecar model file, no database copy of test content (the server catalog is a derived index).

### Component Responsibilities

| Component | Owns | Typical implementation |
|-----------|------|------------------------|
| **Web UI (SPA)** | Rendering, interaction state, optimistic UI. Holds *no* spec logic: it renders the IR JSON the agent sends and sends edit intents back. | React + Vite; two transports: `agentClient` (loopback WS) and `serverClient` (REST/WS to server). |
| **Local Gateway** (agent) | Binding 127.0.0.1, Origin/Host checks, pairing, session tokens, RPC routing, per-method authorization, binary frame streaming. | Fastify + `ws`. One WS per paired UI tab. |
| **Spec Engine** (agent, pure library) | `source text <-> Spec IR`, minimal-diff edits, "advanced code" preservation, locator parsing/printing. No I/O, no Playwright dependency. | ts-morph (TypeScript Compiler API) with node-level text patching. |
| **Browser Session Manager** (agent) | The one Chromium instance + context shared by human, recorder, AI, replay. Launch, attach points (MCP, recorder), screencast, input injection, take-over/hand-back state machine. | `playwright-core` (library mode), pinned version. |
| **Recorder adapter** (agent) | Turns human actions into typed Actions and hands them to the Spec Engine. Also the element picker. | Playwright's built-in recorder via `context._startRecording` event sink (see Pattern 3) behind a `RecorderPort` interface. |
| **AI Provider Adapters** (agent) | Detect CLI, check login, spawn per-task child process, generate MCP config, normalize streamed events, enforce tool allowlist, cancel. | One adapter per CLI behind `AiProvider` interface. |
| **MCP surface** (agent) | Tools the AI uses: browser tools on the shared session + Relay-specific tools (`ask_user`, spec read/modify through the engine, credential by reference). | Stock `@playwright/mcp` attached to the shared browser + a small custom Relay MCP server (`@modelcontextprotocol/sdk`). |
| **Workspace + Git** (agent) | Approved workspace roots, clone/pull/commit/push/PR, history/compare/restore, sync status, file watcher. | `git` CLI via `simple-git` (uses user's existing Git auth) + Octokit/`gh` for PRs; chokidar watcher. |
| **Credentials/Env** (agent) | Environment definitions (base URLs per env), private credentials in OS keychain, resolution into env vars at run time. | OS keychain binding (stack research decides the library; `keytar` is archived). |
| **Runner** (agent) | Run `npx playwright test` against a checked-out commit with injected env/creds, stream per-test results, collect artifacts. Same code for local runs and `--runner` mode. | Child process of the repo's own Playwright + out-of-tree reporter. |
| **Server: Agent Registry** | Enrolled agents, online state, versions, capabilities (runner or interactive). | PostgreSQL + in-memory WS connection map. |
| **Server: Catalog + History** | Metadata-only index of tests (path, title, tags, step count), run records, result rows, artifact pointers. | PostgreSQL; agents push catalog diffs. |
| **Server: Presence** | Advisory "X is editing file Y" with TTL. | In-memory + broadcast; no locks. |
| **Server: Run Orchestrator + Scheduler** | Queue, assign jobs to execution agents, trigger/track GitHub Actions, cron schedules. | Postgres-backed queue (e.g. `pg-boss`) + `croner`; no Redis for one team. |

---

## Recommended Project Structure

pnpm workspaces monorepo. One rule governs everything: **`apps/web` may import only `protocol` and `spec-model`**. Only the agent depends on `playwright-core`, `ts-morph`, and keychain/OS code.

```
relay/
├── apps/
│   ├── web/                 # React + Vite SPA (no Node-only deps)
│   ├── server/              # Fastify + Postgres (registry, catalog, runs, scheduler)
│   └── agent/               # Node CLI/daemon: `relay-agent start | --runner`
│       └── src/
│           ├── gateway/     # loopback WS/HTTP, origin/host checks, pairing, sessions
│           ├── uplink/      # outbound WSS client to server (reconnect, heartbeat, job intake)
│           ├── browser/     # session manager, screencast, input, take-over state machine
│           ├── recorder/    # RecorderPort + Playwright-internal adapter + jsonl fallback adapter
│           ├── replay/      # instrumented replay (run-to-step) — spike-gated
│           ├── ai/          # provider registry, detect/login-check, adapters/{claude,codex,copilot}
│           ├── mcp/         # relay MCP server + config generator for each CLI
│           ├── workspace/   # approved roots, git, watcher, PR
│           ├── secrets/     # keychain + env resolution
│           └── runner/      # playwright test invocation + reporter + artifact collection
├── packages/
│   ├── protocol/            # zod schemas + inferred types for ALL wire messages (3 channels)
│   ├── spec-model/          # Spec IR types + zod only (shared with web; no ts-morph)
│   ├── spec-engine/         # ts-morph parse/patch/print; depends on spec-model; agent-only
│   ├── pw-reporter/         # out-of-tree Playwright reporter used by runner (never imported by specs)
│   ├── tsconfig/            # shared TS configs
│   └── test-corpus/         # real-world .spec.ts fixtures for round-trip tests
└── pnpm-workspace.yaml      # Turborepo optional; add only when build times hurt
```

### Structure Rationale

- **`protocol/` separate from `spec-model/`:** protocol changes with every feature; the IR changes slowly and is the contract between engine and UI. Splitting keeps the web bundle free of ts-morph.
- **`spec-engine` as a pure library:** no I/O, string in / string out, so it is the one component that can be built and exhaustively tested before anything else exists. It is also the core value (no lock-in), so it deserves the best test harness.
- **`pw-reporter` as its own package:** the generated automation repo must have zero Relay imports. The reporter is passed by absolute path on the CLI at run time, never referenced from the repo's `playwright.config.ts`.
- **Agent owns all domain logic:** the web UI is a thin renderer. This is what makes the "offline / no-server" future possible and keeps the server light.
- **One protocol package, three channels:** UI<->agent, agent<->server, UI<->server share envelope and version-handshake code.

---

## Architectural Patterns

### Pattern 1: Loopback Gateway with Origin-Bound Pairing  [HIGH for browser rules, MED for pairing details]

**What:** The HTTPS web page opens `ws://127.0.0.1:<port>` directly to the agent. Defense is layered because a WebSocket upgrade is not subject to CORS: any website can attempt it.

**Browser rules that shape the design (verified):**
- Chrome shipped the **Local Network Access** permission prompt in Chrome 142, replacing the abandoned Private Network Access preflight approach. A public/local-origin page connecting to `127.0.0.0/8`, `::1`, or `localhost` needs the **`loopback-network`** permission (user is prompted once per site). **WebSocket is gated** (private/loopback IP literal, `localhost`, `.local`); use `ws://`, and do not pass an options object. For `fetch`, pass `targetAddressSpace: 'loopback'`, which also exempts the request from mixed-content blocking once permission is granted. [HIGH: Chrome developer docs, MDN]
- **The permission is auto-denied in insecure (`http://`) top-level contexts.** The Relay web app itself must therefore be served over **HTTPS**, even on an internal network (internal CA is fine). "Trusted network, no TLS" is not viable. This constrains the open "Hosting" decision. [HIGH: Chrome guidance; the secure-context requirement is also in MDN]
- Cross-origin iframes are blocked by default; if the UI is ever embedded, delegate with `allow="local-network; loopback-network"` plus a `Permissions-Policy` header. [HIGH]
- Firefox is rolling out its own LNA prompt (`network.lna.blocking`, sources disagree on Firefox 149 vs 151 for general rollout; enterprise policy `LocalNetworkAccess` with `SkipDomains` exists). [MED]
- Safari/WebKit has historically blocked `ws://127.0.0.1` from HTTPS pages despite the spec treating loopback as trustworthy (WebKit bugs 171934 / 173161 / 279249); a 2025 comment suggests it was relaxed but the shipped version is unclear. [LOW] **Do not promise Safari support.**
- Chromium enterprise policies can pre-grant the permission for a site (name unverified: do not hard-code, look it up when needed). For a team with managed Edge/Chrome this removes the prompt entirely. [MED]

**What precedents actually do:**
- **Figma** runs a local "Figma Agent" that figma.com calls on localhost (HTTP, port 44950) for local fonts, and its help center now tells users to grant the browser Local Network Access permission. This is the closest precedent for what Relay does. [HIGH: Figma help center]
- **Postman** ships a *Desktop Agent* that the web app uses to send requests without CORS limits; the browser talks to a local process. (Port and handshake details not verified.) [MED]
- **1Password** started with localhost WebSocket, then moved to **browser extension + native messaging** specifically to avoid a network connection to itself and the breakage security software caused. This is Relay's escape hatch if loopback becomes untenable: a thin Relay browser extension that relays the same protocol over native messaging. Defer, but keep the protocol transport-agnostic so it is a transport swap, not a rewrite. [HIGH]
- **Docker Desktop** is *not* a precedent: it exposes a Unix socket/named pipe to local clients, not a web-page-to-loopback channel. Ignore it for this decision.

**Gateway rules (all must hold):**

```typescript
// apps/agent/src/gateway/upgrade.ts  (shape, not final code)
server.on('upgrade', (req, socket, head) => {
  // 1. Bind: listen on 127.0.0.1 only (IPv4 literal; never 0.0.0.0, never 'localhost').
  // 2. Host header must be exactly "127.0.0.1:<port>"  -> defeats DNS rebinding.
  // 3. Origin header must exactly match an allowlist entry (scheme+host+port).
  //    Browsers always send Origin on WS upgrades and page JS cannot forge it.
  // 4. Unauthenticated sockets may only speak `hello` / `pair`; 5s timeout then close.
  // 5. Tokens go in the first message, never in the URL (URLs leak into logs).
});
```

- **Pairing:** agent shows a 6-8 char one-time code in its tray/terminal (and optionally a deep link); the user types it in the web UI; the agent verifies code + Origin, then the *UI side also shows the agent's fingerprint/name* and the user confirms on both sides (as PROJECT.md requires). Code is single-use, expires in ~2 min, rate-limited (lock after 5 failures). Result: a signed session token bound to `{origin, pairingId}`, short expiry (e.g. 8 h) with silent refresh over the live socket, revocable from the agent UI, stored in `sessionStorage` (not `localStorage`).
- **Method-level authorization:** the RPC router has an explicit allowlist of methods. There is no "run command" method. File methods take workspace-relative paths and resolve them under an approved root (realpath check to defeat symlink/`..` escapes). Anything touching Git, the browser, or credentials is a typed method, not a pass-through.
- **Fallback worth designing in now ("agent-hosted shell"):** the agent can also serve the same SPA bundle at `http://127.0.0.1:<port>/`. Loopback is a potentially-trustworthy origin, so the page is a secure context, and everything talks same-origin to the agent while only coordination calls go to the server (CORS allowlist for `http://127.0.0.1:<port>`). This sidesteps LNA/Safari entirely. Cost: fixed port, bundle version skew vs. the server. Not v1 default; keep the option alive by never hard-coding the UI origin.

**Trade-offs:** Chromium-only for v1 is acceptable for an internal QA team (they can standardize on Edge/Chrome) and should be stated as a supported-browser decision, with a first-run screen that detects `navigator.permissions.query({name:'loopback-network'})`, explains the prompt, and shows remediation when `denied`.

### Pattern 2: Spec Engine = Minimal-Diff Patching Over an IR View  [MED: design, no prior art found]

**What:** The file is the truth; the IR is a *view* produced by parsing and discarded/re-derived after every write. Edits never re-print the file.

```typescript
// packages/spec-model (shared with web)
type Spec   = { file: string; baseHash: string; tests: TestNode[]; preamble: RawBlock };
type TestNode = { id: StepPath; title: string; fixtures: string[]; body: BodyNode[]; unsupported?: string };
type BodyNode = StepNode | ActionNode | RawBlock;
type StepNode = { kind: 'step'; id: StepPath; title: string; children: (ActionNode | RawBlock)[] };
type ActionNode = { kind: 'click'|'fill'|'press'|'check'|'select'|'goto'|'expect…'; id: StepPath;
                    target?: LocatorNode; value?: ValueRef; range: [number, number] };
type RawBlock = { kind: 'raw'; id: StepPath; text: string; reason: 'unrecognized'|'control-flow'|'custom-fixture'|'comment' };
type ValueRef = { kind: 'literal'; v: string } | { kind: 'env'; name: string } | { kind: 'credential'; name: string };
type LocatorNode = { chain: LocatorCall[] } | { raw: string };   // getByRole('button',{name:'Save'}).first() ...
```

Rules:
1. **Recognize, don't require.** A statement becomes an `ActionNode` only if it matches a known pattern (`await page.<locator chain>.<action>(args)`, `await expect(<locator>).<matcher>(args)`, `await page.goto(...)`). Everything else (loops, conditionals, helper calls, page-object calls, variables, `test.use`, hooks) is a `RawBlock` kept verbatim and shown in Monaco as an "advanced code" block. Unknown code is never rewritten or normalized.
2. **Patch, don't print.** Every IR node carries its source range. A mutation = replace or insert text for that node only via ts-morph (`replaceWithText`, `insertStatements`, `remove`); untouched text, comments, and formatting remain byte-identical. Never call `printer`/Prettier on the whole file. Format only the inserted snippet using the surrounding indentation.
3. **Steps are `test.step` blocks** (requirement). Parse `await test.step('title', async () => { … })`; statements outside any step are shown as an implicit unnamed group and become step-wrapped only when the user edits/records there.
4. **No IDs in the file** (no Relay markers; plain Playwright is the product). Node identity = structural path + content hash, recomputed per parse; UI selection survives re-parse by diffing old/new trees.
5. **Optimistic concurrency:** every write carries `baseHash`; the agent rejects if the file changed on disk, and the UI reloads and re-applies (this is also how VS Code hand-edits stay safe).
6. **Credentials never inline:** `fill` values that are credentials emit `process.env.RELAY_CRED_<NAME>` (or a fixture) from the Spec Engine; the IR stores `{kind:'credential', name}`, never the secret.
7. **Locators as a chain model**, not a string, so the UI can swap `getByRole` -> `getByTestId` and the picker can propose alternatives. Anything non-parsable stays `{raw}` and is edited as text.
8. **Test harness is part of the component:** (a) *identity round-trip*: parse then write with no edits must be byte-identical across a corpus (`test-corpus/`); (b) *edit locality*: one edit changes only that node's byte range; (c) idempotence: parse(write(parse(x))) equals parse(x); (d) corpus includes ugly real-world specs (page objects, loops, `test.describe.serial`, custom fixtures, data-driven tests).

**Watcher:** chokidar on approved workspaces; on external change, debounce, re-parse, and push `spec.changed` to the UI. Ignore events matching the hash of the agent's own last write.

### Pattern 3: Recorder = Playwright's Own Recorder, Behind a Port  [HIGH for what exists, MED for stability]

**What exists (read from upstream source this session):**
- The server-side `Recorder` (`packages/playwright-core/src/server/recorder.ts`) injects the recording script into every page/frame, handles iframes, shadow DOM, navigation, popups, and emits `ActionAdded` / `ActionUpdated` / `SignalAdded` / `ElementPicked` / `ModeChanged`. Modes include recording, inspecting (pick locator), and assertion modes (`assertText`/`assertValue`/`assertVisible`/`assertChecked`/`assertSnapshot` actions exist).
- The client exposes it, underscored and undocumented: `context._startRecording(params, eventSink)` with `eventSink.actionAdded(page, action, code)`, `actionUpdated`, `signalAdded`. `_showRecorder` shows the Inspector UI instead. Typed actions (`click`, `fill`, `press`, `check`, `select`, `setInputFiles`, `navigate`, `openPage`, `closePage`, `assert*`) live in `packages/isomorphic/codegen/actions.d.ts`.
- The **supported** structured output is the CLI: `npx playwright codegen --target=jsonl -o file <url>` emits one JSON object per action including a parsed `locator` object (from `jsonl.ts`). That is the stable-ish public contract.
- Playwright 1.59+ also ships `playwright-cli` with `recording-start` / `recording-stop`, which print Playwright code (text only, no events). Not useful as an integration surface.

**Decision:** Build the recorder as a `RecorderPort` interface with two adapters:

```typescript
interface RecorderPort {
  start(session: BrowserSession, mode: 'record'|'pick-locator'|'assert'): void;
  stop(): void;
  on(event: 'action' | 'actionUpdated' | 'picked', cb: (e: RecordedAction) => void): void;
}
// Adapter A (primary): context._startRecording({mode:'recording'...}, sink)   -> shares the live session, gives picker + asserts
// Adapter B (fallback): spawn `playwright codegen --target=jsonl`            -> separate browser; loses shared session; supported API
```

Why not write a custom injected recorder: you would re-implement selector generation, frame/shadow/popup handling, input-event coalescing (`fill` vs keystrokes, `press`), and assertion UX, exactly what Playwright already maintains. A custom recorder is a month of work to reach parity and then drifts from Playwright's locator heuristics. Only choose it if the spike shows Adapter A cannot coexist with the other attached clients.

**Consequences:** pin `playwright-core` to an exact version in the agent; upgrade deliberately with a recorder contract test (record a fixture page, assert action stream). Recorded `action` objects go straight to the Spec Engine (`insertAction(testId, afterStepPath, action)`), which maps `selector` (Playwright internal format like `internal:role=button[name="Save"i]`) to a `LocatorNode` using the same `asLocator` logic. Ensure Relay's own overlay/pairing UI is never inside the recorded page.

**Spike gate (Phase 2):** verify with a pinned version that (1) `_startRecording` works on a context that also has MCP and a screencast attached, (2) `ElementPicked` fires for "pick a different element", (3) page actions performed by the AI through MCP are *not* recorded as human actions (the recorder listens to user input events; programmatic `page.click` should be ignored) or are tagged by source.

### Pattern 4: One Browser, Many Clients (Shared Session, Explicit Control State)  [MED: API verified, attach semantics need a spike]

**What:** The agent launches one Chromium and owns it. Four things attach to the *same context*: the human (headed window and/or screencast), the recorder, the AI (MCP), and replay. A tiny state machine arbitrates who may act:

```
 IDLE ──record──► HUMAN_RECORDING ──pause/stop──► IDLE
 IDLE ──ai run──► AI_DRIVING ──pause──► PAUSED(AI) ──take over──► HUMAN_RECORDING
 HUMAN_RECORDING ──hand back──► AI_DRIVING            (human + AI actions land in one spec)
 any ──replay(step N)──► REPLAYING ──done──► IDLE (page left at step N state)
```
Only the state's owner may write to the spec (single-writer rule per spec file). While `AI_DRIVING`, MCP tool calls are allowed and UI input/recorder are off; on `take over`, in-flight MCP tool calls are drained and further calls return "paused by user" (the AI is told, so it can wait or stop).

**Attach mechanics (verified API, unverified semantics):**
- Playwright 1.59 added `browser.bind(name, {workspaceDir})` returning an endpoint; clients attach with `chromium.connect(endpoint)`, `playwright-cli attach`, or **`@playwright/mcp --endpoint=<name>`**; multiple clients are supported; `host`/`port` makes it a `ws://` endpoint; 1.66 added `allowedHosts`. [HIGH: release notes]
- `@playwright/mcp` also has `--cdp-endpoint`, `--extension`, `--port` (HTTP transport), `--shared-browser-context` (one context across multiple HTTP clients), `--secrets <dotenv>`, `--allowed-origins`/`--blocked-origins`, `--caps`, `--config`, `--isolated`, `--user-data-dir`. Playwright now bundles MCP and CLI (`npx playwright mcp`, 1.62+). [HIGH: playwright.dev MCP options]
- **Unverified:** whether an MCP client attached via `--endpoint` or `--cdp-endpoint` operates on the *existing* context/pages or creates a fresh context. CDP clients typically take `contexts()[0]` (the default context); a plain `chromium.launch()` creates *non-default* contexts, so the AI would not see the human's pages. Candidate fix: agent uses `launchPersistentContext` (default context) or spawns Chromium with `--remote-debugging-port` and connects to it itself. **Spike this first in Phase 2** because the whole "same session" requirement hangs on it.
- Fallback if stock MCP cannot share the context: the Relay MCP server exposes its own thin browser tools bound directly to the agent's `Page` (snapshot via `page.ariaSnapshot()`, click/fill by ref, etc.). More code, total control.

**MCP composition (opinionated):** give each AI run *two* MCP servers:
1. `playwright`: stock `@playwright/mcp`, attached to the shared session, with an explicit tool allowlist (see Pitfalls: deny `browser_evaluate`-class tools and file upload/arbitrary navigation outside `allowed-origins`).
2. `relay`: custom, in-process in the agent, tools: `ask_user(question, options?)` (clarification; surfaces in UI, blocks until answered), `get_spec()`, `apply_edit(...)` (goes through Spec Engine so AI edits are AST patches, not raw file writes), `list_credentials()` (names only), `use_credential(name, field)` (agent types the secret; the model never sees the value), `run_spec()`.
The AI is told to author the spec via `relay.apply_edit` and not by editing files with generic file tools (deny those tools), so human and AI edits go through the same engine and single-writer lock.

Transport for the MCP servers: Streamable HTTP on `127.0.0.1:<ephemeral>` with a per-run bearer token written into a `0600` temp config, or a stdio shim (`relay-agent mcp-proxy`) that forwards to the agent. All three CLIs support stdio MCP; HTTP support varies, so keep the stdio shim ready. [MED]

### Pattern 5: Live Browser View = Screencast Frames + Input Forwarding  [HIGH: Playwright ships the pattern]

**What:** Playwright's own `@playwright/dashboard` (1.59+) is the reference design: the page screencast emits JPEG frames; the UI draws them in an `<img>`/canvas; the UI sends `mousemove/mousedown/mouseup/wheel/keydown/keyup`, `navigate/back/forward/reload`, tab select/close, and debugger pause/step back to the browser. Its channel types (`frame {data,viewportWidth,viewportHeight}`, `tabs`, `debuggerPaused`, `apiCalls`, `debuggerSource`) are a ready-made shape for Relay's `browser.*` RPC. [HIGH: read from upstream source]

**Sources of frames:** `page.screencast.start({ onFrame: ({data, timestamp}) => ..., size, fps })` (1.59; `timestamp` 1.61; `fps` 1.64) or CDP `Page.startScreencast`. Frames ride the loopback WS as **binary** messages (not base64 JSON) with backpressure (drop frames when the socket buffer is high).

**Decision, phased:**
1. **v1 authoring = real headed Chromium window.** The user asked for "a real browser opens". It is zero-latency, handles file dialogs, IME, extensions, and costs nothing. The web UI sits beside it.
2. **v1.x = embedded screencast view** (needed for the visual editor's "next to the live app" layout, element hover-highlight, and step overlays). Build it by following the dashboard's pattern. Embedding the target app in an `<iframe>` is not an option (X-Frame-Options/CSP frame-ancestors, cookies, VPN-only hosts).
3. Element picking works in either mode via the recorder's `inspecting` mode (`ElementPicked` carries selector + aria snapshot).

### Pattern 6: CLI Provider Adapter  [MED: Claude HIGH, Codex MED, Copilot MED/LOW]

**What:** One interface; adapters spawn the user's own installed CLI per task, normalize output to Relay events, and never read or store tokens.

```typescript
interface AiProvider {
  id: 'claude' | 'codex' | 'copilot';
  detect(): Promise<{ installed: boolean; version?: string; authenticated: 'yes'|'no'|'unknown' }>;
  run(task: AiTask, ctx: { cwd: string; mcpServers: McpServerSpec[]; env: NodeJS.ProcessEnv; signal: AbortSignal }): AsyncIterable<AiEvent>;
}
type AiEvent = { t:'text'|'tool_call'|'tool_result'|'ask_user'|'cost'|'done'|'error'; ... };
```

Per-CLI mapping (verified facts, then what must be spiked):

| | `claude -p` | `codex exec` | `copilot -p` |
|---|---|---|---|
| Stream format | `--output-format stream-json --verbose --include-partial-messages` (NDJSON); `system/init` event lists `mcp_servers` + `mcp_server_errors`; `result` has `total_cost_usd`, `session_id` [HIGH] | `--json` JSONL: `thread.started`, `turn.*`, `item.*` (incl. MCP tool call items), `error` [HIGH] | `--output-format json` JSONL; general event schema not documented in what I read [MED/LOW] |
| MCP config | `--mcp-config <file-or-json>`; add `--strict-mcp-config` so repo `.mcp.json` is ignored [HIGH] | `config.toml` `[mcp_servers.*]`; `-c mcp_servers…=` override reported working in a blog, but one issue reports `--ignore-user-config` + `-c` did not register the server [LOW] | `--additional-mcp-config` (I recall `@file`/JSON; not found in docs I fetched) [LOW]; `copilot mcp` manages persistent config [MED] |
| Non-interactive tool approval | `--allowedTools "mcp__playwright__*,mcp__relay__*"`; `--permission-mode dontAsk` or `--permission-prompts none` (v2.1.259+) so unlisted calls are denied, not hung [HIGH] | Default sandbox read-only; **issue reports MCP tool calls auto-cancel in `exec` because approval can't be answered** (needs per-tool `approval_mode`, or the dangerous bypass flag) [LOW, single report] | `--allow-tool 'server(tool)'`, `--deny-tool`, `--no-ask-user`, `--allow-all-tools` [HIGH] |
| Resume / multi-turn | `--resume <session_id>`, `--continue` [HIGH] | `codex exec resume <id>` [HIGH] | not verified |
| Schema output | `--json-schema` [HIGH] | `--output-schema` [HIGH] | not verified |
| Auth detection | CLI handles login; `--bare` ignores subscription login, so **do not use `--bare`** for subscription users [HIGH] | `codex login` / saved creds; `CODEX_API_KEY` for CI [HIGH] | `COPILOT_GITHUB_TOKEN` > `GH_TOKEN` > `GITHUB_TOKEN`; classic PATs (`ghp_`) unsupported [HIGH] |

**Rules for all adapters:**
- Spawn with a **sanitized env** (do not leak Relay session tokens, credential env vars, or the agent's own secrets into the child). Pass only what the CLI needs to find its own login.
- Use `cross-spawn` or `shell:false` with resolved `.cmd` paths on Windows; global npm CLIs are `.cmd` shims and plain `spawn('claude')` fails there.
- Detect = run `<cli> --version`, then a cheap auth probe per CLI; return `unknown` rather than guessing, and let the user run a 1-token "test connection" from the UI.
- Prompts reference credentials by name (`{{cred:qa_user}}` -> `relay.use_credential`), never values.
- Hard timeout + `AbortSignal` -> SIGINT first (Claude ends the turn cleanly on SIGINT, not SIGTERM), then kill the process tree.
- Surface cost where the CLI reports it (`total_cost_usd`).

**Vendor-terms note [MED, needs a human decision before ship]:** Anthropic's legal page permits an end user to sign in to the **unmodified** Claude Code binary with their own subscription, but forbids third-party developers from offering Claude.ai login, routing requests through subscription credentials, or collecting/storing tokens; developers building products on the Agent SDK are told to use API keys. Relay launching the user's own installed binary and never touching tokens is on the permitted side of that line as written, but it is close to the boundary and the policy changed several times in 2026 (press reports a separate Agent SDK/`claude -p` usage credit from mid-June 2026 for subscription plans; secondary sources only, LOW). Keep the provider interface API-key-capable (Agent SDK with Console key) as the contractually clean alternative. Codex's CI guidance says use `CODEX_API_KEY`, treats `~/.codex/auth.json` as a password, and recommends not exposing keys to workflows that run repo code.

### Pattern 7: Two Run Paths, One Result Contract  [MED: design]

**What:** Local run, execution-agent run, and GitHub Actions run all execute **`npx playwright test` from the repo's own config** and produce the same machine format, so the server has exactly one ingestion path.

- **Contract:** Playwright's JSON reporter output (+ `test-results/` artifacts) normalized to `RunResult` in `packages/protocol`. Per-test events are streamed live only on agent paths; Actions path ingests the final JSON after the run.
- **Execution agent (`relay-agent --runner`):** same binary, no gateway/UI. Pulls typed job `{repoUrl, commitSha, grep|paths, envName, workers}` over its outbound WSS; fetches/checks out the commit into its own cache directory using *its own* Git credentials; resolves env + credentials from its local keychain/env; runs Playwright with `--reporter=<abs path to pw-reporter>,json` and CLI overrides (`--trace=retain-on-failure` etc.) so the repo config is untouched; uploads results (and artifacts if configured). **The job schema is a closed set of fields, never a command string.** With no server auth in v1, a free-form "run this" message would be remote code execution on every runner for anyone on the network.
- **GitHub Actions:** workflow in the generated repo takes `workflow_dispatch` inputs (env, grep) and uploads the JSON report + traces as artifacts. **Who holds the GitHub token is the real design question:** the server holding a PAT/App key contradicts "an unauthenticated server must not hold shared secrets", and GitHub-hosted runners cannot call back into an internal server. Recommended v1: the *triggering user's agent* dispatches the workflow and polls/ingests results using that user's existing GitHub credentials, then reports the summary to the server. Scheduled suites on Actions can use workflow `schedule:` cron in the repo and be ingested by any online agent. Revisit when Entra SSO lands. [LOW/MED: this is a recommendation to validate in phase research]
- **Credentials:** execution agents get credentials from their own keychain/env; Actions get them from repo secrets (as in PROJECT.md). The same env-var contract (`RELAY_CRED_*`, `BASE_URL`) makes specs identical across paths.

### Pattern 8: Replay-to-Step / Run-from-Step  [LOW: the hardest open design problem]

"Replay up to a selected step, then continue by hand or AI in the same page" conflicts with Playwright Test's lifecycle: the test runner owns the context and closes it at test end. Options:

- **(A) Instrumented in-agent replay (recommended candidate):** use ts-morph to make a temp copy of the test body, insert `await __relay.checkpoint(i)` between top-level statements (so pause/step/stop work), transpile, and evaluate in the agent against the shared `page` with `expect` in scope. Because it executes the spec's *own statement text*, "advanced code" blocks run too, and variables share scope across steps. Limits: custom fixtures, hooks, `test.use`, and config-driven options are unavailable, so detect them and fall back to (B). Place the temp file beside the original so relative imports resolve.
- **(B) Truncated spec through real `@playwright/test`,** connected to the shared browser via `connectOptions`, held open at the end. Faithful semantics, but the test creates its own context (not the shared default), so the take-over target differs. Needs the spike from Pattern 4.
- **(C)** Always re-run from the start headed (no shared state afterwards). Simplest; poor UX for long flows.

Whatever is chosen, **"Run" (pass/fail source of truth) is always the real `npx playwright test`.** Replay is a *dev-loop* feature; label it as such.

---

## Data Flow

### Pairing + Session

```
Agent start ─► prints/shows pairing code, listens 127.0.0.1:PORT
Web UI ─► (LNA prompt: loopback-network) ─► ws://127.0.0.1:PORT   [Origin checked]
UI: send {hello, protocolVersion} ─► Agent: {agentId, name, version, needsPairing}
UI: send {pair, code} ─► Agent verifies code+origin ─► asks local user to confirm
Agent ─► {sessionToken (signed, bound to origin), expiresAt}  ─► UI stores in sessionStorage
Subsequent connections: {resume, sessionToken} first message
```

### Record

```
UI: browser.start({url, env}) ─► Session Manager launches Chromium (headed), attaches recorder
Human clicks/types in the real window
  Playwright Recorder ─► actionAdded(action, code) ─► Recorder adapter ─► Spec Engine.insertAction(...)
  Spec Engine patches file text ─► workspace writes file (hash check) ─► watcher ignores own write
  Agent ─► UI: spec.changed {ir}      (UI step list updates live)
UI: replay/run ─► Runner (`npx playwright test file -g title --headed`) ─► per-step results ─► UI
```

### AI authoring (with take-over)

```
UI: ai.start({prompt, provider}) ─► AI adapter: build MCP config (playwright + relay) ─► spawn CLI
CLI ─► MCP tools ─► shared browser (human watches headed window / screencast)
CLI ─► relay.apply_edit ─► Spec Engine ─► file ─► spec.changed ─► UI
CLI ─► relay.ask_user("Is 10% discount before or after tax?") ─► UI prompt ─► answer ─► tool result
UI: pause ─► state PAUSED(AI) ─► user takes over ─► recorder on ─► human actions ─► Spec Engine
UI: hand back ─► AI_DRIVING (agent injects "user did X; continue" into the CLI session via resume/next turn)
AI finishes ─► relay.run_spec() ─► Runner ─► validation result ─► AI adapter emits done
```
Because `claude -p`/`codex exec` are one-shot processes, "hand back" is implemented as a **new turn with `--resume <session_id>`** carrying a summary of what the human did, not as a live injection.

### Visual edit

```
UI: spec.open(path) ─► Spec Engine.parse ─► IR ─► UI renders steps (+ Monaco for raw blocks)
UI: edit intent {op:'setLocator', node, locator} ─► Spec Engine patch ─► file ─► IR delta
UI: pickElement(node) ─► recorder 'inspecting' ─► ElementPicked ─► candidate locators ─► UI chooses
UI: replayTo(node) ─► Pattern 8 ─► live view shows state at step N
VS Code hand-edit ─► watcher ─► re-parse ─► spec.changed (UI keeps selection by tree diff)
```

### Agent <-> Server (outbound WSS)

```
Agent ─► wss://server/agent  {enrollToken, agentId, version, capabilities:[interactive|runner]}
Server ─► {accepted, serverTime, config}        # reconnect with jittered backoff; ping/pong 20s
Agent ─► catalog.diff {project, files:[{path,tests:[{title,tags,steps}]}]}   # metadata only
Agent ─► presence.editing {project, path, user, ttl}                          # advisory
Agent ─► git.sync {project, branch, ahead, behind, dirty}                      # for team-visible status
Server ─► job.assign {jobId, repoUrl, sha, grep, envName}                      # closed schema; runner only
Agent ─► job.event {jobId, test, status, duration} … job.done {resultSummary, artifactRefs}
UI ◄─► Server REST/WS: projects, agents, history, schedules, reports
```
All three channels use one envelope `{id, type, method|event, params|result|error, v}` validated by zod on both ends, plus a `protocolVersion` handshake: agent and server must tolerate N-1; additive-only changes within a major.

### Key Data Flows (summary)

1. **Edit path:** UI intent -> agent Spec Engine -> file -> watcher -> IR delta -> UI. Never UI -> server -> agent.
2. **Browser path:** Chromium -> screencast -> agent -> binary WS -> UI; input the reverse. Never via the server.
3. **Result path:** Playwright JSON -> `RunResult` -> server (history/reports). Server holds results and metadata only, not source.

---

## Build Order (Dependencies)

```
protocol + spec-model ─┬─► spec-engine ───────────────────────────────┐
                       ├─► agent gateway + pairing ──► web shell      │
                       └─► server skeleton + uplink (parallel)        │
agent gateway ─► browser session mgr ─► recorder ─► (engine) ─► RECORD E2E
                                   └─► screencast/live view
RECORD E2E ─► workspace+git ─► env/credentials ─► runner (local run)
runner + engine + session ─► visual editor (+ replay-to-step, element pick)
session + engine + credentials ─► MCP + AI adapters ─► AI mode (+ take-over)
runner ─► execution-agent mode ─► scheduler ─► GitHub Actions path
```

Suggested phase cut (feeds the roadmap):

1. **Foundations + walking skeleton.** Monorepo, `protocol`, server/agent skeletons, outbound WSS handshake, HTTPS-served web app, loopback gateway with Origin/Host checks and pairing, first-run LNA onboarding screen. *Parallel track:* `spec-engine` + corpus + round-trip test harness (it has no upstream dependency and is the core value). Exit: paired UI can call `agent.ping` and open a file via the engine.
2. **Browser session + record mode.** Session manager, shared-context spike (Pattern 4), recorder adapter + contract test, record -> spec via engine, local run with per-step results. Exit: record a click flow, get a clean `test.step` spec that runs with plain `npx playwright test`.
3. **Workspace, Git UX, environments, credentials.** Clone/pull/commit/push/PR, sync status, env manager, keychain credentials + `RELAY_CRED_*` emission.
4. **Visual editor.** IR rendering, locator editing, insert/delete/reorder, Monaco advanced blocks, hand-edit reload, element picker, embedded screencast, replay-to-step (spike-gated, Pattern 8).
5. **AI mode.** Relay MCP + stock Playwright MCP attach, one provider end-to-end first (Claude: best-documented headless contract), then Codex and Copilot adapters, take-over/hand-back state machine, `ask_user`, "run once to validate".
6. **Server coordination features.** Registry UI, catalog index, presence, history/reporting (the uplink already exists from Phase 1; this phase fills in the features).
7. **Remote runs + scheduling.** Execution-agent mode, job queue, scheduler, then GitHub Actions dispatch/ingest, artifact upload config.

Phases 1's engine track and server skeleton can run in parallel with gateway work. Phase 5 depends on Phase 2's session decisions, so do not start MCP work before the shared-context spike resolves.

---

## Scaling Considerations

Target is one QA team, so scale is about reliability, not volume.

| Scale | Architecture Adjustments |
|-------|--------------------------|
| ~10-50 agents, 1 team | Single Fastify instance + Postgres, in-memory WS map, `pg-boss` queue. This is the design above. |
| ~200 agents / many runs | Add sticky routing or Redis pub/sub for the WS fan-out if the server is scaled horizontally; move artifacts to S3-compatible storage. |
| Multi-team / SSO era | Entra SSO, per-project authorization on every method, shared credential vault, signed job dispatch. |

### Scaling Priorities

1. **First bottleneck: artifact volume** (traces/videos). Default to keeping artifacts on the agent with a pointer, upload on demand or on failure only; add object storage later.
2. **Second: run queue fairness** with few execution agents. Per-project concurrency caps and agent capability tags before anything fancier.
3. **Agent-side:** screencast bandwidth over loopback is a non-issue; CPU for JPEG encoding is. Cap fps/size, pause the stream when the tab is hidden.

---

## Anti-Patterns

### Anti-Pattern 1: Re-printing the whole spec after an edit
**What people do:** Parse to a model, edit the model, regenerate the file (or run Prettier over it).
**Why it's wrong:** Rewrites user formatting/comments, reorders code, and destroys the "developers and testers share one file" promise; every edit makes noisy Git diffs.
**Do this instead:** Node-level text patching with source ranges (Pattern 2); byte-identical no-op round trip as a CI test.

### Anti-Pattern 2: A second source of truth (sidecar JSON / DB copy of steps)
**What people do:** Store the visual model in Relay's DB and "export" to code.
**Why it's wrong:** It is exactly the proprietary-DSL lock-in PROJECT.md rejects; it drifts the moment someone edits in VS Code.
**Do this instead:** File is truth; IR is derived on every read; server catalog is a disposable index.

### Anti-Pattern 3: Routing code or browser frames through the central server
**What people do:** Relay everything through the server because it avoids loopback/LNA problems.
**Why it's wrong:** Violates the core privacy/architecture decision, adds latency, and makes the unauthenticated server a holder of source and session data.
**Do this instead:** Direct loopback channel; if a browser cannot reach loopback, use the agent-hosted shell or a native-messaging extension, not the server.

### Anti-Pattern 4: Generic shell/file endpoints on the agent, or generic tools for the AI
**What people do:** Add `exec` / `readFile(path)` RPCs "for convenience", or give the CLI `Bash`/`Edit`.
**Why it's wrong:** Any compromised web origin or prompt-injected page becomes code execution on the user's machine.
**Do this instead:** Typed methods only; workspace-root realpath checks; AI limited to MCP tools via allowlist, spec edits through `relay.apply_edit`.

### Anti-Pattern 5: Using `localhost`, `0.0.0.0`, or tokens in URLs
**What people do:** Bind to `localhost`/all interfaces, pass the session token as `?token=`.
**Why it's wrong:** DNS rebinding, LAN exposure, IPv6/IPv4 mismatch, tokens in logs/history.
**Do this instead:** Bind `127.0.0.1`, validate `Host` and `Origin`, auth in first message.

### Anti-Pattern 6: Letting the AI observe secrets
**What people do:** Put passwords in prompts or let the model call `evaluate`/read input values.
**Why it's wrong:** Secrets enter vendor logs and model context.
**Do this instead:** `use_credential` typed by the agent; disable evaluate-style tools; consider Playwright MCP `--secrets` masking (verify exact semantics); prompts contain names only.

### Anti-Pattern 7: Building a custom recorder first
**What people do:** Inject a custom script to capture clicks.
**Why it's wrong:** Re-implements iframe/shadow/popup/locator-quality problems Playwright solved; ends up worse and drifting.
**Do this instead:** Playwright's recorder behind `RecorderPort`; custom only as a measured last resort.

### Anti-Pattern 8: Server-dispatched free-form commands to agents
**What people do:** `job.assign {command: "..."}` for flexibility.
**Why it's wrong:** With no server auth in v1 this is network-wide RCE on every runner.
**Do this instead:** Closed job schema, enrollment tokens, allowlisted repo URLs per runner.

---

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Playwright (`playwright-core`, `@playwright/test`, `@playwright/mcp`) | Library + child process; pin exact version in agent | Recorder `_startRecording`, `browser.bind`, `page.screencast` are version-sensitive (1.59+ features; latest seen 1.66). Contract tests on upgrade. |
| `claude` / `codex` / `copilot` CLIs | Spawn per task, JSON stream out, MCP config in | Never read their token files. Windows `.cmd` shims. Project-level config in the repo (`.mcp.json`, hooks) is loaded by `claude -p` without a trust prompt unless `--bare`/`--strict-mcp-config`: use `--strict-mcp-config` and treat the repo as untrusted input. |
| GitHub | `git` CLI for clone/push (user's creds), Octokit/`gh` for PRs and `workflow_dispatch` | See Pattern 7 on token custody. |
| OS keychain | Native binding in agent | Private credentials only in v1; never sent to server. |
| Browser permission APIs | `navigator.permissions.query('loopback-network')` in UI | Drive first-run onboarding and the denied-state remediation message. |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Web UI <-> Agent gateway | WS JSON RPC + binary frames, direct loopback | Typed by `protocol`; the only path for source/browser data. |
| Web UI <-> Server | HTTPS REST + WS | Metadata only. |
| Agent <-> Server | Outbound WSS, same envelope | Agent always dials; closed message set; runner jobs closed schema. |
| Gateway <-> Domain services | In-process typed calls | Gateway holds auth; services assume authenticated, authorized input. |
| Spec Engine <-> everything | Pure functions (text in/out) | No Playwright, no fs; trivially testable. |
| Agent <-> AI CLI | stdio (stream-json/JSONL) + MCP over loopback or stdio shim | Child process lifecycle owned by adapter. |
| AI CLI <-> Browser | MCP only | Single-writer lock decides who may act. |

---

## Research Flags (what needs deeper phase-level research or a spike)

| Item | Phase | Why |
|------|-------|-----|
| Shared context across recorder + MCP + screencast (`browser.bind` vs persistent context + CDP port) | 2 (before 5) | Whole "same session" requirement; attach semantics unverified. |
| `context._startRecording` params, coexistence with other clients, whether programmatic actions are ignored | 2 | Underscore API; may need Adapter B (jsonl). |
| Replay-to-step design (A/B/C) | 4 | No prior art found; affects UX promise. |
| Codex `exec` + MCP approvals; Copilot `--additional-mcp-config`/event schema | 5 | Single-report / unverified facts; test with real installs on all three OSes. |
| Claude/Anthropic terms for `claude -p` + subscription; usage-credit change | before 5 ships | Secondary sources only; legal/vendor read needed. |
| Safari/Firefox behavior for `ws://127.0.0.1` from HTTPS | 1 | Decide supported-browser matrix; test on actual versions. |
| GitHub token custody for Actions dispatch/ingest | 7 | Conflicts with no-secrets-on-server; recommended agent-side custody needs validation. |
| Agent packaging/distribution on 3 OSes (Node + Playwright + browsers; SEA not straightforward) | 1 | `npx`/global install is the safe v1; installers later. |
| Server hosting must be HTTPS (internal CA) | 1 | Chrome auto-denies LNA from insecure contexts. |

---

## Sources

- Chrome for Developers, "Local Network Access" blog and guidance (permission prompt in Chrome 142, `loopback-network`/`local-network`, WebSocket/fetch/`targetAddressSpace`, secure-context requirement, Permissions-Policy delegation): https://developer.chrome.com/blog/local-network-access , https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access  [HIGH]
- MDN, Local network access: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_Network_Access  [HIGH]
- Mozilla support, Firefox local network permissions (`network.lna.blocking`, rollout 149/151 conflict): https://support.mozilla.org/en-US/kb/control-personal-device-local-network-permissions-firefox , https://firefox-admin-docs.mozilla.org/reference/policies/localnetworkaccess/  [MED]
- WebKit bugs on loopback mixed content (171934, 173161, 279249): https://bugs.webkit.org/show_bug.cgi?id=171934 , https://bugs.webkit.org/show_bug.cgi?id=279249  [LOW for current status]
- Figma, Local network access in Figma: https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma  [HIGH]
- Postman Agent docs: https://learning.postman.com/docs/getting-started/about-postman-agent/  [MED]
- 1Password community (move from localhost WebSocket to native messaging): https://1password.community/discussion/comment/382752  [MED]
- Playwright release notes (`browser.bind`, `page.screencast`/`onFrame`, bundled MCP/CLI, WebMCP; latest seen 1.66): https://playwright.dev/docs/release-notes  [HIGH]
- Playwright MCP options: https://playwright.dev/mcp/configuration/options ; browser extension mode: https://playwright.dev/mcp/configuration/browser-extension  [HIGH]
- Playwright source read via GitHub raw (recorder events, `_startRecording` event sink, codegen action types, `jsonl` language, dashboard channel): `packages/playwright-core/src/server/recorder.ts`, `packages/playwright-core/src/client/browserContext.ts`, `packages/isomorphic/codegen/actions.d.ts`, `packages/isomorphic/codegen/jsonl.ts`, `packages/dashboard/src/dashboardChannel.ts` in https://github.com/microsoft/playwright  [HIGH; internal APIs, version-pin]
- Playwright CLI codegen page (text output only): https://playwright.dev/agent-cli/commands/codegen  [MED]
- Claude Code headless/Agent SDK CLI (`-p`, `stream-json`, `--mcp-config`, `--allowedTools`, `--permission-prompts none`, `--bare` and subscription login, `--resume`, `--json-schema`): https://code.claude.com/docs/en/headless  [HIGH]
- Claude Code legal and compliance (unmodified binary, no third-party login/token intermediation): https://code.claude.com/docs/en/legal-and-compliance  [HIGH]
- Codex non-interactive mode (`--json`, `--output-schema`, sandbox, resume, `CODEX_API_KEY`, MCP trust): https://learn.chatgpt.com/docs/non-interactive-mode ; MCP config: https://developers.openai.com/codex/mcp ; exec MCP approval issue: https://github.com/openai/codex/issues/24135  [HIGH / LOW for the issue]
- GitHub Copilot CLI programmatic reference (`-p`, `--output-format`, `--allow-tool`, `--no-ask-user`, token env vars): https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference  [HIGH; `--additional-mcp-config` not confirmed]
- Press on Anthropic subscription/Agent SDK policy changes in 2026: https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access , https://venturebeat.com/technology/anthropic-reinstates-openclaw-and-third-party-agent-usage-on-claude-subscriptions-with-a-catch  [LOW]

---
*Architecture research for: AI-native no-code Playwright test automation (hybrid web + local agent)*
*Researched: 2026-12-18*
