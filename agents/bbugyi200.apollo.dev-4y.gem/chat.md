# Chat History - ace-run (dev-4y.gem)

- **TIMESTAMP:** 2026-12-31 13:31:08 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-4y.gem

## Prompt

#gh:gh_bbugyi200__dev
%id(gem, clan=dev-4y)
%m:agy/gemini-4-neon-xhigh 

You are researcher gem in a 4-researcher swarm.
The other researchers, `dev-4y.cdx`, `dev-4y.cld`, `dev-4y.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

Leave figure creation and polish to the lead. If your research already produced a
useful image, save it beside your draft with a name starting with the full draft stem
(including the researcher suffix) and embed it with a relative link.

I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Can you do some research with the goal of helping me decide the best way to implement this? Also, critique this plan in general. Is this a good idea? Would you take a different approach? Make any adjustments to the requirements that you think are justified but clearly call these out. End your analysis with a recommended solution.

Task brief from bead dev-4y (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
Start adding the total number of sase commits, approved plans, and bob beads opened/closed to every daily file the next day!
Task: sase_bob.md#^custom-daily-stats · in sase_bob ‹ dev ‹ life
Created: 2026-12-31

Requirements:
1. [ ] This should be supported in an abstract way that allows users to configure which fields (if any) get pulled every day.
2. [ ] These fields should be required to have numeric values so they can be aggregated and displayed across my period notes.

Notes:
- We should be able to get the sase commits and approved plans by running the `sase stats project -r YYYY-MM-DD -j` command for yesterday. Run this command on my athena machine so commits are collected for all projects.
- I was thinking we could implement the daily job that does this using either the `bob tick` command or the `bob nightly` command?
- These fields should be displayed prominently somewhere in the daily file and in period notes. Think hard about how to make these fields stand out.
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

Follow this bead's Instructions section too (`task_type_fields.agent_instructions`). Bryan wrote them for every task under the notes they name. If two conflict, the later one wins, and the task and any Feedback win over both. They never relax the rules below. If you write a plan, include what its workers need.

Research mode delivery (planning swarm):
- The planner (.plan) owns this bead: it alone keeps, returns, or closes it, and its approved plan delivers the task.
- The lead (.final) registers its report. The linker (.linker), when it runs, publishes and registers the canonical report. Neither records a return on this bead or closes it.
Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.
- No plan: when the report recommends not building, record a done return that cites the report's registered `file:explicit:<id>` ref and its `research:` label, then close this bead. Keep it open when handing off a question.
- Missing or ambiguous report: record no done return and leave this bead open.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.
````

Instructions from bead dev-4y, to follow (fenced only so macro-like text stays literal):

````text
From sase_bob:
- Make sure you explore the sase, bob-cli, and sase-bob repos before deciding on your plan.
````

 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

Research complete and registered as a durable SASE artifact.

- **Report:** [custom_daily_stats__gem.md](file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/research/202612/custom_daily_stats__gem.md)
- **Registered artifact:** `file:explicit:bdf09aff497b37cc77cca279` (`research:202612/custom_daily_stats__gem.md`)

### Key Findings & Recommended Architecture

1. **Verdict: Build — leveraging what `bob-cli` already has.**
   - `bob-cli` already implements `stats.metrics.<id>` with `kind: field` reading top-level YAML frontmatter from daily notes, computing 7-day rolling medians / `typical` day comparisons, and rendering charts in `bob stats` and `dash_stats.md`.
   - `vault_block_merge` already merges YAML frontmatter per top-level property key (`Kind::Property(key)`), so `athena`-written stat keys merge cleanly with Mac edits to `reflection`/`intentions`/body.
2. **Scheduler: `bob nightly` on `athena` (not `bob tick`).**
   - `bob-nightly` already runs unattended on `athena` at 03:30 `America/New_York` (where all SASE projects live, with 3.5h post-midnight settle time, `bob_sync.lock`, scoped commits, and pre/post `vault-sync`), while `bob-tick` runs every 5m on the sleeping MacBook (`hypnos`).
   - Implement a standalone **`bob stats pull`** command (supporting `-d DATE|START..END` backfill, `-n/--dry-run`, `-F/--force`, and `stats.pull.writer: athena`) and register it as a `bob nightly` step with a 7-day catch-up lookback (`lookback_days: 7`) for missed nights or late-created daily notes.
3. **Data Producers (`sase-core` + `sase`; zero changes to `sase-bob`):**
   - **Commits & Approved Plans:** Extend `sase stats project` with `--facets output` (skipping SLOC `code` and `runs` index overhead) and include `--plans` sidecars in `refresh_project_repos()` (currently only `code_repos` are refreshed). Guard writes against `sase stats project`'s exit-0 offline behavior using `require:` checks on `freshness.status`.
   - **Bob Beads Opened/Closed:** Neither `sase-bob`'s machine-local SQLite ledger (misses `apollo` dispatches) nor `bob agents list` (tracks Agent Note run lifecycles, not bead creation/closure) is accurate. Upgrade **`sase bead stats`** in `sase-core`/`sase` with `-a/--all-projects`, `-r/--range`, `-T/--task-type bob`, `-j`, and `--beads` sidecar freshness checking.
4. **Abstract 3-Layer Config & Visual Design (`bob-cli` + `bob-plugins`):**
   - Separate **`stats.pull.collectors`** (1 command → N numeric fields via dotted JSON paths + `require:` freshness guards), **`stats.metrics`** (`kind: field` + `aggregate: sum|mean|median`, `group`, `short_label`, `unit: signed` support), and **`stats.strip_metrics`**. Mark pulled keys `Role::Derived` in `bob props` to comply with `decisions:card-editors-cover-authored-type-fields`.
   - Keep the 6 core human-attention facts untouched and mount a visually distinct **Custom Stats Band** immediately beneath them on both Day Strips and Period Strips (subtle tinted capsule with accent left rail, group kicker, metric-hue tabular numerals, `typical` lines, **inline 16px SVG mini-sparklines** on period notes, click-to-pin drilldown into `dash_stats.md`, and a quiet single-line `pulls overnight` whisper on today's note so no `⚠ missing` warnings flash during the workday). Also surface `custom_facts` in `bob periods brief`.

### Three Decisions to Confirm Before Planning
1. **`bob_beads_closed` semantics:** Count all closed Bob beads (`totals.closed`, matching net open-queue delta) or only completed (`totals.closed_done`, excluding canceled like Bob's `Done`)?
2. **Today's daily note (before overnight pull):** Show the quiet single-line overnight whisper (`┃ SASE · pulls overnight · typical …`) or hide the custom band completely until populated?
3. **Storage confirmation:** Confirm top-level daily-note YAML frontmatter (recommended—matches the prompt, `kind: field`, and Dataview) vs. an append-only `.bob/stats/` JSONL journal (captures no-daily-note days with zero `.md` writes).
