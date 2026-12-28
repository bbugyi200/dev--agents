# Chat History - ace-run (dev-37)

- **TIMESTAMP:** 2026-12-28 16:00:35 EST
- **MODEL:** claude/opus
- **AGENT:** dev-37

## Prompt

#gh:gh_bbugyi200__dev
%id(dev-37, bead=dev-37)
%m:@xlarge
Can you complete the work for task bead dev-37 by running the `sase bead read dev-37 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close dev-37 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `dev-37` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open dev-37` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read dev-37 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Make sure your report is concise, easy to understand, and contains great visuals. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete. %q(1.5x,w=0.3)

## Response

I'll read the context bead, the required memories and the relevant skills next.

I'll open the remaining repos in parallel and read the epic plan through the project that owns it.

Zero standing tasks are live today, so the answer has to separate what's shipped from what's designed. Next I'll gather evidence on how routines behave now.

The claim was wrong: nothing in the job launch path reads those global limits, so routines have no daily limit at all today. Now I'll compute the data for the chart.

Git confirms the six-day gap in file splits, so I'll chart that. I'm skipping the docs commit count because two earlier reports disagree on it and my count matches neither.

The TUI's own message ("edit its config to enable it") confirms that turning off a job today takes a config edit. zsh doesn't split the command variable, so I'm re-running the diagram render.

Two fixes are needed: a gridline runs through the chart's label, and the diagram is slightly too wide.

The chart is clean now. In the diagram, "Routine today" should come first on the left, so I'll reorder it and write the report.

Both figures read well. Writing the report now.

Every claim in the table matches the live state. I'll tighten one loose sentence, then register the report.

The report is registered. Next I'll put the answer on the Bob task, which also records this bead's return.

The biggest benefit of standing bugs is that SASE checks whether the work actually fixed the problem. Today a routine only knows that its agent finished.

Three more benefits build on that check, most important first:

1. **It stops and tells you.** Two misses set an item aside, and three in a row pause the standing bug. If an agent hasn't started after six hours, you get one notice.
2. **It keeps every attempt.** Today a job keeps only its last 10 finished runs, which can be under two hours of history.
3. **You can pause one project** with one command, instead of editing config.

**None of this is live yet.** There are no standing bugs, and 5 of the 13 steps in `sase-26h.1` are closed. The commands and TUI view exist, but the parts that start, check and stop runs are still being built.

- **Where it pays off:** new work such as keeping releases going. For file splits and docs alone, a longer job history and an alert for stuck agents would cost less.
- **A correction to two earlier reports:** your two global launch limits don't cover routines at all, so routines have no daily limit today. Standing bugs add one, 12 runs a day by default.
- **What I couldn't measure:** how often an agent finishes without fixing its problem, because nothing records that today.

**Worth doing now:** start `bob-cli-14e`. bob-cli's last 23 scheduled releases, since December 16, failed or were cancelled. An earlier report traced that to the Mac test this bug covers, and nobody has started it.

The answer is on your Bob task and `dev-37` is closed. The report has a before-and-after diagram, a comparison table and a chart of this month's six-day split outage. It's registered as `file:explicit:58e00cbd5e5781fa4d8eea91`, and SASE commits it to the research repo now that this turn is ending.

Report: `research:202612/standing_bug_benefits.md`
