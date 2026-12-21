# Chat History - ace-run (dev-1d--review)

- **TIMESTAMP:** 2026-12-21 13:38:42 EST
- **MODEL:** claude/opus
- **AGENT:** dev-1d--review

**Plan:** /home/bryan/.sase/plans/202612/task_link_agent_marks.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/task_link_agent_marks.md`

> # Plan: Agent marks on Bob task links
> Bob task bead `dev-1d` (Bob task `dev.md#^agent-task-link-icons`). Bryan wrote: _"Start
> showing some kind of robot head (or another appropriate icon) next to task links that
> have running sase agents associated with them! … This icon should also indicate the
> current status of the agent's work somehow (add another little icon if necessary). For
> example, I should be able to tell if the agent is running, waiting for me, or
> complete."_
> All implementation happens in two external repositories. This `+dev` repo only hosts the
> plan. **Never edit files under `~/bob/` directly.** The vault changes only through
> `bob plugins sync`.

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
You are reviewing, improving (only where you have high confidence), and then proposing an already-validated SASE epic plan for Bob task bead dev-1d.

THE PLAN FILE: `sase_plan_task_link_agent_marks.md` at the root of this workspace. Read it in full first. It is a valid `tier: epic` plan with three medium phases (`contract`, `live`, `reading`) and three reviewer decisions (`ledger_rows`, `click`, `palette`).

WHAT BRYAN ASKED FOR (bead dev-1d, a Bob vault task; read it with: sase bead read dev-1d -r "Need the task scope for plan review"): show a robot head (or another fitting icon) next to Bob task links whose task has a running SASE agent, and make the icon show the agent's status too (running, waiting for me, complete), with a second small icon if needed. He asked that the design be intuitive, reliable, and beautiful. The bead is in plan mode: propose the plan and stop at the PlanApproval/EpicApproval gate. Do NOT close or return dev-1d yourself; the plan's Landing section has the epic land agent do that.

THE DESIGN IN ONE PARAGRAPH: a display-only mark goes after each task link (prose links that already qualify for the task-link status ring, plus dedicated Pomodoro ledger Task Link rows). It is a monochrome stroke robot head with a notched state pip ("presence dot"). It appears only when the target is an open task line carrying an agent link whose agent note is in an Agents-Dash-active state. The pip comes from the existing agent chip tone (dot = running, dashed ring = checking, ring = queued or held, ? = needs you on an accent capsule, check = review, cross = failed). Clicking opens the existing Agent Card. Implementation lives in bob-plugins (bob-ledger-tools source fragments) plus small docs cross-links in bob-cli.

HOW TO REVIEW
1. Open the code with your /sase_repo skill, never by other means: `sase repo open gh:bobs-org/bob-plugins -r "<why>"` and `sase repo open bob-cli -r "<why>"`. Work read-only in those checkouts; make NO changes to either repo in this turn.
2. Before judging, read the bob-cli decisions roster as that project's memory requires: run `sase memory read roster:decisions -r "<why>"` from inside the opened bob-cli checkout.
3. Verify the plan's factual claims against the code. Start with the ones most likely to be wrong:
   - In bob-plugins plugins/bob-ledger-tools/src: the `side` values of every after-link Live Preview widget that can share the robot's offset (off-clock chip is side 4; check frees marks, keep-moving marks, and any others), so the robot is really closest to the link.
   - That the Tasks memo row's `originalMarkdown` (284a `taskLinkMarkFromMemo`) is the raw task line including agent links, and that the metadata cache's `cache.links` entries can identify agent links on the block's line, as the plan's resolver extension assumes.
   - The `taskLinkMarkSpans` and `taskLinkMarkDocContext` / `taskLinkMarkIsLedgerTaskLinkLine` behavior in 148, and that the ring tests project spans with `spanSummary`, so adding `end` is safe.
   - `agentChipModel` tones and tooltip strings in 142m, which the TP vectors quote (for example `bob-cli-k3 · running for 12m`), and the Agents Dash active and terminal sets in 244a.
   - `openAgentCard`, `armAgentChipCard`, and the Open agent card command in 271l and 142n, including whether manual binds open correctly.
   - The UTF-16 offsets in the TA vectors.
   - bob-cli docs: whether the link target `reference/plugins/agent-chips.md#task-link-agent-marks` is the right form for linking a mounted bob-plugins page from docs/task-link-marks.md and docs/agents.md (look at how docs/agents.md links agent-chips today and how `just docs-check` resolves mounted docs).
   - Fragment line counts and the 1000-line limit, the npm scripts named, and the e2e and preview script patterns cited.
4. Judge the design for intuitiveness, reliability, and beauty: placement, the state-to-pip mapping, constant box width, color policy, interaction, liveness and refresh triggers, and performance. Also judge the phase split and sizes and the decisions (each needs a default you would defend and a local difference).

EDITING RULES
- Edit the plan ONLY for improvements you have high confidence in: factual corrections, missing steps a phase agent would trip on, wrong offsets or strings, clearer acceptance criteria, or a clearly better design choice. Do not churn wording or restructure for taste. If you find nothing you are highly confident about, leave the file unchanged.
- Keep the plan self-contained, and never mention any workspace directory path in it. Keep the frontmatter rules: phase descriptions start with `<id>: `, at most five decisions, decision callouts match decision ids and keys.
- After any edit, run `sase plan validate sase_plan_task_link_agent_marks.md --explain`, fix every diagnostic, then rerun `sase plan validate sase_plan_task_link_agent_marks.md` until it exits 0.

THEN PROPOSE
- Run `sase plan propose sase_plan_task_link_agent_marks.md` in the foreground and wait for it to exit. If it reports Staged, finish your turn through your /sase_final skill (do not wait for the approval gate). If it does not report Staged, read the output and fix or retry.
- In your final reply, list each change you made to the plan and why (or say you made none), plus any lower-confidence concerns you chose not to apply, so Bryan can weigh them at approval.

## Response

I’ll read the full plan first, then use the SASE memory and repo skills to check it against the bead and both codebases. I’ll keep the checkouts read-only and use the SASE plan and final skills to stage the proposal for approval.

I found two constraints that affect the plan. The unblocked glyph already uses `side: 1`, ahead of frees, keep-moving, and off-clock. The ring scanner is also at 995 of 1,000 lines. I’ll check the other widgets and tests before specifying how to fit the mark in.

All six UTF-16 placement offsets checked out. I also ran the chip model against the tooltip examples. It shows Running when `observed_at` is absent, even on a dispatch note. The Dash also filters out manual binds, while the card command can open them. I’ll clarify both distinctions and keep manual binds in scope.

I confirmed the mounted docs link is correct. I also found three integration steps worth adding. Reading view has to recognize the robot as decoration, the editor CPU test has to register the new extension, and each version bump has to regenerate the docs inventory before tests run.

The review also turned up a cache-key issue. Two links can point to different tasks in the same note, so the lookup needs the block ID as well as the path. I’m adding a test for that case, along with checks for stale clicks after a rebind and a running mark that ages while the view is hidden.

I’ve kept the three medium phases and all three decision defaults. The alternate choices now say how they affect the tests and landing check, so choosing prose-only or dispatch-only won’t leave an acceptance test expecting the default behavior. I’ll validate the revised file next.

**The revised epic plan is staged for EpicApproval.** Validation passed with zero warnings. Both external repositories remain unchanged, and dev-1d remains open for the epic land agent.

### Changes made

- **Placement** — Specified `side: -1` so the robot precedes unblocked, frees, keep-moving, and off-clock widgets. Added an adjacent-link ordering test.
- **Agent eligibility** — Corrected the Dash comparison. Manual binds qualify for marks even though the Dash lists only dispatch delegations.
- **Status and tooltips** — Verified the exact chip strings, clarified missing `observed_at` behavior, and specified Dataview-safe tooltip sanitization.
- **Resolution** — Required block IDs in memoization keys, preserved raw task-line identity, and tightened metadata-cache fallback eligibility.
- **Interaction** — Preserved existing Agent Card actions, clarified manual-bind handling, and added keyboard focus and stale-rebind checks.
- **Liveness** — Added visibility-restoration and detached-section recovery to prevent stale running indicators.
- **Reading view** — Added the ledger decoration allowlist, insertion ordering, query retry, and listener-restoration requirements.
- **Performance and validation** — Specified the existing CPU budgets, extension coverage registration, fragment limits, inventory regeneration, mounted docs checks, and rollout verification.
- **Reviewer choices** — Made alternate decisions consistent with their tests and landing instructions.

All six original UTF-16 placement offsets and the mounted documentation link were correct.

### Recommendations for approval

I retained all three medium phases and their dependencies, with these defaults:

| Decision | Recommended default |
|---|---|
| Ledger rows | Show marks |
| Click | Every run, including manual binds |
| Palette | Quiet |

**Remaining judgment calls:** The smallest dashed and question-mark pips may need optical tuning at 100% zoom. I left that to the planned Chromium preview. I also retained the shared check shape for both review states, with warning tint and tooltip distinguishing thin review.

The real Obsidian rendering and cache behavior remain implementation-phase verification work.
