# Chat History - ace-run (dev-3m.1.1--mon)

- **TIMESTAMP:** 2026-12-29 11:43:10 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-3m.1.1--mon

## Prompt

sase monitor start --command 'GIT_EDITOR=true sase tool run check' --reason 'Run sase-bob full check (lint + fake-bob tests with coverage) for dev-3m.1.1'

## Response

sase tool run 1388bae15a9136580ae6349ba110b807
sase tool run 0e7dee95f8526b0397b4a29100d886cf
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/ruff format --check src/ tests/
208 files already formatted
.venv/bin/mypy
Success: no issues found in 68 source files
.venv/bin/pytest --cov --cov-report=term-missing 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collected 4501 items

tests/e2e/test_agent_log.py ssssssssssssssss                             [  0%]
tests/e2e/test_agent_waits.py ssssssssssss                               [  0%]
tests/e2e/test_crash_suite.py sssssssssssssssssssssssssss                [  1%]
tests/e2e/test_linked_tasks.py ssssssss                                  [  1%]
tests/e2e/test_live_updates.py sss                                       [  1%]
tests/e2e/test_logged_runs.py ssss                                       [  1%]
tests/e2e/test_machine_hosts.py s                                        [  1%]
tests/e2e/test_mail.py sssssss                                           [  1%]
tests/e2e/test_privacy_timing.py sssssssss                               [  1%]
tests/e2e/test_questions.py ssss                                         [  2%]
tests/e2e/test_quiet_heartbeats.py s                                     [  2%]
tests/e2e/test_real_sase_agent_log.py sss                                [  2%]
tests/e2e/test_real_sase_authority.py sssssss                            [  2%]
tests/e2e/test_real_sase_blocks.py s                                     [  2%]
tests/e2e/test_real_sase_capture.py sss                                  [  2%]
tests/e2e/test_real_sase_claim.py s                                      [  2%]
tests/e2e/test_real_sase_close.py s                                      [  2%]
tests/e2e/test_real_sase_completion.py ss                                [  2%]
tests/e2e/test_real_sase_fixture.py sss                                  [  2%]
tests/e2e/test_real_sase_gateway.py ssssss                               [  2%]
tests/e2e/test_real_sase_instructions.py s                               [  2%]
tests/e2e/test_real_sase_live.py ss                                      [  2%]
tests/e2e/test_real_sase_mirror.py s                                     [  2%]
tests/e2e/test_real_sase_plans.py ssssssssss                             [  2%]
tests/e2e/test_real_sase_privacy.py sssssss                              [  3%]
tests/e2e/test_real_sase_redo.py s                                       [  3%]
tests/e2e/test_real_sase_research.py ssssssssss                          [  3%]
tests/e2e/test_real_sase_routes.py ssss                                  [  3%]
tests/e2e/test_real_sase_sandbox.py sss                                  [  3%]
tests/e2e/test_real_sase_works_on.py ssssssssssssssssssssss              [  3%]
tests/e2e/test_worker_leaves.py ...........                              [  4%]
tests/test_add.py ...........................................            [  5%]
tests/test_answer.py .................                                   [  5%]
tests/test_asks.py ..................................................... [  6%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [ 11%]
........................................................................ [ 13%]
..........                                                               [ 13%]
tests/test_attach.py ............................                        [ 13%]
tests/test_bob_client.py ............................................... [ 15%]
........................................................................ [ 16%]
.......................................                                  [ 17%]
tests/test_bridge.py ....................                                [ 17%]
tests/test_cancel.py ................................................... [ 19%]
..........................................                               [ 20%]
tests/test_claim.py .................................................... [ 21%]
........................................................................ [ 22%]
.............................................................            [ 24%]
tests/test_claim_integration.py ...........                              [ 24%]
tests/test_cli.py ...................................................... [ 25%]
.....................                                                    [ 26%]
tests/test_config.py ................................................... [ 27%]
............................                                             [ 27%]
tests/test_draft.py .................................................... [ 28%]
........................................................................ [ 30%]
........................................................................ [ 32%]
............................................................             [ 33%]
tests/test_enforcement.py ..............................                 [ 34%]
tests/test_entry_points.py ...........                                   [ 34%]
tests/test_evidence_links.py ...............................             [ 35%]
tests/test_for_bead.py ................................................. [ 36%]
.............................................................            [ 37%]
tests/test_gateway.py ..........                                         [ 37%]
tests/test_grant_harvest.py ............................................ [ 38%]
........................................                                 [ 39%]
tests/test_handoff.py ......................                             [ 40%]
tests/test_harvest.py .................................................. [ 41%]
........................................................................ [ 42%]
........................................................................ [ 44%]
........................................................................ [ 46%]
........................................................................ [ 47%]
..............................................................           [ 48%]
tests/test_intake.py ................................................... [ 50%]
................................................                         [ 51%]
tests/test_lane.py .................................                     [ 51%]
tests/test_late_links.py ............................................... [ 52%]
....................................                                     [ 53%]
tests/test_launch_and_fanout.py ........................................ [ 54%]
...........                                                              [ 54%]
tests/test_launch_gate.py .............................................. [ 55%]
.......................................................................  [ 57%]
tests/test_ledger.py ................................................... [ 58%]
........................................................................ [ 60%]
...........................................                              [ 61%]
tests/test_linked_copies.py ........................                     [ 61%]
tests/test_linked_reports.py ........................................... [ 62%]
....                                                                     [ 62%]
tests/test_linked_section.py .....................................       [ 63%]
tests/test_linked_tasks.py ............................................. [ 64%]
.                                                                        [ 64%]
tests/test_linked_walk.py ..................                             [ 65%]
tests/test_live_reach.py ............................................... [ 66%]
..                                                                       [ 66%]
tests/test_live_updates.py ............................................. [ 67%]
..................................                                       [ 67%]
tests/test_logged_runs.py .............................................. [ 68%]
.....................................                                    [ 69%]
tests/test_machine_routing.py ............................               [ 70%]
tests/test_macro_steps.py .............................................. [ 71%]
...............................                                          [ 72%]
tests/test_macro_workflow.py ..............                              [ 72%]
tests/test_mail.py ...........                                           [ 72%]
tests/test_mirror.py ................................................... [ 73%]
...........................................................              [ 75%]
tests/test_mirror_tooling.py ....................                        [ 75%]
tests/test_models.py ................................................... [ 76%]
...........................................................              [ 77%]
tests/test_next_run.py ................................................. [ 79%]
.                                                                        [ 79%]
tests/test_preview_area_check.py ....................................... [ 79%]
.................                                                        [ 80%]
tests/test_prompt_and_journal.py ..............................          [ 80%]
tests/test_quiet_heartbeats.py ............                              [ 81%]
tests/test_reactions.py ................................................ [ 82%]
.............................                                            [ 82%]
tests/test_relink.py ....................                                [ 83%]
tests/test_returns.py ............................                       [ 83%]
tests/test_run_reads.py ..........................                       [ 84%]
tests/test_sase_api.py ................................................. [ 85%]
........................................................................ [ 87%]
........................................................................ [ 88%]
............................                                             [ 89%]
tests/test_sase_block.py ............................................    [ 90%]
tests/test_sase_client.py ....................                           [ 90%]
tests/test_scan.py ..................................................... [ 92%]
.......................................................                  [ 93%]
tests/test_section_round_trip.py ............                            [ 93%]
tests/test_section_split.py ............................................ [ 94%]
...........................................................              [ 95%]
tests/test_start_times.py ..............                                 [ 96%]
tests/test_store.py .................................................... [ 97%]
..........                                                               [ 97%]
tests/test_swarm_owner.py .................                              [ 97%]
tests/test_task_types.py ..............................                  [ 98%]
tests/test_tick.py .......................                               [ 99%]
tests/test_tick_world.py ..                                              [ 99%]
tests/test_waits.py .........                                            [ 99%]
tests/test_withdrawal.py ..............................                  [100%]

=============================== warnings summary ===============================
tests/test_grant_harvest.py::test_real_bindings_restart_mid_launch_resumes_once_without_an_alert
tests/test_grant_harvest.py::test_real_bindings_expired_resume_alerts_exactly_once
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=870338) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843a0d030>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843a0d300>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843a0d3f0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398fe20>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4c70>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4e50>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4d60>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4f40>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f54e0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1372: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f5c60>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f5f30>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f63e0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f5210>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f64d0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f67a0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f6a70>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398db70>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f5b70>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f6d40>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f7010>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f72e0>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f75b0>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f7880>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f7b50>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:366: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f6020>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:366: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4130>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:366: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f4040>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:366: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398da80>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:366: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398e5c0>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398fc40>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398fa60>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356c7c0>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356c6d0>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356ca90>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356cd60>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_ignores_the_days_count_and_the_review_backlog
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356d030>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356d5d0>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356d8a0>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356db70>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356de40>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356e110>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356e3e0>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356e6b0>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_is_idempotent_across_crashes
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:1495: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356e980>
    for i, item in enumerate(_list(data, "logged_runs", context))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/error.py:6: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356ef20>
    def __init__(self, name, index, line, column, buffer, pointer):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/error.py:6: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356f1f0>
    def __init__(self, name, index, line, column, buffer, pointer):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84398fb50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356d300>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356ec50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-None]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356fa60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8436f7e20>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356f4c0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84356fd30>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843494130>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-None]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843a0d210>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843efe110>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843efe200>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843efcd60>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434946d0>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843496c50>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:775: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843497970>
    private = frozenset(stem.casefold() for stem in private_sources)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843496110>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843496020>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843496200>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843496e30>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434944f0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843495e40>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843497100>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434954e0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/argparse.py:1819: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434945e0>
    def _prog_name(prog=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/argparse.py:1819: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434974c0>
    def _prog_name(prog=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/argparse.py:1819: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434958a0>
    def _prog_name(prog=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/argparse.py:1819: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843494f40>
    def _prog_name(prog=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843494d60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff8434972e0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_sase_api.py::test_redo_publishes_one_blocked_target_in_one_commit[delivered]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/reprlib.py:27: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff843494040>
    wrapper.__module__ = getattr(user_function, '__module__')
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_sase_api.py::test_redo_publishes_one_blocked_target_in_one_commit[delivered]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/reprlib.py:27: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7ff84861af20>
    wrapper.__module__ = getattr(user_function, '__module__')
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================================ tests coverage ================================
_______________ coverage: platform linux, python 3.14.7-final-0 ________________

Name                                Stmts   Miss Branch BrPart  Cover   Missing
-------------------------------------------------------------------------------
src/bob_sase/__main__.py                3      3      0      0     0%   3-7
src/bob_sase/add.py                   107     10     34      5    89%   43-45, 53, 76-77, 81-82, 110, 114->118, 166
src/bob_sase/asks.py                  403      0    142      1    99%   452->451
src/bob_sase/block_reservation.py     146      3     68      3    97%   70, 175, 283
src/bob_sase/bob_client.py            492     23    152     19    93%   282-283, 286, 292-293, 302-303, 356, 364, 393, 456, 458, 471, 480, 486, 980->982, 1043, 1055, 1059, 1065, 1070, 1072, 1076, 1159
src/bob_sase/bridge.py                188      3     58      3    98%   308, 315, 479
src/bob_sase/cancel.py                272     14     96      6    93%   374-375, 378-381, 384-385, 408-410, 436, 497, 503
src/bob_sase/capture.py                96      6     36      5    92%   35, 95, 105, 110-111, 183
src/bob_sase/claim.py                 722     40    336     26    92%   333, 742->746, 743->742, 852, 1219->1221, 1301, 1327, 1379, 1419, 1483, 1503-1507, 1596, 1666, 1699, 1706, 1726, 1732, 1752, 1757-1771, 1834-1836, 1889->1895, 1933->1992, 1939, 2074, 2084, 2182, 2189-2196, 2273
src/bob_sase/cli.py                   251      6     82      6    96%   475, 477, 498, 715-716, 722, 749->752
src/bob_sase/commands.py              810     50    280     24    92%   349, 353, 357->exit, 662->664, 665-666, 677-680, 683, 685, 740, 769, 1083-1084, 1123->1125, 1174, 1199, 1212-1213, 1300-1301, 1307-1308, 1319, 1389, 1443, 1471-1473, 1514-1519, 1540, 1588-1591, 1609->1617, 1672, 1864-1865, 1903-1904, 1906, 1932-1936, 1938, 1950
src/bob_sase/config.py                303      3    106      2    99%   333-336, 610
src/bob_sase/draft.py                 806     60    360     41    91%   371-373, 376-378, 461-463, 548, 603, 605, 760, 767, 775, 1496, 1545-1555, 1568, 1657, 1669, 1673, 1675, 1684-1688, 1690, 1728, 1740, 1761, 1763, 1779, 1840, 1860->1862, 1878, 1916, 1924, 1931-1932, 1948, 1972-1973, 1975, 2035, 2045->2047, 2056, 2060-2061, 2065, 2094-2098, 2100, 2105-2107, 2109->2118, 2112->2118, 2116-2117, 2119->exit, 2219->2216
src/bob_sase/enforcement.py           264     19    100      5    93%   153-154, 399, 450, 468, 492-493, 500-501, 508-509, 516-517, 524-525, 536-537, 542-543
src/bob_sase/for_bead.py              195      4     74      4    97%   252, 266, 284, 290
src/bob_sase/handoff.py               345    116    172     44    63%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 174-178, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py              1985    199    936    114    88%   334, 363, 390->388, 395, 413, 419, 450-451, 485, 493->495, 519->exit, 613, 622, 643, 650, 688->694, 712, 721-722, 725-726, 767, 794, 796, 823-824, 827-829, 837-838, 843-844, 851, 867, 876-877, 879-880, 903-907, 917, 993, 1017->1028, 1020-1021, 1022->1028, 1062-1063, 1069, 1082-1084, 1088-1091, 1094, 1098-1101, 1139-1142, 1158->1163, 1174-1175, 1180, 1187-1188, 1209, 1262, 1263->1265, 1290, 1326, 1465, 1477, 1505, 1534-1551, 1647, 1661-1673, 1700, 1710-1713, 1720-1721, 1748-1749, 1814-1815, 1835-1849, 1854-1867, 2005, 2040, 2092-2093, 2132-2134, 2161, 2165, 2341, 2399, 2432, 2458, 2469-2470, 2602-2603, 2611-2621, 2745, 2750, 2768, 2777-2782, 2810-2811, 2814-2815, 2835, 2837->2842, 2892-2893, 2946-2947, 2975, 2976->2978, 2983-2994, 3005-3007, 3011-3012, 3013->3021, 3021->3023, 3039->3047, 3047->3049, 3056-3057, 3072-3073, 3095, 3192-3197, 3228-3229, 3258, 3316, 3334, 3347, 3365->exit, 3418, 3492-3493, 3495, 3498->3497, 3523, 3531, 3533, 3535, 3538, 3541, 3544, 3551-3552, 3591, 3684, 3798, 3887, 3934, 3937->3936, 3972, 3991, 3992->4001, 4096, 4116, 4139-4146, 4300-4301
src/bob_sase/health.py                357     12    132     18    94%   153->155, 223, 237, 371, 595, 601, 770->772, 772->774, 808, 810, 829->831, 831->833, 845, 860, 882, 884, 907, 936->938
src/bob_sase/intake.py                433     14    190     18    94%   357->359, 544-545, 563, 615->exit, 758, 760->765, 839, 842, 849, 855->864, 858->860, 864->exit, 933-937, 946->922, 955->exit, 967->969, 1025->1027, 1046, 1054
src/bob_sase/journal.py               109      3     18      1    97%   71-72, 97
src/bob_sase/lane.py                  161      6     42      5    95%   153, 239, 319, 322->324, 329-331
src/bob_sase/late_links.py            269     10     80      6    95%   319-320, 370, 373, 409-410, 471, 543, 593-594
src/bob_sase/launch_gate.py           869     78    360     45    90%   326, 345, 496, 509->517, 550, 563, 578-579, 583-585, 598-599, 608-609, 651, 654-656, 663, 695-696, 706-708, 711, 724-730, 754, 763-764, 767-768, 774, 777-779, 796->802, 798->802, 805-806, 818, 875, 907-909, 914, 922-923, 925-926, 954->956, 971->exit, 984, 1010, 1030-1039, 1124, 1162->exit, 1171, 1176-1178, 1191-1202, 1252, 1262, 1307, 1326, 1358, 1452-1453, 1495->1497, 1508, 1510, 1523, 1528, 1530, 1555
src/bob_sase/ledger/rows.py           316      5     22      1    98%   143-144, 152-153, 224
src/bob_sase/ledger/store.py          620     12    164     10    97%   226, 438, 451, 453, 723-724, 851-852, 1006, 1303, 1309->1316, 1312, 1424
src/bob_sase/linked_copies.py         163      5     54      1    97%   123-124, 173-174, 245
src/bob_sase/linked_reports.py        114      6     44      6    92%   36, 79, 112->117, 127, 130-131, 157->159, 173
src/bob_sase/linked_section.py         76      2     20      2    96%   147, 151
src/bob_sase/linked_tasks.py          334      2    112      2    99%   324->309, 429-430, 436->434
src/bob_sase/linked_walk.py            77      5     34      3    93%   67-68, 89, 125-127, 160->152
src/bob_sase/live_reach.py            229      5     82      4    97%   174, 315, 323, 362-363
src/bob_sase/live_updates.py          348     21     92     11    92%   248, 275, 279, 340, 356-358, 360, 366, 369-372, 417, 426, 658, 662-663, 667, 675-676, 761
src/bob_sase/logged_runs.py           185      8     72      7    94%   194->198, 238->242, 250-251, 263, 286, 290->280, 314-315, 347-348
src/bob_sase/macro_steps.py           321     29     76      9    90%   287-288, 299-300, 330-336, 352-355, 357-359, 403, 477-478, 489-490, 496, 544, 561-562, 567, 702-714, 893
src/bob_sase/mirror.py                480     17    184     11    95%   140-141, 148, 237, 239, 290, 320, 326, 393, 399, 477-478, 534-536, 567, 680
src/bob_sase/models.py                983     19    170     17    97%   130, 175, 213->217, 215->213, 445, 531, 533, 834, 849-850, 854, 858, 864, 1163, 1607, 1611, 1637, 1646, 1666->1662, 1808-1809, 1920
src/bob_sase/preclaim.py              119     18     64     13    80%   80, 120, 144, 159, 163->168, 167, 176-178, 182-183, 185, 206, 208, 219, 225, 233-241
src/bob_sase/previous_run.py           75      1     28      2    97%   162->157, 170
src/bob_sase/prompt.py                 76      0     26      1    99%   88->90
src/bob_sase/reactions.py             523     97    232     40    81%   178->exit, 200-203, 221, 249, 313-317, 322, 344-345, 354, 357-358, 360, 394, 409, 427-428, 458, 468, 472, 481, 511-513, 514->516, 528, 534-535, 538, 541, 545, 560-561, 563, 567, 569, 600-602, 608, 634->643, 647, 654-655, 714-717, 726, 746, 752, 772-773, 791-792, 800-801, 807-808, 825-827, 840-841, 845-846, 856-858, 865, 867-874, 877, 881-883, 911-913, 928-929, 931-932, 937-939, 948, 955, 969-971, 985
src/bob_sase/relink.py                213     41     84     19    78%   98, 103, 114, 123-144, 161->168, 164-165, 171->173, 206->215, 209, 212, 218, 282-283, 371, 374-375, 386->385, 388, 398, 401, 408, 414->416, 417, 429, 434
src/bob_sase/returns.py               134      1     44      1    99%   73
src/bob_sase/sase_api.py             2185    166    512     59    91%   194, 216-217, 292-293, 392, 423, 426-427, 447->445, 461->459, 517, 521, 1067-1068, 1072, 1155-1156, 1163-1164, 1169, 1215, 1314, 1347, 1585, 1593, 1621->1649, 1626, 1631->1633, 1658, 1716, 1964, 2032-2033, 2100->2099, 2235, 2338->exit, 2352, 2435-2436, 2470-2471, 2516-2518, 2675-2684, 2695-2709, 2738, 2800-2801, 2919-2924, 2990, 3029->3031, 3087-3088, 3101-3106, 3124, 3127-3128, 3130, 3133, 3137->3139, 3139->3141, 3323-3324, 3370, 3376, 3417->3421, 3419->3418, 3454, 3474, 3562, 3625-3632, 3659-3660, 3754, 3758-3768, 3772, 3774, 3791, 3794, 3810, 3812, 3825-3839, 3850, 3854, 3866-3877, 3901, 3907-3925, 3955-3963, 3969-3972, 4008, 4014, 4025, 4027, 4050, 4052, 4057-4063, 4115, 4125, 4171, 4287-4289, 4310-4314, 4321-4325, 4362-4363, 4371-4372, 4380-4381, 4387-4391, 4405-4409
src/bob_sase/sase_block.py            278      7    122      6    97%   146, 251->261, 355->354, 434->436, 439, 465, 498-501
src/bob_sase/sase_client.py           210      5     52      4    97%   85, 179, 204, 339, 402
src/bob_sase/scan.py                  285      6    110      5    97%   402-404, 427->445, 528-529, 561, 674
src/bob_sase/store.py                 334     13    114     11    94%   173, 382, 529, 546, 560, 564, 568-572, 640, 660, 690, 734->733, 779
src/bob_sase/swarm_owner.py            60      3     20      1    95%   115, 123-124
src/bob_sase/task_types.py             92      2     40      2    97%   262->268, 265-267
src/bob_sase/tick.py                  262      5     34      2    98%   231, 578, 649-651
src/bob_sase/visibility.py            315     16    124      9    94%   216, 255, 266, 294->293, 322->328, 355-356, 424-425, 434->436, 448, 465-466, 475, 481-482, 493, 500-501
-------------------------------------------------------------------------------
TOTAL                               19736   1199   6736    660    92%

17 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.43%
========= 4321 passed, 180 skipped, 79 warnings in 1343.55s (0:22:23) ==========
succeeded  exit=0  duration=1347689ms
succeeded  exit=0  duration=1351197ms

