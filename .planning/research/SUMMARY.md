# Project Research Summary

**Project:** Relay
**Domain:** AI-native, no-code test automation on Playwright. Hybrid: React studio, Fastify/Postgres coordination server, cross-platform local agent. Output is plain Playwright `.spec.ts` in Git.
**Researched:** 2026-12-18
**Confidence:** MEDIUM overall (STACK and ARCHITECTURE MEDIUM-HIGH; FEATURES and PITFALLS MEDIUM-HIGH; several load-bearing items are spikes, not facts)

## Executive Summary

Relay sits between two camps. Commercial no-code tools (ACCELQ, Testim, mabl, Katalon, testRigor, Reflect) give testers a visual step editor but trap tests in a proprietary runtime. Code-first tools (Playwright codegen, Playwright Test Agents, Playwright MCP) output standard Playwright but have no tester-friendly UX. Nothing found combines a visual step editor with bidirectional round-tripping of a real Playwright spec. That combination is the product, and it is also its main technical risk. Playwright Test Agents now commoditize "prompt to spec" for developers, and Octomind shut down in 2026, so the value has to sit in the non-developer workflow (visual editing, human-in-the-loop AI, Git abstraction, credential handling), not in raw generation.

The recommended approach is a TypeScript pnpm monorepo. The agent is a Node 24 process using pinned `playwright-core` (1.66.1), `ts-morph` 28 for minimal-diff AST edits, and `@napi-rs/keyring` for the OS keychain. It runs on the user's machine and talks to the studio over loopback. The server only coordinates: registry, catalog metadata, history, scheduling. It never holds source, browser frames, or prompts. The `.spec.ts` file on disk is the single source of truth. The AI uses the user's own `claude -p`, `codex exec`, or `copilot -p` CLI through an MCP server that the agent hosts. Every AI browser action becomes a spec step, and credentials are passed by reference only. The v1 scope is fixed by the user (three authoring modes, three CLI providers, full hybrid server, both execution agents and GitHub Actions). Research shapes the order of delivery, not the scope.

The key risks are: (1) the browser-to-agent link, which Chrome's Local Network Access gating breaks unless the studio is served over HTTPS and the connection is user-initiated; (2) a loopback agent that is a drive-by attack target (DNS rebinding, WebSocket hijacking, MCP endpoint abuse); (3) the AST round-trip, which will lose code or produce noisy diffs unless it is built on text-range splicing with a golden corpus from day one; (4) unauthenticated server plus runners, which is remote code execution unless runners only accept closed job schemas and locally allowlisted repos; and (5) vendor terms and CLI flag drift for subscription-based AI. Mitigations are in the phase plan below. Each one is a gate, not a nice-to-have.

## Key Findings

### Recommended Stack (see STACK.md)

- **Monorepo, TypeScript everywhere:** `apps/studio` (React 19, Vite 8, Tailwind 4, shadcn/ui, TanStack Query/Router, Zustand, Monaco lazy-loaded), `apps/server` (Fastify 5, Drizzle 0.45, Postgres 17, pg-boss 12), `apps/agent` (Node 24 LTS), `packages/shared` (Zod schemas as the single wire protocol). Pin TypeScript to 6.0 for tooling. Do not use TypeScript 7 as the AST dependency.
- **Playwright:** `playwright-core@1.66.1` exact pin in the agent. Generated repos use `@playwright/test@1.66.1`. The exact pin matters because recording uses the private `BrowserContext._startRecording`.
- **Recording:** Playwright's own recorder behind a `RecorderAdapter`, with a smoke test on every Playwright bump. Fallback is `addInitScript` plus `page.pickLocator()`. Do not write a custom recorder first, and do not scrape `codegen` output.
- **AST:** `ts-morph` 28 (bundles TS 6.0). Targeted node edits only, never a whole-file reprint.
- **Keychain:** `@napi-rs/keyring`. `keytar` is unmaintained (last release 2023-05).
- **Git:** `simple-git` over the user's system `git`, so their credential helper and SSH config carry over. `isomorphic-git` is rejected.
- **Agent packaging:** a plain Node CLI first (`npx` or global install, also runner mode). Electron tray shell later, for signed installers and auto-update. Browsers are downloaded on first run, not bundled.
- **Live browser view:** v1 authoring uses a real headed Chromium window beside the studio. Embedded `page.screencast` frames over binary WebSocket come later. noVNC is rejected.

### Expected Features (see FEATURES.md)

**Must have (table stakes for v1):**
- Record in a real browser from a URL, emitting human-readable `test.step` blocks (action / target / value)
- Per-step replay in a visible browser, with a custom reporter streaming step events
- Visual step editor: edit, insert, delete, reorder, disable steps. Advanced-code passthrough for unrecognized statements
- Element picker with ranked locators (role > label > text > test-id > CSS last) and live match-count validation
- Assertion-from-page (visible, text, value, URL, count), web-first `expect` only
- Parameterization (variables, JSON/CSV data tables mapped to Playwright-native constructs)
- Environments (base URL per env) plus credentials in the OS keychain, with secret masking
- Git abstraction: Get latest / Save / Publish / Submit for review / History / Restore, with sync status always visible
- Run history with per-step results and an embedded Playwright trace viewer
- Test catalog, schedules, and GitHub Actions or execution-agent runs (remote, v1 scope)

**Should have (differentiators, all v1 scope):**
- Zero lock-in: the generated repo runs with `npx playwright test` and no Relay package. Enforce with a CI check
- Bidirectional visual editor and hand-edit reload (the AST round-trip)
- Human-in-the-loop AI: watch, pause, take over, hand back, with one spec history
- AI asks (`ask_user`) instead of inventing expected results
- Authoring-time-only AI, deterministic runs. Repair is a reviewable diff, never runtime healing
- Secrets never enter AI prompts (credential references resolved inside the `fill` handler)
- Step-level diff and no-Git-knowledge Git UX
- Bring-your-own AI via the user's CLI (no per-seat AI markup)

**Defer within v1 (ordering, not scope cut):** embedded screencast view, step-level diff, visual snapshot assertions, flaky-test trends, and "coverage of intent" view are sequenced to later phases. Reusable step groups and per-task AI routing are not v1 blockers.

**Anti-features (do not build):** runtime self-healing, proprietary DSL or export step, server-side cloning, shared team vault before SSO, a cross-browser cloud grid, AI visual diffing, auto-editing assertions to make tests pass, real-time co-editing, low-code scripting language, and a proprietary recorder browser extension.

### Architecture Approach (see ARCHITECTURE.md)

The rule that governs everything: **the web studio imports only `protocol` and `spec-model`**. Only the agent depends on `playwright-core`, `ts-morph`, and OS code. The spec file is truth. The IR is a view re-derived on each read. The server catalog is a disposable index.

**Major components:**
1. **Spec Engine** (agent, pure library, no I/O): source text to Spec IR and back, via source-range patching. Recognizes a closed "visual subset" and keeps the rest as opaque `RawBlock`s.
2. **Loopback Gateway** (agent): binds `127.0.0.1` only, checks Host and Origin on HTTP and WS upgrade, runs pairing, issues short-lived signed sessions, dispatches typed methods only (no exec, no generic file access).
3. **Browser Session Manager** (agent): one Chromium context shared by human, recorder, AI, and replay. Controller state machine (`human | agent | paused`).
4. **Recorder Adapter** (agent): wraps Playwright's recorder behind a `RecorderPort`, also provides the element picker.
5. **AI Provider Adapters** (agent): one adapter per CLI. Detect, auth-check (without reading token files), spawn with `shell:false` in an empty temp cwd, normalize streamed events, enforce a tool allowlist, cancel by killing the process tree.
6. **Relay MCP server** (agent, in-process, `@modelcontextprotocol/sdk`): the only tool surface the AI gets. Browser actions, `apply_edit` (through the Spec Engine), `ask_user`, `use_credential` (names only, values resolved locally).
7. **Workspace + Git** (agent): approved roots (realpath-checked), `simple-git`, Octokit for PRs, file watcher (`chokidar`) for VS Code hand-edits.
8. **Runner** (agent, `--runner` mode): executes `npx playwright test` from the repo's own config on a checked-out commit. Jobs use a closed schema.
9. **Server:** agent registry, catalog and history index (metadata only), presence (advisory, TTL), run orchestrator and scheduler (pg-boss), GitHub Actions dispatch and ingest.

Data flows that must hold: edits go UI to agent to file to watcher to UI, never through the server. Browser frames go agent to UI only. Results go Playwright JSON to `RunResult` to server. The server never sees source, screenshots, or prompts.

### Critical Pitfalls (see PITFALLS.md)

1. **Browser-to-agent link breaks in real environments.** Chrome LNA auto-denies in insecure contexts, so the studio must be HTTPS (internal CA is fine). Connect only from an explicit user gesture, handle `denied` with recovery steps, and build a connection-doctor screen. Chromium-only in v1. Spike an agent-served same-origin UI at `http://127.0.0.1` as the fallback. Never bundle a shared TLS key or install a root CA.
2. **Drive-by attacks on the loopback agent.** Check Host (defeats DNS rebinding), Origin on the WS upgrade (not just HTTP), and a session token in the first message, never the URL. Pairing codes are single-use, short-lived, rate-limited, and confirmed on the agent side by a human. The local MCP endpoint gets its own per-session bearer token and shuts down with the AI run. Add a hostile-page test to CI.
3. **AST round-trip corrupts or bloats specs.** Use a closed subset grammar, with everything else as "advanced code" that is never rewritten. Splice text ranges only. Preserve EOL and quote style. Gate phase exit on a golden corpus: zero-edit parse and write is byte-identical across real and hostile specs (CRLF, loops, `describe.serial`, custom fixtures). Each edit op changes only its own lines.
4. **Unauthenticated server plus runners is RCE.** Runners accept only commits of repos on a local allowlist configured on the runner. Jobs use a closed schema with no command or URL field. Enrollment uses a one-time token. Gate remote-run work on a minimal shared secret over HTTPS, even before SSO.
5. **Subscription CLI use drifts with vendor terms.** Spawn only the unmodified, user-installed CLI, as that user, on that user's action. Never read or forward token files, and never set auth env vars on the user's behalf. Keep API-key mode as a first-class option from day one. A written terms-compliance note is a gate before provider coding starts.
6. **Headless CLI traps.** The CLI must run in an empty temp cwd with a minimal env, so repo hooks, `.mcp.json`, and `CLAUDE.md` never load. Use an explicit allow list of MCP tools and a deny list of shell, write, and fetch tools. Never use `--allow-all`, `--yolo`, or `--bare` (`--bare` drops subscription login). Check `is_error`, `permission_denials`, and `mcp_server_errors` on every run, and fail loudly. Keep a recorded-transcript contract test per provider.

Also high-priority: recorder locator flakiness and plaintext passwords (Pitfall 9); AI tautological assertions (Pitfall 10, mitigated with provenance tags, a lint gate, and a negative-run check); secret leakage into traces, logs, and Git (Pitfall 11); human/AI race conditions (Pitfall 7); Git stuck states (Pitfall 13); and packaging on three OSes (Pitfall 14).

## Implications for Roadmap

Phase numbers are ordering, not scope cuts. All v1 features stay in scope. Each phase has an exit gate so that the core loop (record, spec, edit, replay, save) is proven before the server and AI breadth are built on top of it (Pitfall 15).

### Phase 1: Secure Agent Core and Transport Spikes
**Rationale:** Everything depends on the loopback gateway, pairing, and the browser-to-agent link. If that link fails in the team's environment, nothing else matters. The spec-engine track has no upstream dependency and can run in parallel.
**Delivers:** pnpm monorepo, `protocol` package (Zod), CLI agent (`npx`/global) with a loopback gateway (Host/Origin/token checks, pairing with human confirm), HTTPS studio shell with an LNA first-run flow and connection doctor, outbound WSS handshake to the server skeleton. Spike results recorded for: transport on Chrome, Edge, Firefox, and Safari against an HTTPS server; the agent-served `http://127.0.0.1` fallback; Playwright inside a packaged app (for later). Decision record: no bundled certs, no root CA.
**Avoids:** Pitfalls 1, 2, 3, 14 (spike only).
**Uses:** Fastify 5, `@fastify/websocket`, `jose`, `fastify-type-provider-zod`, Zod 4, Vite, React 19.

### Phase 2: Spec Engine and Round-Trip Corpus
**Rationale:** The spec engine is the core value and the largest technical risk. It must be proven on real specs before the visual editor is built. It can run in parallel with Phase 1.
**Delivers:** `spec-model` IR and `spec-engine` (ts-morph, closed visual-subset grammar, `RawBlock` advanced code, source-range patching, `baseHash` optimistic concurrency, EOL and quote detection). Golden test corpus from real team specs plus hostile fixtures. Measured share of team specs that map to steps.
**Avoids:** Pitfall 8 (exit gate), Pitfall 15.
**Uses:** `ts-morph` 28, Vitest 5.

### Phase 3: Browser Session, Record, Replay, Environments, Credentials
**Rationale:** Record to spec is the first user-visible loop. It needs the shared-context spike, which the AI phase also depends on. Credentials must ship with recording, so typed passwords never reach a spec.
**Delivers:** Browser Session Manager (one context, controller state machine, single-writer step log with source tags). `RecorderAdapter` on `_startRecording`, with a recorder contract test. Locator ranker with live uniqueness validation, scoping instead of `nth()`, and visible warnings. Password fields replaced with `RELAY_CRED_*` references. Replay via the repo's own `npx playwright test` with a custom reporter, and "replay to step" as a truncated temp spec. Environments and keychain credentials. Generated `.gitignore` and `.gitattributes`. Canary-password test.
**Avoids:** Pitfalls 7 (controller and step log), 9, 11, 12 (picker as overlay, not iframe).
**Uses:** `playwright-core` 1.66.1 (pinned), `@napi-rs/keyring`, `execa`.
**Spikes that gate this phase:** shared context across recorder, screencast, and MCP (`browser.bind` vs persistent context plus CDP); `_startRecording` coexistence and whether programmatic actions are ignored.

### Phase 4: Git Workflow
**Rationale:** Save and Submit are how non-developers get work into the repo. They depend on the spec engine (for conflict and dirty-tree checks) and on the runner (for pre-publish validation).
**Delivers:** Git state machine (`clean`, `local changes`, `unpublished`, `behind`, `diverged`, `conflicted`, `detached`) with plain-language states and safe actions. Personal working branches, never the default branch. Get latest as fast-forward only. Restore as a new commit. Pre-publish scan (secret registry, `.env`, `auth*.json`, file-size cap, conflict markers). `GIT_TERMINAL_PROMPT=0`, guided sign-in. Crash recovery on start.
**Avoids:** Pitfall 13 (failure-injection suite), Pitfall 11 (pre-publish scan).
**Uses:** `simple-git`, `@octokit/rest`, `@octokit/auth-oauth-device`, `gh` fallback.

### Phase 5: Visual Editor
**Rationale:** Builds on the proven engine, recorder, and Git flow. This is the cost center, so it comes after the engine has a corpus and the recorder works.
**Delivers:** Steps panel beside the headed browser window (the live site is the browser, not an iframe). Insert, delete, reorder, duplicate, disable. Inline edits to target, value, and title. Monaco advanced-code blocks (lazy-loaded). Element picker with candidate locators and match counts. Parameterization: variables, JSON/CSV data tables, `test.describe` loops. Run-to-step and record-from-step. Hand-edit reload and conflict-marker state. Undo/redo, dirty indicator.
**Avoids:** Pitfall 8 (no second serializer), Pitfall 12.
**Uses:** `@dnd-kit/core`, `react-resizable-panels`, `@monaco-editor/react`, `chokidar`, Zustand.
**Spike gate (ARCHITECTURE Pattern 8):** replay-to-step design. Candidate A is in-agent instrumented replay (temp copy with checkpoints). Fallback B is a truncated spec through real `@playwright/test` with `connectOptions`. Choose before committing to the UX promise.

### Phase 6: AI Modes and Providers
**Rationale:** AI is a client of the record and edit infrastructure, so it comes after both. It needs the shared-context spike result and the controller state machine. Claude is the best-documented headless contract, so it is the first provider.
**Delivers:** Vendor-terms compliance note (gate before coding). Relay MCP server (own, in-process) with tools: snapshot, click, fill, press, select, navigate, assert, `use_credential`, `ask_user`, `apply_edit`, `run_spec`, `done`. `AiProvider` interface with `detect`, `authStatus`, `run`, and a per-capability matrix. Claude adapter end to end: empty temp cwd, `--mcp-config`, `--strict-mcp-config`, `--allowedTools mcp__relay__*`, `--permission-mode dontAsk`. Then Codex (read-only sandbox, `--json`, `--output-schema`) and Copilot (`--allow-tool`, `--deny-tool`, `--no-ask-user`). Take-over and hand-back as a new `--resume` turn with a summary of human actions. Provenance tags on assertions, lint gate on generated specs, negative-run check, "confirm expected result" UI, plan-first review. Authoring-time repair ("fix this step") from a failed run.
**Avoids:** Pitfalls 5, 6, 7 (bridge), 10, 11 (AI redaction), and prompt injection from the page under test.
**Uses:** `@modelcontextprotocol/sdk` 1.32.3, `execa`, `which`.
**Spikes that gate this phase:** Codex MCP tool calls in `exec` (openai/codex #24135); Copilot MCP config flag and JSON event schema; `--strict-mcp-config` and deny-flag spellings per CLI version; a malicious-repo fixture proving repo config never loads.

### Phase 7: Server Coordination
**Rationale:** The server adds shared value (registry, catalog, history, presence) but none of it is needed for a single tester. It starts after a tester has completed the Phase 1 to 5 loop (Pitfall 15).
**Delivers:** Agent enrollment with one-time tokens and a per-agent key. Agent registry, online state, capabilities (`interactive | runner`). Catalog metadata index (content-hash deltas, derived, never authoritative). Run history and reporting ingest (Playwright JSON). Advisory "currently editing" presence with TTL and heartbeat. Minimal shared secret over HTTPS on the server, since v1 has no SSO.
**Avoids:** Pitfall 4 (enrollment design, prerequisite for Phase 8), Pitfall 13 (advisory lock TTLs).
**Uses:** Fastify, Drizzle, Postgres 17, the same Zod protocol.

### Phase 8: Remote Runs, Scheduling, GitHub Actions
**Rationale:** GitHub Actions dispatch is cheaper than execution agents and doubles as proof that specs run with plain Playwright, so it comes first within this phase. Execution agents need the job-security design from Phase 7 in place.
**Delivers:** Scheduling (pg-boss cron, per environment). GitHub Actions: `workflow_dispatch` with closed inputs, JSON report and artifact ingest, and a `schedule:` cron in the generated repo for unattended runs. Execution-agent (`--runner`) mode: closed job schema, signed jobs (server key pinned at enrollment), local repo allowlist, per-project concurrency caps, isolated OS user. Artifact policy: traces `retain-on-failure`, videos off by default, upload off until authenticated, scrub pass before upload. Failure notifications (Slack/Teams webhook).
**Avoids:** Pitfalls 4 (signing and allowlist), 11 (artifact scrub), and orphan processes.
**Uses:** pg-boss 12, `@octokit/webhooks`, S3-compatible storage or a volume behind an abstraction.
**Decision gate:** GitHub token custody (see Decisions below). Resolve before building dispatch.

### Phase 9: Hardening and Distribution
**Rationale:** Packaging and signing come last in delivery, but the packaging spike happens in Phase 1, so no surprises arrive here.
**Delivers:** Electron tray shell for interactive agents (native pairing confirmation dialog, auto-start, `electron-updater`), installers via `electron-builder` for Windows, macOS, and Linux, macOS notarization, Authenticode signing, signed update manifests, first-run browser download with progress and "use installed Chrome/Edge", `doctor` command, clean-VM install CI behind a proxy, headless-Linux keychain fallback (env or encrypted file). Re-audit the loopback and MCP surface.
**Avoids:** Pitfalls 2 (re-audit), 14 (packaging).

### Phase Ordering Rationale

- **Core loop before breadth:** Phases 1 to 5 deliver a single-user, local, no-AI, no-server agent that testers can use end to end. This is the Pitfall 15 gate and the MVP PROJECT.md describes.
- **Transport and security before features:** the loopback link and its checks are Phase 1 because every interactive feature depends on it, and the failures (LNA, DNS rebinding) are not recoverable late.
- **Engine before editor:** the round-trip corpus is the exit criterion for Phase 2, so the visual editor never invents a second serializer.
- **Shared session before AI:** the controller state machine and shared-context spike are in Phase 3, so Phase 6 MCP work does not start on an unresolved session model.
- **Server after the local loop:** server features are coordination, not product value for one tester. Remote runs wait for enrollment and job signing.
- **GitHub Actions before execution agents:** cheaper, and it proves plain Playwright in CI.

### Research Flags

**Needs deeper research or a spike during planning:**
- **Phase 1:** Browser transport matrix (Safari and Firefox behavior for `ws://127.0.0.1` from HTTPS pages is LOW confidence). Chrome WebSocket LNA gating version is unverified. Agent-served UI fallback.
- **Phase 3:** `_startRecording` (private API) stability and coexistence with MCP and screencast. Shared-context attach semantics for `browser.bind` vs persistent context plus CDP. Playwright trace redaction of `fill` values.
- **Phase 5:** Replay-to-step design (A vs B). No prior art. Affects the UX promise directly.
- **Phase 6:** Codex `exec` MCP approvals (issue #24135). Copilot MCP config flag and event schema. Claude flag stability (`--strict-mcp-config`, `--permission-prompts`). Vendor terms and billing for `claude -p` under subscription auth (secondary sources, shifting). Needs a legal or vendor read before shipping.
- **Phase 8:** GitHub token custody. Dispatch and ingest design.
- **Phase 9:** Playwright inside a packaged Electron app (asar unpack, browser download path, macOS notarization with child browser processes).

**Standard patterns (skip research-phase):**
- **Phase 2:** ts-morph text patching is well documented. The corpus approach is standard golden-file testing.
- **Phase 4:** `simple-git` and Octokit usage are well documented. The state machine is designed in the research.
- **Phase 7:** Fastify plus Postgres plus WS registry is a conventional pattern.

## Conflicts Between Research Files: Resolutions

**1. Own MCP server vs stock `@playwright/mcp` (STACK vs ARCHITECTURE).**
- STACK: build an in-process MCP server on `@modelcontextprotocol/sdk`. Stock `@playwright/mcp` is pre-1.0 (0.0.88), pins a Playwright alpha, and does not know Relay's step model, credential references, or `ask_user`.
- ARCHITECTURE: attach stock `@playwright/mcp` to the shared session for browser tools, plus a small Relay MCP for `ask_user`, `apply_edit`, and credentials.
- **Recommendation: build our own MCP server for all browser actions in v1.** Every AI action has to become a spec step in order, and only a server we own can guarantee that. It is also the only way to keep passwords out of prompts and results (the `fill` handler resolves the credential). The cost is more code and a larger tool surface to maintain, which is acceptable for roughly 15 tools. Use `@playwright/mcp` only as a reference for tool shapes and for prototyping. If the Phase 3 shared-context spike shows stock MCP can attach to the shared context and still log every action, reconsider it for read-only snapshot tools only.

**2. Packaging: Electron tray vs npm global / `npx` (STACK vs ARCHITECTURE).**
- Both agree that a plain Node CLI comes first, for runner mode and the dev loop. They differ on the end state.
- **Recommendation: CLI in Phase 1 (`npx` and global install). Electron tray shell in Phase 9**, for signed installers, auto-start, and auto-update. The native pairing confirmation that PITFALLS and PROJECT.md require can be a terminal prompt in Phase 1, but it must become a native dialog before the Electron release, because a web page must not be able to spoof it.

**3. GitHub Actions token custody (STACK vs ARCHITECTURE vs PITFALLS).** This is a user decision. See Decisions below.

**4. Live view.** STACK recommends embedded `page.screencast` in the studio. ARCHITECTURE puts it in v1.x. PITFALLS says do not embed the app. **Resolution:** v1 uses a headed browser window beside the studio. The app under test is never embedded in an iframe. A screencast view of the browser (not the app in an iframe) is optional polish in Phase 5, sequenced after the picker and step panel work.

**5. Agent-served UI fallback.** ARCHITECTURE and PITFALLS both say build it; STACK lists it only as a browser-specific fallback. **Resolution:** spike it in Phase 1 and keep the studio's transport behind one interface. Build it only if the Phase 1 browser matrix shows a team browser cannot reach loopback.

## Decisions for the User

**DECISION REQUIRED: GitHub Actions token custody.** Remote runs via GitHub Actions need the server to trigger `workflow_dispatch`, which needs a GitHub token. PROJECT.md says an unauthenticated server must not hold shared secrets.

- **Option A: GitHub App key held by the server (deployment env var).** Scoped to `actions:write` and `contents:read` on listed repos. Simplest for scheduled suites. It is a shared secret on an unauthenticated server, which the PROJECT.md rule forbids, though it is a deployment secret rather than a user-visible vault. It also weakens the trusted-network boundary.
- **Option B: the triggering user's agent dispatches with that user's GitHub credentials, then reports the summary to the server.** No shared secret on the server, and it fits the rule. Scheduled runs can use the repo's own `schedule:` cron, with any online agent ingesting results. Interactive dispatch requires the user to be online, and unattended scheduling is harder.
- **Recommendation: Option B for v1**, with scheduled Actions runs driven by the repo's own `schedule:` cron. Revisit Option A when Entra SSO lands. If the team needs fully unattended dispatch from the server before SSO, record that as an explicit exception in PROJECT.md.

**DECISION RECOMMENDED: minimal shared secret for the server before SSO.** Pitfall 4 recommends gating remote-run work (Phase 8) on a static admin secret over HTTPS, even though PROJECT.md has no login in v1. This revisits a PROJECT.md Key Decision.

**DECISION RECOMMENDED: Chromium-only browser support in v1.** Already in the research. Confirm with the team that Edge and Chrome cover them.

**DECISION RECOMMENDED: Codex is "experimental" until the MCP-in-exec spike passes.** If the spike fails, ship Claude and Copilot first and keep the Codex adapter behind the interface.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM-HIGH | Versions verified against the npm registry and official docs on 2026-12-18. The private `_startRecording` API and Electron packaging are MEDIUM and need spikes. Node SEA and pkg are rejected with reasons. |
| Features | MEDIUM | Playwright-native capabilities are HIGH (official docs). Competitor feature sets are MEDIUM (vendor and aggregator sources, not independently verified). Octomind shutdown is MEDIUM (found via search). |
| Architecture | MEDIUM-HIGH | Browser rules (LNA, secure context, WebSocket gating) are HIGH from Chrome and MDN. Shared-context attach semantics, replay-to-step, and CLI MCP wiring are MEDIUM or LOW and flagged as spikes. |
| Pitfalls | MEDIUM-HIGH | Vendor terms, Chrome LNA, Claude `-p` flags, and MCP/Ollama CVEs are from primary sources. Safari and Firefox, Copilot MCP flags, Playwright trace redaction, and several packaging items are `[VERIFY]` and need spikes. |

**Overall confidence: MEDIUM.** The direction is clear and well supported. The unresolved items below are load-bearing, so the roadmap must schedule their spikes early and treat any failure as a re-plan trigger.

### Gaps to Address

- **Vendor terms for `claude -p` under subscription auth:** secondary sources only, and billing status changed several times in 2026. Needs a human read of the current legal and support pages before Phase 6 coding, recorded in `.planning/`. Keep API-key mode working as the contractually clean alternative.
- **Codex `exec` and MCP approvals:** a single upstream issue (#24135) reports MCP calls auto-cancelled in `exec` mode. Spike in Phase 6. If it fails, Codex ships as experimental.
- **Copilot CLI MCP config and JSON event schema:** not confirmed from the docs read. Spike in Phase 6.
- **Shared session across recorder, MCP, and screencast:** `browser.bind` vs persistent context plus CDP port. Spike in Phase 3, before any MCP work.
- **`_startRecording` stability:** private API, pinned to 1.66.1. Build the adapter and a CI recorder contract test first. Fallback is `addInitScript` plus `pickLocator`.
- **Replay-to-step design:** no prior art. Choose A (instrumented in-agent replay) or B (truncated spec through `@playwright/test`) during Phase 5 planning, keeping "Run is always real `npx playwright test`".
- **Loopback transport on real browsers:** Safari and Firefox behavior for `ws://127.0.0.1` from HTTPS pages is LOW confidence. Chrome WebSocket LNA gating version is unverified. Phase 1 spike on a real HTTPS server across three OSes.
- **Round-trip coverage on real team specs:** unknown what share of the team's existing specs map to the visual subset. Measure in Phase 2. If the advanced-code share is high, revisit the editor's value proposition before Phase 5.
- **Playwright trace redaction of `fill` values and Authorization headers:** `[VERIFY]`. Test on a real trace in Phases 3 and 8.
- **Headless Linux keychain:** Secret Service is absent on runners and containers. Use env vars or an encrypted file for runner mode. Confirm in Phase 8.
- **Windows `.cmd` shim spawning and CRLF:** test in CI from Phase 1, not Phase 9.
- **Server hosting:** Chrome auto-denies LNA on insecure origins. HTTPS (internal CA or reverse proxy) is a deployment requirement to document in Phase 1.

## Sources

### Primary (HIGH confidence)
- Chrome Local Network Access guide: https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access and https://developer.chrome.com/blog/local-network-access
- MDN, Local Network Access: https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Local_Network_Access
- Playwright release notes and Screencast API: https://playwright.dev/docs/release-notes and https://playwright.dev/docs/api/class-screencast
- Playwright MCP options: https://playwright.dev/mcp/configuration/options
- Playwright Test Agents: https://playwright.dev/docs/test-agents
- Playwright source (recorder, `_startRecording`, codegen actions, dashboard channel): microsoft/playwright `packages/playwright-core` at 1.66.1
- Anthropic, Claude Code legal and compliance: https://code.claude.com/docs/en/legal-and-compliance
- Claude Code headless reference: https://code.claude.com/docs/en/headless
- Codex non-interactive mode and auth: https://learn.chatgpt.com/docs/non-interactive-mode and https://developers.openai.com/codex/auth
- GitHub Copilot CLI programmatic reference: https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference
- Node.js SEA and `node:sqlite` docs (v24, v26)
- Electron releases feed (45.8.2 = Node 24.24, Chromium 156): https://releases.electronjs.org/releases.json
- npm registry, queried 2026-12-18 (versions in STACK.md)
- NCC Group, Ollama DNS rebinding (CVE-2024-28224): https://www.nccgroup.com/research/technical-advisory-ollama-dns-rebinding-attack-cve-2024-28224/
- MCP Inspector CVE-2025-49596: https://www.oligo.security/blog/critical-rce-vulnerability-in-anthropic-mcp-inspector-cve-2025-49596
- MCP SDK DNS rebinding advisories (CVE-2025-66414 / 66416): https://github.com/modelcontextprotocol/typescript-sdk/security/advisories/GHSA-w48q-cv73-mx4w
- TypeScript 7.0 announcement: https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/
- Figma local network access (precedent): https://help.figma.com/hc/en-us/articles/34458998159511-Local-network-access-in-Figma

### Secondary (MEDIUM confidence)
- Octomind shutdown letter (vendor, via search): https://octomind.dev/blog/a-letter-to-our-users-customers-and-readers/
- Claude help center, Agent SDK with your plan: https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan
- Mozilla, Firefox local network permissions: https://support.mozilla.org/en-US/kb/control-personal-device-local-network-permissions-firefox
- WebKit loopback bugs (171934, 173161, 279249, 281149): https://bugs.webkit.org/show_bug.cgi?id=171934
- Postman Agent docs: https://learning.postman.com/docs/getting-started/about-postman-agent/
- 1Password community (localhost WebSocket to native messaging): https://1password.community/discussion/comment/382752
- Coverage vs mutation score for LLM tests: https://arxiv.org/html/2506.02954v6 and https://arxiv.org/html/2407.00225v3
- ts-morph formatting docs: https://ts-morph.com/manipulation/formatting

### Tertiary (LOW confidence, needs validation)
- Codex MCP-in-exec approval issue: https://github.com/openai/codex/issues/24135 (single report)
- Third-party coverage of Anthropic subscription policy (April 2026 enforcement, June 2026 billing change, later paused): https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access and https://venturebeat.com/technology/anthropic-reinstates-openclaw-and-third-party-agent-usage-on-claude-subscriptions-with-a-catch
- Playwright trace secret exposure: https://currents.dev/posts/playwright-avoid-data-leak

---
*Research completed: 2026-12-18*
*Ready for roadmap: yes, once the GitHub token custody decision is recorded (it can be deferred to Phase 8 planning)*
