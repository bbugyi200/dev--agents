# Chat History - ace-run (research.9e.cld)

- **TIMESTAMP:** 2026-12-14 23:09:19 EST
- **MODEL:** claude/opus
- **AGENT:** research.9e.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261214_225026.md`

## Prompt

%id(cld, clan=research.9e)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.9e.cdx`, `research.9e.grk`, `research.9e.mus`, `research.9e.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Can you help me understand the epics that are planned after beads-2 (soon to be renamed
to dev-2)? Make sure that everything is ready after beads-2 completes, so we are ready
to launch the next epic (make sure there are no gaps in the plan). This report will
serve as guidance for me (on what this epic is doing) and future agents (the agent that
plans the 2nd epic, for example, is likely to read this report. Make sure your report is
concise, easy to understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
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

Reading SASE bead conventions, then the beads-2 epic and its plan.

Reading the lead research report that defines the post-beads-2 epics.

Checking the actual code in sase, bob-cli, bob-sase, and bob-plugins to see what the next epic can rely on.

Checking which projects' bead stores are public vs private (this decides which Bob tasks epic 2 may route).

Drafting the two figures and checking that they render and fit.

Writing the report now.

Submitting the final commit declaration for the report and its figures.

The next epic isn't ready to launch yet, but no new research is needed. The gaps are decisions and bookkeeping, plus a few design questions the epic 2 plan has to settle. I wrote this up as a report with two diagrams and registered it as a durable snapshot.

**The epics after beads-2 (dev-2):**
- **Epic 2, the dispatch loop:** you type `#agent` on an open task. A bridge plugin on athena turns it into a task bead, swaps the tag for the agent link, and launches a worker named after that bead. Launches are capped at 12 a day.
- **Epic 3, enforcement:** a new `launch: auto` field on beads, a refused close when the agent returns no evidence, and an Agent Card for review. This needs new sase-core work.
- **Epic 4:** `#agent_plan` and `#agent_research` modes, a Delegate action, and an Agents dashboard.
- **Epic 5:** optional polish.

**Before epic 2 can launch (seven items, P1–P7; four are yours):**
- **P1:** none of epic 1's bob-cli work is on master yet. bob-cli is at 0.9.0, but bob-sase expects 0.10.0, and its test data was written before the real `bob agents` output existed.
- **P2 (you):** add one test to the live pilot: tag five real tasks and confirm `sase bob scan --dry-run` classifies all five correctly. Epic 1 only tests a fake vault.
- **P3 (you):** your vault's "Implement E2 of bob-sase epic chain!" task depends on the `bob_task_agent_delegation` design, which the lead report rejected. Meanwhile the report epic 1 is actually built on is marked "superseded by" it.
- **P4:** four bob-cli decision records were deferred out of epic 1. Epic 2's workers will need to cite them.
- **P5 (you), routing and privacy:**
  - Tasks in `dev.md` match two projects (`+dev` by name and `+tailnet` by alias), and beads-1 will make `dev--beads` public.
  - The body, cash, job and love bead stores are already private, so tasks there would qualify for agents. The design limits the first version to coding projects, so that needs an explicit allowlist.
- **P6 (you):** I found no general command for renaming bead IDs, so check that `dev-2` actually resolves after the rename.
- **P7:** two test-environment problems found during epic 1 will break `just check` for epic 3's sase work.

**Design questions the epic 2 plan must settle (13 in the report; the main ones):**
- **Duplicate agent notes:** the bridge claims the task before the agent starts. Under epic 1's rules, the worker's own bind would then create a second note. The fix is to have bind adopt the claimed note (diagram 2 shows this).
- **Bead creation:** the `bob` task type is marked as not agent-creatable, which also blocks the bridge's `sase bead create` calls. The bridge has to use the Python API, as the GitHub mirror does.
- **Launch status:** launch straight from `open`. Setting `ready` raises a TaskTriage gate that is only cleared on the next five-minute tick.
- **Reusing epic 1's `#bob` macro:** passing it as the launch feedback text should reuse the macro unchanged.

Epic 2 needs no sase or sase-core changes. Launching, unique bead identity, plugin task types and periodic jobs already exist. The report also lists checked prerequisites for epics 3 and 4. Notably, landing an epic does not close the task bead that spawned it, so `#agent_plan` needs a small sase change.

I didn't file any task beads; the gaps are recorded in the report for the lead researcher to act on. One of them is a planner slip: beads-2.2's title was cut to "Reserve the" because an unquoted `#` started a YAML comment.

Files are in the research checkout:
- `202612/bob_sase_epics_after_dev2__cld.md` (snapshot ref `file:explicit:d5b81b6e978bb6c5112e7c52`)
- `202612/bob_sase_epics_after_dev2__cld_assets/` (the two diagrams)
