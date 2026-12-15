#gh:gh_bbugyi200__dev %m:claude/claude-fable-5 You are the subtask-2 planner in the ^bob handoff chain (attempt 2, dev project).
Governing plan: plan:202612/bob_handoff_chain_dev.md - read it with sase artifact
read; also read the ^bob anchor block in ~/bob/sase.md. You run on
claude/claude-fable-5. Apply the governing plan's bind_bob behavior to yourself now.

Subtask 2: fix the issue that caused beads-* bead names instead of dev-* names, and
rename the old beads-* beads. State when the chain was planned (re-verify ALL of it):
the root cause is already fixed (sase commit 6fddea8e51,
plan:202612/bead_store_prefix_first_mint.md); the rename is already planned AND
reviewer-approved as plan:202612/dev_beads_lineage_rename.md (actstat_prefix = true),
whose coder 1ms.f0--code stopped cleanly at its precondition on 2026-12-15 because
beads-1/beads-2 were in flight; and - new since that approval - the beads-2 land
triage minted task beads beads-3..beads-f in the dev store, so the approved migration
set now contains open task beads and the "every root in the set is closed"
precondition may not become true for weeks.

Per the chain's settled subtask2_reuse decision, build on the approved plan: author
and propose an amendment/supersession that keeps its rename rule and surfaces but
fixes the migration-set/precondition contradiction (for example: rename closed epic
lineages plus open task beads that have no live agents or running work named after
them), rather than re-planning from scratch - unless your re-verification contradicts
the state above, in which case say so in your plan. Read with audited reads: both
plans above, beads-1, beads-2, and a sample of beads-3..beads-f. Honor the approved
plan's governing decisions (decisions:machine-link-writes-off-primary,
decisions:agents-sync-publish-only, decisions:gates-never-block,
decisions:host-owned-completion). If beads-1/beads-2 are still open, your plan must
say how its executor waits (an approval "Wait for bead=..." or /sase_monitor
sleep-recheck) - never by ending a turn to wait.

HARD REQUIREMENT - chain continuation, one subtask at a time: after the migration has
landed and been verified, your plan's final vehicle performs hop 3 per the chain's
settled p3_launch decision: start the subtask-3 epic planner by following the
governing plan's "Hop protocol" section exactly (pre-flight at turn start, token
plan3, model claude/claude-fable-5, reason "plan ^bob subtask 3 (next Bob->SASE
epic)", run_fallback = fallback), with a body that is the governing plan's "Prompt P3"
section copied verbatim. Copy the Hop protocol's commands into your plan so your
vehicle needs no other source. That hop must not happen before subtask 2 is verifiably
done. Implementation starts only after Bryan approves your plan through the
PlanApproval gate.