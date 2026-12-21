# Chat History - ace-run (dev-1f.3)

- **TIMESTAMP:** 2026-12-21 16:35:02 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** dev-1f.3

## Prompt

%auto
#gh:gh_bbugyi200__dev
%id(3, clan=dev-1f, bead=dev-1f.3)
%model:@medium
%w(dev-1f.1,dev-1f.2, for_epic=false)
%w(bead=dev-1f.1)
%w(bead=dev-1f.2)
Can you complete the work for bead dev-1f.3? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `dev-1f.3` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open dev-1f.3` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read dev-1f.3 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read dev-1f.3 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close dev-1f.3 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols dev-1f.3`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note dev-1f.3 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done — bead `dev-1f.3` is closed.

The harvest-links phase is implemented in sase-bob. Every evidence write now resolves through `sase artifact resolve` in the run's own project key and sends `{text, link}` objects to bob: dispatch harvest (via `destination.key`, resolved before `dispatch_update`), the `#bob` macro post-step (via the launch `project_file` stem), `sase bob bind` (via `SaseAgent.project`), and `refresh` plus harvest's bind refresh (via the `agent_meta.json` project). Anything unverifiable stays today's plain strings — resolver errors, timeouts, old sase, and old bob all fail open — and an `evidence_invalid` refusal from bob retries once with plain strings, then the rest of the process stays plain. Harvest spends at most 30s per pass on resolving, and `evidence_links.enabled: false` kills it everywhere.

Also shipped: the `SaseClient.resolve_evidence` client, the `evidence_links` config block (defaults, schema, packaged yml), docs in `bob-contracts.md` and `commands.md`, and 29 new tests at 100% module coverage. Two existing tests were updated for the intended new contract (refresh now makes resolve calls; defaults summary gains the new block).

Verification: ruff and format are clean, mypy shows only the 3 pre-existing environment errors (identical on the clean tree), and all touched-area tests pass. The full suite reports 1664 passed / 18 failed, and I confirmed each of those 18 fails identically without my changes (sase-master drift in research paths, plus a stale sibling checkout behind the schema-compose contract test) — so this phase adds no regressions. `just check` stays red on those pre-existing items, which belong to their own owners, not this bead.

Declaration accepted — commit staged for `external:sase-bob`, bead left as-is.
