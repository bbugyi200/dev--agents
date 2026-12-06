# Chat History - ace-run (research.80.final)

- **TIMESTAMP:** 2026-12-06 07:01:03 EST
- **MODEL:** claude/claude-fable-5
- **AGENT:** research.80.final
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261206_063718.md`

## Prompt

%clan(research.80, tribe=research, summary=[[[bold]RESEARCH PROMPT:[/bold] I want to learn how "release trains" and "merge queues" work along with best practices
for building them, using them, and keeping them working. Can you do some research with
the goal of helping me find some great new articles to read (papers can be included if
they are not too technical and are very useful--set an even higher bar than you do for
articles)?

End your analysis with a ranked list of articles that you think I should consider
reading.]]) %id:research.80.final %m:claude-fable-5
%wait:research.80.cdx %wait:research.80.cld %wait:research.80.grk %wait:research.80.mus %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are the lead researcher: 4 independent researchers have reported on the request
below, and you will add your own research and merge every perspective into one
consolidated report.

SASE derives your plan's links from the artifacts you read this turn; use
`sase artifact read` for context you actually used.

Research request:

I want to learn how "release trains" and "merge queues" work along with best practices
for building them, using them, and keeping them working. Can you do some research with
the goal of helping me find some great new articles to read (papers can be included if
they are not too technical and are very useful--set an even higher bar than you do for
articles)?

End your analysis with a ranked list of articles that you think I should consider
reading.

When you author or carry over Mermaid diagrams, load `/mermaid_diagrams` before
drafting, even when no image or diagrams companion runs. The skill has the shared
figure-selection, styling, and PDF-render review rules. If the provider skill is not
deployed, verify the edited plugin's guide with `sase macro show skill/mermaid_diagrams --format raw` (or
`sase macro show /mermaid_diagrams --format raw`) and use the form this host supports.
This guidance does not enable a companion diagrams agent.

The researchers' registered reports:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

Month directory (create it if missing):

First run `sase repo open research -r "Write the swarm research reports"` and use
the path it prints as `<research checkout>`. The month directory is
`<research checkout>/202612`; create it if missing.

Steps:

1. From the registered reports above, identify exactly one report per expected suffix
   in cdx, cld, grk, mus, belonging to this
   dispatch's `research.80.cdx`, `research.80.cld`, `research.80.grk`, `research.80.mus` dependencies, matching by `wait_name` and the canonical research
   label's existing `__<suffix>.md` suffix. Never reassign suffixes from list order.
   Read each report through its canonical research reference (or the `ref` field's
   `file:<id>` reference if the original has
   moved) using `sase artifact read`. Do not read predecessor chat transcripts. If the
   records above do not identify exactly one report per expected suffix, stop and report
   the missing or ambiguous input instead of guessing.
2. Research the request yourself, prioritizing gaps, weak evidence, and disagreements
   between the reports.
3. Pick a descriptive stem `<name>` that collides with nothing in the month directory
   (do NOT end the name with `_consolidated` or `_<YYYYmmdd>` or anything similar unless
   it relates to the research topic), create `<month-dir>/<name>/`, and move each report
   inside it as `<name>__<suffix>.md`, preserving its existing suffix. Each report's
   `source_path` is provenance for where it lives in your own opened research checkout;
   resolve its canonical repo-relative path there before moving it. Never modify the
   other agents' checkouts or the stored snapshot recorded at `ref` — only the copy in
   your own checkout moves. Preserve every file and never overwrite: on any collision,
   pick a different stem first.
4. Write the consolidated report to `<name>/<name>__final.md`: merge the strongest findings
   from every report above and your own research, resolve conflicts, cut duplication,
   and add missing critical context without unnecessary length.

   Do not create `<name>/<name>.md`, not even as a placeholder, because the linker
   agent `research.80.linker` publishes it from your report.

5. After the write succeeds, register the consolidated report as a durable snapshot so
   the linker agent, `research.80.linker`, can find it:

   sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

   Use the consolidated report's actual absolute path and its path relative to the
   research repo root, for example `research:202609/<name>/<name>__final.md`. Register
   only the consolidated report, and do not pass `--move`. If registration fails,
   report that failure; do not report the task as fully complete.

Final layout:

```text
<month-dir>/<name>/
├── <name>__cdx.md
├── <name>__cld.md
├── <name>__grk.md
├── <name>__mus.md
└── <name>__final.md
```

## Response

I'll start by opening the research repo and reading the four researchers' reports.

Now I'll read the four researchers' reports through their canonical artifact references.

Two reports were saved to files due to size — reading those now.

All four reports are read. Before merging, I'll verify the uniquely-sourced, highly-ranked articles (several top picks appear in only one report) and check the month directory layout.

Three of four verified (Tian Pan, ResortPass, Spotify Part 2 all exist). The theopnv.com explainer didn't surface — I'll check it directly, plus the remaining uniquely-sourced items.

All reports are in place. Now I'll write the consolidated report, merging the four perspectives with my verification findings.

Now registering the consolidated report as a durable artifact for the linker agent.

The report is registered. Now I'll submit the final declaration before ending the turn.

The context requires one commit declaration for the research repo. Submitting it now.

The consolidated report is written, registered, and declared for commit. Here's a summary of what I did and found.

**What happened:** I read all four researcher reports (cdx, cld, grk, mus), ran my own verification pass focused on their disagreements and uniquely-sourced picks, then merged everything into `202612/release_trains_merge_queues_reading_guide/release_trains_merge_queues_reading_guide__final.md` in the research repo. The four source reports (and grk's two rendered figures, moved alongside so their relative links keep working) now live in that same folder. The final report is registered as artifact `file:explicit:1ac390bd6941444ad7cdb5e9` for the linker agent.

**Key verification findings from my own research:**
- Every uniquely-sourced top pick checks out: the ResortPass daily-train post, Tian Pan's bottleneck piece, Spotify Part 2, the cubic.dev setup guide, Mergify's 2026 dataset report, the arXiv agent-PR preprint, and the Conf42 talk all exist as described.
- One correction: the grk report attributed the excellent theopnv.com merge-queue series to "Théophile Onfroy" — I fetched both posts and the author is actually **Théo Penavaire**. The articles themselves fully match grk's description; they're just poorly indexed by search engines.
- The apparent Thoughtworks contradiction was two different Radar entries (release-train *technique* on Hold in 2019 vs. GitHub merge-queue *tool* at Assess in 2023), and Mergify's report has been updated since grk read it (now 200k merges across 477 teams).
- All ~100 candidates were checked against your Bob library by the researchers with zero hits, and my final list adds no new candidates beyond theirs.

**The consolidated ranked list (top tier — the full report has 16 ranked entries plus a manuals sidebar and deep cuts):**

1. **GitHub — How GitHub uses merge queue to ship hundreds of changes every day** (2024) — the one article that covers both concepts, from a team that retired human-conducted trains for a queue; three of four researchers ranked it.
2. **Shopify — Successfully Merging the Work of 1000+ Developers** (2019) — still the best build-and-operate queue write-up, including the flake-tolerance math and audited emergency bypass.
3. **Théo Penavaire — Merge queues: how many changes can you land at once?** (2026) — the best current vendor-neutral mechanics explainer (batching math, death spiral, build vs. buy), with his zero-gap vs. trailing-gap companion piece.
4. **Monzo — Our mobile release process: An illustrated story** (2022) — the best release-train introduction, showing the process evolving rather than a finished checklist.
5. **Jane Street — Making "never break the build" scale** (2014) — the whole design space in six minutes, plus the enduring "speculation tweaks constants, not asymptotics" warning.
6. **Tyler Cipriani — Repos that always pass their tests** (2022) — the 4-minute version of the core invariant (Graydon Hoare's original 403'd for three of four researchers, so this is the reliable entry point).
7. **Fowler — Patterns for Managing Source Code Branches** (selected sections) and **Colyer's digest of Uber's "Keeping Master Green at Scale"** — the vocabulary and the one paper that cleared your higher bar, via its readable digest.

Then operating stories by context (ResortPass's daily SaaS train, Spotify's instrumented weekly train, Mozilla's pocket guide, Squarespace's "boring releases") and the agent-era frontier (Tian Pan, Uber's 2025 CI-cost post, Danjou's "a queue keeps main buildable, not coherent").
