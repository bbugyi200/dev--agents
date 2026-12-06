# Chat History - ace-run (research.80.cld)

- **TIMESTAMP:** 2026-12-06 06:51:56 EST
- **MODEL:** claude/opus
- **AGENT:** research.80.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261206_063718.md`

## Prompt

%id(cld, clan=research.80)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are researcher cld in a 4-researcher swarm.
The other researchers, `research.80.cdx`, `research.80.grk`, `research.80.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to learn how "release trains" and "merge queues" work along with best practices
for building them, using them, and keeping them working. Can you do some research with
the goal of helping me find some great new articles to read (papers can be included if
they are not too technical and are very useful--set an even higher bar than you do for
articles)?

End your analysis with a ranked list of articles that you think I should consider
reading. 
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

Opened the research repo and checked your library for reading history. Next I'll search the web for articles on release trains and merge queues.

Still searching — found strong candidates so far (Uber, Shopify, GitHub, Jane Street, Rust, Chrome, Spotify, Fowler). Now covering batching/flaky-test practice and AI-agent-era pieces.

Have a broad candidate list now. Next I'm reading the top candidates in parallel to check their quality before ranking them.

Finished quality checks on about 35 candidates. Now checking which ones are already in your library before writing the ranked report.

Rendering a single figure for the report; it's too tall, so one more revision before I drop it per the diagram rules.

Figure fits now (83% scale). Writing the report.

Report written. Registering it as an artifact.

Registration succeeded. Now finishing with the final declaration.

I've written the report and registered it as an artifact (`explicit:5bf6ab4581553556c44f99da`). It goes into the research repo's commit when this turn ends.

**Report:** `202612/release_trains_and_merge_queues_reading_list__cld.md` in the research repo.

**How the two fit together:**
- **A merge queue controls what gets into mainline.** It tests each approved change on top of the changes queued ahead of it, so mainline never moves to a failing commit. Testing several queued changes ahead of time, testing them in batches and splitting a failed batch to find the culprit, and using the build graph to let unrelated changes land separately all exist to make that cheap at scale.
- **A release train controls what leaves mainline for users.** A release branch is cut on a fixed schedule, gets only fixes, and rolls out in stages. Fixes always land on mainline first and are copied onto the release branch. Anything not ready at the cutoff waits for the next train.
- **Keeping either one working mostly comes down to three things.** Quarantine flaky tests or set an explicit failure tolerance. Measure the right things (wait times, CI builds per change, how often the release branch needs fixes). Have an audited bypass for emergencies.
- **AI agents are the 2026 stress test.** The most useful advice for that case: compare how fast PRs arrive with how fast the queue can land them, give each agent a retry budget, and split the queue by which code a change touches.

The report also has a vocabulary table (GitLab's "merge train" is a merge queue; SAFe's "Agile Release Train" is a planning structure, not a release mechanism) and one diagram.

**Top 5 of the 22 ranked articles:**
1. Jane Street, "Making 'never break the build' scale" (6 min)
2. Martin Fowler, "Patterns for Managing Source Code Branches" (read only the release sections)
3. Shopify, "Successfully Merging the Work of 1000+ Developers"
4. Tian Pan, "The Merge Queue Is the New Bottleneck" (2026; aimed at agent fleets)
5. Monzo, "Our mobile release process: An illustrated story"

Only two papers clear the higher bar: Uber's "Keeping Master Green at Scale" (start with Adrian Colyer's summary, ranked #10) and Facebook's 2016 paper on continuous deployment of mobile software. The report also suggests three reading paths, depending on whether you want the basics, agent-fleet operations, or a release cadence for a library.

**Caveats:**
- I couldn't fetch Graydon Hoare's original "not rocket science" post, Plaid's merge-queue post, or Graphite's history post.
- Only part of Fowler's article loaded, so its release-train claims in the report are my paraphrase.
- I could only check the abstract of the Facebook paper.
- I flagged the vendor-written pieces (Trunk, Mergify, GitHub) in the list.

Library check: 0 of 42 candidates already in your library (0 finished). The one near-match was an earlier agent-written research note, not one of these articles. The report includes `bob ref create` lines for the top five; I didn't run them.
