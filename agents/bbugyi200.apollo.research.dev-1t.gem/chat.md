# Chat History - ace-run (research.dev-1t.gem)

- **TIMESTAMP:** 2026-12-23 14:48:35 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.dev-1t.gem

## Prompt

#gh:gh_bbugyi200__dev
%id(gem, clan=research.dev-1t)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)

You are researcher gem in a 4-researcher swarm.
The other researchers, `research.dev-1t.cdx`, `research.dev-1t.cld`, `research.dev-1t.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Can you do some research with the goal of helping me decide the best way to implement this? Also, critique this plan in general. Is this a good idea? Would you take a different approach? Make any adjustments to the requirements that you think are justified but clearly call these out. End your analysis with a recommended solution.

Task brief from bead dev-1t (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
Give agent card gates (in Obsidian) excellent support for viewing plan files in Obsidian somehow.
Task: sase_bob.md#^plans-in-obsidian · in sase_bob ‹ dev ‹ root
Created: 2026-12-23

Notes:
- It would be great if we could render and view the plan file right there in Obsidian, but I'd be willing to settle for a link to the appropriate plan file (e.g. in that project's plans sidecar repo).
- See the sase, bob, and sase-bob projects for context.
- image-1.png
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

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

I have completed my independent research and design analysis for viewing plan files from Obsidian Agent Card gates.

### Deliverables

- **Report:** [obsidian_agent_card_plan_viewer__gem.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/research/202612/obsidian_agent_card_plan_viewer__gem.md)
- **Registered Artifact:** `file:explicit:bbea055a88593b7be21dfb31` (label: `research:202612/obsidian_agent_card_plan_viewer__gem.md`, stored at [obsidian_agent_card_plan_viewer__gem-0cc88d3f8ae5.md](file:///home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261223143201/obsidian_agent_card_plan_viewer__gem-0cc88d3f8ae5.md))

### Core Conclusions & Recommended Solution

1. **Build direct Obsidian rendering — do not settle for a `plans` sidecar link.**
   - Plans are **not** archived into `<project>--plans` until *after* approval (`archive_approved_plan` in `sase`). At gate time, the editable plan lives only in the dispatch host's gate bundle (`<bundle_path>/plan.md`), so a sidecar link does not exist when the reviewer needs it.
   - Meanwhile, `sase_gateway` (`sase-core`) **already** returns a device-bound 5-minute download token for `<bundle_path>/plan.md` inside `body.attachments[]` on `GET /api/v1/notifications/{gate_id}` and streams the raw UTF-8 Markdown from `GET /api/v1/attachments/{token}`. `bob-ledger-tools` currently discards `body.attachments`.
   - **V1 ships entirely in one repository (`bobs-org/bob-plugins`, `plugins/bob-ledger-tools/`)** with zero changes to `sase`, `sase-core`, `sase-bob`, or `bob-cli`, riding the existing `agent_card.gateway_answers: true` switch.

2. **Expand `AgentCardModal` into a side-by-side Plan Review Studio.**
   - Keep the compact card fast on open (zero extra network calls until expanded), turning the dead filename text in the Gate box into a crisp document button (`p` / click) alongside `notes[1]` (`N decisions · 🧠 M`) when present.
   - Expanding widens the modal in place (`.is-plan-open`, following `bob-conflicts`'s `.is-comparing` precedent) into a scrollable plan pane on the left and a sticky decision rail on the right — so **Send Feedback** stays open *beside* the scrollable plan instead of hiding it behind a stacked modal.
   - Honor `decisions:q-and-ctrl-bracket-mirror-esc` with strict one-layer back-out (`Esc`/`q`/`Ctrl+[`: cancel feedback → collapse plan → close modal), plus `p` (toggle), `y` (copy Markdown), outline jump, and narrow-screen stacking.

3. **Render strictly through an upgraded pure-DOM Inert Markdown Renderer — never `MarkdownRenderer.render`, never temp vault files.**
   - Calling Obsidian's `MarkdownRenderer.render` on agent-authored Markdown runs every installed code-block processor (`dataviewjs` = arbitrary JS execution) before any post-DOM sanitizer can intervene, and writing temp `.md` files into the vault violates Bob's vault ownership and triggers vault-sync.
   - Extending `bob-ledger-tools`'s existing text-node-only pattern (`241tqa-plugin-snapshot-inert-markdown.js`) with semantic GFM tables, Obsidian-styled callouts (including `> [!decision] <id> = <key>` default vs. alternative branch tinting), structured frontmatter header (tier, size/phase table, read-only Decisions summary), and diff/code styling achieves native Obsidian beauty with zero XSS/RCE surface.

4. **Reliability & Phasing:**
   - Handle `410 attachment_expired` (5-min TTL) and `400` size-changed (plan edited on host) with one automatic `GET /notifications/{id}` refresh + retry, filter out internal `.gp` / `*_request.json` attachments, decode UTF-8 via `TextDecoder("utf-8")` on `arrayBuffer`, and allow read-only plan viewing in `ready`, `fallback`, and `already_answered` states.
   - **Phase 2** adds interactive Plan Decisions (already accepted via `option_inputs` on `POST /api/v1/actions/gate/{prefix}`), additive gateway metadata (`plan_summary` / clean attachment roles in `sase-core`), and an optional "Pop out to tab" virtual `ItemView`. **Phase 3** optionally exposes post-approval archived plan links on the Agent Card after `gate_id` clears.
