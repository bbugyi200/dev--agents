# Chat History - ace-run (dev-44.1.4--mon-0)

- **TIMESTAMP:** 2026-12-30 00:55:31 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-44.1.4--mon-0

## Prompt

sase monitor start --command 'env -u GIT_EDITOR -u EDITOR sase tool run check' --reason 'Verify sase-bob ordinary check (lint, mypy, and fake-bob pytest) for dev-44.1.4 with 3h timeout'

## Response

sase tool run 5d8970b1e83d6a17ead66acd3b7aebe8
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 13m 17s
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/ruff format --check src/ tests/
215 files already formatted
.venv/bin/mypy
Success: no issues found in 70 source files
.venv/bin/pytest --cov --cov-report=term-missing 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collected 4713 items

tests/e2e/test_agent_log.py ssssssssssssssss                             [  0%]
tests/e2e/test_agent_waits.py ssssssssssss                               [  0%]
tests/e2e/test_crash_suite.py sssssssssssssssssssssssssss                [  1%]
tests/e2e/test_linked_tasks.py ssssssss                                  [  1%]
tests/e2e/test_live_updates.py sss                                       [  1%]
tests/e2e/test_logged_runs.py ssss                                       [  1%]
tests/e2e/test_machine_hosts.py s                                        [  1%]
tests/e2e/test_mail.py sssssss                                           [  1%]
tests/e2e/test_privacy_timing.py sssssssss                               [  1%]
tests/e2e/test_questions.py ssss                                         [  1%]
tests/e2e/test_quiet_heartbeats.py s                                     [  1%]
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
tests/e2e/test_real_sase_plans.py sssssssssss                            [  2%]
tests/e2e/test_real_sase_privacy.py sssssss                              [  2%]
tests/e2e/test_real_sase_redo.py s                                       [  3%]
tests/e2e/test_real_sase_research.py ssssssssss                          [  3%]
tests/e2e/test_real_sase_routes.py ssss                                  [  3%]
tests/e2e/test_real_sase_sandbox.py sss                                  [  3%]
tests/e2e/test_real_sase_works_on.py sssssssssssssssssssssss             [  3%]
tests/e2e/test_takeover.py sssss                                         [  3%]
tests/e2e/test_worker_leaves.py ...........                              [  4%]
tests/test_add.py ...........................................            [  5%]
tests/test_answer.py .................                                   [  5%]
tests/test_asks.py ..................................................... [  6%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [ 11%]
........................................................................ [ 12%]
..........                                                               [ 12%]
tests/test_attach.py ............................                        [ 13%]
tests/test_bob_client.py ............................................... [ 14%]
........................................................................ [ 16%]
........................................                                 [ 16%]
tests/test_bridge.py ....................                                [ 17%]
tests/test_cancel.py ................................................... [ 18%]
..........................................                               [ 19%]
tests/test_claim.py .................................................... [ 20%]
........................................................................ [ 21%]
.............................................................            [ 23%]
tests/test_claim_bead.py ............................................... [ 24%]
............................                                             [ 24%]
tests/test_claim_integration.py ...........                              [ 25%]
tests/test_cli.py ...................................................... [ 26%]
......................                                                   [ 26%]
tests/test_config.py ................................................... [ 27%]
...............................                                          [ 28%]
tests/test_draft.py .................................................... [ 29%]
........................................................................ [ 31%]
........................................................................ [ 32%]
............................................................             [ 33%]
tests/test_enforcement.py ..............................                 [ 34%]
tests/test_entry_points.py ...........                                   [ 34%]
tests/test_evidence_links.py ...............................             [ 35%]
tests/test_for_bead.py ................................................. [ 36%]
.....................................................................    [ 37%]
tests/test_gateway.py ..............                                     [ 38%]
tests/test_grant_harvest.py ............................................ [ 39%]
........................................                                 [ 39%]
tests/test_handoff.py ......................                             [ 40%]
tests/test_harvest.py .................................................. [ 41%]
........................................................................ [ 42%]
........................................................................ [ 44%]
........................................................................ [ 46%]
........................................................................ [ 47%]
..............................................................           [ 48%]
tests/test_intake.py ................................................... [ 49%]
................................................                         [ 50%]
tests/test_lane.py .................................                     [ 51%]
tests/test_late_links.py ............................................... [ 52%]
.......................................                                  [ 53%]
tests/test_launch_and_fanout.py ........................................ [ 54%]
...........                                                              [ 54%]
tests/test_launch_gate.py .............................................. [ 55%]
.......................................................................  [ 57%]
tests/test_ledger.py ................................................... [ 58%]
........................................................................ [ 59%]
............................................................             [ 60%]
tests/test_linked_copies.py ........................                     [ 61%]
tests/test_linked_plans.py ...............                               [ 61%]
tests/test_linked_reports.py ........................................... [ 62%]
....                                                                     [ 62%]
tests/test_linked_section.py .....................................       [ 63%]
tests/test_linked_tasks.py ............................................. [ 64%]
.                                                                        [ 64%]
tests/test_linked_walk.py ..................                             [ 64%]
tests/test_live_reach.py ............................................... [ 65%]
..                                                                       [ 65%]
tests/test_live_updates.py ............................................. [ 66%]
...................................                                      [ 67%]
tests/test_logged_runs.py .............................................. [ 68%]
...........................................                              [ 69%]
tests/test_machine_routing.py ............................               [ 70%]
tests/test_macro_steps.py .............................................. [ 71%]
...............................                                          [ 71%]
tests/test_macro_workflow.py ..............                              [ 72%]
tests/test_mail.py ...........                                           [ 72%]
tests/test_mirror.py ................................................... [ 73%]
...........................................................              [ 74%]
tests/test_mirror_tooling.py ....................                        [ 75%]
tests/test_models.py ................................................... [ 76%]
...........................................................              [ 77%]
tests/test_next_run.py ................................................. [ 78%]
.                                                                        [ 78%]
tests/test_preview_area_check.py ....................................... [ 79%]
.................                                                        [ 79%]
tests/test_prompt_and_journal.py ................................        [ 80%]
tests/test_quiet_heartbeats.py ............                              [ 80%]
tests/test_reactions.py ................................................ [ 81%]
.............................                                            [ 82%]
tests/test_relink.py ....................                                [ 82%]
tests/test_returns.py ............................                       [ 83%]
tests/test_run_reads.py ..........................                       [ 83%]
tests/test_sase_api.py ................................................. [ 84%]
........................................................................ [ 86%]
........................................................................ [ 87%]
.....................................................                    [ 89%]
tests/test_sase_block.py ............................................    [ 89%]
tests/test_sase_client.py ....................                           [ 90%]
tests/test_scan.py ..................................................... [ 91%]
.......................................................                  [ 92%]
tests/test_section_round_trip.py ............                            [ 92%]
tests/test_section_split.py ............................................ [ 93%]
...........................................................              [ 95%]
tests/test_standing_review.py .......                                    [ 95%]
tests/test_start_times.py ..............                                 [ 95%]
tests/test_store.py .................................................... [ 96%]
..........                                                               [ 96%]
tests/test_swarm_owner.py .................                              [ 97%]
tests/test_takeover.py .....................................             [ 98%]
tests/test_task_types.py ..............................                  [ 98%]
tests/test_tick.py .......................                               [ 99%]
tests/test_tick_world.py ..                                              [ 99%]
tests/test_waits.py .........                                            [ 99%]
tests/test_withdrawal.py ..............................                  [100%]

=============================== warnings summary ===============================
tests/test_grant_harvest.py::test_real_bindings_restart_mid_launch_resumes_once_without_an_alert
tests/test_grant_harvest.py::test_real_bindings_expired_resume_alerts_exactly_once
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1507767) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1552: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cf3bd30>
    columns = ", ".join(f"{column} = ?" for column in values)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1552: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cf38400>
    columns = ", ".join(f"{column} = ?" for column in values)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1552: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cf3a4d0>
    columns = ", ".join(f"{column} = ?" for column in values)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c487e20>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c4849a0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c4864d0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c4857b0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c487790>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c485990>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c486c50>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c486110>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c487010>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c485b70>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c487b50>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c4873d0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c1e40>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c22f0>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c14e0>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c1210>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c3010>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c2e30>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c1a80>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c31f0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c3c40>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c3d30>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c0c70>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c1f30>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c0a90>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c0310>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c2980>
    return tuple(entry.stem for entry in request.parent_chain)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c2110>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c0400>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c36a0>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c13f0>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c2200>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f804f0>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_adoption_with_digest_or_generation_mismatch[request_digest]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/mirror.py:447: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f80220>
    paths.update(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb318a0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c485c60>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c4871f0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c34c0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c2b60>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5c2c0f40>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f807c0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f80a90>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f80d60>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f81030>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f81300>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f815d0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/scanner.py:286: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f818a0>
    for level in list(self.possible_simple_keys):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-research.bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb32110>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-research.bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb334c0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f83970>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f836a0>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f832e0>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f82f20>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f82890>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/linked_tasks.py:343: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f83f10>
    for parts in chain(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f83100>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f823e0>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f107c0>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f10130>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f10400>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f10c70>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f10f40>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f11300>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f10a90>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f117b0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f11a80>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f11d50>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f82c50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f115d0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f81b70>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb31030>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb315d0>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b5cb30f40>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f7b57f827a0>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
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
src/bob_sase/bob_client.py            492     23    152     19    93%   282-283, 286, 292-293, 302-303, 356, 364, 393, 456, 458, 471, 480, 486, 984->986, 1047, 1059, 1063, 1069, 1074, 1076, 1080, 1163
src/bob_sase/bridge.py                188      3     58      3    98%   308, 315, 479
src/bob_sase/cancel.py                298     14     98      6    94%   380-381, 384-387, 392-393, 416-418, 444, 505, 511
src/bob_sase/capture.py                96      6     36      5    92%   35, 95, 105, 110-111, 183
src/bob_sase/claim.py                 730     41    340     27    92%   339, 725, 784->788, 785->784, 894, 1264->1266, 1346, 1372, 1424, 1465, 1529, 1549-1553, 1643, 1713, 1746, 1753, 1773, 1779, 1799, 1804-1818, 1882-1884, 1937->1943, 1981->2040, 1987, 2122, 2132, 2230, 2237-2244, 2321
src/bob_sase/claim_bead.py            329      2    140      4    99%   471->490, 892->890, 894, 977
src/bob_sase/cli.py                   251      6     82      6    96%   495, 497, 518, 735-736, 742, 769->772
src/bob_sase/commands.py              815     50    286     24    93%   349, 353, 357->exit, 670->672, 673-674, 685-688, 691, 693, 748, 777, 1091-1092, 1131->1133, 1182, 1207, 1220-1221, 1308-1309, 1315-1316, 1327, 1397, 1451, 1479-1481, 1522-1527, 1548, 1596-1599, 1617->1625, 1680, 1872-1873, 1911-1912, 1914, 1940-1944, 1946, 1958
src/bob_sase/config.py                324      3    114      2    99%   352-355, 647
src/bob_sase/draft.py                 808     60    362     41    91%   377-379, 382-384, 467-469, 554, 609, 611, 766, 773, 781, 1505, 1554-1564, 1577, 1666, 1678, 1682, 1684, 1693-1697, 1699, 1737, 1749, 1770, 1772, 1788, 1849, 1869->1871, 1887, 1925, 1933, 1940-1941, 1957, 1981-1982, 1984, 2044, 2054->2056, 2065, 2069-2070, 2074, 2103-2107, 2109, 2114-2116, 2118->2127, 2121->2127, 2125-2126, 2128->exit, 2228->2225
src/bob_sase/enforcement.py           264     19    100      5    93%   153-154, 399, 450, 468, 492-493, 500-501, 508-509, 516-517, 524-525, 536-537, 542-543
src/bob_sase/for_bead.py              203      4     82      4    97%   254, 268, 286, 292
src/bob_sase/handoff.py               345    116    172     44    63%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 174-178, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py              2068    199    978    113    89%   338, 373, 400->398, 405, 423, 462-463, 497, 505->507, 531->exit, 699, 708, 729, 736, 774->780, 798, 807-808, 811-812, 853, 880, 882, 909-910, 913-915, 923-924, 929-930, 937, 953, 962-963, 965-966, 989-993, 1003, 1079, 1103->1114, 1106-1107, 1108->1114, 1148-1149, 1155, 1168-1170, 1174-1177, 1180, 1184-1187, 1225-1228, 1244->1249, 1260-1261, 1266, 1273-1274, 1295, 1348, 1349->1351, 1376, 1415, 1554, 1566, 1594, 1623-1640, 1736, 1750-1762, 1789, 1799-1802, 1809-1810, 1837-1838, 1903-1904, 1924-1938, 1943-1956, 2094, 2129, 2181-2182, 2221-2223, 2250, 2254, 2432, 2490, 2523, 2549, 2560-2561, 2700-2701, 2709-2719, 2843, 2848, 2866, 2875-2880, 2908-2909, 2912-2913, 2933, 2935->2940, 2994-2995, 3048-3049, 3077, 3078->3080, 3085-3096, 3107-3109, 3113-3114, 3115->3123, 3123->3125, 3141->3149, 3149->3151, 3158-3159, 3174-3175, 3198, 3289-3290, 3300-3305, 3338-3339, 3368, 3426, 3444, 3457, 3475->exit, 3528, 3602-3603, 3605, 3608->3607, 3633, 3641, 3643, 3645, 3648, 3651, 3654, 3661-3662, 3701, 3969, 4058, 4105, 4108->4107, 4143, 4162, 4163->4172, 4267, 4287, 4310-4317, 4476-4477
src/bob_sase/health.py                367     12    134     18    94%   155->157, 225, 239, 373, 597, 603, 792->794, 794->796, 830, 832, 851->853, 853->855, 867, 882, 904, 906, 929, 958->960
src/bob_sase/intake.py                433     14    190     18    94%   357->359, 544-545, 563, 615->exit, 758, 760->765, 839, 842, 849, 855->864, 858->860, 864->exit, 933-937, 946->922, 955->exit, 967->969, 1025->1027, 1046, 1054
src/bob_sase/journal.py               109      3     18      1    97%   71-72, 97
src/bob_sase/lane.py                  161      6     42      5    95%   153, 239, 319, 322->324, 329-331
src/bob_sase/late_links.py            269     10     80      6    95%   320-321, 371, 374, 410-411, 472, 549, 599-600
src/bob_sase/launch_gate.py           869     78    360     45    90%   326, 345, 496, 509->517, 550, 563, 578-579, 583-585, 598-599, 608-609, 651, 654-656, 663, 695-696, 706-708, 711, 724-730, 754, 763-764, 767-768, 774, 777-779, 796->802, 798->802, 805-806, 818, 875, 907-909, 914, 922-923, 925-926, 954->956, 971->exit, 984, 1010, 1030-1039, 1124, 1162->exit, 1171, 1176-1178, 1191-1202, 1252, 1262, 1307, 1326, 1358, 1452-1453, 1495->1497, 1508, 1510, 1523, 1528, 1530, 1555
src/bob_sase/ledger/rows.py           317      5     22      1    98%   143-144, 152-153, 224
src/bob_sase/ledger/store.py          653     12    178     10    97%   226, 438, 451, 453, 723-724, 851-852, 1006, 1347, 1353->1360, 1356, 1468
src/bob_sase/linked_copies.py         163      5     54      1    97%   123-124, 173-174, 245
src/bob_sase/linked_reports.py        114      6     44      6    92%   36, 79, 112->117, 127, 130-131, 157->159, 173
src/bob_sase/linked_section.py         91      3     28      3    95%   150, 171, 175
src/bob_sase/linked_tasks.py          381      3    130      4    99%   327->312, 442-443, 449->447, 541, 561->570
src/bob_sase/linked_walk.py            77      5     34      3    93%   67-68, 89, 125-127, 160->152
src/bob_sase/live_reach.py            229      5     82      4    97%   174, 315, 323, 362-363
src/bob_sase/live_updates.py          348     21     92     11    92%   250, 277, 281, 342, 358-360, 362, 368, 371-374, 419, 428, 660, 664-665, 669, 677-678, 763
src/bob_sase/logged_runs.py           185      8     72      7    94%   194->198, 238->242, 250-251, 263, 286, 290->280, 314-315, 347-348
src/bob_sase/macro_steps.py           321     29     76      9    90%   287-288, 299-300, 330-336, 352-355, 357-359, 403, 477-478, 489-490, 496, 544, 561-562, 567, 702-714, 893
src/bob_sase/mirror.py                480     17    184     11    95%   140-141, 148, 237, 239, 290, 320, 326, 393, 399, 477-478, 534-536, 567, 680
src/bob_sase/models.py                983     19    170     17    97%   130, 175, 213->217, 215->213, 445, 531, 533, 834, 849-850, 854, 858, 864, 1163, 1607, 1611, 1637, 1646, 1666->1662, 1808-1809, 1920
src/bob_sase/preclaim.py              125     18     66     13    81%   80, 120, 150, 172, 176->181, 180, 189-191, 195-196, 198, 219, 221, 232, 238, 246-254
src/bob_sase/previous_run.py           75      1     28      2    97%   162->157, 170
src/bob_sase/prompt.py                 76      0     26      1    99%   88->90
src/bob_sase/reactions.py             523     97    232     40    81%   178->exit, 200-203, 221, 249, 313-317, 322, 344-345, 354, 357-358, 360, 394, 409, 427-428, 458, 468, 472, 481, 511-513, 514->516, 528, 534-535, 538, 541, 545, 560-561, 563, 567, 569, 600-602, 608, 634->644, 648, 655-656, 715-718, 727, 747, 753, 773-774, 792-793, 801-802, 808-809, 826-828, 841-842, 846-847, 857-859, 866, 868-875, 878, 882-884, 912-914, 929-930, 932-933, 938-940, 949, 956, 970-972, 986
src/bob_sase/relink.py                213     41     84     19    78%   98, 103, 114, 123-144, 161->168, 164-165, 171->173, 206->215, 209, 212, 218, 282-283, 371, 374-375, 386->385, 388, 398, 401, 408, 414->416, 417, 429, 434
src/bob_sase/returns.py               134      1     44      1    99%   73
src/bob_sase/sase_api.py             2338    183    538     65    91%   218, 225-226, 232, 246-247, 254-255, 257->267, 281, 296-297, 303-304, 322-323, 336-337, 411, 433-434, 509-510, 609, 640, 643-644, 664->662, 678->676, 734, 738, 1286-1287, 1291, 1374-1375, 1382-1383, 1388, 1434, 1533, 1566, 1804, 1812, 1840->1868, 1845, 1850->1852, 1877, 1943, 2198, 2266-2267, 2349->2348, 2414, 2494, 2631->exit, 2645, 2736-2737, 2817-2819, 2959, 2984-2993, 3004-3018, 3109-3110, 3246, 3310, 3313, 3352, 3412, 3455->3457, 3513-3514, 3527-3532, 3550, 3553-3554, 3556, 3559, 3563->3565, 3565->3567, 3749-3750, 3796, 3802, 3843->3847, 3845->3844, 3880, 3900, 3988, 4051-4058, 4085-4086, 4180, 4184-4194, 4198, 4200, 4217, 4220, 4236, 4238, 4251-4265, 4276, 4280, 4292-4303, 4327, 4333-4351, 4381-4389, 4395-4398, 4434, 4440, 4451, 4453, 4476, 4478, 4483-4489, 4541, 4551, 4597, 4713-4715, 4736-4740, 4747-4751, 4788-4789, 4797-4798, 4806-4807, 4813-4817, 4831-4835
src/bob_sase/sase_block.py            278      7    122      6    97%   146, 251->261, 355->354, 434->436, 439, 465, 498-501
src/bob_sase/sase_client.py           210      5     52      4    97%   85, 179, 204, 339, 402
src/bob_sase/scan.py                  285      6    110      5    97%   402-404, 427->445, 528-529, 561, 674
src/bob_sase/store.py                 334     13    114     11    94%   173, 382, 529, 546, 560, 564, 568-572, 640, 660, 690, 734->733, 779
src/bob_sase/swarm_owner.py            60      3     20      1    95%   115, 123-124
src/bob_sase/task_types.py             92      2     40      2    97%   262->268, 265-267
src/bob_sase/tick.py                  264      5     34      2    98%   231, 580, 651-653
src/bob_sase/visibility.py            315     16    124      8    95%   221, 260, 271, 299->298, 327->333, 360-361, 429-430, 453, 470-471, 480, 486-487, 498, 505-506
-------------------------------------------------------------------------------
TOTAL                               20506   1221   7020    672    93%

18 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.61%
========= 4526 passed, 187 skipped, 79 warnings in 1475.64s (0:24:35) ==========
succeeded  exit=0  duration=1481146ms

