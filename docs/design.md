# Sightline QA: design v1

> **Status: APPROVED as written, 2026-12-05.** Open questions (§13) take the
> proposed defaults until answered: one model for all modes, N = 1 run per
> story and mode, stories GH-01..04, three triage classes; Copilot test in M6.
> AI-DLC references are to [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)
> at tag **v2.11.5**; Ghost references are to TryGhost/Ghost at **v6.81.2**.
> Items marked **(verify)** are assumptions to check before relying on them.

## 1. Goal and scope

Give an AI assistant running AI-DLC what it needs to automate UI tests for an
**existing** web product, from the QA side: discover how to reach each screen,
design tests against what is already covered, write Playwright tests whose
selectors were checked on the rendered page, and triage failures.

In scope for v1:

- The kit: four QA stages, policies, schemas/templates, packaged as a
  third-party AI-DLC plugin named `sightline`, plus plain-Markdown adapters.
- The proof: a full run on Ghost in Docker, committed phase by phase, with CI.
- The experiment: the same stories in three modes (A, B, C), measured.
- One maintenance run on seeded breaks.

Out of scope for v1: Stripe/paid memberships, newsletter sending, ActivityPub,
Tinybird analytics, mobile, visual regression, load testing, Jira integration
(stories may come from an existing Jira MCP server, but v1 uses YAML files).

## 2. What AI-DLC already gives us, and the gap

| Need | AI-DLC v2.11.5 | Source |
|---|---|---|
| Read the app's and the test repo's code | `reverse-engineering`, per repo, 9 artifacts into `aidlc/spaces/<space>/codekb/<repo>/` | `core/aidlc-common/stages/inception/reverse-engineering.md` |
| Run nothing while reading | RE "runs none of the project's tests, builds or programs" | same file, Step 2 |
| Approval gates | every stage, `report --result awaiting-approval` | `core/aidlc-common/protocols/stage-protocol.md` |
| Developer-side tests of generated code | test-pro plugin | `plugins/test-pro/` |
| Real browser as E2E evidence | one sentence each | `construction/build-and-test.md`, `knowledge/aidlc-quality-agent/testing-guide.md` |
| Rendered page, flow map, selector checks, UI test maintenance | **nothing** | (searched `core/`, `plugins/`) |

Phase 0 already found five places where Ghost's code and its rendered page
disagree (`docs/research/phase0-findings.md`), e.g. the role "Super Editor"
is shown only as "Editor (beta mode)" and only when a Labs flag is on.

## 3. Evidence model

Three sources, each with a job:

1. **Code**: AI-DLC's reverse-engineering over the app repo (Ghost) and the
   existing test repo (Ghost's own Playwright suite in `e2e/`, 99 admin test
   files at v6.81.2). Gives routes, guards, toggles, API calls, test ids,
   existing coverage.
2. **Rendered page**: Microsoft's Playwright MCP (`@playwright/mcp`, pin at
   0.0.86 or later at build time). Gives real roles and accessible names,
   state-dependent visibility, modals, timing.
3. **Execution**: Playwright runs (trace, screenshot, console, network) and
   Ghost's server log (`docker compose logs`).

Rule: code proposes, the page confirms, execution decides.

## 4. The plugin: `sightline`

Name rules from `docs/reference/18-plugin-mechanism.md` §3, §8, §9: manifest
`name` equals the directory, is not `aidlc`/`aidlc-*`; artifacts, stages,
scopes and agents are `sightline-` prefixed; listed in our own catalogue
(`aidlc.marketplace: "sightline-qa"`).

### 4.1 Stages

All four: `mode: inline`, lead `aidlc-quality-agent` (core persona, reused as
test-pro does). Inline keeps Playwright MCP in the main session; dispatched
subagents may not see MCP tools **(verify per harness)**.

| Stage (phase) | Consumes | Produces | Approval asks |
|---|---|---|---|
| `sightline-ui-flow-discovery` (inception, after `reverse-engineering`) | codekb of app + test repo; stories | `sightline-flow-map` (YAML), `sightline-ui-surface` (code vs page discrepancies) | Are routes, roles, setup paths right? |
| `sightline-test-design` (construction) | flow map, stories, test-repo codekb | `sightline-test-design` (scenarios, level API/UI/hybrid, gap analysis: covered / partial / missing / obsolete) | Approve the design; your notes are recorded |
| `sightline-test-generation` (construction) | approved design, flow map | Playwright TS specs + fixtures, `sightline-generation-report` (locators checked, first-run result) | Approve the tests and the run result |
| `sightline-test-triage` (operation, on demand) | failing run, trace, flow map, code diff since last green | `sightline-triage-report` (class + evidence + action) | Approve each fix or product-bug report |

How they enter a workflow: a plugin scope `sightline-ui-qa`
(`scopes/sightline-ui-qa.md`) lists our stages, and a contribution
(`contributions/inception/reverse-engineering.md`, `adds.scopes`) puts the
core `reverse-engineering` stage in that scope (18-plugin-mechanism.md §6:
own-plugin scopes only, scope file installed first). Run with
`/aidlc --scope sightline-ui-qa`. Our stages also join `feature` and
`enterprise` so a normal run can reach them. Initialization stages are always
on (§5). Because `when:` is parsed but not evaluated (§7, §9), stage
conditions are written as Step 1 checks in prose, like core does.

The contribution to `reverse-engineering` also adds one prose fragment
(`after-step:2`): when the repo is a UI test repo, list page objects, fixtures,
selectors in use and covered flows. Additive only; core is not edited.

### 4.2 Other plugin parts

- `memory/rules.md` (`rulesLevel: team`): selector policy, assertion policy,
  hybrid-test policy, safety rules. Short; details in knowledge.
- `knowledge/aidlc-quality-agent/sightline-*.md`: flow-map method, selector
  policy with examples, triage method. **(verify)** a plugin may add files to a
  core agent's knowledge dir; fallback: ship them under the stage prose or a
  `sightline-` support agent.
- Sensor `sensors/aidlc-sightline-selector-policy.md` +
  `tools/aidlc-sensor-sightline-selector-policy.ts`: static scan of generated
  specs; reports the share of role/label/test-id locators vs text vs CSS/XPath.
  Advisory, like test-pro's sensors. (File name must match `aidlc-<id>.md`,
  §9.)
- `tools/sightline-doctor.ts`: Playwright installed, MCP server configured for
  the harness, base URL reachable, saved login states present and not expired.

### 4.3 Policies (the knowledge-engineering core)

- **Selector policy**: `getByRole` with name, then `getByLabel`, then
  `getByTestId`, then `getByText`, CSS last, XPath never. Before a locator is
  written it is resolved on the rendered page via MCP: exactly one match,
  visible, in the state the test will be in. Accessible names come from the
  page, not from source labels (Ghost's Labs switches are named `superEditors`,
  not "Enhanced Editor role (beta)").
- **Assertions** on user-visible outcomes (text, role, URL, enabled state),
  not on implementation (class names, store state).
- **Hybrid tests**: set up through API, seeded data or saved login state;
  drive and assert only the steps under test through the UI; use MCP only
  where seeing the page matters (discovery, locator check, triage).
- **Flow map**: per target screen: route and whether it deep-links, required
  role, required data, required toggles, fastest setup, UI steps under test,
  `verified_on` (date, app version, by MCP or not). Code fills it; MCP verifies
  each entry once. Schema: `schemas/flow-map.schema.json`.
- **Triage**: failing test -> trace + rendered page now + code diff since last
  green -> classify **test bug** (incl. "test out of date": intended product
  change), **product bug**, or **environment** -> fix the test, write a bug
  report, or fix the setup. Every classification cites its evidence.
- **Safety**: local or owned targets only; test accounts; passwords in
  git-ignored env files; login state via saved storage state, never typed in
  chat.

### 4.4 Without AI-DLC (adapters)

One source of truth in `kit/` (policies, templates, stage playbooks as plain
Markdown). Thin adapters point to it: `AGENTS.md`, `CLAUDE.md`,
`.github/copilot-instructions.md`. A build script copies `kit/` into the
plugin tree; CI fails if they drift. This serves teams that use Copilot or
Claude Code without installing AI-DLC.

## 5. Repository layout

```
sightline-qa/
  kit/                     policies, templates, playbooks (source of truth)
  schemas/                 flow-map, story, test-design JSON Schemas
  plugins/sightline/       AI-DLC plugin source (aidlc plugin validate|build|test)
  adapters/                AGENTS.md, CLAUDE.md, copilot-instructions.md
  examples/ghost/
    lab/                   docker compose: Ghost 6.81.2 + MailPit, seed scripts
    stories/               GH-0x.yaml
    run-c/                 the full AI-DLC run, committed phase by phase
    tests/                 generated Playwright TypeScript (mode C, approved)
  experiment/              protocol, raw logs per mode, results.md
  .github/workflows/       plugin validate + Ghost e2e
  docs/                    design, research, how-to
```

## 6. The Ghost lab

- `ghost:6.81.2-alpine`, SQLite, development mode, `127.0.0.1:2368`.
- **MailPit** container for mail (Ghost's own e2e suite uses MailPit). This
  restores staff device verification and lets us seed staff through real
  invites: create invite via Admin API -> read the email in MailPit -> accept
  via `/authentication/invitation` (`ghost/core/server/services/invites/accept.ts`).
  Phase 0 disabled device verification; with MailPit we can keep it on
  **(verify)**.
- Seed script: owner, one user per role (Administrator, Editor, Author,
  Contributor, Super Editor), a few posts, Labs flags per scenario.
- Saved login state per role, made by API session login in Playwright global
  setup.

## 7. Stories (draft; final wording after flow discovery)

| Id | Story | Why it is a good test |
|---|---|---|
| GH-01 | Owner turns on "Enhanced Editor role (beta)" and invites a staff member as "Editor (beta mode)" | Labs toggle, modal, code/page naming mismatch |
| GH-02 | Contributor writes a draft and cannot publish it | Role-dependent visibility in the editor |
| GH-03 | Editor publishes an Author's draft; it appears on the public site | Two roles, admin + front end |
| GH-04 | Administrator changes site title in Settings; the public site shows it | Settings modal, save state, front end |
| GH-05 (reserve) | Owner turns on "Show post excerpt inline"; the editor shows an excerpt field | Toggle changes editor layout |

Format: `kit/templates/story.yaml` (id, title, actor role, preconditions,
acceptance criteria). Stories live in files; the AI reads them.

## 8. The experiment

Same stories (GH-01..04), same model and harness, same seeded Ghost, fresh
session per story per mode, no human edits before the first run.

| Mode | AI gets | AI does not get |
|---|---|---|
| A: code only | Ghost source + test repo, stories, Playwright docs | browser/MCP; on failure, error text only (a trace holds DOM snapshots, so it would leak the page) |
| B: page only | Playwright MCP on local Ghost, stories | Ghost source, codekb |
| C: Sightline | both, plus the flow map and policies via the plugin | nothing |

Measured per story and mode:

| Metric | How |
|---|---|
| First-run pass rate | tests passing on first run / tests generated; a pass counts only if the test checks the story's acceptance criteria (my checklist, published) |
| Runs to green | fix iterations until green, max 3 |
| Selector quality | sensor output: share of role/label/test-id vs text vs CSS/XPath |
| MCP steps | MCP tool calls in the session transcript |
| Cost | tokens and USD from session usage (AI-DLC also ships `core/skills/aidlc-session-cost`) |
| Wall time | start to first run |

Reported honestly: N = 4 stories x 1 run per mode (2 runs if cost allows).
That is an indication, not a benchmark. Threats to validity stated in the
results: model may know Ghost from training; my own design of the stories;
single model; single app.

## 9. Maintenance run (seeded breaks)

Six breaks on the green mode-C suite, answer key committed as a SHA-256 hash
before the run and revealed after:

| # | Class | Seeding method |
|---|---|---|
| 1 | test bug | wrong locator name in one spec |
| 2 | test bug | wrong expected text in one assertion |
| 3 | test out of date | Ghost image overlay renames a button label (intended change, visible in the diff) |
| 4 | product bug | Ghost image overlay hides a role option it should show |
| 5 | environment | Labs flag not seeded |
| 6 | environment | expired saved login state |

Score: correct class, correct action, and for test fixes, the suite green again
without weakening assertions.

## 10. Harnesses

- **Claude Code**: plugin installed from our catalogue; full run C there.
- **GitHub Copilot**: (a) `aidlc config --harness copilot` + plugin, and (b)
  adapters only, in VS Code agent mode with Playwright MCP. One story end to end
  on each to call it "tested". Needs a Copilot subscription **(question below)**.

## 11. CI

GitHub Actions on `ubuntu-latest`: `docker compose up` (Ghost + MailPit), seed,
`npx playwright test` on `examples/ghost/tests`, upload report and traces.
Second job: `aidlc plugin validate` + `plugin test` against a disposable
install, and the `kit/` vs plugin drift check. Pinned versions: AI-DLC 2.11.5,
Ghost 6.81.2, Playwright 1.65.x.

## 12. Milestones

| # | Deliverable | Done when |
|---|---|---|
| M1 | Kit v0.1: policies, templates, schemas, plugin skeleton | `aidlc plugin validate` + `plugin test` clean |
| M2 | Ghost lab: compose, MailPit, seed, saved states, CI smoke test | CI green on one hand-written smoke test |
| M3 | Run C on Ghost, phase by phase, with my approval notes | approved design + generated tests green in CI |
| M4 | Experiment A, B, C | `experiment/results.md` with raw logs |
| M5 | Maintenance run | triage reports + scored answer key |
| M6 | Copilot test, README with numbers, v0.1.0 release | Done-for-v1 list in the brief all checked |

## 13. Open questions for you

1. Do you have a GitHub Copilot subscription (VS Code agent mode and/or
   Copilot CLI) for the Copilot test?
2. Model for the experiment: same model for all modes (proposal: the one this
   session runs, recorded with effort level). OK?
3. Budget cap for the experiment (tokens/USD), so I size N = 1 or 2 runs.
4. Stories GH-01..04: keep, or swap any?
5. Triage classes: three as in your brief, with "test out of date" as a
   sub-class of test bug. OK?
