# Relay

## What This Is

Relay is an AI-native, no-code test automation platform, similar in spirit to ACCELQ, built on top of Playwright. Testers create tests in three ways: recording what they do in a real browser, telling an AI agent what to test and letting it do the work, or opening an existing test and editing it visually next to the live website (locators, users, passwords, input values). Everything Relay writes is saved as a native Playwright `.spec.ts` file in a Git repository. Testers get no-code, developers get plain code, and nobody is locked in. First users: the author's own QA team.

## Core Value

A tester can create and fix a test without writing code, and the result is a standard Playwright spec that runs with `npx playwright test` with no dependency on Relay.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Authoring modes**
- [ ] Record mode: user enters a URL, a real browser opens, actions are recorded as human-readable steps (action / target / value) and saved as a native Playwright spec using `test.step` blocks
- [ ] Replay a recorded/generated test in a visible browser and show per-step results
- [ ] AI mode: user describes a test in natural language; the AI agent drives the browser, picks locators, adds assertions, writes the spec, and runs it once to validate
- [ ] User can watch the agent live, pause it, take over the browser, and hand back control; human and AI actions land in the same spec
- [ ] Agent asks for clarification when a business rule is ambiguous instead of inventing expected results
- [ ] Visual edit mode: open an existing spec, see it as steps beside the live app, replay up to a selected step, pick a different element from the page, edit locators/values/credentials, insert/delete/reorder steps, record from a step, ask AI to modify or repair a step
- [ ] Specs are read and written through an AST (ts-morph / TS Compiler API); code that can't be shown as visual steps is kept untouched as an "advanced code" block
- [ ] Specs edited by hand in VS Code reload correctly in the visual editor (bidirectional)

**AI providers (bring your own AI)**
- [ ] One provider interface; v1 ships three CLI providers (`claude -p`, `codex exec`, `copilot -p`) plus Anthropic/OpenAI API-key mode; Codex is experimental until its MCP-in-exec check passes
- [ ] The agent detects which CLIs are installed, checks they're logged in, and lets the user pick one; AI is optional, so Relay still works for recording, editing and running with no provider set up
- [ ] Browser actions are exposed to the AI through a local MCP server driving the same Playwright session the human sees
- [ ] Test passwords are referenced, never put into AI prompts

**Local agent**
- [ ] Cross-platform local agent (Windows, macOS, Linux) running Playwright, Git, the AI providers, the recorder and the code engine
- [ ] Web UI talks directly to the local agent for interactive work: bound to loopback only, exact origin allowlist, short-lived single-use pairing code confirmed on both sides, signed sessions with expiry/revocation, file access limited to approved workspaces, no arbitrary shell endpoint
- [ ] Agent keeps an outbound WSS connection to the main server for coordination

**Git (GitHub)**
- [ ] Repos are cloned on the user's machine by the agent (or the agent points at an existing clone); the server never clones
- [ ] No-Git-knowledge UX: Get latest / Save (local) / Publish (commit + push) / Submit for review (GitHub PR) / Version history / Compare / Restore
- [ ] Sync status (unpublished changes) is always visible

**Credentials & environments**
- [ ] Environment manager (e.g. Dev/QA/UAT base URLs); same spec runs against any environment
- [ ] Credential manager with private credentials stored in the OS keychain; specs reference them via env vars/fixtures

**Main server (hybrid)**
- [ ] Web app + coordination backend: project config (repo URL, branch, tests dir), agent registry, test catalog index (metadata only), execution history, reporting
- [ ] Advisory "currently editing" indicators across users
- [ ] Scheduling of test suites
- [ ] Remote runs via execution agents (same agent binary in runner mode, checks out a commit, runs, reports back)
- [ ] Remote runs via GitHub Actions (server triggers workflow_dispatch, ingests results)
- [ ] Execution results with Playwright traces/screenshots/videos; artifact upload configurable

### Out of Scope

- Server login/SSO in v1 — v1 uses a shared team secret over HTTPS; next milestone adds Microsoft Entra ID SSO
- Shared (team) credential vault — deferred until Entra SSO exists; an unauthenticated server must not hold shared secrets. Planned model: each credential is marked shared (server vault, encrypted) or private (OS keychain)
- Multi-tenant orgs, billing, signup — first users are one team
- Azure OpenAI and local models (Ollama, LM Studio) — the provider interface supports them; v1 ships the three CLIs + Anthropic/OpenAI API keys
- Safari/Firefox for the studio — loopback connection unreliable there; v1 studio is Chrome/Edge only
- Azure DevOps / GitLab / Bitbucket integration — team is on GitHub
- Per-task AI provider routing and org-level AI policy — later
- Visual conflict resolution UI — v1 relies on advisory locks + Git; visual merge comes later
- Proprietary test DSL / export step — rejected by design; the spec is the source of truth
- AI at execution time / runtime self-healing — normal runs are deterministic Playwright; AI only helps during authoring and maintenance
- Extracting or reusing CLI auth tokens — CLIs keep handling their own login

## Context

- Workspace was empty at the start; greenfield.
- Inspiration: ACCELQ (usability, parameterization), Playwright codegen (recording), AI browser agents (autonomy).
- Proposed stack: TypeScript throughout. React + Vite + Tailwind + shadcn/ui frontend, Node + Fastify backend, Playwright / Playwright Test, ts-morph, Monaco for advanced code view, WebSockets, SQLite (agent) / PostgreSQL (server). To be confirmed by research.
- Generated automation repo layout: `tests/<area>/*.spec.ts`, `fixtures/`, `test-data/`, `playwright.config.ts`, `.env.example`.
- Execution agents and GitHub Actions runs need credentials: per-agent keychain/env for execution agents, GitHub repo secrets for Actions (no shared vault in v1).
- Open technical questions: how browsers restrict HTTPS → localhost (Private Network Access / local network permission prompts) affects the transport; whether `claude -p` / `codex exec` / `copilot -p` allow programmatic use under subscription auth (check each vendor's terms); how far the AST round-trip can go before code falls back to "advanced" blocks.

## Constraints

- **Output format**: Tests must be plain Playwright TypeScript with no Relay imports or runtime. That's the core differentiator.
- **Platform**: Local agent must run on Windows, macOS, Linux. Team uses all three.
- **Git host**: GitHub only for v1 — team's code lives there.
- **Security**: Agent listens only on loopback, exact origin checks, no generic shell endpoint, secrets in the OS keychain. It runs a browser and Git on user machines.
- **Vendor terms**: CLI providers are used only in ways each vendor permits; never touch their tokens.
- **Hosting**: Server deployment target undecided — keep it Docker-deployable.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Hybrid: central web platform + local agent | Local browser and Git access, works with internal apps behind VPN, server stays light | — Pending |
| Playwright spec is the single source of truth (AST read/modify/write) | No lock-in; developers and testers share one repo | — Pending |
| Git-first; clones live on agents, never on the server | Source and Git auth stay on user machines; the server only coordinates | — Pending |
| Direct browser↔agent link for interactive work (pairing + origin checks) | Code and browser sessions never pass through the server; offline mode becomes possible | — Pending |
| Bring your own AI: CLI providers (claude/codex/copilot) first | Reuse subscriptions the team already has; AI is optional | — Pending |
| AI at authoring time only; deterministic execution | Cost, repeatability, no assertions quietly "healed" into passing | — Pending |
| No user login in v1; shared team secret + HTTPS; Entra SSO next | Unauthenticated server + runners would be RCE; HTTPS needed for Chrome loopback access | ⚠️ Revisit |
| GitHub Actions runs started by the user's own agent; scheduled Actions via repo `schedule:` cron | No GitHub secret on a server without user login | — Pending |
| API-key mode alongside CLI providers | Vendors point builders to API keys; contractually clean fallback | — Pending |
| Studio supports Chrome/Edge only in v1 | Chrome Local Network Access is predictable; Safari/Firefox are not | — Pending |
| Execution agents run only signed, closed-schema jobs for locally allowlisted repos | Prevents the server becoming a remote code execution channel | — Pending |
| Shared credential vault deferred until SSO | Unauthenticated server must not hold shared secrets | — Pending |
| Remote runs via both execution agents and GitHub Actions | Team wants both paths | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-18 after initialization*
