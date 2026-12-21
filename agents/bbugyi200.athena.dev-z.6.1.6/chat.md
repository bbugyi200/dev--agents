# Chat History - ace-run (dev-z.6.1.6)

- **TIMESTAMP:** 2026-12-21 10:25:34 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** dev-z.6.1.6

## Prompt

%auto
#gh:gh_bbugyi200__dev
%id(6, clan=dev-z.6.1, bead=dev-z.6.1.6)
%model:@medium
%w(dev-z.6.1.3, for_epic=false)
%w(bead=dev-z.6.1.3)
Can you complete the work for bead dev-z.6.1.6? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `dev-z.6.1.6` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open dev-z.6.1.6` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read dev-z.6.1.6 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read dev-z.6.1.6 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close dev-z.6.1.6 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols dev-z.6.1.6`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note dev-z.6.1.6 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done. Phase dev-z.6.1.6 is complete and closed.

I removed SASE's legacy research prompt rewriter: `work_research.py` is gone, with `ResearchPromptPlan` and `safe_clan_summary_text` moved to `work_types.py` and imports updated in `work.py`, `work_sase_block.py`, and `work_sase_swarm.py`. Task work now routes only through the declared `task_dispatch` compiler, and stored `mode=research` beads without a `sase_block` recipe fail before claim or launch with recovery guidance. I deleted the legacy test file and updated the block CLI test to assert the refusal with no mutation.

Verification: focused suites passed (107 + 67 tests), real-plugin tests skip cleanly, and ruff/mypy are clean. The full `sase tool run check` still fails on pre-existing symvision errors for external sase-bob symbols in untouched files, which I recorded as a proposed follow-up.
