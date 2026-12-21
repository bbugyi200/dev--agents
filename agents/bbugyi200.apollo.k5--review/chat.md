# Chat History - ace-run (k5--review)

- **TIMESTAMP:** 2026-12-21 07:17:30 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** k5--review

## Linked Chats

- 1.  — `~/.sase/chats/202612/gh_bbugyi200__dev-ace_run-k5-261221_065517.md`
- **2. --review** — `~/.sase/chats/202612/gh_bbugyi200__dev-ace_run-k5__review-261221_065517.md`

## Prompt

%model:codex/gpt-6.3-astra
You are the reviewer and editor for a new user guide on SASE blocks (task-owned `sase` code-fence recipes on Bob tasks). A previous agent researched the landed implementation and wrote a first draft. Your job: review it critically and improve it as needed, so it is an excellent, visually appealing, but concise guide written from a user's perspective. Every change you make MUST be recorded in the guide's existing "Change History" section.

## Where the guide is

1. Run `sase repo open research -r "Review and improve the sase blocks user guide"` and use the path it prints as the research checkout.
2. The guide is `202612/sase_blocks_user_guide.md` in that checkout. Its figure is `202612/sase_blocks_user_guide__lifecycle.png` and `.svg` (the Mermaid source is embedded in the guide's details block). These three files are new and not committed yet.

## Context

- The feature came from the dev-z epic ("Migrate Bob tasks from agent tags to task-owned sase blocks"). Read the bead with `sase bead read dev-z -r "<why>"` if you need its decisions and phase status. Phases 1 to 4 are closed. Phase 5 (Bob Mac Capture) has landed but has one open fix: a Shift-Command-E preload/hint mismatch on bare targets. Phase 6 (vault migration and retirement of the legacy `agent_plan`/`agent_research` tags) is in progress.
- The research checkout is a PUBLIC repo (bbugyi200/dev--research). Keep examples synthetic. Do not include hostnames, machine names, local filesystem paths, `research:` artifact references, personal data, or private vault content. Links to other files in the research repo stay relative. Links to code repos use full GitHub URLs.

## Sources to verify against

Open each repo with `sase repo open <name> -r "<why>"` and read the printed path. Never web-fetch repo files.
- `bob-cli`: docs/reference/glossary.md (SASE Block), docs/capture.md (SASE recipes section), docs/agents.md (Requests), docs/task-anatomy.md.
- `sase`: docs/reference/work-units/bead-work.md (Task launches), docs/reference/macros/templating.md, docs/reference/macros/fields.md (Task Dispatch Field), docs/reference/macros/directives.md, src/sase/bead/work_sase_block.py, src/sase/bead/work_sase_swarm.py.
- `gh:bobs-org/bob-sase` (this is sase-bob): README.md, docs/dispatch.md (the sase_block dispatch section), docs/commands.md (refusals and preview).
- `gh:bobs-org/bob-plugins`: docs/bob-sase.md, docs/task-card.md (Delegate), docs/bob-snippets.md (Task recipes).
- `gh:bobs-org/bob-mac-capture`: docs/sase-recipes.md, docs/keyboard.md.
- `gh:sase-org/sase-research-artifacts`: src/sase_research_artifacts/xprompts/research_swarm.md.

## What to scrutinize

1. **Accuracy.** Check each claim, example, key binding, refusal code, and status row against the sources above. These draft claims carry the most risk:
   - The three compile shapes table and the automatic plan rule for large and xlarge tasks.
   - The research_swarm framing-text example, which uses the double-colon text form after the parenthesized arguments.
   - The example directive values (`%q:2`, `%dispatch:buildbox`, `%m:opus`).
   - The "Fix" column of the refusal table.
   - The redo and re-tag advice for a request held as `changed`.
   - The size defaults: medium, or large when the recipe requests planning.
   - The Obsidian Task Card key sequences.
2. **Concision and appeal.** Tighten wording, remove redundancy, and improve scannability. Keep GitHub-flavored callouts, tables, and the figure. The reader is a user, not an implementer, so cut internals that don't help someone write or debug a recipe. Add a missing user-facing item only if it clearly earns its space.
3. **Rendering.**
   - Do NOT run prettier on the file. It breaks the GitHub callout blocks and the tab-indented task examples.
   - Keep the literal tab indentation in the two task examples. Tabs are Bob's canonical form.
   - If you change the figure, follow your `/mermaid_diagrams` skill's render recipe. Keep the fit at or above 75%, update the PNG, SVG, embedded source, and caption numbers together, and look at the PNG.

## Change History

Add one row per meaningful change, or a few grouped rows, to the existing table at the end of the guide. Use date 2026-12-21 and author "Codex (gpt-6.3-astra)". Say concretely what changed and why. If you make no changes, add a row that records a review with no changes and what you verified.

## When done

1. Re-register the updated report as a durable snapshot. Use the absolute path under the research checkout: `sase artifact create -p "<absolute path to 202612/sase_blocks_user_guide.md>" -l "research:202612/sase_blocks_user_guide.md"` (no `--move`). The first draft is already registered as `file:explicit:9d5cef19881f24aef90f06ca`. If registration fails, report the failure and do not claim full completion.
2. Finish through `/sase_final`. Commit the guide, PNG, and SVG in the research checkout. In your final reply, summarize what you changed and give the new artifact ref.

## Response

I’ll use the SASE repository, memory, and artifact skills to open the draft and check it against the six source repos. I’ll also use the Mermaid skill to review the figure and the SASE finalization skill to submit the three files.

The research checkout already tracks the guide and both figures. I’ll check the draft against the registered snapshot and verify the rollout status against the epic. The first issue I spotted is that the figure suggests every launch needs a click, while approved mode can launch automatically.

The checked-in draft matches the registered snapshot. I’ll use the SASE beads skill to check the open Mac shortcut issue and whether the legacy tags still work.

I found a recovery issue that could leave a reader stuck. A `changed` request is still live, so re-tagging joins it and Redo is unavailable. I’ll separate that case from ordinary refusals and explain how to start fresh after a claim. I’ll also dry-run the recipe examples against the compiler.

Both swarm examples compiled with the `::` text ahead of the task brief. The compiler also accepted `%q:2`, `%m:opus`, and the remote dispatch syntax. I’ll clarify that `2` sets capacity, use a placeholder for the remote destination, and distinguish model choice from task size. The new figure renders at 80.1% fit.

Bob parsed both tab-indented task examples in an isolated test vault and reported identical recipe revisions before and after the claim. I’ll start the guide with an unarmed draft so readers can preview it before adding `#agent`.

The preview tests surfaced two useful corrections. The recipe’s `sase block` row can show `large` while the separate `#agent` row says `medium`, and several actual refusal codes differ from the draft’s labels. I’ll include the preview excerpt and pair the observed codes with specific fixes.

The guide now follows one task from draft through claim, with the launch details folded away for readers who want them. I’ll check the Markdown tables and callouts, the source links, and the Capture examples, then register the revised snapshot.

The checks passed for all four Capture inputs, the saved-recipe dry run, and automatic planning on both `large` and `xlarge` tasks. I also verified the 32 links, four callouts, eight tables, literal tabs, and figure measurements. I’ll copy the three reviewed files into the research checkout and confirm the snapshot matches.

Reviewed and revised the [SASE Blocks user guide](https://github.com/bbugyi200/dev--research/blob/main/202612/sase_blocks_user_guide.md) against all six source repositories.

- Added a practical draft-to-launch walkthrough.
- Corrected refusal codes, recovery advice, keyboard shortcuts and rollout status.
- Verified recipe examples and automatic planning through compiler dry runs.
- Redrew the lifecycle figure at **80.1% fit** and visually inspected the PNG.

All changes are recorded in five Change History entries. The guide, PNG and SVG passed verification and were accepted by SASE for commit.

**New durable artifact:** `file:explicit:c520a16abce6f7d40c69192b`

The registered snapshot matches the revised guide byte for byte.
