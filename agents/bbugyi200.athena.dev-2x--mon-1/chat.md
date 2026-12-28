# Chat History - ace-run (dev-2x--mon-1)

- **TIMESTAMP:** 2026-12-27 21:45:07 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** dev-2x--mon-1

## Prompt

sase monitor start --command 'export SASE_PYTHON_PATH="$PWD/../sase"\nexport SASE_RUST_CORE_PATH="$PWD/../../gh/sase-org/sase-core"\ncrash_status=0\nBOB_E2E_BIN="$PWD/.venv/bob-e2e-debug" just e2e tests/e2e/test_crash_suite.py -q --tb=short || crash_status=$?\necho "Debug Bob crash suite exit $crash_status"\ncheck_status=0\nsase tool run check || check_status=$?\necho "Full check exit $check_status, debug crash suite exit $crash_status"\nif [ "$check_status" != 0 ]; then exit "$check_status"; fi\nexit "$crash_status"' --reason 'Verify dev-2x with debug Bob and the full sase-bob check after repairing the crash, macro, and redo tests'

## Response

sase tool run eb3ca26405569ddb8faec3d1e624e36c
using BOB_E2E_BIN=/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/bob-e2e-debug
......................                                                   [100%]
22 passed in 56.06s
Debug Bob crash suite exit 0
sase tool run 3e9d5ee79ac504b3c4d99773aa6a6256
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/ruff format --check src/ tests/
190 files already formatted
.venv/bin/mypy
Success: no issues found in 64 source files
.venv/bin/pytest --cov --cov-report=term-missing 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collected 3871 items

tests/e2e/test_agent_waits.py ssssssssssss                               [  0%]
tests/e2e/test_crash_suite.py ssssssssssssssssssssss                     [  0%]
tests/e2e/test_linked_tasks.py sssssss                                   [  1%]
tests/e2e/test_live_updates.py sss                                       [  1%]
tests/e2e/test_machine_hosts.py s                                        [  1%]
tests/e2e/test_mail.py sssssss                                           [  1%]
tests/e2e/test_privacy_timing.py sssssssss                               [  1%]
tests/e2e/test_questions.py ssss                                         [  1%]
tests/e2e/test_quiet_heartbeats.py s                                     [  1%]
tests/e2e/test_real_sase_authority.py sssssss                            [  1%]
tests/e2e/test_real_sase_blocks.py s                                     [  1%]
tests/e2e/test_real_sase_capture.py sss                                  [  1%]
tests/e2e/test_real_sase_claim.py s                                      [  2%]
tests/e2e/test_real_sase_close.py s                                      [  2%]
tests/e2e/test_real_sase_completion.py ss                                [  2%]
tests/e2e/test_real_sase_fixture.py sss                                  [  2%]
tests/e2e/test_real_sase_gateway.py ssssss                               [  2%]
tests/e2e/test_real_sase_instructions.py s                               [  2%]
tests/e2e/test_real_sase_live.py ss                                      [  2%]
tests/e2e/test_real_sase_mirror.py s                                     [  2%]
tests/e2e/test_real_sase_plans.py ssssssssss                             [  2%]
tests/e2e/test_real_sase_privacy.py sssssss                              [  2%]
tests/e2e/test_real_sase_redo.py s                                       [  2%]
tests/e2e/test_real_sase_research.py ssssssssss                          [  3%]
tests/e2e/test_real_sase_routes.py ssss                                  [  3%]
tests/e2e/test_real_sase_sandbox.py sss                                  [  3%]
tests/e2e/test_worker_leaves.py ...........                              [  3%]
tests/test_add.py ...........................................            [  4%]
tests/test_answer.py .................                                   [  5%]
tests/test_asks.py ..................................................... [  6%]
........................................................................ [  8%]
..................                                                       [  8%]
tests/test_attach.py ............................                        [  9%]
tests/test_bob_client.py ............................................... [ 10%]
........................................................................ [ 12%]
..................................                                       [ 13%]
tests/test_bridge.py ....................                                [ 14%]
tests/test_cancel.py ................................................... [ 15%]
......................................                                   [ 16%]
tests/test_claim.py .................................................... [ 17%]
........................................................................ [ 19%]
................................................                         [ 20%]
tests/test_claim_integration.py ...........                              [ 21%]
tests/test_cli.py ...................................................... [ 22%]
..................                                                       [ 22%]
tests/test_config.py ................................................... [ 24%]
............................                                             [ 24%]
tests/test_draft.py .................................................... [ 26%]
........................................................................ [ 28%]
........................................................................ [ 30%]
..........................................................               [ 31%]
tests/test_enforcement.py ..............................                 [ 32%]
tests/test_entry_points.py ...........                                   [ 32%]
tests/test_evidence_links.py ...............................             [ 33%]
tests/test_for_bead.py ................................................. [ 34%]
.............................................................            [ 36%]
tests/test_gateway.py .........                                          [ 36%]
tests/test_grant_harvest.py ............................................ [ 37%]
........................................                                 [ 38%]
tests/test_handoff.py ......................                             [ 39%]
tests/test_harvest.py .................................................. [ 40%]
........................................................................ [ 42%]
........................................................................ [ 44%]
........................................................................ [ 46%]
........................................................................ [ 47%]
..........                                                               [ 48%]
tests/test_intake.py ................................................... [ 49%]
............................................                             [ 50%]
tests/test_lane.py .................................                     [ 51%]
tests/test_late_links.py ............................................... [ 52%]
.......................                                                  [ 53%]
tests/test_launch_and_fanout.py ........................................ [ 54%]
...........                                                              [ 54%]
tests/test_launch_gate.py .............................................. [ 55%]
.......................................................................  [ 57%]
tests/test_ledger.py ................................................... [ 58%]
........................................................................ [ 60%]
..............................                                           [ 61%]
tests/test_linked_copies.py ........................                     [ 62%]
tests/test_linked_section.py .....................................       [ 63%]
tests/test_linked_tasks.py .........................................     [ 64%]
tests/test_live_reach.py ............................................... [ 65%]
..                                                                       [ 65%]
tests/test_live_updates.py ............................................. [ 66%]
............................                                             [ 67%]
tests/test_machine_routing.py ............................               [ 68%]
tests/test_macro_steps.py .............................................. [ 69%]
..............................                                           [ 70%]
tests/test_macro_workflow.py ..............                              [ 70%]
tests/test_mail.py ...........                                           [ 70%]
tests/test_mirror.py ................................................... [ 72%]
.........................................................                [ 73%]
tests/test_mirror_tooling.py ..................                          [ 73%]
tests/test_models.py ................................................... [ 75%]
...........................................................              [ 76%]
tests/test_preview_area_check.py ....................................... [ 77%]
..........                                                               [ 78%]
tests/test_prompt_and_journal.py ..............................          [ 78%]
tests/test_quiet_heartbeats.py ............                              [ 79%]
tests/test_reactions.py ................................................ [ 80%]
.............................                                            [ 81%]
tests/test_relink.py ....................                                [ 81%]
tests/test_returns.py ............................                       [ 82%]
tests/test_run_reads.py ........................                         [ 83%]
tests/test_sase_api.py ................................................. [ 84%]
........................................................................ [ 86%]
........................................................................ [ 88%]
......................                                                   [ 88%]
tests/test_sase_block.py ............................................    [ 89%]
tests/test_sase_client.py ....................                           [ 90%]
tests/test_scan.py ..................................................... [ 91%]
.......................................................                  [ 93%]
tests/test_section_round_trip.py ............                            [ 93%]
tests/test_section_split.py ............................................ [ 94%]
...........................................................              [ 95%]
tests/test_start_times.py ..............                                 [ 96%]
tests/test_store.py .................................................... [ 97%]
..........                                                               [ 97%]
tests/test_swarm_owner.py .................                              [ 98%]
tests/test_task_types.py ............................                    [ 99%]
tests/test_tick.py .......................                               [ 99%]
tests/test_tick_world.py ..                                              [ 99%]
tests/test_waits.py .........                                            [100%]

=============================== warnings summary ===============================
tests/test_grant_harvest.py::test_real_bindings_restart_mid_launch_resumes_once_without_an_alert
tests/test_grant_harvest.py::test_real_bindings_expired_resume_alerts_exactly_once
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1871337) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_backfill_writes_missing_size_and_visibility
  <string>:4: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286748f100>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a246d0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24040>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24130>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:280: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a244f0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713fa60>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a26d40>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a258a0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24220>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24400>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a26f20>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24f40>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a249a0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a26b60>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713ea70>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713f2e0>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713f970>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713f880>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713fb50>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713d030>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a27a60>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a26200>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a25f30>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a27010>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a27c40>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a27880>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a27b50>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1c400>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/rows.py:493: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1e6b0>
    @classmethod
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1d8a0>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1d6c0>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1d300>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1e020>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1cf40>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1db70>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:356: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1f2e0>
    return next(i for i, t in enumerate(twins) if t is task)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1e7a0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1f6a0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1e890>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1f5b0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1f3d0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1f010>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1ef20>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_under_gate_and_approved_claims_for_gates_stage
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:370: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1fe20>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286713e110>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a26980>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1c8b0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1dc60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1fa60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866748310>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866a24e50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866b1cb80>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866748040>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674b880>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-None]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866d518a0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866d51990>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866d51a80>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674bd30>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f28667496c0>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866749e40>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674be20>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f28667489a0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674b3d0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674a200>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674a110>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674b100>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674a7a0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f28667493f0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866748c70>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866749f30>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674b4c0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866749d50>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f2866748f40>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:203: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674b6a0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_five_live_requests_in_two_projects_cost_two_stores_and_one_index_read
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:203: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f28667494e0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_sase_api.py::test_redo_publishes_one_blocked_target_in_one_commit[delivered]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/sdd/agent_urls.py:31: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286674bc40>
    class AgentUrlLookup:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_sase_api.py::test_redo_publishes_one_blocked_target_in_one_commit[delivered]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/sdd/agent_urls.py:31: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f286748eb60>
    class AgentUrlLookup:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================================ tests coverage ================================
_______________ coverage: platform linux, python 3.14.7-final-0 ________________

Name                                Stmts   Miss Branch BrPart  Cover   Missing
-------------------------------------------------------------------------------
src/bob_sase/__main__.py                3      3      0      0     0%   3-7
src/bob_sase/add.py                   107     10     34      5    89%   43-45, 53, 76-77, 81-82, 110, 114->118, 166
src/bob_sase/block_reservation.py      76      2     30      2    96%   58, 163
src/bob_sase/bob_client.py            481     23    148     19    93%   282-283, 286, 292-293, 302-303, 356, 364, 393, 456, 458, 471, 480, 486, 961->963, 1024, 1036, 1040, 1046, 1051, 1053, 1057, 1140
src/bob_sase/bridge.py                188      3     58      3    98%   308, 315, 479
src/bob_sase/cancel.py                260     14     98      7    93%   354-355, 358-361, 364-365, 388-390, 416, 417->422, 467, 473
src/bob_sase/capture.py                96      6     36      5    92%   35, 95, 105, 110-111, 183
src/bob_sase/claim.py                 714     40    332     26    92%   325, 734->738, 735->734, 844, 1194->1196, 1276, 1302, 1354, 1394, 1458, 1478-1482, 1571, 1641, 1674, 1681, 1701, 1706, 1724, 1729-1743, 1803-1805, 1858->1864, 1899->1958, 1905, 2040, 2050, 2148, 2155-2162, 2239
src/bob_sase/cli.py                   251      6     82      6    96%   475, 477, 498, 715-716, 722, 749->752
src/bob_sase/commands.py              794     50    272     24    92%   343, 347, 351->exit, 656->658, 659-660, 671-674, 677, 679, 734, 753, 1061-1062, 1101->1103, 1152, 1177, 1190-1191, 1272-1273, 1279-1280, 1291, 1360, 1409, 1436-1438, 1479-1484, 1505, 1553-1556, 1574->1582, 1637, 1829-1830, 1868-1869, 1871, 1897-1901, 1903, 1915
src/bob_sase/config.py                303      3    106      2    99%   333-336, 610
src/bob_sase/draft.py                 794     65    356     45    90%   357-359, 362-364, 445-447, 529, 584, 586, 732, 739, 747, 1427, 1430, 1481-1491, 1559, 1571, 1583, 1587, 1589, 1598-1602, 1604, 1661, 1681, 1683, 1685, 1699, 1754, 1767, 1769->1771, 1794, 1836, 1856, 1876, 1884, 1891-1892, 1902, 1907, 1917-1918, 1920, 1959, 1985, 1989-1990, 1994, 2033-2037, 2039, 2044-2046, 2048->2057, 2051->2057, 2055-2056, 2058->exit, 2135->2132
src/bob_sase/enforcement.py           258     17    100      5    94%   390, 441, 459, 483-484, 491-492, 499-500, 507-508, 515-516, 527-528, 533-534
src/bob_sase/for_bead.py              191      4     70      4    97%   252, 266, 279, 285
src/bob_sase/handoff.py               345    116    172     44    63%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 174-178, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py              1852    214    872    106    87%   342, 369->367, 374, 392, 398, 429-430, 459, 467->469, 481-482, 493->exit, 521-555, 573, 582-583, 586-587, 628, 655, 657, 684-685, 688-690, 698-699, 704-705, 712, 728, 737-738, 740-741, 764-768, 778, 854, 878->889, 881-882, 883->889, 923-924, 930, 943-945, 949-952, 955, 959-962, 1000-1003, 1019->1024, 1035-1036, 1041, 1048-1049, 1070, 1123, 1124->1126, 1151, 1308, 1320, 1362-1379, 1473, 1487-1499, 1526, 1536-1539, 1546-1547, 1574-1575, 1640-1641, 1661-1675, 1680-1693, 1828, 1880-1881, 1920-1922, 1949, 1953, 1993, 2119, 2164, 2197, 2223, 2234-2235, 2367-2368, 2376-2386, 2510, 2515, 2533, 2542-2547, 2575-2576, 2579-2580, 2600, 2602->2607, 2650-2651, 2699-2700, 2725-2728, 2729->2731, 2736-2747, 2758-2760, 2764-2765, 2766->2774, 2774->2776, 2792->2800, 2800->2802, 2809-2810, 2825-2826, 2848, 2942-2947, 2995, 3024-3025, 3053, 3062, 3071, 3084, 3102->exit, 3155, 3229-3230, 3232, 3235->3234, 3260, 3268, 3270, 3272, 3275, 3278, 3281, 3288-3289, 3328, 3421, 3549, 3596, 3599->3598, 3634, 3653, 3654->3663, 3758, 3778, 3801-3808, 3862-3863, 3954-3955
src/bob_sase/health.py                346     12    126     18    94%   152->154, 222, 236, 361, 576, 582, 736->738, 738->740, 774, 776, 795->797, 797->799, 811, 826, 848, 850, 873, 902->904
src/bob_sase/intake.py                394     10    156     12    96%   350->352, 551, 717, 719->724, 795, 800->exit, 870->858, 892-894, 899-900, 911->913, 980, 988
src/bob_sase/journal.py               109      3     18      1    97%   71-72, 97
src/bob_sase/lane.py                  158      6     42      5    94%   153, 239, 310, 313->315, 320-322
src/bob_sase/late_links.py            252      7     70      4    97%   318-319, 351, 354, 489, 539-540
src/bob_sase/launch_gate.py           869     78    360     45    90%   326, 345, 496, 509->517, 550, 563, 578-579, 583-585, 598-599, 608-609, 651, 654-656, 663, 695-696, 706-708, 711, 724-730, 754, 763-764, 767-768, 774, 777-779, 796->802, 798->802, 805-806, 818, 875, 907-909, 914, 922-923, 925-926, 954->956, 971->exit, 984, 1010, 1030-1039, 1123, 1161->exit, 1170, 1175-1177, 1190-1201, 1251, 1261, 1306, 1325, 1357, 1451-1452, 1494->1496, 1507, 1509, 1522, 1527, 1529, 1554
src/bob_sase/ledger/rows.py           299      4     16      0    99%   142-143, 151-152
src/bob_sase/ledger/store.py          606     11    156      9    97%   226, 440, 442, 712-713, 840-841, 993, 1290, 1296->1303, 1299, 1396
src/bob_sase/linked_tasks.py          230      0     72      1    99%   213->201
src/bob_sase/live_reach.py            227      4     80      3    98%   313, 321, 360-361
src/bob_sase/live_updates.py          338     20     86     10    92%   245, 274, 335, 351-353, 355, 361, 364-367, 412, 421, 636, 640-641, 645, 653-654, 734
src/bob_sase/macro_steps.py           319     29     74      9    90%   287-288, 299-300, 330-336, 352-355, 357-359, 403, 477-478, 489-490, 496, 544, 559-560, 565, 700-712, 891
src/bob_sase/mirror.py                448     17    172     11    95%   127-128, 135, 221, 223, 255, 285, 291, 358, 364, 439-440, 496-498, 517, 626
src/bob_sase/models.py                922     19    168     17    97%   130, 175, 213->217, 215->213, 415, 501, 503, 804, 819-820, 824, 828, 834, 1133, 1487, 1491, 1517, 1526, 1546->1542, 1676-1677, 1785
src/bob_sase/preclaim.py              114     19     60     14    78%   96, 120, 144, 150, 156->161, 160, 169-171, 175-176, 178, 184, 191, 193, 204, 210, 218-226
src/bob_sase/prompt.py                 76      0     26      1    99%   88->90
src/bob_sase/reactions.py             523    100    232     40    81%   177->exit, 191-193, 199-202, 218, 246, 310-314, 319, 341-342, 351, 354-355, 357, 391, 406, 424-425, 455, 465, 469, 478, 508-510, 511->513, 525, 531-532, 535, 538, 542, 557-558, 560, 564, 566, 597-599, 605, 631->640, 644, 651-652, 711-714, 723, 743, 749, 769-770, 788-789, 797-798, 804-805, 822-824, 837-838, 842-843, 853-855, 862, 864-871, 874, 878-880, 908-910, 925-926, 928-929, 934-936, 945, 952, 966-968, 982
src/bob_sase/relink.py                213     41     84     19    78%   98, 103, 114, 123-144, 161->168, 164-165, 171->173, 206->215, 209, 212, 218, 282-283, 371, 374-375, 386->385, 388, 398, 401, 408, 414->416, 417, 429, 434
src/bob_sase/returns.py               134      1     44      1    99%   73
src/bob_sase/sase_api.py             2156    164    504     59    91%   191, 213-214, 379, 410, 413-414, 434->432, 448->446, 504, 508, 1016-1017, 1021, 1104-1105, 1112-1113, 1118, 1164, 1260, 1291, 1531, 1539, 1567->1595, 1572, 1577->1579, 1604, 1662, 1910, 1978-1979, 2046->2045, 2181, 2284->exit, 2298, 2381-2382, 2416-2417, 2462-2464, 2621-2630, 2641-2655, 2684, 2746-2747, 2865-2870, 2936, 2975->2977, 3033-3034, 3047-3052, 3070, 3073-3074, 3076, 3079, 3083->3085, 3085->3087, 3269-3270, 3316, 3322, 3363->3367, 3365->3364, 3400, 3420, 3508, 3571-3578, 3605-3606, 3700, 3704-3714, 3718, 3720, 3737, 3740, 3756, 3758, 3771-3785, 3796, 3800, 3812-3823, 3847, 3853-3871, 3901-3909, 3915-3918, 3954, 3960, 3971, 3973, 3996, 3998, 4003-4009, 4061, 4071, 4117, 4233-4235, 4256-4260, 4267-4271, 4308-4309, 4317-4318, 4326-4327, 4333-4337, 4351-4355
src/bob_sase/sase_block.py            262      7    120      6    97%   146, 251->261, 343->342, 422->424, 427, 453, 463-466
src/bob_sase/sase_client.py           210      5     52      4    97%   85, 179, 204, 339, 402
src/bob_sase/scan.py                  282      6    110      5    97%   390-392, 415->433, 516-517, 549, 662
src/bob_sase/store.py                 326     13    112     11    94%   173, 382, 512, 529, 543, 547, 551-555, 623, 643, 673, 717->716, 762
src/bob_sase/swarm_owner.py            60      3     20      1    95%   115, 123-124
src/bob_sase/task_types.py             91      2     40      2    97%   253->259, 256-258
src/bob_sase/tick.py                  258      9     32      3    96%   563, 584-586, 590, 596, 634-636
src/bob_sase/visibility.py            292     16    112      8    94%   214, 253, 264, 292->291, 313-314, 372-373, 382->384, 396, 412-413, 422, 428-429, 440, 447-448
-------------------------------------------------------------------------------
TOTAL                               18466   1182   6216    622    92%

20 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.08%
========= 3742 passed, 129 skipped, 79 warnings in 1877.18s (0:31:17) ==========
succeeded  exit=0  duration=1883099ms
Full check exit 0, debug crash suite exit 0
succeeded  exit=0  duration=1941954ms

