# Chat History - ace-run (dev-q.3--plan)

- **TIMESTAMP:** 2026-12-18 11:35:14 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-q.3--plan

**Plan:** /home/bryan/.sase/plans/202612/sase_cutover.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/sase_cutover.md`

> - **PARENT:**
>   [202612/snipstop_migration_umbrella.md](202612/snipstop_migration_umbrella.md)
> # Cut Over `sase-core`, `sase`, and `sase-nvim` onto `snipstop-core`
> Child epic for umbrella phase **`dev-q.3`** (`sase-cutover`, parent epic `dev-q`, plan
> `plan:202612/snipstop_migration_umbrella.md`).
> This child epic builds and lands tested, **inert** code across three repositories —
> `gh:sase-org/sase-core`, `sase`, and `gh:sase-org/sase-nvim` — so every SASE surface
> (TUI prompt bar, `gt`/`gT`/`gX` authoring & browsing, `sase snippet` CLI,
> `sase editor helper-bridge snippet-catalog`, `sase-macro-lsp`, and `sase-nvim`) runs
> exclusively on `snipstop-core` and `~/.config/snipstop/snippets.yml` with zero legacy

*See full plan file for details.*

## Prompt

%auto
#gh:gh_bbugyi200__dev
%id(3, clan=dev-q, bead=dev-q.3)
%model:@xlarge
%w(dev-q.1, for_epic=false)
%w(bead=dev-q.1)
Can you complete the work for bead dev-q.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `dev-q.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open dev-q.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read dev-q.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read dev-q.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close dev-q.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols dev-q.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note dev-q.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Validated and staged the 5-phase child epic plan for **`dev-q.3`** (`sase-cutover`) to cut over `gh:sase-org/sase-core`, `sase`, and `gh:sase-org/sase-nvim` onto `snipstop-core`.

### Summary of Proposed Child Epic (`sase_plan_sase_cutover.md`)

- **Tier:** `epic` (staged via `sase plan propose` under inherited `child_plans = auto`, `sase_core_dep = auto_git_or_crates`, and `mac_offline_policy = retire_now`; `sase plan validate` passed with 0 errors and 0 warnings).
- **Contract baseline (verified against `dev-q.1` `CONTRACT MANIFEST` and live `HEAD`s):**
  - `snipstop`: `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` (`golden_vectors.json` `sha256:53274ffaad6297a3`)
  - `sase-core`: `d9d2a2f10f2182a470327bc91dba71a2db55f201`
  - `sase`: `3bc853335bfe1a433257d810594b02191cb2f246`
  - `sase-nvim`: `b0b48f43e63c6be6c2d117d2c8cbe1f815176df9`
- **Phases (all `medium`, strictly inert Build Track — zero `chezmoi` edits, zero global installs, zero `sase/memory/` mutations):**
  1. **`core-engine`** (`sase-core`): Pin `snipstop-core` at `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5`, run `cargo hakari generate && cargo hakari manage-deps`, replace `snippet_catalog.rs`, `snippet_session.rs`, and `snippet_variables.rs` with thin `snipstop-core` adapters (zero dual-engine flags), extend `apply_snippet_session_event` for rich `PlannedStop` lengths (`${1:default}`), and expose atomic scoped YAML load/plan/apply/retry/render/lookup PyO3 bindings.
  2. **`core-loaders-lsp`** (`sase-core`, depends on `core-engine`): Rewire `macro_catalog::loader_sources::load_user_snippets` and `load_editor_snippet_catalog` exclusively onto `snipstop-core` (`scopes: ["sase"]`) + opt-in project `.snipstop.yml` + read-only macro overlay, replace `sase_macro_lsp::catalog_cache` unioning with atomic `(context, revision)` snapshot replacement, switch `lsp_convert.rs` to `snipstop_core::export::to_vscode_snippet_body`, and add suffix trigger (`--` → `—`) completion support.
  3. **`sase-catalog-cli-doctor`** (`sase`, depends on `core-loaders-lsp`): Ratchet `sase-core-revision.txt`, update `tools/validate_sase_core_rs`, delete `src/sase/macro/snippet_config_yaml.py` and duplicate Python YAML parsers, cut over `src/sase/snippet/`, parent-dir off-thread config watching, rich `${1:default}` + `--` prompt-bar expansion, `sase snippet --scope`, remove `ace.snippets` / `ace.snippet_config_path` defaults and schema, and add `config.retired_ace_snippets` to `src/sase/doctor/checks_config_retired.py`.
  4. **`sase-tui-ux`** (`sase`, depends on `sase-catalog-cli-doctor`): Upgrade `gt`, `gT`, and `gX` modals with the focusable **Scope** toggle, smart Scope default preserving explicit overrides, plain-word capability badges (`Capture ✓ · N fields`, `Global · Capture skips multiple lines`, `SASE only`, `Macro · read only`), stale-digest conflict recovery retaining draft/caret/scope with Reload / Review diff, `"Source saved · apply failed"` one-key retry UX, preserved macro authoring in `gX`, updated `?` help popups, and refreshed TUI PNG visual snapshots.
  5. **`docs-nvim-parity`** (`sase` + `sase-nvim`, depends on `sase-tui-ux`): Regenerate and update `sase/docs/` snippet pages (`just fix`, `just docs-check`), update `sase-nvim` `README.md`, `tests/lsp_snippet_smoke.lua`, and `tests/lsp_placeholder_smoke.lua` to seed Snipstop config via `SNIPSTOP_CONFIG`, verify headless Neovim smoke tests and byte-for-byte parity across all three repos.
- **Land Agent:** Verifies all three landed SHAs, forwards child `PROPOSED FOLLOW-UP:` notes to `dev-q.3`, posts `ROLLOUT MANIFEST · sase-cutover` on `dev-q.3` (honoring `mac_offline_policy = retire_now`), and closes the child epic and `dev-q.3`.

### Finalization

- Staged proposal ref: `807937b4-e303-4fff-8fb2-1e1ee3a23a5d`.
- Checked `sase final context -f json`: `submission_required: false`, `unscanned_writes: []`, `obligations: []` — no finalizer submission required.
