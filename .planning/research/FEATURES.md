# Feature Research

**Domain:** AI-native no-code test automation platform on Playwright (output = plain `.spec.ts` in Git)
**Project:** Relay
**Researched:** 2026-12-18
**Confidence:** MEDIUM overall. HIGH for Playwright-native capabilities (official docs). MEDIUM for competitor feature sets (vendor marketing and aggregator pages, not independently verified; competitor features also change fast).

## Landscape Summary

The commercial field (ACCELQ, Testim/Tricentis, mabl, Katalon, testRigor, Reflect, QA Wolf) splits into two camps:

1. **Proprietary-runtime platforms** (ACCELQ, Testim, mabl, testRigor, Reflect, Katalon). Tests live in the vendor's model/DSL. Differentiate on recording, self-healing at *runtime*, cloud grids, reporting, and test-management features. Lock-in is the main complaint.
2. **Code-output / AI-agent tools** (Octomind, QA Wolf, Playwright codegen/UI mode, Playwright Test Agents, Playwright MCP). Output standard Playwright. Weak on non-technical UX (no step editor, no Git abstraction, no env/credential UI).

Relay's gap: camp 1's authoring UX on top of camp 2's output format. Nothing found combines a visual step editor with bidirectional Playwright-spec round-tripping. Treat that as the main differentiator, and also the main technical risk.

Notable market signals:
- **Octomind (a closest analogue: AI generation + exported Playwright) shut down in 2026** (founders' letter; product off end of May 2026). Do not assume "AI generates Playwright tests" alone is a business; the surrounding UX and maintenance workflow is what matters. Confidence MEDIUM (letter found via search, not fetched).
- **Playwright now ships official Test Agents** (planner / generator / healer, `npx playwright init-agents`, since ~1.56). Planner writes Markdown plans to `specs/`, generator writes `tests/*.spec.ts` and verifies selectors live, healer replays failing steps and patches locators/waits/data, and skips the test if the app is genuinely broken. Seed test `tests/seed.spec.ts` carries fixtures/setup. This commoditizes "prompt -> spec" for developers. Relay's AI value must sit in the *non-developer workflow* (human-in-the-loop, visual review/edit, Git abstraction), not in raw generation. (HIGH, official docs.)
- Playwright codegen/UI mode/trace viewer/HTML report are free and good. Relay's reports/replay must beat or wrap them, not reimplement them poorly.

## Feature Landscape

### Table Stakes (Users Expect These)

Complexity: LOW / MEDIUM / HIGH. "Req" column maps to PROJECT.md Active requirements where applicable.

#### Authoring: recording and replay

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Record in a real browser from a URL | Every competitor and codegen does this | MEDIUM | Inject recorder into a Playwright-launched browser; capture click/fill/select/check/press/navigate/upload. Reuse Playwright's own codegen locator generator (`@playwright/test` internals / `playwright-core` recorder) rather than writing one. |
| Human-readable steps (action / target / value) | ACCELQ, Testim, mabl, Reflect all present tests as step lists, not code | MEDIUM | Map to `test.step` blocks + a recognized call vocabulary; this is the AST<->step model (see Dependencies). |
| Replay in a visible browser with per-step pass/fail | Core feedback loop | MEDIUM | Run spec with a custom reporter streaming step events over agent WS. Needs per-step identity that survives AST edits. |
| Run a single test / whole folder / tag from UI | Basic execution | LOW | Shell out to `npx playwright test` via the agent with a fixed argument allowlist (no generic shell). |
| Headed vs headless, browser choice (chromium/firefox/webkit) | Table stakes for any cross-browser claim | LOW | Pass-through of Playwright projects. |
| Waits handled automatically | Users never want to author waits | LOW | Free from Playwright auto-waiting; surface explicit "wait for" step only as an escape hatch. |
| Handle iframes, new tabs/popups, dialogs, file upload/download | Real apps hit these within the first week | MEDIUM | Recorder must emit `frameLocator`, popup handling, `setInputFiles`, download waits. Common cause of bad recordings. |
| Auth/session reuse (login once, reuse storageState) | Every real suite needs it; otherwise tests are slow/flaky | MEDIUM | Generate `storageState` setup project. Keep as a first-class "login" reusable step. |

#### Step editor (visual edit)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| View spec as ordered steps beside live app | ACCELQ/Testim/Reflect editor model | HIGH | Core Relay differentiator and cost center. |
| Edit step fields (target, value, step description) inline | Basic editing | MEDIUM | AST patch via ts-morph; preserve formatting/comments. |
| Insert / delete / reorder / duplicate / disable (comment out) step | Basic editing | MEDIUM | Disable = keep code, mark skipped; do not delete info. |
| Run to selected step / run from step / run only this step | Every modern editor (Testim, mabl, Reflect) has it | HIGH | Needs a live session persisting state; "replay up to step N" means executing prefix then pausing. Page state is the hard part. |
| Record from a step (insert recorded actions mid-test) | Testim/mabl "record more" | MEDIUM | Depends on run-to-step to get the browser into the right state first. |
| Undo/redo and unsaved-change indicator | Editor hygiene | LOW | |
| Reusable steps / groups (shared login, "add to cart") | Testim shared groups, ACCELQ reusable actions, mabl flows; dedupe is expected in any suite > 20 tests | MEDIUM | Map to plain TS helper functions / fixtures / page-object-ish modules; must remain plain Playwright. |
| "Advanced code" block for unrecognized code | Needed for honest round-tripping; Katalon/Testim have custom code steps | MEDIUM | Pass-through of untouched AST ranges; show in Monaco. Already in requirements. |

#### Locators and element picker

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Element picker: click an element in the live page to retarget a step | Universal (Testim, mabl, Katalon Spy, Playwright pick-locator) | MEDIUM | Overlay in the page; highlight on hover; return candidate locators. Playwright's inspector "Pick locator" is the reference behavior. |
| Locator strategy ranking: role > label > text > placeholder > test-id > CSS/XPath last | Playwright best practice; tools that default to brittle XPath get blamed for flakiness | MEDIUM | Reuse Playwright's locator generator ordering. Always emit `getByRole`/`getByLabel`/`getByTestId` over CSS where possible. |
| Show multiple candidate locators with match count and highlight | Testim/Katalon show alternatives; testers need to choose | MEDIUM | Evaluate each candidate live for uniqueness (`locator.count()`). Surface "matches 3 elements" warnings. |
| Manual locator edit with live validation | Power users | LOW | Run `count()` + highlight on the live page as user types. |
| Configurable test-id attribute (`data-testid`, `data-qa`, ...) | Common in enterprise apps | LOW | Single `testIdAttribute` in `playwright.config.ts`. |
| Scoping / chaining (within a row/dialog, filter by text, nth) | Tables and repeated elements are where recordings break | MEDIUM | Picker should offer "within parent X" suggestions; otherwise testers hit ambiguity constantly. |

#### Assertions

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Add assertion from the page (pick element, choose check) | Recording without assertions is not a test; all tools offer "add verification" | MEDIUM | Assertion mode in the picker: visible, hidden, text equals/contains, value, enabled/disabled, checked, count, URL, title. Emit web-first `expect(...)` only. |
| Web-first (auto-retrying) assertions only | Avoids flaky one-shot reads | LOW | Policy in the code generator: never emit `expect(await x.textContent())`. |
| URL / title / page-level assertions | Basic | LOW | |
| Soft assertions option | Common request | LOW | `expect.soft`. |
| Visual snapshot assertions | Expected by mabl/Reflect/Applitools buyers | MEDIUM | Playwright `toHaveScreenshot` is built in; baseline files live in Git. Table stakes only as a thin wrapper; see Anti-Features for AI visual diffing. |
| API response assertions / network waits | Moderate demand | MEDIUM | Defer past MVP (see MVP). |

#### Parameterization and test data

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Replace a literal with a variable/parameter in a step | ACCELQ's strongest point; every platform has it | MEDIUM | Extract to `const` / fixture / data-file ref via AST. |
| Data-driven runs from CSV/JSON/Excel-like table (one run per row) | Standard data-driven testing | MEDIUM | Generate loop over `test-data/*.json` creating one `test()` per row (Playwright's documented pattern). Provide a visual table editor; store JSON/CSV in Git. |
| Per-environment data | Needed alongside environments | LOW | Resolve data by env key; see Environments. |
| Generated/random data helpers (unique email, timestamp, faker) | Needed for create-flows to be re-runnable | LOW | Small vetted helper set; emit `@faker-js/faker` usage or tiny inline helpers. Dev dependency only; no Relay import. |
| Capture and reuse a value from page (e.g. order ID) | Testim/mabl/ACCELQ "store value" | MEDIUM | Emit `const x = await ...textContent()` then reference. Visual UI for "save text to variable". |

#### Environments and credentials

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Named environments (Dev/QA/UAT) with base URL; switch at run time | All platforms | LOW | `baseURL` via env var / `playwright.config.ts`; env files committed *without* secrets. |
| Environment-scoped variables | Same | LOW | |
| Credential manager: named users per environment, password never in spec text | Every serious platform masks secrets | MEDIUM | OS keychain (private) per PROJECT.md. Specs reference `process.env.X` / fixture. Needs resolver on the agent that injects env into the Playwright process. |
| Masking of secrets in logs, traces, reports | Security hygiene | MEDIUM | Playwright traces/screenshots capture typed values. Needs a policy (mask password inputs in screenshots, avoid `fill` values in step titles). Frequently overlooked. |
| `.env.example` documenting required variables | Lets developers run `npx playwright test` unaided | LOW | Already in repo layout. |

#### AI test generation (basic)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Natural-language prompt -> working test | Table stakes in 2026 (testRigor, mabl GenAI, Testim, Octomind, Playwright agents) | HIGH | Agent drives browser via MCP, writes spec, runs once to validate. |
| AI proposes locators and assertions, user can review | Users distrust opaque AI output | MEDIUM | Output is just steps in the same editor; no separate AI-only view. |
| Run-to-validate before declaring done | Playwright generator and Octomind both do this | MEDIUM | Re-run the generated spec headless/headed; report real pass/fail. |
| AI optional, tool still useful without it | Relay-specific constraint but also an adoption need | LOW | Hard rule from PROJECT.md. |

#### Failure analysis, history, reports

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Run history per test and per suite (pass/fail, duration, date, env, commit, who triggered) | Every platform | MEDIUM | Server DB. Ingest Playwright JSON/blob reporter output. |
| Per-step results with screenshot at failing step | Universal | MEDIUM | |
| Trace, video, screenshot artifacts viewable | Playwright traces are the benchmark | MEDIUM | Embed Playwright's trace viewer (static viewer from artifact URL) instead of building a custom one. |
| Error message + failing line + step | Basic | LOW | |
| Flaky-test indicator (passed on retry; pass-rate over last N) | mabl, Testim, QA Wolf highlight flakiness | MEDIUM | Needs retry config + history aggregation. |
| Filter/search history; compare two runs | Basic ops | LOW-MEDIUM | |
| Notifications on failure (email/Slack/Teams) | Expected with scheduling | LOW-MEDIUM | Webhook out; Slack/Teams incoming webhook is enough for v1. |

#### Scheduling and remote execution

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Schedule suite runs (cron-like, per environment) | All platforms | MEDIUM | Server scheduler dispatching to execution agent or GitHub Actions. |
| Trigger from CI (GitHub Actions) | CI integration expected | MEDIUM | `workflow_dispatch` + result ingest; since specs are plain Playwright, plain CI also works with no Relay at all (selling point). |
| Tags / suites / grouping of tests | Needed to choose what to schedule | LOW | Playwright `@tag` / `--grep`; folder = suite. |
| Parallel runs / workers config | Expected for speed | LOW | Playwright workers pass-through. |
| Retries config | Expected | LOW | |

#### Git collaboration for non-technical users

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| "Get latest / Save / Publish / Submit for review / History / Compare / Restore" with no Git vocabulary | Testim/mabl have built-in versioning; Katalon wraps Git; testers do not know Git | HIGH | Already in requirements; hard parts are conflicts, detached states, unauthenticated pushes, and dirty-tree handling. |
| Always-visible sync state (unpublished changes) | Prevents lost work | LOW-MEDIUM | |
| Per-test version history and restore | Expected from tools with versioning | MEDIUM | `git log -- file`, `git show`, restore = checkout of file + commit. |
| Human-readable diff of a test (step-level) | Non-technical users cannot read unified code diffs | MEDIUM-HIGH | Diff AST step lists, not text. Big UX win; moderate cost once step model exists. |
| Branch-per-change workflow hidden behind "Submit for review" | Prevents tester commits straight to main | MEDIUM | Create branch -> push -> open PR via GitHub API/`gh`. |

#### Test organization

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Test catalog: tree by folder/area, search, tags, last-result | Every platform | MEDIUM | Server index of metadata (per PROJECT.md); derived from repo, never authoritative. |
| Create / rename / move / delete / duplicate tests | Basic | LOW | File operations + Git. |

### Differentiators (Competitive Advantage)

Aligned with Core Value: "create and fix a test without writing code, output is standard Playwright with zero Relay dependency."

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| **Zero lock-in: output is plain Playwright, runs with `npx playwright test`** | ACCELQ/Testim/mabl/testRigor/Katalon all trap tests in a runtime. Octomind/QA Wolf output code but with no tester-first UX | (inherent) | Enforce with a CI check: generated repo runs with Relay uninstalled. Make this a tested invariant, not a promise. |
| **Bidirectional visual editor <-> hand-edited code (AST round trip)** | Testers and developers share one file; nobody else in the field does this well | HIGH | Biggest technical risk. Strategy: constrained step vocabulary + "advanced code" passthrough + formatting-preserving ts-morph edits. Needs a corpus-based round-trip test suite from day one. |
| **Human-in-the-loop agent: watch live, pause, take over, hand back, same spec** | Playwright agents/Octomind/testRigor are fire-and-forget; mixed control is rare | HIGH | Single Playwright session shared by agent (via MCP) and human (via UI). Needs arbitration (who owns the page now) and step attribution. Most compelling demo. |
| **Agent asks instead of inventing expected results** | Biggest AI-test failure mode is plausible-but-wrong assertions that pass | MEDIUM | Prompt policy + an "ask user" MCP tool + UI affordance. Cheap relative to value; prioritize. |
| **Authoring-time-only AI, deterministic runs** | mabl/Testim/ACCELQ "self-heal" at runtime and can silently mask real bugs; Octomind pitches "source-level healing" as the better model, Playwright healer does the same | LOW (by omission) | Relay's pitch: healing is a reviewable diff in Git, never a hidden run-time substitution. Market this explicitly. |
| **Authoring-time repair: "fix this step" from a failed run** | Replaces runtime healing with reviewable fix; same idea as Playwright's healer but with a visual UI and PR path | MEDIUM-HIGH | Inputs: failure + trace + DOM snapshot -> proposed locator/wait patch shown as step diff -> user accepts. Never auto-edit assertions; if app is broken, say so (Playwright healer's skip-on-real-failure rule is a good model). |
| **Bring-your-own AI via existing CLI subscriptions** (`claude -p`, `codex exec`, `copilot -p`) | No per-seat AI markup, no new vendor, no data to a third-party QA cloud | MEDIUM | Check each vendor's terms for programmatic use (open question in PROJECT.md). |
| **Secrets never enter AI prompts** | Enterprise security objection #1 to AI testing | MEDIUM | Credential refs only; injection happens in the agent's Playwright process after the model's tool call. Needs output scrubbing of trace/DOM snapshots sent back to the model. |
| **No-Git-knowledge Git: step-level diff, Save/Publish/Submit** | Gives testers PR review without Git literacy; competitors either hide Git entirely (lock-in) or expose it raw | HIGH | See Table Stakes; the *step-level* diff is where it becomes a differentiator. |
| **Local-first: browser, repo, secrets on the user's machine; works on internal apps behind VPN** | SaaS tools need tunnels/private grids for internal apps | HIGH | Agent security is the cost (loopback binding, origin allowlist, pairing). |
| **Seed/auth-aware generation and exploration (planner-style test plan -> reviewable plan -> specs)** | Playwright planner pattern: human reviews a Markdown plan before code is generated | MEDIUM | Optional AI mode step: "show me the plan first" lets testers approve scenarios before the agent burns time. Cheap trust builder. |
| Advisory "currently editing" indicators | Cheap protection from merge collisions | LOW | Already scoped; good ROI. |
| Coverage-of-intent view: show prompt/plan -> generated steps -> assertions | Helps reviewers see what an AI test actually checks | MEDIUM | Defer to v1.x. |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Runtime self-healing (AI substitutes locators during CI runs) | Headline feature of mabl/Testim/ACCELQ; reduces "red builds" | Masks real regressions, makes runs non-deterministic, costs money per run, breaks "plain Playwright" guarantee (out of scope per PROJECT.md) | Authoring-time repair producing a Git diff; flaky/failed run -> "Fix with AI" -> reviewed PR |
| Proprietary DSL / "natural-language steps executed at runtime" (testRigor style) | Readable by business users | Lock-in, slow/non-deterministic execution, requires Relay runtime | Natural language at *authoring*; saved as Playwright. Show human-readable step labels via `test.step` titles |
| Export step / separate "code view" that diverges from source | Common in tools with proprietary models | Two sources of truth drift apart | Spec file is the only artifact |
| Server-side cloning/running of customer repos by default | Easier central ops | Violates Git-first/local-first security stance; server holds Git creds | Agents clone; execution agents or GitHub Actions run |
| Shared team credential vault in v1 | Teams want one place for shared logins | Unauthenticated server must not hold secrets (PROJECT.md) | Private OS-keychain creds + GitHub secrets for Actions; vault after Entra SSO |
| Own cross-browser/device cloud grid (BrowserStack/Sauce clone) | Competitors bundle it | Huge infra cost; not a differentiator | Playwright projects locally; point at a third-party grid via standard Playwright config later |
| Mobile native / desktop app / API-only / Salesforce+SAP "packaged app" testing | ACCELQ and Katalon sell breadth | Dilutes web focus; each is its own product | Web (Playwright) only; API assertions only inline in web tests |
| AI visual diffing as a custom engine | Reflect/mabl/Applitools market it | Heavy ML, false positives | Use Playwright `toHaveScreenshot` (pixel/threshold, baselines in Git) |
| Full test-management suite (requirements traceability, manual test cases, plans/cycles, Jira sync) | ACCELQ/Katalon bundle it | Second product; team already uses other tools | Tags + links; minimal Jira/issue link later if demanded |
| Auto-generate huge suites from a crawl ("test everything") | Marketed by Octomind-style discovery | Low-value, noisy, flaky tests; nobody owns them | Planner-style scoped plan the user approves first |
| Auto-edit assertions to make a failing test pass | Appeals as a "fix" | Hides real bugs; destroys test value | Repair may touch locators/waits/data only; assertion changes require explicit human confirmation |
| Visual conflict-resolution UI in v1 | Non-technical users hit merge conflicts | Large build; PROJECT.md defers | Advisory locks + warn-and-block on dirty/behind; "ask a developer" escape |
| Low-code scripting language/formula editor for steps | Testers ask for logic (if/loops) | Re-invents a programming language | Offer small fixed constructs (data-driven rows, reusable step, "advanced code" block) |
| Proprietary recorder browser extension for the user's everyday browser | Easy to install, records "real" sessions | Security, cross-browser complexity, session capture risk | Launch Playwright-controlled browser from the agent (profile reuse via storageState) |
| Real-time multi-user co-editing of the same spec | Looks collaborative | CRDT over AST is a research project | Advisory "currently editing" + Git |

## Feature Dependencies

```
Local agent (Playwright/Git/Keychain, loopback+pairing)
    ├──requires──> Record mode
    │                  └──requires──> Spec writer (AST/ts-morph) + step model (test.step)
    │                                      ├──requires──> Replay w/ per-step results (stable step IDs)
    │                                      │                  └──requires──> Run-to-step / record-from-step
    │                                      └──requires──> Visual editor (step list + live browser)
    │                                                         ├──requires──> Element picker + locator ranking
    │                                                         │                  └──enhances──> Assertion-from-page
    │                                                         ├──requires──> Parameterization (var extraction, data tables)
    │                                                         └──requires──> Advanced-code passthrough (bidirectional)
    ├──requires──> Env manager ──requires──> Credential manager (keychain) ──requires──> Secret-masking policy
    └──requires──> Git abstraction (Save/Publish/PR/History) ──enhances──> Step-level diff/restore

AI provider interface (CLI detect + auth check)
    └──requires──> Local MCP server over the *same* Playwright session
                       ├──requires──> AI test generation (needs Spec writer + Replay-to-validate)
                       │                  ├──enhances──> Plan-first (planner-style review)
                       │                  └──requires──> Credential refs (no secrets in prompts)
                       ├──requires──> Human-in-the-loop (pause/take over/hand back + step attribution)
                       ├──requires──> Ask-for-clarification tool
                       └──requires──> Authoring-time repair ──requires──> Run history + trace/DOM capture

Main server
    ├──requires──> Run results ingest (Playwright JSON/blob reporter + artifacts)
    │                  ├──enables──> History/reports/flaky detection
    │                  └──enables──> Failure analysis ──feeds──> Authoring-time repair
    ├──requires──> Execution agent OR GitHub Actions ──enables──> Scheduling
    └──requires──> Env + credential model on the execution side (per-agent keychain / GH secrets)

Runtime self-healing ──conflicts──> Deterministic Playwright runs / zero-Relay-dependency guarantee
Proprietary DSL ──conflicts──> Plain Playwright source-of-truth
Shared credential vault ──conflicts──> No server auth in v1
```

### Dependency Notes

- **Everything visual depends on the step model + AST round-trip.** Define the recognized step vocabulary (and the "advanced code" fallback) before building editor, replay, parameterization, or AI-write paths. All of them read/write through it.
- **Replay-to-step is the hardest editor dependency.** Run-to-step, record-from-step, and "pick element for step N" all need the browser to be in the page state of step N. This pushes toward a long-lived Playwright session owned by the agent, which is the same session the AI/human handoff needs. Build one session manager, not two.
- **Parameterization requires the step model and data files.** Variable extraction (AST) and data tables (JSON/CSV) are both needed for data-driven runs; env + credentials resolve through the same mechanism (env vars/fixtures). Design one "value reference" concept (literal | variable | data column | env var | credential).
- **Credentials require masking.** Traces, screenshots and step titles leak typed secrets; masking must ship with credentials, not later.
- **AI generation requires replay-to-validate and the spec writer**, not the other way round. AI mode is a *client* of record/edit infrastructure; do not build a parallel write path.
- **Authoring-time repair requires run history and trace/DOM data**, so it follows reporting ingest. A simpler pre-cursor (re-open failing step in editor with picker) provides most value earlier at lower cost.
- **Scheduling requires remote execution**, which requires a credential story on the runner side. GitHub Actions path is cheaper (no runner agent needed) and doubles as the plain-Playwright proof.
- **Human-in-the-loop requires MCP over the same session** plus step attribution (human vs AI) in the spec history.

## MVP Definition

### Launch With (v1 - validate Core Value with the author's QA team)

Slice goal: tester can record, edit visually, run, save to Git, with plain Playwright output. AI second (it is optional by design and the visual editor is the harder dependency).

- [ ] Local agent + web UI pairing (loopback, origin allowlist) - prerequisite for everything
- [ ] Record mode -> `test.step` Playwright spec via AST writer - Core Value
- [ ] Replay in visible browser with per-step results - closes the feedback loop
- [ ] Step editor: edit/insert/delete/reorder, advanced-code passthrough, run-to-step - Core Value (HIGH risk, start early)
- [ ] Element picker with ranked locators and live match-count validation - editor is unusable without it
- [ ] Assertion-from-page (visible, text, value, URL, count) - recordings without assertions are useless
- [ ] Bidirectional reload of hand-edited specs (with round-trip corpus tests) - lock-in defense
- [ ] Parameterization: variables + JSON/CSV data table - table stakes for real suites
- [ ] Environments (base URL) + credentials in OS keychain + secret masking - needed to run on QA/UAT
- [ ] Git abstraction: Get latest / Save / Publish / Submit for review / Version history / Restore + visible sync state
- [ ] Local run history (pass/fail, per-step, trace/screenshot via embedded Playwright viewer)

### Add After Validation (v1.x)

- [ ] AI mode (prompt -> spec) via one CLI provider first (`claude -p`), then others - once step model is stable
- [ ] Human-in-the-loop pause/takeover/handback - after AI mode works unattended
- [ ] Ask-for-clarification tool + plan-first review - ships with AI mode
- [ ] AI "modify/repair this step" in editor - after history/trace capture exists
- [ ] Main server: catalog, execution history, "currently editing" indicators
- [ ] Remote runs via GitHub Actions, then execution agents
- [ ] Scheduling + failure notifications (Slack/Teams webhook)
- [ ] Reusable step groups, session reuse (storageState) UX polish
- [ ] Flaky-test detection / pass-rate trends
- [ ] Step-level diff view for Compare

### Future Consideration (v2+)

- [ ] Entra SSO + shared credential vault - blocked on auth
- [ ] Visual merge/conflict resolution
- [ ] API-key and local-model AI providers
- [ ] Other Git hosts (Azure DevOps, GitLab)
- [ ] Per-task AI routing / org AI policy
- [ ] Third-party cross-browser grid integration
- [ ] Coverage-of-intent view (prompt -> steps -> assertions)

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Record -> Playwright spec (AST writer) | HIGH | MEDIUM | P1 |
| Replay with per-step results | HIGH | MEDIUM | P1 |
| Visual step editor + run-to-step | HIGH | HIGH | P1 |
| Element picker + ranked locators | HIGH | MEDIUM | P1 |
| Assertion-from-page | HIGH | MEDIUM | P1 |
| Bidirectional AST round-trip + advanced block | HIGH | HIGH | P1 |
| Parameterization + data tables | HIGH | MEDIUM | P1 |
| Environments + credentials + masking | HIGH | MEDIUM | P1 |
| Git abstraction (Save/Publish/PR/History) | HIGH | HIGH | P1 |
| Run history + embedded trace viewer | HIGH | MEDIUM | P1 |
| AI prompt -> spec | HIGH | HIGH | P2 |
| Human-in-the-loop takeover/handback | HIGH | HIGH | P2 |
| Agent asks for clarification | HIGH | LOW-MEDIUM | P2 (ship with AI mode) |
| Authoring-time repair ("fix this step") | HIGH | MEDIUM-HIGH | P2 |
| Scheduling | MEDIUM | MEDIUM | P2 |
| GitHub Actions remote runs | MEDIUM | MEDIUM | P2 |
| Execution agents (runner mode) | MEDIUM | MEDIUM-HIGH | P2 |
| Step-level diff | MEDIUM-HIGH | MEDIUM-HIGH | P2 |
| Flaky detection | MEDIUM | MEDIUM | P2 |
| Reusable step groups | MEDIUM | MEDIUM | P2 |
| Visual snapshot assertions | MEDIUM | LOW | P3 |
| Notifications | MEDIUM | LOW | P2 |
| Visual merge UI, SSO vault, other Git hosts | MEDIUM | HIGH | P3 |

**Priority key:** P1 must have for launch; P2 should have, add when possible; P3 nice to have, future.

## Competitor Feature Analysis

Sources are vendor sites/aggregators; treat details as MEDIUM confidence and re-verify any competitor claim before it appears in requirements or marketing copy.

| Feature | ACCELQ / Testim / mabl / Katalon / testRigor / Reflect | QA Wolf / Octomind / Playwright agents | Relay approach |
|---------|--------------------------------------------------------|---------------------------------------|----------------|
| Recording | All have recorders; step lists or NL steps; proprietary model | codegen records code; Octomind generates; QA Wolf writes via humans+AI | Record to step model backed by Playwright source |
| Step editor | Core of ACCELQ/Testim/mabl/Reflect | None (code only) | Visual editor on top of AST; the gap |
| Locators | AI-weighted multi-attribute "smart locators" (Testim), runtime fallback | Playwright role/test-id; Playwright healer patches | Ranked Playwright locators, picker, no hidden fallbacks |
| Assertions | GUI-added; visual checks (mabl/Reflect) | Code `expect` | Page-picker assertions emitting web-first `expect` |
| Data/parameters | ACCELQ strong data-driven; others vary (could not verify mabl/Testim from independent source) | Code (JSON, fixtures) | Visual tables -> JSON/CSV in repo, fixtures |
| Environments/credentials | Built-in vaults/environments (cloud-held) | `.env` / CI secrets | Env manager + OS keychain (private); GitHub secrets for Actions |
| AI generation | NL -> test (testRigor, mabl, Testim, ACCELQ), runtime-bound | Planner/generator (Playwright), Octomind prompts/crawl | Agent via CLI providers + MCP, output Playwright, human-in-the-loop |
| Human-in-the-loop | Mostly review-after | Playwright agents run in IDE loops; limited mid-run takeover | Pause/take over/hand back in one session (differentiator) |
| Self-healing | Runtime, vendor-claimed confidence scores (ACCELQ states it does not touch assertions - vendor claim) | Playwright healer & Octomind: source-level repair | Authoring-time only, shown as diff, assertions untouched without confirmation |
| Failure analysis | Root-cause hints, screenshots, logs, Jira/Teams push (mabl, Testim; vendor-sponsored comparison) | Playwright trace viewer/HTML report | Embed trace viewer + AI "explain/fix this failure" at authoring time |
| Scheduling/reports | Cloud scheduler, dashboards | CI-driven | Server scheduler -> execution agent or GitHub Actions; dashboards from ingested results |
| Git | Built-in versioning (proprietary store) or Git sync (Katalon) | Native Git | Non-technical Git UX over a real repo |
| Lock-in | High | Low | None (hard invariant) |

## Sources

- Playwright Test Agents official docs (planner/generator/healer, seed test, `init-agents`, healer behavior): https://playwright.dev/docs/test-agents (HIGH)
- Octomind features, source-level healing, Playwright export (vendor + aggregators; MEDIUM): https://octomind.dev/product/playwright-self-healing/ and https://testguild.com/tools/octomind
- Octomind shutdown letter (MEDIUM; found via search, not fetched in full): https://octomind.dev/blog/a-letter-to-our-users-customers-and-readers/
- Comparison of self-healing tools and healing/root-cause claims (aggregators/vendor-sponsored; LOW-MEDIUM): https://qaskills.sh/blog/self-healing-test-automation-tools-comparison-2026 , https://www.testsprite.com/use-cases/en/compare/mabl-vs-testim , https://www.getapp.co.uk/compare/111257/122447/accelq/vs/mabl
- G2 feature grids (sparse data): https://www.g2.com/compare/testsigma-vs-mabl-vs-accelq
- ACCELQ AI testing tools overview (vendor): https://www.accelq.com/blog/ai-testing-tools/
- Playwright built-in tooling (codegen, UI mode, trace viewer, `toHaveScreenshot`, web-first assertions, storageState, `testIdAttribute`): training knowledge of official docs (HIGH; not re-fetched this session)
- Competitor details for testRigor, Katalon, Reflect, QA Wolf: training knowledge only, not re-verified this session (MEDIUM-LOW)

---
*Feature research for: AI-native no-code test automation on Playwright (Relay)*
*Researched: 2026-12-18*
