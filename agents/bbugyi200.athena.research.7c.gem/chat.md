# Chat History - ace-run (research.7c.gem)

- **TIMESTAMP:** 2026-12-19 15:08:26 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7c.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261219_144331.md`

## Prompt

%id(gem, clan=research.7c)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.7c.cdx`, `research.7c.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^sase-macro-code-blocks task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Completed the independent design and architecture research for `^sase-macro-code-blocks` and registered the report as a durable snapshot:

- **Report**: [sase_macro_code_blocks__gem.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_12/sase/repos/research/202612/sase_macro_code_blocks__gem.md)
- **Registered artifact**: `research:202612/sase_macro_code_blocks__gem.md` (`file:explicit:c92d47ca1735c2a111ed4ea7`)

### Verdict & Summary

**Strong yes — with six load-bearing requirement adjustments.** Replacing the proliferating `#agent_*` tag catalog (`#agent_work`, `#agent_plan`, `#agent_research`, `#agent_epic`, `#agent_work_pro`, etc.) with a single `#agent` dispatch trigger plus an optional task-owned ```` ```sase ```` fenced block eliminates combinatorial tag growth, restores full SASE prompt/macro/model expressiveness in Bob, and unifies SASE prompt authoring across Obsidian, `bob-mac-capture`, and `sase-nvim`.

### Six Justified Requirement Adjustments

1. **Bare indented ```` ```sase ```` fence over `- ```sase` list-item bullet.** Emit `\t```sase` / `\t...` / `\t``` ` (zero mixed tab+space indentation, clean CommonMark closing-fence behavior, and zero HyperMD live-preview quirks; already matches all 18 indented task fences observed in live vault notes). Accept `- ```sase` tolerantly on read and normalize it in `bob task tidy`.
2. **First-class Task Anatomy slot (Zone 3).** `bob-cli`'s `task_children.rs` currently skips fenced code blocks, meaning `bob task tidy` / `scoop_loose_notes` would swallow a `sase` fence into `- **Notes**` or glue it to a preceding link. Add `TaskChildKind::SaseBlock` / `AnatomyRole::SaseBlock` in a dedicated Zone 3 (after Managed Links, before Reqs), cap at one direct `sase` block per task, and keep depth ≥ 2 fences inert as note prose.
3. **Partial Snipstop migration (12 of 17 snippets) + prose-guard carve-out.** Migrate 12 of the 17 `scopes.sase` snippets (`n`, `q`, `qp`, `r`, `w`, `rs`, `rsa`, `repr`, `work`, `saf`, `sas`, plus bug-fixed `forw`) to `scopes.both` (or a new shared `scopes.sase_macros` scope). Keep 5 (`bd`, `epic`, `repic`, `s`, `wb`) in `scopes.sase` because they rely on `#{project}`, which `snipstop --profile capture` drops and `bob-snippets` quarantines. Also carve out `sase` fences in `bob-snippets`'s `010-load.js`/`040-prose-guard.js` and `bob-mac-capture`'s `CaptureSnippetProseGuard.swift`, which currently suppress snippet expansion inside code blocks.
4. **Declarative `task_dispatch:` macro contract instead of regex `%clan` rewriting.** Replace `sase/src/sase/bead/work_research.py`'s fragile regex rewriting with declarative `task_dispatch:` macro frontmatter and an optional `bead_id` input on `#research_swarm`. This supports both bare `#research_swarm(gemini=true)` (auto-fills `prompt` with the quoted task brief and injects `bead_id`) and framing form `#research_swarm(...):: <focus>`, while statically deriving required output stores (`beads`, `agents`, plus `research`/`plans`/`primary`) prior to fail-closed `qualify_exposure`.
5. **Typed `{{ bead_id }}` Jinja context + implicit `#bd/work_task` wrapping.** Register `bead_id` (`JinjaAvailabilityRule::RunNeedsBead`) in `sase-core`'s Jinja catalog and runtime prompt context. Auto-prepend `#bd/work_task:{{ bead_id }}` for modifier-only or raw-instruction blocks unless a `task_dispatch` or `work_task_bead` macro is present. Keep `#agent` as the sole dispatch trigger; `bob agents bind` consumes `#agent` while leaving the `sase` block intact for redos and re-tags.
6. **Hardened trust boundary & pragmatic editor/capture integration:**
   - **Security**: Extend `bob-cli`'s `refuse_added_for_agent` to block agent-authored `sase` block mutations, evaluate `+project` overrides *before* `qualify_exposure` (preserving `private_sources` fail-closed enforcement), and flag/gate `$(...)` shell substitutions.
   - **Obsidian + Mac Capture LSP**: Run one resident `sase lsp` stdio child process per host (`bob-sase` Electron plugin and `bob-mac-capture` Swift store) with per-document virtual URI context (`project`, `bob_block=1`), hitting ~1–3 ms warm round-trips within Capture's latency budgets.
   - **Capture ergonomics & `#agent` visual**: Use trailing `%sase: <single line>` (avoids colliding with `%s` Schedule and avoids escaping SASE `#`/`%`/`+`/`@`), indented ```` ```sase ```` for multiline, `%sase!` to clear, atomic `@foo+bar %o:agent %sase: ...`, `⌘E`/`Tab` existing-block preload with `BlockDiffCard` preview, and a compact violet-tinted `#agent` capsule reusing Bob's `--bob-anatomy-glyph-agent` 16×16 stroke glyph.

### Recommended Delivery Sequence

1. **Core substrate (`sase-core`, `sase`, `sase-research-artifacts`)**: `bead_id` Jinja variable, `task_dispatch:` metadata + static store derivation, `sase-macro-lsp` virtual-URI context.
2. **Bob anatomy & dispatch (`bob-cli`, `sase-bob`)**: `SaseBlock` Zone 3 + `bob task tidy` normalization + `refuse_added_for_agent` guard + `#agent` trigger + `sase-bob` compiler & fail-closed exposure check.
3. **Snipstop & Obsidian UX (`chezmoi`, `bob-plugins`)**: 12-snippet migration + `sase`-fence prose-guard carve-out + `bob-sase` CodeMirror 6 widget/LSP client + `#agent` capsule glyph in `bob-ledger-tools`.
4. **Mac Capture (`bob-cli` capture parser + `bob-mac-capture`)**: `%sase:` / fenced child / `%sase!` directives, resident `sase lsp` completion & validation, existing-block preload, and `BlockDiffCard` diff preview.
5. **Migration & deprecation**: One-shot vault codemod (`#agent_<mode>` → `#agent` + ```` ```sase ````), keep compatibility aliases during rollout, then remove `#agent_*` catalog entries.
