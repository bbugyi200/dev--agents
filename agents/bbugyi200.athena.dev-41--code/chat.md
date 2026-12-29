# Chat History - ace-run (dev-41--code)

- **TIMESTAMP:** 2026-12-29 18:32:25 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-41--code

## Prompt

%model:@small
#gh:gh_bbugyi200__dev
@plan:202612/answer_angle_tokens.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved plan (`plan:202612/answer_angle_tokens.md`) for bead `dev-41` in **sase-bob**:

### Changes in `sase-bob`
- [prompt.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/prompt.py#L218-L223): Added both bullets to `answer_instructions()` (right after "Repeat `-n` and `-e` as needed", before the `enforced` branch) telling question agents to wrap angle-bracket tokens like `` `<foo>` `` and `` `<model>` `` in backticks in both the answer and every `-n` detail, and to keep single quotes (using `` `'\''` `` for apostrophes) so Bash does not run backticks as command substitution. Left `return_instructions()` unchanged.
- [cli.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/cli.py#L118-L128): Extended the `sase bob answer --help` epilog after the `--` line with the backtick/single-quote rule and single-quoted example.
- [commands.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/docs/commands.md#L151-L160) & [dispatch.md](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/docs/dispatch.md#L1385-L1390): Documented the guidance, rationale (Bob preserves code spans but passes bare `<foo>` through to Obsidian), and fenced bash example.
- Tests:
  - [test_prompt_and_journal.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/test_prompt_and_journal.py#L210-L245): Added `test_answer_instructions_require_backticks_and_single_quotes` across `enforced=False|True`, asserting each rule appears once in `answer_instructions()` and neither appears in `return_instructions()`.
  - [test_draft.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/test_draft.py#L536-L549): Extended `test_a_question_bead_is_marked_and_says_how_to_answer` to assert both rules on question drafts and neither on ordinary drafts.
  - [test_claim.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/test_claim.py#L1100-L1102): Extended `test_a_claimed_question_is_told_to_answer_on_every_replay` to check both rules in `delivery_instructions`.
  - [test_cli.py](file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/test_cli.py#L750-L763): Added `test_answer_help_teaches_backticks_and_single_quotes`.

### Verification & Finalization
- Inspected rendered `bead_rules_description(question=True, enforced=True)`, `bead_rules_description(enforced=True)`, and `sase bob answer --help`.
- With source `sase`, `sase-core`, and `sase-research-artifacts` installed in `sase-bob/.venv`:
  - `just fmt` / `ruff check` / `ruff format --check` / `mypy`: **0 issues** (210 formatted files, 68 typed source files).
  - Targeted pytest (`test_prompt_and_journal.py`, `test_draft.py`, `test_claim.py`, `test_cli.py`): **549/549 passed**.
  - `sase tool run check` (`0a6f86df4cab6ef9bc45775495e42598`): lint + mypy + **92.33% coverage** + **4,397 passed, 185 skipped**; the only 14 failures were `tests/test_sase_api.py` rebase-publish contract tests caused solely by ambient `GIT_EDITOR=false` in the agent shell breaking `git rebase --continue`. Re-running all 14 with `env -u GIT_EDITOR -u EDITOR` passed **14/14**.
- Recorded the `done` return on `dev-41` (`plan:202612/answer_angle_tokens.md`), closed `dev-41`, and submitted the `/sase_final` commit declaration for `sase-bob` (`fix(questions): tell agents to wrap angle-bracket tokens in backticks`).
