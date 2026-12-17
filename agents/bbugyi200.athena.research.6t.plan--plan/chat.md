# Chat History - ace-run (research.6t.plan--plan)

- **TIMESTAMP:** 2026-12-14 22:17:37 EST
- **MODEL:** claude/opus
- **AGENT:** research.6t.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261214_211358.md`

**Plan:** /home/bryan/.sase/plans/202612/bob_sase_agent_identity.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/bob_sase_agent_identity.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md | Lead research report whose recommended solution, requirement adjustments, and phasing (phases 0-1: ground + identity) this epic implements. |
> <!-- sase:links:end -->
> # Bob → SASE agent loop, epic 1: named agents on Bob tasks
> ## Context
> This plan implements the lead research report
> `research:202612/bob_sase_agent_loop/bob_sase_agent_loop__final.md`. Its verdict is

*See full plan file for details.*

## Prompt

%id(plan, clan=research.6t) %m:@xlarge
%wait:research.6t.final %q(1.5x)
#gh:gh_bbugyi200__dev 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.6t.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I have been seriously considering creatinga one or more new repos (bobs-org/bob-sase?)
to integrate my bob-cli project's Obsidian tasks with sase, so it easier / automatic for
me to launch agents for simpler tasks.

- The idea would be that certain types of tasks (tasks with a `#sase` tag?) result in a
  new task bead being created (using existing bug mirroring infrastructure?) which, in
  turn, triggers a sase agent to auto-launch (I think we'll need to figure out how to
  make this work generically too--i.e. how to update/create a task bead that triggers an
  auto-launch of a sase agent).
- It should be immediately clear from looking at the bob task which sase agent picked up
  the work when this happens.
- We should then require that agents store some kind of evidence to that bead which
  triggers a link / rendering of that evidence to be added to the corresponding Obsidian
  task.
- Think hard about what should and should not be implemented, but be ambitious about
  scope where you deem additional functionality would be genuinely useful (I use both
  bob and sase heavily).
- I've already run two research swarms with a near identical prompt. Review the
  bob_sase_delegation_design.md file in the sase project's research sidecar repo and the
  bob_task_agent_delegation.md file in the bob-cli project's research sidecar repo for
  context and inspiration. The plans associated with those swarms were rejected (or will
  be). This research swarm is expected to do a better job than both of them.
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

Confirmed the `external_ref` normalizer behaves as the report says. Now checking sase-core's bead store, the launch path, and the bob-cli and bob-plugins surfaces.

Spawning three read-only explorers in parallel to check the report's claims in sase/sase-core, bob-cli, and bob-plugins, while I look at the epic plan schema.

I've confirmed the macro pre/post-step mechanism that will replace the report's `%bob:` directive. Next I'm checking memory rules before I write the plan.

Reading bob-cli's governing decision records, since that repo requires plans to cite them. Then I'll draft the plan.

The plan is valid. Proposing it now.

I've proposed the first of several epics the report recommends; it is waiting for your approval. It covers the report's phases 0–1: every agent you hand a Bob task to gets named on that task's own line. It does not include auto-launch from `#agent` tags. That comes in the next epic, built on this one's pieces once they're proven.

The report says build, and I adopted its requirement changes as-is: `#agent` instead of `#sase`, one new repo `bobs-org/bob-sase`, an agent link on the task line, and only you mark tasks done. I read it through its file snapshot because its `research:` label didn't resolve from this project. Nothing has been built or tested yet.

**What you'd get:** add `#bob(bob:gkeep-images)` to any launch prompt (a TUI launch, `sase run`, or a research swarm). The task line then gains `[[agents/2026/<name>|🤖 <name>]]` and a stamped "picked up" Work Log entry. A note for that agent records its state and its final report. In Obsidian, a chip after the link shows `● 12m` while it runs, then `✓ review · …`.

**Where the code contradicts the report** (the plan follows the code):
- **No `%bob:` directive.** The set of `%` directives is closed, so a plugin can't add one. Plugins can add `#` macros, and a macro can run steps before and after the agent, which do the binding instead. No SASE core change is needed.
- **Agents can't currently be stopped from adding the tag.** Today Bob only signs what agents write; it never refuses anything. Refusing `#agent` tags from agents is new bob-cli work.
- **No guarded task write or lane-setting command exists.** Both are new. The automatic raise to `[/]` only ever moves a task up, which bob-cli's existing lane rule allows.
- **The `external_ref` fix is Python-only.** sase-core has no normalizer of its own.
- **Bob's derived task titles would show the link text** ("🤖 <name>"). The binding phase strips it.
- **The Obsidian pieces need new code.** The mail badge being copied also runs `bob`, so the chip copies only the part that reads note metadata. Hiding the 🤖 emoji on the task line is new code, and the Mail Close Card is a confirmation dialog, so the report's Agent Card will be new UI.
- **Routing to SASE projects moves to the new plugin**, so bob-cli stays free of SASE knowledge.

**Phases (10):**
1. Fix `bob:` refs being mistaken for GitHub bugs (sase).
2. Reserve the `#agent` tag family, refuse it from agents, and add `%a` (bob-cli).
3. A read-only `bob agents requests` JSON command (bob-cli).
4. The agent note type (bob-cli).
5. `bob agents bind`, which writes the link in one guarded edit (bob-cli).
6. Create the `bob-sase` repo and its basic commands.
7. The `#bob(...)` macro.
8. `sase bob bind`, `refresh`, and `scan --dry-run`.
9. The Obsidian chip (bob-plugins).
10. Install on all three machines, update the dev README, and test on a scratch vault.

No phase writes your live vault. Phase 10 ends with a short checklist for trying it for real.

**Decisions for you at approval** (all default yes):
- Make `bobs-org/bob-sase` a public repo.
- Ask each bound agent to end with a short structured report (outcome, summary, how to verify, evidence) that shows up on its note.
- Have binding raise the task to `[/]`.
- Ship `%a` in this epic. It costs one capture-grammar version bump.

**Not doing:** writing bob-cli's decision records, which the report suggested. They live in bob-cli's SASE memory, which you didn't ask to change, and the plan can't reference that memory from this project. Workers will log them as proposed follow-ups instead.

The plan lists the later epics: auto-launch from `#agent`, required evidence plus the Agent Card, `#agent_plan`/`#agent_research`, and extra polish.
