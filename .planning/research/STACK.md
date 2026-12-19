# Stack Research

**Domain:** AI-native no-code test automation platform on Playwright (hybrid: React studio + Fastify/Postgres coordination server + cross-platform local agent)
**Researched:** 2026-12-18
**Confidence:** MEDIUM-HIGH (versions verified against the npm registry and official docs on 2026-12-18; items marked LOW or MEDIUM below need a spike)

Confidence tags: HIGH = verified in official docs/registry/source; MEDIUM = official docs plus judgment, or a documented-but-evolving surface; LOW = secondary sources or inference.

## Headline decisions

1. **TypeScript everywhere, one pnpm monorepo** (`apps/studio`, `apps/server`, `apps/agent`, `packages/shared`). Zod schemas in `shared` define every wire message (studio-agent, agent-server).
2. **Agent = Node 24 LTS process, shipped inside a thin Electron tray shell** (not Node SEA, not pkg, not Tauri). Reasons are in "Agent packaging" below.
3. **AST = ts-morph 28.** It bundles its own TypeScript 6.0, so the TypeScript 7 native-compiler change does not affect it.
4. **Live browser = Playwright `page.screencast` `onFrame` JPEG frames over a binary WebSocket to a canvas, with input sent back through Playwright's `page.mouse` / `page.keyboard`.** A headed pop-out window is the escape hatch. noVNC is rejected.
5. **Recording = Playwright's own recorder via the private `browserContext._startRecording()`, not a hand-written recorder.** It is in 1.66.1 and gives structured actions plus generated code. Pin Playwright exactly.
6. **Own in-process MCP server on `@modelcontextprotocol/sdk`**, not `@playwright/mcp`. Relay has to see every AI action in order to turn it into a spec step.
7. **Keychain = `@napi-rs/keyring`.** keytar is dead (last release 2023-05).

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Node.js | 24.x LTS (Active LTS, EOL 2028-04) | Runtime for server and agent | Playwright 1.65+ dropped Node 20. Node 24 is Active LTS. Electron 45.8.2 embeds Node 24.24, so the agent runs the same Node in dev and in the packaged app. Node 26 enters LTS in Oct 2026 but Electron's Node line is the constraint. | HIGH |
| TypeScript | 6.0.x for tooling (`typescript@~6.0.3`); ts-morph carries its own 6.0 | Language | TS 7.0 (native compiler) shipped 2026-07 with no programmatic API. 7.1.x now exports a new, different API, but the ecosystem (ts-morph, typescript-eslint, bundler dts plugins) is not migrated. Pin 6.0 for build tooling. You may run `tsgo`/7.x only as a type-check step. | HIGH (TS7 facts), MEDIUM (7.1 ecosystem state) |
| Playwright | `playwright-core@1.66.1`, exact pin (no caret) in the agent; `@playwright/test@1.66.1` in generated repos | Browser automation, recorder, screencast, element picker | 1.59 added `page.screencast` (with `onFrame`) and `page.pickLocator()`. 1.62 bundled MCP/CLI. 1.64 added `fps`. 1.66 is current. Exact pin because Relay depends on one private API (`_startRecording`). | HIGH |
| ts-morph | 28.0.0 (`@ts-morph/common` 0.29.1, bundles TS 6.0) | Read, modify, write Playwright specs through the AST | Node-level navigation, surgical text edits that preserve user formatting and comments, and trivia handling. This is what the "advanced code block" fallback needs. Verified: the bundle's `versionMajorMinor` is "6.0", so TS 7 cannot break it. | HIGH |
| Fastify | 5.12.x | Coordination server and agent local HTTP/WS server | Matches the proposed stack. Fastify 5 is mature, and `@fastify/websocket` 11.x supports it. Use the same framework in server and agent so the auth, validation and logging plugins are shared. | HIGH |
| `@fastify/websocket` | 11.3.x (wraps `ws` 8.x) | WSS to agents, and studio-to-agent channel | Maintained official plugin. | HIGH |
| `fastify-type-provider-zod` | 7.0.0 (needs zod >= 4.1.5, `@fastify/swagger` >= 9.5.1) | Typed routes from the shared Zod schemas | One schema language across the wire protocol, routes and MCP tool schemas. | HIGH |
| Zod | 4.6.x | Schemas for wire protocol, MCP tool inputs, config | MCP SDK 1.32 accepts Zod 3.25 or 4. | HIGH |
| React | 19.3.x | Studio UI | Standard. | HIGH |
| Vite | 8.4.x (needs Node ^20.19 or >=22.12) | Studio build and dev server | Current major. Vitest 5 supports Vite 6/7/8. | HIGH |
| Tailwind CSS | 4.3.x | Styling | v4 CSS-first config, which `shadcn` 4 targets. | HIGH |
| shadcn/ui (CLI `shadcn@4.24`) | n/a (copy-in components on Radix) | Component kit | Copy-in code, no runtime dependency to lock to. | HIGH |
| PostgreSQL | 17 or 18 (Docker image `postgres:17`) | Server database | Required by the brief. Docker-deployable. | HIGH |
| Drizzle ORM | `drizzle-orm@0.45.4` + `drizzle-kit` matching, `pg@8.23` driver | Server schema, migrations, queries | Latest stable tag is 0.45.4. 1.0 is still RC (`1.0.0-rc.6`), so pin 0.45.x and migrate later. TS-first schema fits the shared types. Kysely 0.29 is the equally valid alternative. | MEDIUM |
| pg-boss | 12.43.x (Node >=22.12, Postgres only) | Server scheduling (cron suites), retries, job queue, remote-run dispatch | Postgres-only, so no Redis. Has cron schedules, retries and singleton keys. Fits "scheduling of test suites" and "execution agent run queue" with zero extra infrastructure. | MEDIUM |
| Electron | 45.8.x (Chromium 156, Node 24.24) | Agent tray shell, pairing dialog, auto-update, auto-start | See "Agent packaging". | MEDIUM |
| electron-builder + electron-updater | 26.18.0 + 6.8.11 | Installers (NSIS/MSI, dmg, AppImage/deb), signed auto-update via GitHub Releases | Most mature signing, notarization and update path for Electron. | MEDIUM |
| `@napi-rs/keyring` | 2.1.3 (prebuilt per-platform optional deps: darwin x64/arm64, win32 x64/arm64/ia32, linux gnu/musl x64/arm64) | OS keychain for private credentials | Rust `keyring` crate through napi-rs. Prebuilt binaries mean no node-gyp. Active (published 2026-12-14). keytar 7.9.0 has had no release since 2023-05. API is sync (`new Entry(service, user).setPassword()`). | HIGH |
| `@modelcontextprotocol/sdk` | 1.32.3 | In-agent MCP server exposing browser tools to the AI CLIs | Official TS SDK, current `latest`. | HIGH |

### Studio (React) supporting libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@tanstack/react-query` | 5.108.x | Server state (catalog, runs, history) | All server and agent REST data. |
| `@tanstack/react-router` | 1.171.x | Type-safe routing | SPA with typed route params (project, spec, step). React Router 8.5 is an acceptable substitute. |
| Zustand | 5.1.0 | Local UI state (selected step, live-view mode, agent connection) | The live editing session store. |
| `@monaco-editor/react` + `monaco-editor` | 4.7.0 + 0.58.x | "Advanced code" block viewer/editor | Only for blocks the AST can't show as steps. Lazy-load, because it is large. |
| `@dnd-kit/core` | 6.3.1 | Drag-reorder steps | Step list reordering. |
| `react-resizable-panels` | 4.x | Steps panel beside live browser | Split-pane editor layout. |
| `@xterm/xterm` | 6.0.0 | Optional: show AI CLI output stream | Only if you show raw CLI transcripts; otherwise render parsed events. |
| `vitest` | 5.1.x | Unit tests (also for ts-morph round-trip fixtures) | Everywhere. |

### Agent (Node) supporting libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `simple-git` | 4.3.0 | Git operations (clone, pull, commit, push, log, diff, restore) | Wraps the user's system `git`, so it inherits their credential helper (Git Credential Manager) and SSH config. Detect `git` at startup. |
| `@octokit/rest` | 22.0.1 | GitHub API: create PR, list PRs, `workflow_dispatch`, fetch run results | PR creation from the agent and Actions triggers from the server. |
| `@octokit/auth-oauth-device` | latest | GitHub device-flow login for the user's PR token | Token stored in OS keychain. Fallback: detect `gh auth token`. |
| `execa` | 10.2.1 | Spawn `claude -p`, `codex exec`, `copilot -p` with streaming stdout, timeouts, kill trees | All provider adapters. Always pass argv arrays, never a shell string. |
| `node:sqlite` (`DatabaseSync`) | built in, Stability 1.2 RC on Node 24 | Agent local state (workspaces, sessions, pairings, run cache) | Avoids a native addon in the installer. Fallback: `better-sqlite3` 13.2 if the RC API bites. |
| `jose` | 6.3.1 | Signed, expiring, revocable agent session tokens (EdDSA JWT) | Studio-agent sessions after pairing. |
| `chokidar` | 6.0.1 | Watch spec files so VS Code edits reload in the visual editor | Bidirectional editing. |
| `pino` | 10.4.0 | Structured logging | Fastify default logger. |
| `env-paths` | 4.0.0 | Per-OS config/data/log dirs | Agent state location. |
| `which` | 7.0.0 | Find `claude`, `codex`, `copilot`, `git`, `node` on PATH | Provider detection. On Windows, the `.cmd` shims are the main hazard. |
| `tsdown` | 0.23.x (or `esbuild`) | Bundle server and agent for production | Bundle app code. Leave `playwright-core`, native addons and Electron external. |
| `pnpm` | 12.x workspaces (+ `turbo` 2.11 if build times demand it) | Monorepo | Shared Zod types across three apps. |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Vitest 5 | Unit and AST round-trip tests | Golden-file tests: spec to steps to spec must be byte-stable for untouched code. |
| Playwright Test 1.66 | End-to-end tests for the studio and agent | Dogfood: Relay's own e2e uses the generated-spec shape. |
| `electron-builder` | Package and sign agent | Needs CI runners for all three OSes. macOS needs Developer ID signing and notarization. Windows needs a code-signing certificate or a cloud signing service. |
| Docker + `postgres:17` | Local and prod server | Required by the Docker-deployable constraint. |
| `drizzle-kit` | Migrations | Matches the `drizzle-orm` 0.45.x line. |

## Installation

```bash
# Workspace
corepack enable && pnpm init

# Studio (apps/studio)
pnpm add react react-dom @tanstack/react-query @tanstack/react-router zustand zod \
  @monaco-editor/react monaco-editor @dnd-kit/core react-resizable-panels
pnpm add -D vite@^8 @vitejs/plugin-react tailwindcss@^4 vitest typescript@~6.0
pnpm dlx shadcn@latest init

# Server (apps/server)
pnpm add fastify@^5 @fastify/websocket @fastify/cors @fastify/helmet @fastify/rate-limit @fastify/swagger \
  fastify-type-provider-zod zod drizzle-orm pg pg-boss @octokit/rest pino
pnpm add -D drizzle-kit @types/pg

# Agent (apps/agent)
pnpm add playwright-core@1.66.1 --save-exact
pnpm add ts-morph@^28 fastify@^5 @fastify/websocket zod jose simple-git @octokit/rest @octokit/auth-oauth-device \
  @modelcontextprotocol/sdk @napi-rs/keyring execa chokidar which env-paths pino
pnpm add -D electron@^45 electron-builder tsdown

# Generated test repos (written by the agent into the user's repo)
npm i -D @playwright/test@1.66.1
```

## Architecture-critical stack decisions

### 1. Recording: use Playwright's own recorder via a private API (MEDIUM)

Playwright has no public "give me recorded actions" callback. But `playwright-core@1.66.1` contains `BrowserContext._startRecording(params, eventSink)`. The server side is `ProgrammaticRecorderApp` with `recorderMode: "api"`, and Playwright's own CLI/MCP recorder tool uses it. I verified this in the installed `lib/coreBundle.js`. The sink receives `actionAdded` / `actionUpdated` / `signalAdded` with the structured action (`data`) plus the generated source line (`code`). That is exactly the "action / target / value" step model.

- Wrap it behind one `RecorderAdapter` in the agent, covered by a smoke test that runs on every Playwright bump.
- Pin `playwright-core` exactly. Bump it deliberately.
- Fallback if it breaks: inject a custom recorder with `page.addInitScript` + `page.exposeBinding`, and use public `page.pickLocator()` for locators. This is worse at locator quality. Do not build it up front.
- Do not recommend scraping `npx playwright codegen -o file` output. It opens its own Inspector window and cannot be embedded in the studio.

### 2. Element picking (HIGH)

`page.pickLocator()` (public, 1.59) enters hover-highlight mode and resolves to a `Locator`. `page.cancelPickLocator()` exits it. `locator.normalize()` (also 1.59) converts a locator to Playwright's preferred form. Use pickLocator for "pick a different element" in visual edit mode. Only stringify the result into the spec through the AST.

### 3. Live browser in the web UI (HIGH on API, MEDIUM on UX performance)

| Option | Verdict | Why |
|--------|---------|-----|
| **Playwright `page.screencast.start({ onFrame })`** | **Use** | Public API since 1.59. Gives `{ data: Buffer (JPEG), timestamp, viewportWidth, viewportHeight }`. Works in Chromium, Firefox and WebKit. `size` bounds the frames (default fits 800x800), so set it explicitly. Send frames over a binary WS frame to a `<canvas>` or `<img>` (use `createImageBitmap`). Drop frames when the socket's `bufferedAmount` is high. |
| Raw CDP `Page.startScreencast` + `Input.dispatch*` | Only if screencast limits bite | Chromium only, and you take on ack/backpressure handling yourself. Playwright's screencast is built on the same thing and is cross-browser. |
| Headed window | **Keep as "pop out" escape hatch** | The agent runs on the user's own machine, so a real window is free. Use it for SSO popups, native file pickers, OS dialogs and `<select>` popups, which screencast does not render. Note: screencast captures page content, not browser chrome. |
| noVNC / X11 / WebRTC desktop capture | **Do not use** | Needs a display server (Linux only, or an extra VNC server on Windows and macOS), has extra ports and auth, and the screen is not tied to a Playwright page, so coordinate mapping and element picking get harder. It only makes sense for a remote execution box with no screen, and that is not in v1. |

Input path for takeover: studio sends normalized `{type, x, y, button, key, modifiers}` to the agent. The agent replays with `page.mouse` / `page.keyboard` / `page.mouse.wheel`. Scale coordinates by `viewportWidth/viewportHeight` from the frame. Human and AI share one `Page`. Serialize access with a "who has control" lock, because that is the pause/take-over/hand-back feature.

### 4. AI browser tools: own MCP server (HIGH on SDK, MEDIUM on CLI wiring)

- Build one MCP server in the agent with `@modelcontextprotocol/sdk` 1.32.3. Bind it to loopback only and require a per-session bearer token, or use stdio launched per CLI call.
- Tools: `snapshot` (aria snapshot), `click`, `fill`, `press`, `select`, `navigate`, `assert_*`, `ask_user`, `done`. Each tool call goes through the same session object as the human's actions, and each one appends a step to the spec model. This is why `@playwright/mcp` (0.0.88, pre-1.0) is not the product path: it drives a browser but does not know about Relay's step model, the "password reference, never in the prompt" rule, or `ask_user` clarification.
- Use `@playwright/mcp` only for early prototyping, or as a reference for tool shapes.
- Test passwords: the tool takes a credential reference name (`{{cred:qa-admin}}`). The agent resolves it from the keychain inside the `fill` handler, so the secret never appears in prompts or tool results (redact in aria snapshots as well).

CLI invocation contract (verify on each CLI release, because flags move):

| CLI | Non-interactive call | MCP wiring | Risk |
|-----|---------------------|-----------|------|
| `claude -p` | `claude -p "<prompt>" --output-format stream-json --mcp-config <file> --allowedTools "mcp__relay__*"` | `--mcp-config` file, `--strict-mcp-config` | See "Vendor terms" below. |
| `codex exec` | `codex exec --json --sandbox read-only ...` | `-c mcp_servers.relay...` overrides or a scoped `CODEX_HOME` config | Open upstream issue (openai/codex #24135): MCP tool calls can be auto-cancelled in `exec` mode because approvals can't be answered. Needs a spike before committing to Codex in v1. |
| `copilot -p` | `copilot -p "<prompt>" -s --allow-tool=<...> --no-ask-user` | MCP server config per the Copilot CLI docs | `--additional-mcp-config` and JSON output flags are not confirmed. Read the Copilot CLI programmatic reference when building. |

Provider interface: `detect()`, `authStatus()`, `run({prompt, mcpEndpoint, cwd, signal}) -> AsyncIterable<Event>`. The CLI adapters are thin. Parse each CLI's JSON-lines output into a common event type.

### 5. AST layer (HIGH)

- **ts-morph 28.0.0**: use it. `Project` with `useInMemoryFileSystem: false`, `manipulationSettings` set to detect the file's indentation/quote style. Locate `test(...)`, `test.describe`, `test.step(...)` call expressions. Map each `test.step` body statement to a step model. Anything that doesn't match a known shape (loops, helper calls, custom logic, unknown fixtures) stays as an opaque "advanced" node, preserved by its source range, and is never re-printed.
- Do edits as targeted `replaceWithText` / `insertStatements` / `remove` on nodes. Do not regenerate whole files. This keeps VS Code diffs minimal.
- **Why not the raw TS Compiler API**: you would hand-write a text-edit layer and trivia/comment handling that ts-morph already provides. Use `ts.factory` only inside ts-morph escape hatches.
- **Why not recast**: it is a pretty-printer-preserving transformer for ESTree/Babel ASTs. It reprints modified nodes in its own style, and TS-specific syntax support depends on a Babel parser plugin. Use it only if you leave TS semantics behind.
- **TS 7 note**: the TS 7.0 announcement says the native compiler ships without a programmatic API, and 7.1 ships a new and different one. ts-morph does not use it. Re-evaluate in 2027 only if ts-morph announces a port.
- Do not let AST code depend on the user repo's installed `typescript` version. ts-morph's bundled TS parses their specs regardless.

### 6. Replay and per-step results (HIGH, pattern)

- Replay by spawning the repo's own `npx playwright test <file> -g <name> --headed --reporter=<relay-reporter>` (execa, not a shell). The repo's installed Playwright runs the test, which proves "runs with `npx playwright test` with no Relay dependency" on every run.
- Ship a small custom reporter (a file the agent passes via `--reporter <path>`, not a dependency of the repo) that implements `onStepBegin/onStepEnd`. It streams per-step `{title, status, duration, error, attachments}` to the agent over IPC or a local socket. `test.step` blocks make this natural.
- "Replay up to step N": the agent AST-generates a temporary truncated spec file (outside the repo, or in a git-ignored dir) and runs that. Do not mutate the user's file.
- Use `playwright-core` 1.66.1 for the interactive session (recording, picker, screencast, MCP). Replays use the repo's own version. Expect version skew and surface it ("repo pins 1.52, studio recorder is 1.66").

### 7. Agent packaging and distribution (MEDIUM)

| Option | Verdict | Why |
|--------|---------|-----|
| **Electron tray shell + Node agent in the main process** | **Recommended** | Electron 45.8 embeds Node 24.24, so `playwright-core`, `ts-morph`, `@napi-rs/keyring`, Fastify and `execa` all run unmodified in the main process. You get a tray icon, auto-start at login, a native confirmation dialog for the pairing code ("confirmed on both sides" needs a real native UI the web page cannot spoof), `electron-updater` signed auto-update and `electron-builder` installers for all three OSes. Cost: ~100-150 MB installer. Browsers are downloaded separately (`playwright-core install chromium` into a per-user dir). Configure no BrowserWindow, only tray and dialogs. Keep native addons and `playwright-core` outside the asar (`asarUnpack`). |
| Plain `npm i -g @relay/agent` / `npx` CLI | **Use for dev and CI "execution agent runner mode" first** | Same code, zero packaging. Runner-mode agents on CI boxes and the dev loop don't need a tray. Build this first. |
| Node SEA (`node --build-sea`, Node >=25.5; `postject` before that) | Not for the interactive agent | Stability 1.1 (active development). Not file-based `require`. Native addons (`@napi-rs/keyring`) must be shipped as assets and written to a temp file for `process.dlopen()`. `playwright-core` reads sibling files at runtime (`browsers.json`, `package.json`, its `lib/` tree; the Debian package listing shows these as plain files), so single-file bundling is fragile. Cross-OS builds need `useCodeCache`/`useSnapshot` off. Known Linux arm64 Docker dlopen crash. Consider only for a runner-mode binary, after a spike proves Playwright loads. |
| `pkg` | **Do not use** | `pkg` 5.8.1 is the archived Vercel project. The `@yao-pkg/pkg` 6.26 fork is maintained (Node >=22), but it carries the same asset-resolution problems with Playwright and adds nothing over Electron or SEA. |
| Tauri 2 | Not now | Needs a Node sidecar (Node SEA or a bundled Node) anyway, so the size win mostly disappears. You add a Rust toolchain and a second language to a TS-only team. Revisit if installer size becomes a real complaint. |
| keytar | **Do not use** | Unmaintained, no release since 2023-05, node-gyp problems with Electron. |

Operational notes:
- macOS: Developer ID signing plus notarization is mandatory. Windows: signing is strongly advised (SmartScreen), so budget a certificate or a cloud signing service early. Linux: AppImage and `.deb`.
- Playwright browsers: do not bundle them in the installer. First-run step downloads Chromium to a per-user cache, with progress shown in the tray and studio.
- Linux keychain: `@napi-rs/keyring` needs a Secret Service (GNOME Keyring or KWallet). Headless Linux execution agents have none. For runner mode use env vars or a file readable only by the runner user.
- Electron `safeStorage` is for encrypting blobs, not for named OS keychain entries. Use `@napi-rs/keyring` for the credential manager.

### 8. Browser to agent transport (MEDIUM, needs a spike)

- The studio is served from the main server over HTTPS and talks to `127.0.0.1:<port>` on the agent. Chrome's Local Network Access (LNA) now gates this behind a permission prompt (Chrome 142 and later). `fetch()` must pass `targetAddressSpace: 'loopback'`. `WebSocket` takes no such option and the browser infers it from the URL.
- Mixed content: `ws://127.0.0.1` / `ws://localhost` from an HTTPS page is exempt from mixed-content blocking but still gated by the `loopback-network` prompt. Plan the first-run UX for that prompt ("Allow Relay to connect to apps on your device").
- Cross-origin iframes need a `Permissions-Policy` header, so avoid embedding the agent UI in an iframe. The studio should be a top-level page that opens WebSockets to the agent.
- Do not use `wss://localhost` with a self-signed cert as a first move. It adds a trust-install step per OS. Test Safari and Firefox behavior in a spike (LOW confidence: I did not verify non-Chromium behavior). Fall back to a relay through the main server only if a browser the team uses cannot reach loopback.
- Server-side gate: exact origin allowlist, bound to `127.0.0.1` (not `0.0.0.0`), pairing code single-use and short-lived with a native confirm, `jose`-signed sessions with `exp` and a revocation list, Host header check (anti DNS-rebinding), and a path allowlist limited to approved workspaces.

### 9. Server and scheduling (MEDIUM)

- Fastify 5 + Drizzle 0.45 + Postgres 17 + pg-boss 12. The agent-to-server `WSS` channel carries registration, heartbeat, run-dispatch and result events.
- Remote runs on execution agents: server enqueues a job in pg-boss, dispatches over WSS to a runner-mode agent that checks out the commit and runs `playwright test`, streaming results back.
- GitHub Actions: `octokit.rest.actions.createWorkflowDispatch`, then poll or receive a `workflow_run` webhook (`@octokit/webhooks` 14.x) and ingest results. **Conflict to resolve**: the server has no login in v1 and the PROJECT.md decision says it must not hold shared secrets, yet `workflow_dispatch` needs a token on the server. Recommended: a GitHub App installed on the test repo, with its private key supplied at deploy time as an environment variable (a deployment secret, not a user-visible vault), scoped to `actions:write` and `contents:read`. Make this an explicit decision in the roadmap.
- Artifact uploads for traces, screenshots and videos: S3-compatible storage or a Docker volume behind an abstraction. Make it configurable, as the requirements say.

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| ts-morph 28 | TS Compiler API directly | Never for edits. Only for a one-off analysis script. |
| ts-morph 28 | recast 0.24.4 | If you drop TypeScript semantics and treat specs as plain JS via Babel. |
| Own MCP server (SDK 1.32) | `@playwright/mcp` 0.0.88 | Prototype week, or if Relay stops wanting step capture on AI actions. |
| `page.screencast` `onFrame` | Raw CDP `Page.startScreencast` | If you need Chromium-only features Playwright doesn't expose, or lower overhead. |
| Electron shell | Tauri 2 + Node sidecar | If installer size or RAM becomes a top complaint and the team accepts Rust. |
| Electron shell | Node SEA runner binary | Runner-mode agents on CI/servers after a Playwright-in-SEA spike passes. |
| `@napi-rs/keyring` | `keytar` | Never (unmaintained). |
| `@napi-rs/keyring` | Electron `safeStorage` | Encrypting a blob file, not named keychain entries. |
| Drizzle 0.45 | Kysely 0.29 | If you want a query-builder-only approach with no schema DSL. |
| pg-boss | BullMQ 6.7 / graphile-worker 0.18 | BullMQ if Redis already exists. graphile-worker is a close Postgres-only peer. |
| `simple-git` (system git) | `isomorphic-git` 1.45 | Only if you must run with no git binary. It lacks credential-helper integration, so the team's GitHub auth would not carry over. |
| `node:sqlite` | `better-sqlite3` 13.2 | If the RC API changes break you. Needs an Electron-ABI prebuild. |
| TanStack Router | React Router 8.5 | If the team already knows React Router. |
| Headless-less pop-out window | noVNC | Only for a future remote execution box where a human needs to watch. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `keytar` 7.9.0 | No release since 2023-05; native build pain on Electron | `@napi-rs/keyring` 2.1.3 |
| `pkg` 5.8.1 | Archived upstream; asset resolution fails with Playwright | Electron shell, or `@yao-pkg/pkg` only if you must |
| `typescript@7.x` as the AST dependency | 7.0 ships no programmatic API; 7.1's new API isn't what ts-morph uses | ts-morph 28 (bundled TS 6.0), `typescript@~6.0.3` for tooling |
| Caret range on `playwright-core` in the agent | Private `_startRecording` can change in any minor | Exact pin, with a recorder smoke test in CI |
| `npx playwright codegen` as the recorder | Own window, file-based output, can't be embedded | `_startRecording` behind `RecorderAdapter` |
| noVNC / VNC / desktop capture for the live view | Needs a display server per OS, loses page-to-pixel mapping | `page.screencast` frames to canvas |
| Shell-string spawning (`exec("claude -p " + prompt)`) | Injection and quoting bugs on Windows | `execa(file, argsArray)`, with prompt on stdin or as one argv entry |
| Putting secrets in prompts or MCP results | Violates a stated requirement | Credential references resolved inside the `fill` handler |
| `@yao-pkg/pkg` / SEA for the interactive agent | Playwright's runtime files, native keychain addon | Electron shell |
| Extracting CLI OAuth tokens | Violates the vendor-terms constraint | Spawn the user's own unmodified CLI and let it own login |
| Binding the agent to `0.0.0.0` or `*` CORS | Remote code execution risk | `127.0.0.1`, exact origin allowlist, Host check |
| Server-side clones of repos | Contradicts the Git-first decision | Agent-side clones only |
| `isomorphic-git` for the main path | Slow, no credential-helper, partial feature set | `simple-git` over system git |

## Stack Patterns by Variant

**If the agent runs on a developer or tester laptop (interactive):**
- Use the Electron tray shell, `@napi-rs/keyring`, headed pop-out window, screencast to the studio, loopback API with pairing.
- Because this is where human-in-the-loop and OS keychain apply.

**If the agent runs as a remote execution agent (runner mode):**
- Use the same `apps/agent` code with `--mode runner`, started with `npx` or as a Node service or Docker image (Playwright publishes Docker images with Node 26 as of 1.65). No tray, no loopback API, only the outbound WSS.
- Credentials come from env vars or the OS keychain, as in PROJECT.md. On headless Linux that means env vars.
- Because there is no human and no display.

**If Chrome's LNA prompt or Safari blocks loopback for a given user:**
- Fall back to a relayed WebSocket via the main server for that session only, as an explicit "reduced privacy" mode.
- Because the stated design is direct link first, but a dead link is worse than a relayed one for a trusted-network v1.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| `playwright-core@1.66.1` | Node 22, 24, 26 (Node 20 dropped in 1.65) | Electron 45's Node 24.24 is fine. |
| `@playwright/mcp@0.0.88` | `playwright-core@1.67.0-alpha` (pins an alpha) | Version skew with a pinned 1.66.1. Another reason not to depend on it. |
| `ts-morph@28.0.0` | `@ts-morph/common@~0.29.0`, bundled TS 6.0 | Independent of the repo's TS and of TS 7. |
| `fastify@5.12` | `@fastify/websocket@11.3`, `fastify-type-provider-zod@7` | The type provider needs `zod >= 4.1.5`. |
| `@modelcontextprotocol/sdk@1.32.3` | `zod` 3.25 or 4 | Same Zod as the rest of the stack. |
| `pg-boss@12.43` | Node >=22.12, `pg` ^8.23 | Reuse the same `pg` version as Drizzle. |
| `vite@8.4` | Node ^20.19 or >=22.12; `vitest@5.1` supports Vite 6/7/8 | Fine on Node 24. |
| `@monaco-editor/react@4.7` | React 16.8 to 19, `monaco-editor` >=0.25 <1 | Fine with React 19.3. |
| `drizzle-orm@0.45.4` | `drizzle-kit` 0.31.x line | Check the pair at install. 1.0 RC is a different line. |
| Electron 45.8.2 | Node 24.24, Chromium 156 | `@napi-rs/keyring` is N-API, so there is no Electron-ABI rebuild. This is a real advantage over `better-sqlite3`. |
| `node:sqlite` | Node 24.15 and later is "release candidate" | Electron 45's Node 24.24 satisfies this. |

## Open items the roadmap must schedule as spikes

1. **Vendor terms and billing for `claude -p` under subscription auth (LOW).** Official docs say a product may run an unmodified Claude Code binary where each user signs in with their own subscription or API key, and that developers may not collect, store or route Claude.ai credentials. Relay spawning the user's own installed CLI fits that wording, but the Agent SDK billing split (a separate credit pool from 2026-06-15) was reported with conflicting status in the sources. Re-read the current Claude Help Center and legal page before shipping, and keep the "never touch tokens" rule.
2. **Codex `exec` + MCP approvals** (upstream issue #24135). Prove an MCP tool call works non-interactively without `--dangerously-bypass-approvals-and-sandbox`, or ship Codex as "experimental" in v1.
3. **Copilot CLI MCP and output flags.** Not confirmed from what I could read.
4. **`_startRecording` stability** across 1.66 to 1.67: build the adapter and a CI smoke test first.
5. **Loopback transport** on Chrome, Edge, Safari and Firefox with the real HTTPS-hosted studio, including the LNA prompt UX.
6. **Playwright inside the packaged Electron app**, including the asar unpack list, the browser download path, and macOS notarization with child browser processes.
7. **AST round-trip coverage**: build the golden-file test corpus before building the visual editor (what percent of real team specs map to steps).
8. **Server-held GitHub token** versus the "no shared secrets on an unauthenticated server" rule.

## Sources

- npm registry, queried 2026-12-18 (HIGH): playwright 1.66.1, ts-morph 28.0.0 (deps `@ts-morph/common ~0.29.0`), typescript 7.1.2 and 6.0.3, fastify 5.12.10, `@fastify/websocket` 11.3.8, react 19.3.1, vite 8.4.4, tailwindcss 4.3.5, shadcn 4.24.1, drizzle-orm 0.45.4 (latest; 1.0.0-rc.6 on `rc`), pg-boss 12.43.0, `@napi-rs/keyring` 2.1.3 (published 2026-12-14), keytar 7.9.0 (modified 2023-05-19), `@modelcontextprotocol/sdk` 1.32.3, `@playwright/mcp` 0.0.88, electron 45.8.2, electron-builder 26.18.0, electron-updater 6.8.11, `@yao-pkg/pkg` 6.26.3, pkg 5.8.1, execa 10.2.1, simple-git 4.3.0, `@octokit/rest` 22.0.1, vitest 5.1.2, zod 4.6.7.
- Playwright release notes, https://playwright.dev/docs/release-notes (HIGH): screencast 1.59 with `onFrame`, pickLocator 1.59, browser.bind, Node 20 dropped in 1.65, MP4 AV1 screencast in 1.66.
- Playwright Screencast class, https://playwright.dev/docs/api/class-screencast (HIGH): `onFrame` payload `{data, timestamp, viewportWidth, viewportHeight}`.
- `playwright-core@1.66.1` tarball source, `lib/coreBundle.js` (HIGH): `ProgrammaticRecorderApp`, `BrowserContext._startRecording`, `recorderMode: "api"`, `actionAdded/actionUpdated/signalAdded` events. Also `types.d.ts` for `pickLocator` and `onFrame`.
- TypeScript 7.0 announcement, https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/ (HIGH): no programmatic API in 7.0, a new API expected in 7.1, `@typescript/typescript6` compatibility package. `@ts-morph/common@0.29.1` bundle inspected: `versionMajorMinor = "6.0"` (HIGH).
- Node.js SEA docs, https://nodejs.org/docs/latest-v24.x/api/single-executable-applications.html and https://nodejs.org/docs/latest-v26.x/api/single-executable-applications.html (HIGH): Stability 1.1, `node --build-sea` from 25.5, `mainFormat: "module"`, native addons via assets plus `process.dlopen`, cross-OS caveats.
- Node.js `node:sqlite` docs, v24.x (HIGH): Stability 1.2 release candidate since 24.15.0.
- Electron releases feed, https://releases.electronjs.org/releases.json (HIGH): 45.8.2 = Node 24.24.0, Chromium 156.
- Chrome Local Network Access guide, https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access and https://developer.chrome.com/blog/local-network-access (MEDIUM-HIGH, Chrome only): `targetAddressSpace`, WebSocket gating, mixed-content exemption for loopback, `Permissions-Policy`.
- Claude Code legal and compliance, https://code.claude.com/docs/en/legal-and-compliance (HIGH on wording, LOW on current billing status): unmodified binary, user signs in themselves, no credential routing.
- Codex CLI docs, https://developers.openai.com/codex/noninteractive and issue https://github.com/openai/codex/issues/24135 (MEDIUM): `exec --json`, sandbox flags, MCP approval problem.
- GitHub Copilot CLI programmatic docs, https://docs.github.com/en/copilot/how-tos/copilot-cli/automate-copilot-cli/run-cli-programmatically (MEDIUM): `-p`, `--allow-tool`, `--no-ask-user`, `COPILOT_GITHUB_TOKEN`.
- Third-party Tauri vs Electron comparisons (LOW): used only for the qualitative claim that a Tauri app still has to bundle Node. Sizes are not relied on.

---
*Stack research for: AI-native no-code Playwright test automation platform (Relay)*
*Researched: 2026-12-18*
