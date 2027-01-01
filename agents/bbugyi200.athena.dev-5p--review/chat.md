# Chat History - ace-run (dev-5p--review)

- **TIMESTAMP:** 2027-01-01 08:33:26 EST
- **MODEL:** claude/opus
- **AGENT:** dev-5p--review

**Plan:** /home/bryan/.sase/plans/202701/failed_epic_card_resumes.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202701/failed_epic_card_resumes.md`

> - **BEAD:** dev-5p
> # Plan: Bring a Failed card back when its epic goes on
> Sponsoring bead: `dev-5p`. This also fixes `dev-46`, the same bug filed on 2026-12-30.
> ## What went wrong
> Yes, `sase-2a0.1` is in progress. The card is out of date.
> | When (EST)       | What happened                                                                                                                   |
> | ---------------- | ------------------------------------------------------------------------------------------------------------------------------- |
> | 2026-12-31 17:51 | Phase `sase-2a0.1.1` stopped: its monitor ended, and the follow-up turn was not launched. The other phases were waiting for it. |
> | 2026-12-31 17:52 | Nothing in the epic was running, so the card said `Failed · phase failed`. That was true.                                       |
> | 2027-01-01 05:53 | The phase was started again. SASE reports it as `running`.                                                                      |

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
%macros_enabled:false
Review one implementation plan, improve it only where you are highly confident, and then propose it. Do not implement it.

The plan is the file `sase_plan_failed_epic_card_resumes.md` in the root of your current workspace. It is a validated tale plan for task bead dev-5p. It is git-ignored on purpose. Read it first, then the bead: `sase bead read dev-5p -r "Scope of the plan under review"`. Also read dev-46, the same bug filed earlier, which this plan closes too.

What Bryan asked for: find out why the Bob task card of sase-2a0 says its agent failed while its epic sase-2a0.1 is in progress, and plan the fix. The bead's instructions also say to explore the sase, bob-cli and sase-bob repos before deciding on a plan. That was done. Open any of them with your `/sase_repo` skill, for example `sase repo open sase-bob -r "Review the dev-5p plan"`, and use the path it prints. Do not change files in those repos.

Where to look in sase-bob:
- `src/bob_sase/harvest.py`: `_harvest_one`, `_follow_new_run`, `_follow_retried_member`, `_follow_new_worker`, `_map_plan`, `_map_planned_research`, `_write_plan_note`, `_notify_failed_card`, `child_plan`, `child_plan_agents`, `agents_to_follow`
- `src/bob_sase/takeover.py`, `src/bob_sase/task_swarm.py`, `src/bob_sase/rest.py`
- `src/bob_sase/ledger/store.py`: `take_over`, `resume_swarm`
- `tests/test_takeover.py`, `tests/test_task_swarm.py`, `tests/test_harvest.py`, `docs/dispatch.md`
In bob-cli, `validate_resume` in `src/native/agents/note.rs` has the guards for `--resume`.

What was checked:
- The live host reads sase-2a0.1.1 as `running` in a run that started after the failed one, while the ledger and the card say `failed`, `phase failed`.
- The bug reproduces on sase-bob main 660d4fd with the `tests/test_harvest.py` harness.
- A prototype of steps 1 to 3 passed new unit tests for a retry (also after 40 days), a second failure with a second alert, a queued retry, a question, four cases without proof, an old bob, a planning swarm, and research without a planner. The existing epic, swarm and takeover unit tests passed with it. The e2e suites and the full check were not run.
- The prototype is a scratch copy, if it still exists: /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws12-270101_080634/dev5p_repro.TJXd (`src/`, `tests/test_zz_repro.py`, `tests/test_zz_swarm.py`). It is a reference and not the deliverable.

Points that deserve a hard look:
- Is the proof in step 1 right? It accepts a working agent whose start differs from the failed run's start, or a set of agents that all wait with none failed.
- Can a card flip between Failed and Running or Queued without real news?
- Does the new alert key in step 3 break deduplication or another reader of that key?
- Does the plan miss a caller, a test or a doc that the changes touch?

How to work:
1. Check the plan against the code. Change only what you are highly confident is wrong, missing or clearly better. Leave style and matters of taste alone. Keep the tier `tale`, and keep it short and in plain words. Do not mention any workspace directory in the plan.
2. If you changed it, run `sase plan validate sase_plan_failed_epic_card_resumes.md` until it passes.
3. Use your `/sase_var` skill to set `grill_notes` to a JSON list of one-line strings. Each says what you changed and why. If you changed nothing, set it to an empty list. For example: `sase var set grill_notes --json --value '["Step 1: ... because ..."]'` or `sase var set grill_notes --json --value '[]'`.
4. Then propose the plan with your `/sase_plan` skill: `sase plan propose sase_plan_failed_epic_card_resumes.md`. Set `grill_notes` before you propose.
5. Do not close dev-5p or dev-46 and record no return. The agent that implements the approved plan does that. End your turn through `/sase_final`.
%macros_enabled:true

## Response

I’ll read the plan first, then use the SASE memory and repo skills to check both beads and trace the retry and alert paths. I’ll keep any edits to the plan and leave implementation to the next agent.

Both beads describe the same failure. The phase restarted while the task kept its assignee, so the existing takeover check missed it. I’ll check how later ticks distinguish fresh work from stale status and how they decide whether to alert again. I’ll use `/sase_plan`, `/sase_var`, and `/sase_final` for the proposal and handoff.

I found a way the card could flip back to Failed. The plan counts every open phase as proof of running work, but the next tick ignores Running on some of those phases. I’ll check the exact status rules and whether the same mismatch affects queued retries.

I confirmed that a failed parent launch can already have every child waiting. Those same waits on the next tick would falsely clear the failure. I also found that the alert tests share a helper for parent and land failures, so the plan needs to preserve exact key checks for both.

Bob already rejects a resume when a redo is pending. I’ll add that case, a crash after the card has saved the new start time, and a check that an old failure stays quiet when a sibling finishes. The ledger and host already expose the other checks the plan needs.

The revised medium tale passed validation with zero warnings. Only the ignored plan changed. I’ll save the reasons in `grill_notes`, verify them, then stage the proposal for approval.

Reviewed and revised `sase_plan_failed_epic_card_resumes.md`. **The proposal is staged for approval.**

The edits tighten retry detection, prevent false state changes, preserve alert deduplication, and expand regression coverage.

- Tier remains `tale`, size `medium`.
- Validation passed with zero warnings.
- Saved nine review notes in `grill_notes`.

No implementation changes were made or tests run. Both beads remain open, with no return recorded.
