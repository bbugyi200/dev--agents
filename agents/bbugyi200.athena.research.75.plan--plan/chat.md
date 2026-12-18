# Chat History - ace-run (research.75.plan--plan)

- **TIMESTAMP:** 2026-12-18 08:20:20 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.75.plan--plan
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bbugyi200__dev-multiprompt-261218_073614.md`

**Plan:** /home/bryan/.sase/plans/202612/snipstop_v0_1_0.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/snipstop_v0_1_0.md`

> <!-- sase:links:start -->
> ## Links
> | Relation | Artifact | Why |
> | --- | --- | --- |
> | derives-from | [research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md][1] | Lead research report defining the snipstop architecture, config schema, migration partition, wire contract, and rollout |
> [1]: https://github.com/bbugyi200/dev--research/blob/HEAD/202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md
> <!-- sase:links:end -->
> # Plan: Ship `bbugyi200/snipstop` v0.1.0 (Shared Composable Snippet Engine & CLI)
> ## Overview
> This epic implements **Phase 1** of the consolidated research report

*See full plan file for details.*

## Prompt

%id(plan, clan=research.75) %m:@xlarge
%wait:research.75.final %q(1.5x)
#gh:gh_bbugyi200__dev 
You are the planning agent for a research swarm. The request below was the swarm's
research brief; the lead researcher, `research.75.final`, has already answered it.
Plan the implementation its report recommends.

Original request (context; already researched):

I want to work the ^snippy task in the ~/bob/dev.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.

Use this companion in either mode:

1. **Explicit report:** when the request includes one `@research:` reference, use exactly
   that report.
2. **Waited lead:** when launched with `%wait:` on a research lead, choose from the
   registered report records below. This supports both the swarm's `research.<id>.plan`
   segment and a standalone `%w:research.<id>.final #research/plan %m:@xlarge` follow-up.

Registered research report records from waited agents:

{% if wait is defined %}{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}{% endif %}

Follow this contract:

1. **Find exactly one report.** An explicit `@research:` reference takes precedence and
   must identify the only report you use. Otherwise, select a record from the awaited
   lead `research.<id>.final` whose label is `research:<YYYYMM>/<name>/<name>__final.md`;
   this is the lead's source even if a linker publishes `<name>.md` while you work. If
   there is no `__final.md`, select a lead record labeled
   `research:<YYYYMM>/<name>/<name>.md` for a swarm without a linker. Ignore researcher
   drafts and every other producer. If the selected naming mode has zero or multiple
   matching reports, stop and report the missing or ambiguous input. Never guess from
   neighboring reports, use the newest file, or reconstruct the report from memory.
   Read the exact report with `sase artifact read`. Use its canonical `research:` label;
   if that label does not resolve from this project, use the record's `file:` `ref`
   snapshot instead. Derive `<YYYYMM>/<name>/` from the label, never today's date. Do
   not use another agent's absolute `source_path` as an edit target, and do not read
   researcher drafts or chat transcripts.
2. **The research is finished.** The original request was researched already. Do not
   repeat the research or write another report, and write nothing into the research
   sidecar.
3. **Go / no-go.** If the report recommends "don't build", "not yet", or says the work
   is blocked outside this repository, propose no plan. End with a short explanation
   citing the report. Use `/sase_questions` only if one answer would unblock a plan.
   This no-plan exit overrides the `#plan` instruction below.
4. **Requirements.** Adopt the report's recommended solution and explicitly called-out
   requirement adjustments as the baseline; do not relitigate them. Verify load-bearing
   claims against the target repository. Where the code contradicts the report, follow
   the code and say so in the plan. Never claim the user reviewed a report generated
   after launch.
5. **Open questions become plan decisions.** Add the report's open questions to the
   plan's `decisions:` frontmatter, with its recommendation or a defended default as
   each default, most important first. Ask now only if the answer changes the tier,
   phase graph, or architecture.
6. **Memory carve-out.** Memory or agent-instruction changes proposed by the report are
   out of scope unless the original request explicitly asked for them. For each such
   change, author a memory decision through `/sase_memory_write` that defaults to not
   making the change.
7. **Own the split.** Choose the plan tier, phases, and sizes. Treat the report's
   phasing as input. If it sequences several epics, plan the first independently
   landable one and list the rest as follow-ups.
8. **Lineage.** Add a plan `links:` entry
   `{ref: <research label>, relation: derives-from, description: <why this report informs the plan>}`.
   The link is optional lineage. If `sase plan propose` fails because of the `links:`
   entry or the artifact-link store for any reason, such as an unresolvable label or a
   cutover or other link-store error, delete the `links:` entry, name the report's
   `research:` label in the plan body instead, revalidate, and propose again. The
   audited read already records a `read` link. Never run, or offer the user,
   artifact-link repair or migration commands such as
   `sase artifact link import-indexes`.
9. **Propose the plan.** Follow `/sase_plan`: validate it and run `sase plan propose`.
   On **Staged**, finish through `/sase_final`. Never wait on, poll, or reread the
   proposal, and never spawn a coder.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

Staged epic plan [sase_plan_snipstop_v0_1_0.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase_plan_snipstop_v0_1_0.md) derived from `research:202612/snipstop_shared_snippet_engine/snipstop_shared_snippet_engine__final.md` (read via snapshot `file:explicit:a116c048665a8162af87ff8b`).

### Scope & Split
- **Epic 1 (this plan):** Ships the standalone public two-crate Rust repository `bbugyi200/snipstop` v0.1.0 (`snipstop-core` + `snipstop` CLI) in 5 phases:
  1. `repo-bootstrap` (`small`) — Gate public repo creation via `sase project create` and commit the Rust workspace skeleton (`edition = "2021"`, MSRV `1.89`).
  2. `core-engine` (`medium`) — Extract `sase-core`'s 2,557-line snippet engine, fix literal `#[a__b]` resolution, add scopes, transitive `required_vars`, `match: suffix`, `${1:default}` defaults, coalesced exit stops, UTF-8/UTF-16/scalar planning, lookup, and `fixtures/golden_vectors.json`.
  3. `config-io-export` (`medium`) — Implement YAML 1.2 (`serde-saphyr`) config, opt-in `.snipstop.yml`, optional `settings.chezmoi` redirection, comment- and `# keep-sorted`-preserving atomic YAML editor with SHA-256 conflict guards and `mv` call-site rewriting, `schema_version: 1` JSON / VS Code / Markdown exporters, deterministic `sase.yml` migrator (inspecting both singular `input:` and plural `inputs:` on `macros:`), and `schemas/snippets.schema.json`.
  4. `cli-binary` (`medium`) — Build all 15 `snipstop` CLI subcommands, editorial styling (`NO_COLOR` / non-TTY / `--json` / exit codes `0–3`), clean-`HOME` smoke tests, and live dry-run acceptance against `chezmoi`'s `sase.yml` + `bob capture-parse`.
  5. `docs-ci-release` (`medium`) — Add `README.md`, Diátaxis `docs/`, auto-generated `docs/cli-reference.md` + drift checks, cross-platform CI (Linux + macOS + MSRV `1.89` + `cargo-deny`), and `release-plz` + `taiki-e/upload-rust-binary-action` + optional Homebrew tap workflows.
- **Follow-up Epics (listed in plan):** Epic 2 (`sase-core`, `sase`, `sase_macro_lsp`, and `chezmoi` catalog cutover), Epic 3 (`bob-mac-capture` pure-Swift `CaptureCore` snapshot/session + `Tab` + `Ctrl-G S` integration), and Epic 4 (retiring Neovim's `_snip_utils.lua` manual mirror, `dot_config/sase/AGENTS.md` cleanup via `/sase_memory_write`, public research links, and optional `snipstop browse` TUI).

### Plan Decisions Embedded (5, ordered by importance)
1. `package_name` — default `snipstop` (`bbugyi200/snipstop`) vs `snippy` (GitHub-only).
2. `config_format` — default `yaml` (`snippets.yml`, YAML 1.2 via `serde-saphyr`) vs `toml`.
3. `sase_scope_location` — default `scopes_sase` (`scopes.sase:` in `snippets.yml`) vs `keep_in_sase`.
4. `macro_promotion` — default `true` (promote zero-input prose macros on `migrate --from-sase`).
5. `capture_tab_mode` — default `all` (prose-guarded direct `Tab` + `Ctrl-G S`) vs `allowlist`.

### Verification & Finalization
- Verified `sase plan validate sase_plan_snipstop_v0_1_0.md` passed with 0 errors and 0 warnings.
- Proposed via `sase plan propose sase_plan_snipstop_v0_1_0.md` (**Staged**, `staged_ref: 757a869d-49d5-4dad-bf20-d292d924d05b`).
- Checked `sase final context -f json`: `submission_required: false`, `unscanned_writes: []`, `obligations: []`.
