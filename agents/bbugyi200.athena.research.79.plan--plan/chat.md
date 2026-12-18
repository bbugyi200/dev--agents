# Chat History - ace-run (research.79.plan--plan)

- **TIMESTAMP:** 2026-12-18 09:44:57 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.79.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261218_090118.md`

**Plan:** /home/bryan/.sase/plans/202612/snipstop_migration_umbrella.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/snipstop_migration_umbrella.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md][1] | Consolidated research report recommending this two-track +dev umbrella epic, three parallel xlarge child epics, and additive multi-host chezmoi cutover. |
> [1]: https://github.com/bbugyi200/dev--research/blob/HEAD/202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md
> <!-- sase:links:end -->
> # Complete the Snipstop Migration Across SASE, Bob Mac Capture, and Neovim
> `dev-p` is shipping `bbugyi200/snipstop` v0.1.0—the standalone Rust snippet engine and
> CLI. This `+dev` umbrella epic completes the entire migration across every consumer

*See full plan file for details.*

## Prompt

%id(plan, clan=research.79) %m:@xlarge
%wait:research.79.final %q(1.5x)
#gh:gh_bbugyi200__dev 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.79.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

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

Staged the `+dev` umbrella epic plan [sase_plan_snipstop_migration_umbrella.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/sase_plan_snipstop_migration_umbrella.md) (`sase plan validate` passed with 0 warnings; `sase plan propose` staged the `EpicApproval` handoff, `staged_ref: 345cab23-8b27-41c4-8b1d-211bc823adac`).

### Summary of the Proposed Umbrella Epic

Derived from `research:202612/snipstop_migration_umbrella/snipstop_migration_umbrella__final.md` (audited read via snapshot `file:explicit:2304522beb0cd42f06dc0e57`) and structured on `sase-1yx`'s Build Track vs. Live Track split:

- **Foundation (1 phase):**
  1. `contract` (`medium`, `expect_commit: false`) — waits for running `dev-p` via `/sase_monitor`, verifies or patches the verified post-`dev-p.3` gaps at `snipstop 2818e27` (`session.rs:126` out-of-order `$2 / $1` exit coalescing and missing interactive UTF-16 session + ZWJ vectors in `fixtures/golden_vectors.json`), dry-runs live corpus parity (`261` SASE / `209` Capture spellings), and freezes `CONTRACT MANIFEST`.
- **Build Track — unattended, inert (4 phases: 3 parallel `xlarge` child epics + 1 `medium` docs phase):**
  - `sase-cutover` (`xlarge`) across `sase-core`, `sase`, and `sase-nvim` **∥** `capture-integration` (`xlarge`) in `bob-mac-capture` **∥** `neovim-cutover` (`xlarge`) upgrading `snipstop`'s VS Code exporter (`--vscode-scope`, `--exclude`, default suffix omission, single-visit repeated `$N`, atomic `--output`) plus a scratch-verified `chezmoi` `git format-patch` artifact (`file:explicit:<id>`) **→** `public-links` (`medium`) publishing a sanitized synthetic public research edition and reciprocal links across `dev--research`, `snipstop`, and `dev`.
- **Live Track — four cumulative `/sase_gate` phases (`expect_commit: false`, indefinite timeout):**
  - `rollout-seed` (`small`) installs `snipstop` and seeds additive `snippets.yml` (`sase.yml` untouched) **→** `rollout-sase` (`medium`) reconciles any post-seed `sase.yml` edits by digest, upgrades SASE across hosts, and retires `ace.snippets` (respecting `mac_offline_policy`) **∥** `rollout-capture` (`small`) preflights signing and installs/benchmarks `Bob Mac Capture.app` on Mac **→** `rollout-finish` (`medium`) refreshes `snipstop`, applies the verified `chezmoi` patch (LuaSnip `load_standalone`, `_snip_utils.lua` prune keeping `cb`/`cbb` visual wrap and `--`, and removing all five 189-byte `chezmoi/home/dot_config/sase/*.md` shims outside `sase/memory/`), sweeps any deferred Mac items, and executes the cross-host lifecycle acceptance proof.
- **Land agent (`@xlarge`, automatic for 9 phases):** triages `PROPOSED FOLLOW-UP:` notes via `/sase_new_task`, publishes and registers `202612/snipstop_migration_closing_report.md` in `dev--research`, and closes the umbrella epic.

### Plan Decisions Embedded (3 total, 0 memory decisions)

1. **`child_plans`** (`default: auto`): `auto` (inert child epics start immediately; focus review on the four live gates) vs. `review` (each `xlarge` planner narrows its session to `%auto:tale` before proposing so its child epic pauses at `EpicApproval`).
2. **`sase_core_dep`** (`default: auto_git_or_crates`): use crates.io `"0.1"` when published or pin public HTTPS git rev at the contract SHA vs. `crates_io_only`.
3. **`mac_offline_policy`** (`default: keep_fallback`): keep `ace.snippets` in `sase.yml` if Mac is asleep until swept in `rollout-finish` vs. `retire_now`.

### Live-Code Verification Adjustment

- **Fixed `child_plans = review` vs. the research report:** Live SASE code (`sase/src/sase/bead/work_prompt.py:172`) resolves `autonomy.roles.epic_phase` once at umbrella launch and bakes `%auto` into every phase segment upfront, so mutating `autonomy.roles.epic_phase` in `contract` would not pause already-launched `xlarge` phase workers. The plan instead uses `sase`'s native session narrowing (`sase pipe` with `%auto:tale`, verified in `run_agent_successor_inprocess.py:117`, `autonomy/record.py:369`, and `plan_propose_handler.py:281-286`) so `review` pauses child proposals natively at `EpicApproval` with zero config edits.

`sase final context -f json` confirmed `submission_required: false` and `unscanned_writes: []`, so no final declaration was needed.
