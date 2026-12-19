# Roadmap: Relay

## Overview

Relay is built in four stretches. Phases 1-5 give one tester a local core loop with no AI and no server: pair the studio with the agent, open specs as steps, record and replay, publish through Git, and edit visually beside the live app. Research says to prove this before adding breadth (Pitfall 15). Phases 6-7 add AI on top of the record and edit setup. Phase 6 needs the shared browser session built in Phase 3, and the vendor-terms note comes before any CLI provider code. Phases 8-9 add the team server and remote runs. Agent enrollment (Phase 8) and signed, closed-schema jobs (RUN-03) come before any execution agent runs a job. Phase 10 ships the signed, auto-updating installer last, because it wraps the finished agent. The Phase 1 packaging spike takes the risk out of it early. Each phase has a gate that must pass before the next phase can rely on it.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Secure Agent Pairing and Project Setup** - Install the agent, pair the studio securely, and open a GitHub test project
- [ ] **Phase 2: Tests as Editable Steps** - Open any spec as steps and fix it inline, changing only the edited lines
- [ ] **Phase 3: Record and Replay with Environments and Credentials** - Record in a real browser, replay with per-step results, keep passwords out of specs
- [ ] **Phase 4: Git Without Git Knowledge** - Get latest, Save, Publish, Submit for review, history, compare, and restore in plain language
- [ ] **Phase 5: Visual Editing Beside the Live App** - Restructure steps, pick elements and assertions from the page, record from a step, add data tables and step groups
- [ ] **Phase 6: AI Creates Tests with a Human in the Loop** - Describe a test and watch the AI build it in the shared browser, with take-over and no password exposure
- [ ] **Phase 7: AI Test Maintenance and Provider Choice** - Choose any installed AI CLI, then modify and repair tests through reviewable diffs
- [ ] **Phase 8: Team Server and Shared Catalog** - Shared server with agent registry, test catalog, suites, presence, and run history with traces
- [ ] **Phase 9: Remote Runs, Scheduling and Alerts** - Run suites on GitHub Actions or execution agents, on a schedule, with artifacts, trends, and alerts
- [ ] **Phase 10: Signed Desktop Agent** - Signed installers with tray app and auto-update on Windows, macOS, and Linux

## Phase Details

### Phase 1: Secure Agent Pairing and Project Setup
**Goal**: A tester installs the local agent, pairs it securely with the HTTPS studio in Chrome or Edge, and opens their GitHub test project in the studio
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: AGNT-01, AGNT-02, AGNT-03, AGNT-04, AGNT-05, AGNT-06, GIT-01, GIT-08
**Success Criteria** (what must be TRUE):
  1. User installs and starts the agent (npx or global install) on Windows, macOS, and Linux. They pair the HTTPS studio in Chrome or Edge by confirming the same one-time code in both the studio and the agent. After a browser reload the studio reconnects without pairing again, until the session expires or the user revokes it from the agent.
  2. A hostile web page cannot use the agent. Requests with a non-allowlisted Origin, a wrong Host header, or no session token are rejected on both HTTP and WebSocket. No endpoint runs arbitrary commands or touches files outside approved workspaces. An automated hostile-page test proves this.
  3. When the connection fails (local network permission denied, agent not running, wrong origin), the connection doctor names the cause and walks the user to a fix.
  4. User sets up a project by cloning a GitHub repo or choosing an existing local clone. Their existing Git credentials (credential helper, SSH, or gh) are reused, with a guided sign-in when none work. Relay adds a Playwright config if one is missing, and the studio lists the project's spec files.
**Plans**: TBD
**UI hint**: yes
**Gates**: Spike results are recorded for loopback transport from an HTTPS studio (Chrome and Edge on all three OSes; Firefox and Safari behavior documented), for an agent-served `http://127.0.0.1` UI fallback, and for Playwright inside a packaged app (feeds Phase 10). Decision record: no bundled TLS keys and no root CA install. Windows `.cmd` shim spawning and CRLF handling are covered in CI from this phase on.

### Phase 2: Tests as Editable Steps
**Goal**: A tester opens any existing Playwright spec, sees it as readable steps, and fixes a step without writing code. The file stays clean Playwright and changes only where it was edited.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: SPEC-02, SPEC-03, SPEC-04, EDIT-02, EDIT-06, EDIT-07
**Success Criteria** (what must be TRUE):
  1. User opens any spec in the project and sees recognized statements as steps (action, target, value, title). Code that cannot be shown as steps appears as a read-only-by-default "advanced code" block. Opening and saving with no edits leaves the file byte-identical.
  2. User edits a step's action, target, value, or title inline and saves. `git diff` shows only that step's lines changed, with formatting, comments, line endings, and quote style preserved.
  3. User opens an advanced-code block in a code editor (Monaco), edits it, and saves without disturbing any other step.
  4. User can undo and redo edits and sees an unsaved-changes indicator until they save.
  5. When the same spec is changed in VS Code, the studio reloads it. If the user has unsaved edits, the studio flags the conflict instead of silently overwriting either version.
**Plans**: TBD
**UI hint**: yes
**Gates**: A golden round-trip corpus (real team specs plus hostile fixtures: CRLF, loops, `describe.serial`, custom fixtures) passes a byte-identical zero-edit round trip, and every edit operation changes only its own lines. This must pass before Phase 5 starts. Also measure what share of the team's specs map to steps. If the advanced-code share is high, revisit the editor's value before Phase 5.

### Phase 3: Record and Replay with Environments and Credentials
**Goal**: A tester records a test in a real browser against a chosen environment and replays it with per-step results. The saved test is a plain Playwright spec with no passwords in it.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: REC-01, REC-02, REC-03, REC-05, SPEC-01, SPEC-05, ENV-01, ENV-02, ENV-03
**Success Criteria** (what must be TRUE):
  1. User defines environments (name, base URL, variables), picks one, and starts recording from a URL. A real browser opens, and clicks, fills, selects, checks, navigations, key presses, and uploads appear as human-readable steps. The recorder picks the most stable locator that matches exactly one element, and shows a visible warning when it cannot find one.
  2. The saved test is a plain `.spec.ts` with `test.step` blocks and no Relay imports. An automated check proves the generated project passes `npx playwright test` in CI with no Relay package installed.
  3. User replays the test in a visible browser and sees each step pass or fail as it runs. The same spec runs against a different environment just by switching the environment.
  4. Typing into a password field records a named credential reference, never the value. The value is stored in the OS keychain and masked in the studio, logs, traces, and screenshots Relay produces. A canary-password test finds no plaintext anywhere.
**Plans**: TBD
**UI hint**: yes
**Gates**: Two spikes must resolve before recorder work starts: (1) the shared browser session, meaning one context for human, recorder, replay, and later screencast and MCP (`browser.bind` vs persistent context plus CDP); (2) whether `_startRecording` coexists with programmatic actions. A recorder contract test runs on every Playwright version bump. The session controller (human, agent, paused) built here is required before Phase 6 MCP work.

### Phase 4: Git Without Git Knowledge
**Goal**: A tester moves their work into and out of the team's GitHub repo using plain-language actions, without knowing Git
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: GIT-02, GIT-03, GIT-04, GIT-05, GIT-06, GIT-07, EDIT-10
**Success Criteria** (what must be TRUE):
  1. User always sees a plain-language sync status (up to date, unpublished changes, behind, conflict). Get latest only fast-forwards and never loses local work.
  2. User can Save locally, Publish (commit and push to a personal working branch, never the default branch), and Submit for review (opens a GitHub pull request), and never sees Git terms.
  3. Publish is blocked, with a plain explanation, when it would commit a credential value, `.env` or auth files, or conflict markers.
  4. User views a test's version history, compares two versions as a step-level diff, and restores an earlier version as a new commit.
**Plans**: TBD
**UI hint**: yes
**Gates**: A failure-injection suite (network drop mid-push, rejected push, diverged branch, detached HEAD, crash mid-operation) must leave every repo in a state the user can recover from.

### Phase 5: Visual Editing Beside the Live App
**Goal**: A tester builds and repairs tests visually next to the live app: restructuring steps, picking elements and assertions from the page, recording from any step, and parameterizing data
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: EDIT-01, EDIT-03, EDIT-04, EDIT-05, EDIT-08, EDIT-09, REC-04, REC-06, REC-07
**Success Criteria** (what must be TRUE):
  1. User can insert, delete, reorder, duplicate, and disable steps, and can switch which credential or environment value a step uses.
  2. User replays up to a selected step and inspects the app at that point. From the live page they can pick an element to set a step's target, choosing from ranked locator candidates with match counts. They can also pick an element to add a web-first assertion (visible, text, value, URL, count).
  3. User stops recording and later continues recording from any step. New steps are inserted at that point.
  4. User defines variables and attaches a JSON or CSV data table so a test runs once per row. They can extract steps into a reusable step group (e.g. "Log in") and use it in other tests. The result is still plain Playwright that passes `npx playwright test`.
  5. User sees the live browser embedded in the studio as a screencast, alongside the separate headed window. The app under test is never placed in an iframe.
**Plans**: TBD
**UI hint**: yes
**Gates**: Before committing to the UX, choose the replay-to-step design: (A) instrumented in-agent replay, or (B) a truncated spec run through real `@playwright/test`. Requires the Phase 2 corpus gate. No second serializer outside the spec engine.

### Phase 6: AI Creates Tests with a Human in the Loop
**Goal**: A tester describes a test in plain language and watches an AI agent build it in the shared browser. They approve the plan and expected values and can take over at any time. Passwords never reach the AI.
**Mode:** mvp
**Depends on**: Phase 5
**Requirements**: AI-02, AI-03, AI-04, AI-05, AI-06, AI-07, AI-08, AI-09, AI-13, AI-14
**Success Criteria** (what must be TRUE):
  1. With the Claude Code CLI signed in, or an Anthropic or OpenAI API key stored in the OS keychain, user describes a test in plain language. They approve the AI's step plan and watch it drive the shared browser through Relay's MCP tools. Every AI action appears as a spec step.
  2. User can pause the AI, take over the browser, and hand control back. Human and AI steps land in one spec in the order they happened.
  3. The AI asks the user when a business rule or expected value is ambiguous. The user confirms every AI-chosen expected value before it becomes an assertion. The AI runs the finished test once and reports the result.
  4. Passwords never appear in prompts, MCP tool results, or AI transcripts (canary-credential test). The CLI runs in an empty temporary directory with only Relay's tools, so a malicious repo's config, hooks, or `CLAUDE.md` never load.
  5. With no AI provider configured, recording, editing, and running all still work.
**Plans**: TBD
**UI hint**: yes
**Gates**: A written vendor-terms compliance note for CLI use under subscription auth is recorded in `.planning/` before any provider code. The per-CLI flag check (`--strict-mcp-config`, allowed and denied tools) passes. The malicious-repo fixture and a recorded-transcript contract test run in CI. The MCP endpoint uses a per-run bearer token and shuts down with the run.

### Phase 7: AI Test Maintenance and Provider Choice
**Goal**: A tester picks any installed AI CLI and uses it to modify and repair existing tests through reviewable diffs, with safeguards against assertions that always pass
**Mode:** mvp
**Depends on**: Phase 4, Phase 6
**Requirements**: AI-01, AI-10, AI-11, AI-12, AI-15
**Success Criteria** (what must be TRUE):
  1. The agent detects installed `claude`, `codex`, and `copilot` CLIs, shows whether each is signed in, and lets the user choose one. Codex is labeled experimental until its MCP-in-exec compatibility check passes.
  2. User asks the AI to change an existing test in plain language and reviews the change as a step-level diff before accepting it.
  3. From a failed run, user asks the AI to fix a step. The repair is shown as a reviewable diff and never silently changes an assertion.
  4. AI-generated assertions are tagged as AI-made, linted, and checked with a negative run. Assertions that would always pass are flagged to the user.
**Plans**: TBD
**UI hint**: yes
**Gates**: Spikes for Codex MCP tool calls in `exec` (openai/codex #24135) and for Copilot's MCP config flag and JSON event schema. If the Codex spike fails, ship Claude and Copilot and keep Codex behind the provider interface.

### Phase 8: Team Server and Shared Catalog
**Goal**: The team shares one server that knows their agents, published tests, suites, who is editing, and run history, without ever holding test source
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: SRV-01, SRV-02, SRV-03, SRV-04, SRV-05, SRV-06, RUN-01, RUN-07, RUN-08
**Success Criteria** (what must be TRUE):
  1. Admin deploys the server with Docker over HTTPS behind a shared team secret and configures a project (GitHub repo URL, default branch, tests directory). Agents enroll with a one-time token and keep an outbound WSS connection. Admin sees each agent and whether it is online.
  2. Users browse a catalog of published tests (metadata only; the server never stores spec source), group tests into suites, and filter by tags.
  3. Users see who is currently editing a test. The indicator is advisory and expires on its own when the editor leaves.
  4. User runs a test or suite on their own agent, sees the results in the studio, and finds the run in execution history with per-step results.
  5. User opens the Playwright trace for a run in an embedded trace viewer.
**Plans**: TBD
**UI hint**: yes
**Gates**: Enrollment issues a per-agent key and pins the server's job-signing key. Phase 9 execution agents depend on this.

### Phase 9: Remote Runs, Scheduling and Alerts
**Goal**: Suites run without anyone's laptop, on GitHub Actions or execution agents, on a schedule, and sharded in parallel. Results, artifacts, trends, and failure alerts flow back to Relay.
**Mode:** mvp
**Depends on**: Phase 8
**Requirements**: RUN-02, RUN-03, RUN-04, RUN-05, RUN-06, RUN-09, RUN-10, RUN-11, ENV-04
**Success Criteria** (what must be TRUE):
  1. User triggers a GitHub Actions run of a suite from their agent and sees the results in Relay. Scheduled Actions runs use the repo's own `schedule:` cron and get credentials from repo secrets.
  2. User runs a suite on an execution agent (runner mode on a VM), optionally sharded across several agents. Each runner reads credentials from its own local config (env, keychain, or encrypted file).
  3. An execution agent refuses any job that is not signed by its enrolled server, does not match the closed job schema, or targets a repo outside its local allowlist. Forged-job tests prove this.
  4. User schedules suites on execution agents from the server. When a scheduled run fails, the team gets a Slack or Teams webhook notification.
  5. Run artifacts (screenshots, traces, videos) upload to the server only when enabled and only after a secret-scrubbing pass. User sees per-test pass/fail trends to spot flaky tests.
**Plans**: TBD
**UI hint**: yes
**Gates**: GitHub token custody is decided: the user's own agent dispatches Actions runs with that user's credentials (no GitHub secret on the server); scheduled Actions use the repo `schedule:` cron. Build the GitHub Actions path before execution agents. RUN-03 signing and the repo allowlist must land before any runner executes a job.

### Phase 10: Signed Desktop Agent
**Goal**: Testers install the agent from a signed installer on Windows, macOS, or Linux, and it keeps itself up to date
**Mode:** mvp
**Depends on**: Phase 9
**Requirements**: AGNT-07
**Success Criteria** (what must be TRUE):
  1. User installs the agent from a signed installer on each OS without unknown-publisher or Gatekeeper warnings (macOS notarized, Windows Authenticode).
  2. The tray app starts the agent at login, shows its status, and confirms pairing in a native dialog that a web page cannot spoof.
  3. The agent installs signed updates automatically. On first run it downloads browsers with visible progress, or uses the installed Chrome or Edge.
  4. A clean-VM install on all three OSes, behind a proxy, completes the record, replay, and publish flow end to end.
**Plans**: TBD
**Gates**: Re-audit the loopback and MCP surface before release. Headless Linux keychain fallback (env or encrypted file) confirmed.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Secure Agent Pairing and Project Setup | 0/TBD | Not started | - |
| 2. Tests as Editable Steps | 0/TBD | Not started | - |
| 3. Record and Replay with Environments and Credentials | 0/TBD | Not started | - |
| 4. Git Without Git Knowledge | 0/TBD | Not started | - |
| 5. Visual Editing Beside the Live App | 0/TBD | Not started | - |
| 6. AI Creates Tests with a Human in the Loop | 0/TBD | Not started | - |
| 7. AI Test Maintenance and Provider Choice | 0/TBD | Not started | - |
| 8. Team Server and Shared Catalog | 0/TBD | Not started | - |
| 9. Remote Runs, Scheduling and Alerts | 0/TBD | Not started | - |
| 10. Signed Desktop Agent | 0/TBD | Not started | - |
