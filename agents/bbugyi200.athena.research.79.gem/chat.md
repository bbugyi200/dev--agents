# Chat History - ace-run (research.79.gem)

- **TIMESTAMP:** 2026-12-18 09:18:07 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.79.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261218_090118.md`

## Prompt

%id(gem, clan=research.79)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.79.cdx`, `research.79.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to plan out (starting with research) the remaining epics that we should create to
complete the snipstop migration.

- See the snipstop_shared_snippet_engine.md file in the research sidecar repo and the
  dev-p epic bead for context.
- The epic plan that the planner agent in this swarm proposes should complete ALL of
  this work by nesting all of the required child epics.
- Each of these epics should be dedicated to an xlarge sized phase of the epic plan that
  the planner agent in this swarm proposes. Other (non-xlarge) phases can exist in this
  epic as well if necessary/desirable.
- See the sase-1yx epic bead for an example of an epic that is structured in a similar
  way.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

Independent research for the remaining Snipstop migration epics is complete, written to [snipstop_migration_umbrella_epics__gem.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_13/sase/repos/research/202612/snipstop_migration_umbrella_epics__gem.md), and registered as durable artifact `file:explicit:2e67fd0adbcd8e20fe27879d` (`research:202612/snipstop_migration_umbrella_epics__gem.md`).

### Verdict & Recommended Architecture

**Build as one two-track `+dev` umbrella epic** modeled on `sase-1yx` (10 phases total, automatically receiving an `@xlarge` land agent since `10 > big_epic_phase_threshold (5)`), adapted to Snipstop's parallel repository graph and zero-downtime `chezmoi` cutover:

- **Foundation (`prep`, `S`, `expect_commit: false`):** Checks live `dev-p` (currently `dev-p.1–2` closed, `dev-p.3–5` in progress) and waits via `/sase_monitor` (`bead=dev-p`) if still open, verifies `bbugyi200/snipstop` v0.1.0 + `fixtures/golden_vectors.json` + crates.io status + live dry-run migration + host inventory, and emits one `FOUNDATION MANIFEST`.
- **Build Track — unattended, inert (4 `XL` child epics + 1 `M` phase):**
  1. `sase-cutover` (`XL`, `sase-core` + `sase` + `sase-macro-lsp`, `cargo hakari` + `sase-core-revision.txt` + TUI Scope toggle + `sase doctor` retired-config hint + 18 `sase/docs/` pages) **in parallel with**
  2. `capture-integration` (`XL`, `bob-mac-capture` pure-Swift `CaptureCore` store/session/golden vectors + AppKit prose-safe `Tab`/`Shift-Tab`, single-step `⌘Z`, `⇥ 1/N` footer pill, `Ctrl-G S` card, `Escape` retain, `Scripts/macos-ci-check` + `macos-26` CI green)
  3. `neovim-cutover` (`XL`, after `sase-cutover`: exclude `match: suffix` by default in VS Code export to avoid colliding with `_snip_utils.lua`'s `priority = 1001` `--` fenced section, prepare/test `from_vscode` + `run_onchange_` hook + `autocmds.lua` + `_snip_utils.lua` prune + removal of all **five** `chezmoi/home/dot_config/sase/{AGENTS,CLAUDE,GEMINI,OPENCODE,QWEN}.md` shims)
  4. `browse-tui` (`XL`, optional via `browse_tui` Plan Decision, default `no`: `snipstop browse` `ratatui` TUI or clean `DEFERRED:` note)
  5. `public-links` (`M`, after build epics land: publish a sanitized synthetic public research edition in `dev--research` and wire two-way links across `public_repositories.md`, `snipstop/README.md` + `docs/`, and `dev/README.md` per `public_research_links.md`)
- **Live Track — 4 cumulative, indefinite-timeout human gates (`expect_commit: false`):**
  1. `rollout-seed` (`S`): Install `snipstop` binary (GitHub Release / `cargo install --git` since `bbugyi200/homebrew-tap` does not exist yet) + commit additive `home/dot_config/snipstop/snippets.yml` without touching `sase.yml`.
  2. `rollout-sase` (`M`): Upgrade `sase` + `sase-core` + `sase-macro-lsp` across hosts, verify 131-trigger parity, and conditionally retire `ace.snippets` + the 5 promoted prose macros from `sase.yml` (retaining fallback if `mac` is asleep).
  3. `rollout-capture` (`S`, Mac-scoped): Preflight `Scripts/install.sh --check-signing`, install `Bob Mac Capture.app` on `mac`, and handle sleeping Mac / locked login keychain cleanly without blocking Linux rollouts.
  4. `rollout-finish` (`S`): Commit & apply Neovim cutover + 5-shim deletion, reinstall `snipstop` if `browse-tui` landed, sweep any deferred `mac` / `sase.yml` items, and verify `snipstop doctor` + `sase doctor` green everywhere.

### Key Verified Findings Driving Adjustments

1. **Disjoint repo parallelism:** `sase-cutover` and `capture-integration` share zero writable files and should run in parallel rather than copying `sase-1yx`'s linear build chain.
2. **Unblocked `sase-core` dependency:** `sase-core` sets `publish = false, git_only = true` in `release-plz.toml`, so `sase-cutover` can use crates.io `"0.1"` if published or fall back to a public HTTPS git rev pin without stalling the Build Track on manual crates.io trusted-publisher setup.
3. **Zero-downtime `chezmoi` boundary:** Because every `chezmoi` commit applies to live `$HOME`, keeping all live `chezmoi/home/` commits strictly on the Live Track (seed first, retire `ace.snippets` only after hosts update) prevents breaking snippets on `athena`, `apollo`, or a sleeping `mac`.
4. **Neovim & shims ground truth:** `_snip_utils.lua` defines `--` (`priority = 1001`, `---/---`) which collides with `"--"` → `"—"` unless `--format vscode` omits `match: suffix` by default; `home/dot_config/sase/` contains **five** identical mirror-mandate shims (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `OPENCODE.md`, `QWEN.md`), none under `sase/memory/`.
5. **Current SASE improvements:** Both `expect_commit: false` (`mode=optional`) and truly indefinite `gate_timeout_seconds` (omitting timeout yields `None`) are live in SASE today, avoiding the `NO COMMIT` and 24-hour gate-timeout friction hit by `sase-1yx`.
