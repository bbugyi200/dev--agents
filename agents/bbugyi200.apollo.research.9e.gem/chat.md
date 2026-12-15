# Chat History - ace-run (research.9e.gem)

- **TIMESTAMP:** 2026-12-14 23:05:17 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9e.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261214_225026.md`

## Prompt

%id(gem, clan=research.9e)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.9e.cdx`, `research.9e.cld`, `research.9e.grk`, `research.9e.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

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

I wrote and registered the post-`beads-2` (`dev-2`) epic roadmap and launch readiness audit report:

- **Report:** [post_beads_2_epic_roadmap__gem.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/research/202612/post_beads_2_epic_roadmap__gem.md)
- **Artifact:** `file:explicit:acefa01bfe0df4c4e9e8de4d` (label `research:202612/post_beads_2_epic_roadmap__gem.md`, stored at [post_beads_2_epic_roadmap__gem-7774d7e2192a.md](file:///home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261214225030/post_beads_2_epic_roadmap__gem-7774d7e2192a.md))

### Key takeaways

1. **The 4 epics planned after `beads-2` (`dev-2`, Epic 1):**
   - **Epic 2 (next) — The dispatch loop:** 60 s `athena` routine (`bob-sase`) turns settled `#agent` tasks into `task(bob)` beads (`bob:req:<digest12>`), claims in one guarded write, launches via `submit_task_launch_for_project` behind bridge-side caps (12/day, burst 5/tick, backpressure 8), writes managed `⚠️ AGENT:` refusals, and runs periodic refresh/harvest.
   - **Epic 3 — Enforcement & Agent Card:** Moves launch authority into SASE core (`launch: auto` + triage-tick admission with kill switch, deps-closed check, and daily cap), enforces `return` fields + `close.require_evidence` gated on host completion, adds `derives-from` redo generations, and builds the Obsidian **Agent Card**.
   - **Epic 4 — Bryan's real mix:** Adds `#agent_plan`, `#agent_research` (into `#ref`), Task Card **Delegate**, the **Agents** dash, and private personal-area opt-in.
   - **Epic 5 (optional) — Delight:** Answers gates from the Agent Card via SASE's mobile gateway, adds status-bar counts, and binds SASE goals once spawn-time binding lands.

2. **Readiness verdict — 4 gates to clear before launching Epic 2:**
   - **Ship & pilot Epic 1:** Finish `beads-2.2`–`2.10`, let `bob-cli` ride the daily release train, run `bob plugins sync`, register `bobs-org/bob-sase` as a SASE project, and run the 5-task `sase bob scan --dry-run` + `#bob(...)` live pilot.
   - **Decide `dev` vs `public_ok` after `beads-1`:** `beads-1` makes `dev--beads` public, while `dev` is omitted from `bob_sase.public_ok` — so `dev.md` tasks will refuse unless you explicitly allow `dev` or route private work to `tailnet` (which is already private). Also resolve `dev--attachments` to unblock `sase validate`.
   - **Rename `beads-` → `dev-` before Epic 2:** Do the prefix migration before Epic 2 mints `task(bob)` beads that bake bead IDs into Bob links and `agents/2026/<bead-id>.md` filenames. Note that `sase bead doctor --fix-issue-prefix` will not touch `"beads"` automatically (`prefix_policy.py` only flags key-leaked prefixes).
   - **Clear Epic 1 carry-overs:** Reconcile `bob-sase`'s hand-authored fake-bob JSON fixtures (`beads-2.6`), fix the stale `sase_core_rs` wheel in agent-opened `sase` checkouts (`beads-2.1`), and track Epic 1's deferred `bob-cli` memory decision records.

3. **Biggest code-verified technical gaps documented for the Epic 2–4 planners:**
   - **Host-pin split & bind extensions (Epic 2):** Extend `bob agents bind` with `--origin dispatch --state claimed --bead-url --store`, and enforce `agents.writer` **only** on automated dispatch/refuse/routine writes so manual `#bob(...)` on `apollo`/Mac keeps working.
   - **`TaskTriage` gate race (Epic 2):** `sase bead work` accepts `Status.OPEN` directly; keep cap-held `task(bob)` beads `open` (flipping to `ready` only for the 24 h / 2-failure fallback) so `bead_task_triage` does not raise spurious `TaskTriage` gates before Epic 3's `launch: auto`.
   - **`agent_creatable: false` & `body_template` (Epic 2):** `sase bead create` rejects `agent_creatable: false` unconditionally, so `bob-sase` must draft beads via SASE's Python API (`open_bead_project_for_beads_dir` + `bead_store_write_lock`).
   - **Missing read/signal contracts (Epic 2):** `%a` carries no settle-skip marker (recommend uniform 60 s settle), `bob agents refuse` is net-new `bob-cli` work, and withdraw/settle-first needs closed-task lane + link-presence reporting in `bob-cli`.
   - **`#agent_plan` parent-close gap & private stores (Epic 4):** `sase-core`'s `close_one_and_delegated_parent` only auto-closes `Phase` parents, not `Task` parents (needs extension for `#agent_plan`), while `body`, `cash`, `job`, and `love` already have `visibility: private` bead sidecars (only `nut` lacks `sase/sase.yml`).

All three Mermaid diagrams in the report were rendered and visually inspected with Mermaid CLI 12.0.0 under the PDF-mirroring config (fit scales: 86.0%, 92.2%, and 78.8%).
