# Chat History - ace-run (dev-q.5--plan)

- **TIMESTAMP:** 2026-12-18 11:33:47 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-q.5--plan

**Plan:** /home/bryan/.sase/plans/202612/neovim_cutover.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/neovim_cutover.md`

> - **PARENT:**
>   [202612/snipstop_migration_umbrella.md](202612/snipstop_migration_umbrella.md)
> # Upgrade Snipstop VS Code Export and Prepare Neovim `LuaSnip` Cutover
> Child epic for umbrella phase `dev-q.5` (`neovim-cutover` in
> `plan:202612/snipstop_migration_umbrella.md`, parent epic `dev-q`).
> This epic runs on the **Build Track** in parallel with `dev-q.3` (`sase-cutover`) and
> `dev-q.4` (`capture-integration`). Its writable fence is strictly:
> 1. **`bbugyi200/snipstop`** (VS Code exporter upgrade + atomic `--output` + CLI docs and
>    tests), and
> 2. **One immutable `git format-patch` artifact (`file:explicit:<id>`)** prepared and

*See full plan file for details.*

## Prompt

%auto
#gh:gh_bbugyi200__dev
%id(5, clan=dev-q, bead=dev-q.5)
%model:@xlarge
%w(dev-q.1, for_epic=false)
%w(bead=dev-q.1)
Can you complete the work for bead dev-q.5? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `dev-q.5` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open dev-q.5` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read dev-q.5 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read dev-q.5 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close dev-q.5 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols dev-q.5`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note dev-q.5 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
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

Authored, validated, and staged the child epic plan [sase_plan_neovim_cutover.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase_plan_neovim_cutover.md) for `dev-q.5` (`neovim-cutover`).

### Verification & Live Findings Built Into the Plan
- **Frozen inputs:** Confirmed `dev-q.1` (`CONTRACT MANIFEST`) closed `done` at `bbugyi200/snipstop` `021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5` (`golden_vectors_sha: sha256:53274ffaad6297a3`) and live `chezmoi` `HEAD` `330123250fc8393ab35eb84a2a7df89c260b9a8d`.
- **`snipstop` export gaps:** Verified `VsCodeSnippet` lacks `scope`, `export_vscode*` includes `MatchMode::Suffix` unconditionally and lacks `--exclude`, `to_vscode_snippet_body` mirrors repeated `$N`/`$0` stops instead of matching `session.rs` single-visit semantics, and `commands::export()` uses non-atomic `fs::write` rather than `write_text_atomic`.
- **Empirical `LuaSnip` / `cmp_luasnip` / `sase-nvim` catches:**
  - Verified in headless Neovim 0.13 that `LuaSnip`'s inode-bound `PathWatcher` misses a second consecutive atomic rename on Linux `inotify` and that `cmp_luasnip` does not skip `snip.invalidated` (while `snippet_collection` defers cleanup until `>100` invalidations and `load_standalone` only notifies `"all"`). The plan specifies parent-dir `uv.fs_event` watching + `BufWritePost`/`FocusGained` + explicit `reload_file`, `clean_invalidated({})`, per-scope `refresh_notify`, and `cmp_luasnip.clear_cache()`.
  - Verified `sase-nvim` attaches `sase-macro-lsp` on `sase_prompt_*.md` / `sase_ace_prompt_*.md` / `sase/macros/*` (`ft=markdown`), so the plan wires `cmp_entry_filter` on `cmp.lua`'s `luasnip` source to suppress exported Snipstop triggers whenever `sase-macro-lsp` is attached while keeping Lua-only snippets (`cb`, `cbb`, `--`, autosnippets, local helpers, `all.lua`) active.
  - Verified `home/.chezmoiscripts/run_onchange_after_export_snipstop_nvim.sh.tmpl` needs a `stat` guard on `dot_config/snipstop/snippets.yml` (safe both before and after `rollout-seed`) and that deleting the 5 identical 189-byte `home/dot_config/sase/*.md` shims should also append their target paths to `home/.chezmoiremove`.

### Proposed 3-Phase Child Epic (`tier: epic`)
1. **`vscode-exporter` (`medium`):** Upgrade `VsCodeSnippet`, `VsCodeExportOptions`, `to_vscode_snippet_body`, and `snipstop export --format vscode` (`--vscode-scope`, `--exclude`, default suffix omission + `--include-suffix`, single-visit repeated stops, atomic `--output`), regenerate CLI docs, pass `just check`, and commit `snipstop`.
2. **`chezmoi-cutover` (`medium`, `expect_commit: false`):** Prepare the `LuaSnip` cutover, `config.snipstop`, `run_onchange_after_export_snipstop_nvim.sh.tmpl`, `_snip_utils.lua` prune (~30 static equivalents removed; `cb`/`cbb` visual wrap, `--` `priority = 1001`, `@e`/`@u`/`@@u`/`@U`/`@@U` autosnippets, and local helpers preserved), 5-shim deletion + `.chezmoiremove`, and `busted`/`bashunit` tests inside a disposable scratch clone; pass `chezmoi` `just check` and register the verified `git format-patch` artifact (`file:explicit:<id>`).
3. **`headless-proof` (`small`, `expect_commit: false`):** Apply the registered patch with `git am --3way` in a fresh scratch clone and disposable `$HOME`, rerun `just check`, and prove all 7 headless Neovim + `sase-macro-lsp` non-duplication + `chezmoi apply` 5-shim removal invariants before the child epic land agent posts `ROLLOUT MANIFEST · neovim-cutover` and closes `dev-q.5`.

### Submission Status
- `sase plan validate sase_plan_neovim_cutover.md`: passed (0 warnings).
- `sase plan propose sase_plan_neovim_cutover.md`: **Staged** (`staged_ref: a63631b0-2661-461c-aad1-0bc58f8089e7`, following `child_plans = auto`).
- `sase final context -f json`: `submission_required: false`, `unscanned_writes: []`, `obligations: []`.
