# Requirements: Relay

**Defined:** 2026-12-18
**Core Value:** A tester can create and fix a test without writing code, and the result is a standard Playwright spec that runs with `npx playwright test` with no dependency on Relay.

## v1 Requirements

### Agent & Connection

- [ ] **AGNT-01**: User can install and start the local agent on Windows, macOS, or Linux (Node CLI via npx/global install)
- [ ] **AGNT-02**: User can pair the studio (Chrome/Edge, HTTPS) with their local agent by confirming a matching one-time code on both sides
- [ ] **AGNT-03**: Paired browser reconnects automatically until the session expires or the user revokes it from the agent
- [ ] **AGNT-04**: Agent rejects requests from non-allowlisted origins, wrong Host headers, or missing session tokens (HTTP and WebSocket)
- [ ] **AGNT-05**: User sees a connection doctor that explains and fixes failures (permission denied, agent not running, wrong origin)
- [ ] **AGNT-06**: Agent only accesses files inside workspaces the user approved and exposes no arbitrary shell/command endpoint
- [ ] **AGNT-07**: User can install the agent from a signed installer with auto-update (tray app) on all three OSes

### Spec Engine

- [ ] **SPEC-01**: Relay saves every test as a plain Playwright `.spec.ts` with `test.step` blocks and no Relay imports or runtime
- [ ] **SPEC-02**: User can open any existing spec and see recognized statements as visual steps; unrecognized code shows as a read-only-by-default "advanced code" block that is preserved byte-for-byte
- [ ] **SPEC-03**: Editing one step changes only that step's lines in the file (formatting, comments, EOL and quote style preserved)
- [ ] **SPEC-04**: When a spec is edited outside Relay (e.g. VS Code), the studio reloads it and detects conflicting unsaved edits
- [ ] **SPEC-05**: Generated project runs with `npx playwright test` in CI with no Relay package (enforced by an automated check)

### Recording & Replay

- [ ] **REC-01**: User can start a recording from a URL; a real browser opens and actions (click, fill, select, check, navigate, press, upload) become human-readable steps
- [ ] **REC-02**: Recorder picks the most stable locator (role > label > text > test-id > CSS), validates it matches exactly one element, and warns when it can't
- [ ] **REC-03**: Typing into a password field records a credential reference, never the plaintext value
- [ ] **REC-04**: User can stop, then continue recording from any step
- [ ] **REC-05**: User can replay a test in a visible browser and see pass/fail per step as it runs
- [ ] **REC-06**: User can replay up to a selected step and inspect the app at that point
- [ ] **REC-07**: User can view the live browser embedded in the studio (screencast) in addition to the separate headed window

### Visual Editor

- [ ] **EDIT-01**: User can insert, delete, reorder, duplicate and disable steps
- [ ] **EDIT-02**: User can edit a step's action, target, value and title inline
- [ ] **EDIT-03**: User can pick an element from the live page to set or replace a step's target, seeing ranked locator candidates with match counts
- [ ] **EDIT-04**: User can add an assertion by picking an element (visible, text, value, URL, count), saved as a web-first `expect`
- [ ] **EDIT-05**: User can switch which credential or environment value a step uses
- [ ] **EDIT-06**: User can undo/redo edits and sees an unsaved-changes indicator
- [ ] **EDIT-07**: User can view and edit advanced-code blocks in a code editor (Monaco)
- [ ] **EDIT-08**: User can define variables and attach a JSON/CSV data table so a test runs once per row
- [ ] **EDIT-09**: User can extract steps into a reusable step group (e.g. "Log in") and use it in other tests
- [ ] **EDIT-10**: User can compare two versions of a test as a step-level diff

### Environments & Credentials

- [ ] **ENV-01**: User can define environments (name + base URL + variables) and choose one when recording or running
- [ ] **ENV-02**: User can create named credentials stored in the OS keychain; specs reference them via env vars
- [ ] **ENV-03**: Credential values are masked in the studio, logs, traces and screenshots Relay produces
- [ ] **ENV-04**: Execution agents get credentials from their own local config (env/keychain/encrypted file); GitHub Actions runs use repo secrets

### Git Workflow (GitHub)

- [ ] **GIT-01**: User can set up a project by cloning a GitHub repo or pointing at an existing local clone; Relay scaffolds Playwright config if missing
- [ ] **GIT-02**: User can Get latest (safe fast-forward) without Git terminology
- [ ] **GIT-03**: User can Save (local only), and Publish (commit + push to a personal working branch)
- [ ] **GIT-04**: User can Submit for review, creating a GitHub pull request
- [ ] **GIT-05**: User always sees plain-language sync status (up to date, unpublished changes, behind, conflict)
- [ ] **GIT-06**: User can view version history of a test and restore a previous version (as a new commit)
- [ ] **GIT-07**: Publish is blocked when it would commit secrets, `.env`/auth files, or conflict markers
- [ ] **GIT-08**: Git auth reuses the user's existing credentials (credential helper / SSH / gh) with a guided sign-in when missing

### AI Authoring

- [ ] **AI-01**: Agent detects installed `claude`, `codex` and `copilot` CLIs, checks they are signed in, and lets the user choose one
- [ ] **AI-02**: User can instead configure an Anthropic or OpenAI API key (stored in the OS keychain)
- [ ] **AI-03**: Relay works fully (record, edit, run) with no AI provider configured
- [ ] **AI-04**: User can describe a test in plain language; AI proposes a step plan the user approves before it drives the browser
- [ ] **AI-05**: AI drives the shared browser through Relay's MCP tools; every action it takes becomes a spec step
- [ ] **AI-06**: AI asks the user when a business rule or expected value is ambiguous instead of guessing
- [ ] **AI-07**: User confirms every AI-chosen expected value before it is saved as an assertion
- [ ] **AI-08**: User can watch the AI live, pause it, take over the browser, and hand control back; human and AI steps land in one spec
- [ ] **AI-09**: AI validates a generated test by running it once and reports the result
- [ ] **AI-10**: User can ask AI to modify an existing test in natural language; changes are shown as a reviewable diff
- [ ] **AI-11**: User can ask AI to fix a step from a failed run; the repair is a reviewable diff and never silently changes an assertion
- [ ] **AI-12**: AI-generated assertions are tagged, linted, and checked with a negative run to flag assertions that would always pass
- [ ] **AI-13**: Passwords never appear in prompts, MCP results, or AI transcripts (credentials are used by name only)
- [ ] **AI-14**: CLI providers run in an isolated empty working directory with only Relay's tools (no shell or file writes); repo config never loads
- [ ] **AI-15**: Codex provider is marked experimental until its MCP-in-exec compatibility check passes

### Server & Coordination

- [ ] **SRV-01**: Admin can deploy the server (Docker) over HTTPS, protected by a shared team secret
- [ ] **SRV-02**: Admin can configure a project (GitHub repo URL, default branch, tests directory)
- [ ] **SRV-03**: Agents enroll with a one-time token and keep an outbound WSS connection; admin sees registered agents and their online state
- [ ] **SRV-04**: Users can browse a catalog of published tests (metadata only; server never stores spec source)
- [ ] **SRV-05**: Users see who is currently editing a test (advisory, expires automatically)
- [ ] **SRV-06**: Users can group tests into suites and filter by tags

### Runs, Scheduling & Reporting

- [ ] **RUN-01**: User can run a test or suite on their own agent and see results in the studio
- [ ] **RUN-02**: User can run a suite on an execution agent (agent in runner mode on a VM)
- [ ] **RUN-03**: Execution agents accept only signed jobs with a closed schema, for repos on their local allowlist
- [ ] **RUN-04**: User can trigger a GitHub Actions run of a suite from their agent and see the results in Relay
- [ ] **RUN-05**: User can schedule suites (server-driven for execution agents; repo `schedule:` cron for GitHub Actions)
- [ ] **RUN-06**: Suites can be sharded in parallel across multiple execution agents
- [ ] **RUN-07**: User can see execution history with per-step results for every run
- [ ] **RUN-08**: User can open the Playwright trace for a run in an embedded trace viewer
- [ ] **RUN-09**: Run artifacts (screenshots, traces, videos) can be uploaded to the server after a secret-scrubbing pass (configurable)
- [ ] **RUN-10**: Team gets a Slack/Teams webhook notification when a scheduled run fails
- [ ] **RUN-11**: User can see pass/fail trends per test to spot flaky tests

## v2 Requirements

### Identity & Sharing

- **IDN-01**: Users log in with Microsoft Entra ID SSO
- **IDN-02**: User can mark a credential as shared; shared credentials are stored encrypted in the server vault and available to teammates and runners
- **IDN-03**: Role-based access control per project

### AI

- **AIX-01**: Per-task AI provider routing (generation vs failure analysis vs docs)
- **AIX-02**: Org-level AI provider policy
- **AIX-03**: Local model providers (Ollama, LM Studio) and Azure OpenAI
- **AIX-04**: AI failure analysis in business language from traces

### Collaboration

- **COLB-01**: Visual conflict resolution (step-by-step "keep mine / use published")
- **COLB-02**: Server-side GitHub App dispatch for fully unattended Actions runs

## Out of Scope

| Feature | Reason |
|---------|--------|
| Runtime self-healing / AI during execution | Runs must be deterministic and cheap; repair is authoring-time and reviewed |
| Proprietary DSL or export step | Playwright spec is the source of truth — the core differentiator |
| Server-side Git clones | Source stays on agents; server only coordinates |
| Shared credential vault in v1 | Server has no user login until Entra SSO |
| Server login/SSO in v1 | Shared team secret + HTTPS for v1; Entra SSO next milestone |
| Safari/Firefox for the studio | Loopback connection unreliable there; tests can still target any browser |
| Azure DevOps / GitLab / Bitbucket | Team is on GitHub |
| Multi-tenant orgs, billing, signup | First users are one team |
| Real-time co-editing | Advisory presence + Git is enough |
| Mobile/desktop app testing, cloud device grid | Web testing via Playwright only |
| AI visual diffing | Use Playwright's own screenshot assertions if needed |
| Auto-editing assertions to make tests pass | Would hide real failures |
| Reading or forwarding AI CLI auth tokens | Vendor terms; CLIs keep handling their own login |
| Embedding the app under test in an iframe | SSO frame-ancestors breaks it; use headed window / screencast |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AGNT-01 | Phase 1 | Pending |
| AGNT-02 | Phase 1 | Pending |
| AGNT-03 | Phase 1 | Pending |
| AGNT-04 | Phase 1 | Pending |
| AGNT-05 | Phase 1 | Pending |
| AGNT-06 | Phase 1 | Pending |
| AGNT-07 | Phase 10 | Pending |
| SPEC-01 | Phase 3 | Pending |
| SPEC-02 | Phase 2 | Pending |
| SPEC-03 | Phase 2 | Pending |
| SPEC-04 | Phase 2 | Pending |
| SPEC-05 | Phase 3 | Pending |
| REC-01 | Phase 3 | Pending |
| REC-02 | Phase 3 | Pending |
| REC-03 | Phase 3 | Pending |
| REC-04 | Phase 5 | Pending |
| REC-05 | Phase 3 | Pending |
| REC-06 | Phase 5 | Pending |
| REC-07 | Phase 5 | Pending |
| EDIT-01 | Phase 5 | Pending |
| EDIT-02 | Phase 2 | Pending |
| EDIT-03 | Phase 5 | Pending |
| EDIT-04 | Phase 5 | Pending |
| EDIT-05 | Phase 5 | Pending |
| EDIT-06 | Phase 2 | Pending |
| EDIT-07 | Phase 2 | Pending |
| EDIT-08 | Phase 5 | Pending |
| EDIT-09 | Phase 5 | Pending |
| EDIT-10 | Phase 4 | Pending |
| ENV-01 | Phase 3 | Pending |
| ENV-02 | Phase 3 | Pending |
| ENV-03 | Phase 3 | Pending |
| ENV-04 | Phase 9 | Pending |
| GIT-01 | Phase 1 | Pending |
| GIT-02 | Phase 4 | Pending |
| GIT-03 | Phase 4 | Pending |
| GIT-04 | Phase 4 | Pending |
| GIT-05 | Phase 4 | Pending |
| GIT-06 | Phase 4 | Pending |
| GIT-07 | Phase 4 | Pending |
| GIT-08 | Phase 1 | Pending |
| AI-01 | Phase 7 | Pending |
| AI-02 | Phase 6 | Pending |
| AI-03 | Phase 6 | Pending |
| AI-04 | Phase 6 | Pending |
| AI-05 | Phase 6 | Pending |
| AI-06 | Phase 6 | Pending |
| AI-07 | Phase 6 | Pending |
| AI-08 | Phase 6 | Pending |
| AI-09 | Phase 6 | Pending |
| AI-10 | Phase 7 | Pending |
| AI-11 | Phase 7 | Pending |
| AI-12 | Phase 7 | Pending |
| AI-13 | Phase 6 | Pending |
| AI-14 | Phase 6 | Pending |
| AI-15 | Phase 7 | Pending |
| SRV-01 | Phase 8 | Pending |
| SRV-02 | Phase 8 | Pending |
| SRV-03 | Phase 8 | Pending |
| SRV-04 | Phase 8 | Pending |
| SRV-05 | Phase 8 | Pending |
| SRV-06 | Phase 8 | Pending |
| RUN-01 | Phase 8 | Pending |
| RUN-02 | Phase 9 | Pending |
| RUN-03 | Phase 9 | Pending |
| RUN-04 | Phase 9 | Pending |
| RUN-05 | Phase 9 | Pending |
| RUN-06 | Phase 9 | Pending |
| RUN-07 | Phase 8 | Pending |
| RUN-08 | Phase 8 | Pending |
| RUN-09 | Phase 9 | Pending |
| RUN-10 | Phase 9 | Pending |
| RUN-11 | Phase 9 | Pending |

**Coverage:**
- v1 requirements: 73 total
- Mapped to phases: 73
- Unmapped: 0 ✓

---
*Requirements defined: 2026-12-18*
*Last updated: 2026-12-18 after roadmap creation*
