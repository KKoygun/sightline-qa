# Phase 0 findings (2026-12-05)

Research notes from the first session, before any kit code. AI-DLC paths are relative to awslabs/aidlc-workflows at tag v2.11.5; Ghost paths to TryGhost/Ghost at v6.81.2.

## AI-DLC (awslabs/aidlc-workflows)
- Pinned: **v2.11.5** (latest stable, 2026-11-25, commit 30d674ed). Newer tags are `2.11.6-preview.*` pre-releases.
- 6,422 stars, MIT-0. Installed natively to `%LOCALAPPDATA%\aidlc` (User PATH registered; `aidlc uninstall` removes it).
- Brief claims verified at v2.11.5:
  - Stage dirs `core/aidlc-common/stages/{initialization,ideation,inception,construction,operation}/` (3/7/9/7/7 files).
  - `inception/reverse-engineering.md`: `execution: CONDITIONAL` (brownfield), per repo, 9 `produces` artifacts, lead `aidlc-developer-agent` + `aidlc-architect-agent` in `mode: pipeline`; outputs to `aidlc/spaces/<space>/codekb/<repo>/`. It **only reads code**: "it runs none of the project's tests, builds or programs" (Step 2).
  - Playwright appears only in `construction/build-and-test.md` (~l.221) and `knowledge/aidlc-quality-agent/testing-guide.md` (l.32) as "real browser engine" evidence.
  - Plugin mechanism `docs/reference/18-plugin-mechanism.md`: reserved names `core`, `aidlc`, `aidlc-*` (§3, §9); third-party listed under own name/catalogue (`aidlc.marketplace`); additive-only contributions (§6).
- Plugin surfaces useful for us: new stages (`stages/<phase>/<plugin>-*.md`), contributions to core stages (`contributions/<phase>/<slug>.md`, anchors `after-step:<n>`, `end-of-steps`, ...), agents, scopes, sensors + `tools/*.ts`, knowledge, `memory/rules.md`, doctor check, commands.
- Known limits (§9 "Deferred"): `when:` parsed but not evaluated; `required_sections` not machine-enforced; `after-questions` anchor unsupported.
- Doc inconsistency: `plugins/test-pro/README.md` says "expect 34 stages"; 18-plugin-mechanism.md §9 and the real doctor run say **35** (30 core + 3 bootstrap + 2 test-pro).

## test-pro in Claude Code (a scratch project outside this repo)
- `aidlc config --harness claude` -> `aidlc plugin validate` (VALID) -> `aidlc plugin test` (CLEAN, idempotent) -> `aidlc engine plugin sync --plugin-root <projection>`.
- `aidlc doctor`: 0 problems, "Schema validation: 35/35 stages", 6 test-pro doctor rows ok.
- Gotchas: `plugin test` needs the *authored* root (dir name == manifest name), not the built projection; hooks need `aidlc` on the non-interactive PATH.
- Not yet done: host-store install (`/plugin marketplace add` + `/plugin install`) and an interactive `/aidlc` run; no `claude` CLI on this PC.

## Ghost (`examples/ghost/lab/`)
- `ghost:6-alpine` = **Ghost 6.81.2** (= latest GitHub release v6.81.2). SQLite, dev mode, 127.0.0.1:2368.
- Roles (API and `fixtures.json` @v6.81.2 agree): Owner, Administrator, Editor, Super Editor, Author, Contributor + 4 integration roles.
- **Code vs rendered page differences** (thesis material):
  1. Role "Super Editor" is in the DB and in `GET /roles/?permissions=assign`, but the invite modal shows it **only when Labs `superEditors` is on**, labelled **"Editor (beta mode)"** and *replacing* Editor (`clients/admin/src/settings/general/users/role-selector.tsx`). Verified both states in the browser.
  2. Labs switches' accessible names are the raw keys (`superEditors`, `editorExcerpt`, ...), not the visible labels ("Enhanced Editor role (beta)"). Exception: "Automations (beta)".
  3. `automations` is in `PRIVATE_FEATURES` in `ghost/core/shared/labs.js`, but the running UI lists it under **Beta features**.
  4. `#/settings/labs` deep link scrolls to a collapsed section; it must be opened with a button named "Open" that is **not unique** (Code injection also has one).
  5. Browser sign-in triggers **staff device verification** (emailed code) -> fails without mail ("Failed to send email"). API session login did not hit this. Fixed for the lab with `security__staffDeviceVerification=false`.
- GA flags always on: selfServeArchives, admin7EditorImprovements, inAppSupport. Public beta: superEditors, editorExcerpt, additionalPaymentMethods, navigationIcons.
- Test owner credentials: `examples/ghost/lab/.env.local` (git-ignored, local only).

## Prior art re-check (2026-12-05)
- aniloi/qa-dlc-workflows (0★, Gherkin authoring), longtranngocquoc/aidlc-qa-auto (1★), medhamitra/QA-AI-DLC-Pipeline (0★), maindala/agentic-dev-workflow (0★).
- **aidlc-io/aidlc-testagent (7★)**: "Open-source AI test agent for web, desktop, API & mobile" — not an AI-DLC plugin as far as the description shows; read before any "first" claim.
- Avoid the word "first"; say "an AI-DLC plugin for QA-side UI automation of existing products".
