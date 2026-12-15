# Chat History - ace-run (beads-2.1)

- **TIMESTAMP:** 2026-12-14 22:46:22 EST
- **MODEL:** claude/opus
- **AGENT:** beads-2.1

## Prompt

#gh:gh_bbugyi200__dev
%id(beads-2.1, bead=beads-2.1)
%clan(beads-2, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@small
%auto
Can you complete the work for bead beads-2.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `beads-2.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open beads-2.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read beads-2.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read beads-2.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close beads-2.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols beads-2.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note beads-2.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Opening the sase repo to fix the external-ref scheme guard.

Reading the callers and existing tests before making the fix.

Still surveying existing tests so the new regression tests follow their patterns.

Checking the repo's line-count limits so I know where new tests can go.

Now writing the fix in `bug_links.py`.

Now the regression tests. First, the normalizer itself:

Normalizer tests fail without the fix and pass with it. Now the four caller tests — mirror identity index first, then the three TUI callers.

Every new caller test fails on the old code and passes with the fix. Formatting, then running `just check`.

Lint gates all passed; the check stopped at an environment-only validation step (an unrelated project's sidecar setup). Running the remaining scoped-test and plan stages directly.

All 13 failures reproduce identically on the clean base, so they come from this checkout's stale `sase_core_rs` wheel. Checking whether a bead already tracks that before recording follow-ups:

No existing beads track either issue. Checking epic symbols, then recording follow-ups and closing.

I finished beads-2.1 and closed it. All the fix and test work is in the sase repo, and the commit will be made after this turn ends.

**The fix** (`src/sase/bug_links.py`): `normalize_external_ref` now only parses `http`/`https` values as bug URLs. Any other scheme (`bob:`, `file:`, `mailto:`, or something like `sase:42`) now gives `""`. Before, `bob:bob.md#^alt-f` became `bug:<project>#bob.md`, so every task in one Bob note looked like the same mirrored bug. GitHub issue and PR URLs, `bug:sase#42`, `owner/repo#n`, `#n` and bare numbers give the same results as before.

**One change the plan didn't list:** in `_artifacts_beads_issue_mutations.py`, attaching or creating a GitHub issue from the TUI now fills a bead's `external_ref` only when it's empty. With the fix alone, attaching an issue would have overwritten a bead's `bob:` link with the bug ref. A `bob:req:…` link was already being overwritten today. Now the bug is only added to the bead's refs.

**Tests:** I added regression tests for the four values the plan names, plus one test per caller: the mirror's identity index, the TUI link builder, the `has:bug` filter, and the attach action. Every new caller test fails without the fix and passes with it.

**Checks:**
- All formatting and lint gates in `sase tool run check` passed, including ruff, mypy and symvision.
- The `sase validate` step failed and stopped the run. It wants to create a storage repo for this dev project, which has nothing to do with the code.
- I ran the remaining steps myself. Committed plans passed. The scoped tests gave 2,712 passed and 13 failed.
- The same 13 tests fail on the unchanged code too. This checkout's installed Rust core (`sase_core_rs`) is older than the code that calls it.

I logged both check problems as `PROPOSED FOLLOW-UP:` notes on the bead for the land agent; no existing bead tracks either. The bead had no leftover epic-symbol entries.
