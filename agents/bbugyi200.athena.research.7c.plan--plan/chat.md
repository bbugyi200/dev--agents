# Chat History - ace-run (research.7c.plan--plan)

- **TIMESTAMP:** 2026-12-19 15:47:14 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7c.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261219_144331.md`

**Plan:** /home/bryan/.sase/plans/202612/sase_macro_code_blocks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/sase_macro_code_blocks.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md][1] | Consolidated research swarm report defining architecture, six requirement adjustments, and phased rollout |
> [1]: https://github.com/bbugyi200/dev--research/blob/HEAD/202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md
> <!-- sase:links:end -->
> # Legend Plan: Task-Owned `sase` Code Blocks (`^sase-macro-code-blocks`)
> ## Research Lineage and Scope
> This legend implements the recommended solution and six deliberate requirement

*See full plan file for details.*

## Prompt

%id(plan, clan=research.7c) %m:@xlarge
%wait:research.7c.final %q(1.5x)
#gh:gh_bbugyi200__dev 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.7c.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^sase-macro-code-blocks task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Proposed and staged the `tier: legend` implementation plan [sase_plan_sase_macro_code_blocks.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/sase_plan_sase_macro_code_blocks.md) (staged ref `adb300b0-b2b3-43b2-90a2-4bc3029f3de8`) based on `research:202612/sase_macro_code_blocks/sase_macro_code_blocks__final.md` (audited read via `file:explicit:36a4181de244f1effd8b84b5`).

### Plan Structure (6 Phases, Reader-Before-Writer)

```text
sase-core-dispatch (XL) ──┐
                          ├──► sase-bob-bridge (L) ──┬──► obsidian-surfaces (XL) ──┐
bob-cli-foundation (XL) ──┘                          └──► mac-capture-sase (XL)  ──┼──► migrate-and-retire (L)
```

1. **`sase-core-dispatch` (`xlarge`, no deps):** `sase-core`, `sase`, and `sase-research-artifacts` — `{{ bead_id }}` (`RunNeedsBead` + `SaseBlock`), per-document LSP context (`crates/sase_macro_lsp/src/server/jinja.rs` & `initialize.rs`), `task_dispatch` macro frontmatter schema (`frontmatter.rs`), pure `analyze_sase_block` + PyO3 binding, `sase-core-revision.txt` ratchet, `sase bead work` `sase_block` compilation + runtime `bead_id` injection, and declarative `task_dispatch:` + `bead_id` on `research_swarm.md`.
2. **`bob-cli-foundation` (`xlarge`, no deps):** `bob-cli` — container-aware `markdown.rs` fence scanner, Zone 3 `SaseBlock` across anatomy/layout/tidy/move/split/merge with shared fixtures, `agents requests` `schema_version: 2` (`sase_block` + exact digests + bind preservation), `agent_tags.rs` signed-agent write guard, capture grammar rev 52 (`%sase:`, child ```` ```sase ````, `%sase!`, `@route+id`), and the explicitly requested `glossary:sase-block` strand.
3. **`sase-bob-bridge` (`large`, depends on `sase-core-dispatch`, `bob-cli-foundation`):** `sase-bob` — `BobClient` schema v2 support, optional `sase_block` field on `bob` beads, `analyze_sase_block` `+project` override & dynamic output-store resolution before `qualify_exposure`, `$(...)` policy, exact digest recheck at launch admission, and deprecated dual-read fallback for `#agent_plan`/`#agent_research`.
4. **`obsidian-surfaces` (`xlarge`, depends on `sase-bob-bridge`):** `bob-plugins` & `chezmoi` — dedicated `bob-sase` plugin (resident `sase lsp` peer, per-fence virtual docs, CM6 tokens/completion/diagnostics/hover, at-rest recipe card, mobile lexical fallback), violet `#agent` capsule mark (`--bob-anatomy-glyph-agent`) + Task Card updates in `bob-ledger-tools`, `sase`-fence Snipstop support in `bob-snippets`, `chezmoi` `forw` fix + `plugins.sync` entry for `bob-sase` + `bob plugins sync`.
5. **`mac-capture-sase` (`xlarge`, depends on `sase-bob-bridge`):** `bob-mac-capture` — `CaptureGrammarGate` rev 52, lazy resident `SaseLspClient.swift` over `bob` `SaseBlockPayload` spans, `⌘E`/`Tab` preload, `Shift+Enter` fence promotion, `BlockDiffCard` preview, `sase`-scope Snipstop guard/store updates, Mac latency benchmark, and exact-SHA macOS CI verification.
6. **`migrate-and-retire` (`large`, depends on `obsidian-surfaces`, `mac-capture-sase`):** gated dry-run-first vault migration of open `#agent_plan`/`#agent_research` tasks, hard teaching refusal in `bob-cli`, removal from `chezmoi` `bob/config.yml` `tags:`, Task Card Tags, `sase-bob`, and deletion of the legacy regex rewriter in `sase`'s `work_research.py`.

### Live-Code Deltas Incorporated

- Corrected `sase_macro_lsp/src/jinja.rs` (cited in report T8) to the actual path `crates/sase_macro_lsp/src/server/jinja.rs`.
- Added `task_dispatch` registration in `sase-core/crates/sase_core/src/editor/frontmatter.rs` so `validate_frontmatter` and `sase lsp` accept the new frontmatter key on `research_swarm.md`.
- Added required `chezmoi/home/dot_config/bob/config.yml` updates missed by the report: adding `bob-sase` to `plugins.sync` before `bob plugins sync` in Phase 4a, and removing `agent_plan`/`agent_research` from `tags:` in Phase 5.

### Embedded Plan Decisions (5)

1. **`fence_syntax`** (default: `bare`) — bare tab-indented ```` \t```sase ```` (with tolerant bullet read + tidy normalization) vs. canonical `\t- ```sase`.
2. **`snipstop_sase_scope`** (default: `keep_scoped`) — keep all 17 in `scopes.sase` + `--scope sase` with `#{project}` bound inside `sase` blocks vs. promote 12 non-`#{project}` triggers to global scope.
3. **`obsidian_block_fold`** (default: `inline_short`) — show 1–6 line blocks inline in a compact card and fold >6 lines vs. collapse all at-rest blocks to one summary bar.
4. **`command_substitution_policy`** (default: `gate_confirm`) — require explicit human launch-gate confirmation for `$(...)` vs. forbid `$(...)` outright at intake.
5. **`bob_cli_decision_records`** (default: `false`, memory carve-out) — whether to also author superseding `bob-cli` decision records for `decisions:task-block-anatomy` and `decisions:capture-tags-existing-tasks` during `bob-cli-foundation`, or defer them to `/sase_new_task` `memory` beads while authoring only the explicitly requested `glossary:sase-block` strand.
