# Chat History - ace-run (dev-4f.1.5--mon-0)

- **TIMESTAMP:** 2026-12-31 02:44:38 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-4f.1.5--mon-0

## Prompt

sase monitor start --command 'sase tool run check' --reason 'Run sase tool run check in sase-bob for dev-4f.1.5 after removing unused Path import'

## Response

sase tool run c480cbcc8fbebc675edb34e1d39b2f8c
sase: waiting for a check slot (limit 2: 2 running, 3 ahead)
sase: waiting for a check slot (limit 2: 1 running, 3 ahead)
sase: waiting for a check slot (limit 2: 2 running, 2 ahead)
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 1 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 36m 20s
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/ruff format --check src/ tests/
224 files already formatted
.venv/bin/mypy
Success: no issues found in 72 source files
.venv/bin/pytest --cov --cov-report=term-missing 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collected 4982 items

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
tests/e2e/test_real_sase_agent_log.py sss                                [  1%]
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
tests/e2e/test_real_sase_plans.py sssssssssssssss                        [  2%]
tests/e2e/test_real_sase_privacy.py sssssss                              [  2%]
tests/e2e/test_real_sase_redo.py s                                       [  2%]
tests/e2e/test_real_sase_research.py ssssssssss                          [  3%]
tests/e2e/test_real_sase_routes.py ssss                                  [  3%]
tests/e2e/test_real_sase_sandbox.py sss                                  [  3%]
tests/e2e/test_real_sase_takeover.py sssssssss                           [  3%]
tests/e2e/test_real_sase_works_on.py sssssssssssssssssssssss             [  3%]
tests/e2e/test_takeover.py sssss                                         [  4%]
tests/e2e/test_worker_leaves.py ...........                              [  4%]
tests/test_add.py ...........................................            [  5%]
tests/test_answer.py .................                                   [  5%]
tests/test_asks.py ..................................................... [  6%]
........................................................................ [  7%]
........................................................................ [  9%]
........................................................................ [ 10%]
........................................................................ [ 12%]
..........                                                               [ 12%]
tests/test_attach.py ............................                        [ 13%]
tests/test_bob_client.py ............................................... [ 13%]
........................................................................ [ 15%]
.................................................                        [ 16%]
tests/test_bridge.py ....................                                [ 16%]
tests/test_cancel.py ................................................... [ 17%]
..........................................                               [ 18%]
tests/test_claim.py .................................................... [ 19%]
........................................................................ [ 21%]
.............................................................            [ 22%]
tests/test_claim_bead.py ............................................... [ 23%]
................................                                         [ 23%]
tests/test_claim_integration.py ...........                              [ 24%]
tests/test_cli.py ...................................................... [ 25%]
......................                                                   [ 25%]
tests/test_config.py ................................................... [ 26%]
.................................                                        [ 27%]
tests/test_draft.py .................................................... [ 28%]
........................................................................ [ 29%]
........................................................................ [ 31%]
..................................................................       [ 32%]
tests/test_enforcement.py ..............................                 [ 33%]
tests/test_entry_points.py ...........                                   [ 33%]
tests/test_evidence_links.py ...............................             [ 34%]
tests/test_for_bead.py ................................................. [ 35%]
.....................................................................    [ 36%]
tests/test_gateway.py ..............                                     [ 36%]
tests/test_grant_harvest.py ............................................ [ 37%]
...............................................                          [ 38%]
tests/test_handoff.py ......................                             [ 39%]
tests/test_harvest.py .................................................. [ 40%]
........................................................................ [ 41%]
........................................................................ [ 42%]
........................................................................ [ 44%]
........................................................................ [ 45%]
..............................................................           [ 47%]
tests/test_install_recipe.py .........................                   [ 47%]
tests/test_intake.py ................................................... [ 48%]
................................................                         [ 49%]
tests/test_lane.py .................................                     [ 50%]
tests/test_late_links.py ............................................... [ 51%]
.......................................                                  [ 51%]
tests/test_launch_and_fanout.py ........................................ [ 52%]
...........                                                              [ 52%]
tests/test_launch_gate.py .............................................. [ 53%]
........................................................................ [ 55%]
...                                                                      [ 55%]
tests/test_launch_refusal.py ....................................        [ 56%]
tests/test_ledger.py ................................................... [ 57%]
........................................................................ [ 58%]
............................................................             [ 59%]
tests/test_linked_copies.py ........................                     [ 60%]
tests/test_linked_plans.py ...............                               [ 60%]
tests/test_linked_reports.py ........................................... [ 61%]
....                                                                     [ 61%]
tests/test_linked_section.py .....................................       [ 62%]
tests/test_linked_tasks.py ............................................. [ 63%]
.                                                                        [ 63%]
tests/test_linked_walk.py ..................                             [ 63%]
tests/test_live_reach.py ............................................... [ 64%]
..                                                                       [ 64%]
tests/test_live_updates.py ............................................. [ 65%]
...................................                                      [ 66%]
tests/test_logged_runs.py .............................................. [ 67%]
.................................................                        [ 68%]
tests/test_machine_routing.py ............................               [ 68%]
tests/test_macro_steps.py .............................................. [ 69%]
...............................                                          [ 70%]
tests/test_macro_workflow.py ..............                              [ 70%]
tests/test_mail.py ...........                                           [ 70%]
tests/test_mirror.py ................................................... [ 71%]
...........................................................              [ 72%]
tests/test_mirror_tooling.py ....................                        [ 73%]
tests/test_models.py ................................................... [ 74%]
............................................................             [ 75%]
tests/test_next_run.py ................................................. [ 76%]
.                                                                        [ 76%]
tests/test_preview_area_check.py ....................................... [ 77%]
.................                                                        [ 77%]
tests/test_prompt_and_journal.py ................................        [ 78%]
tests/test_quiet_heartbeats.py ............                              [ 78%]
tests/test_reactions.py ................................................ [ 79%]
...............................                                          [ 80%]
tests/test_relink.py ....................                                [ 80%]
tests/test_rest.py ..................................................... [ 81%]
.......................................                                  [ 82%]
tests/test_returns.py ............................                       [ 82%]
tests/test_run_reads.py ..........................                       [ 83%]
tests/test_sase_api.py ................................................. [ 84%]
........................................................................ [ 85%]
........................................................................ [ 87%]
.............................................................            [ 88%]
tests/test_sase_block.py .............................................   [ 89%]
tests/test_sase_client.py ....................                           [ 89%]
tests/test_scan.py ..................................................... [ 90%]
.......................................................                  [ 91%]
tests/test_section_round_trip.py ............                            [ 92%]
tests/test_section_split.py ............................................ [ 93%]
............................................................             [ 94%]
tests/test_standing_review.py .......                                    [ 94%]
tests/test_start_times.py ..............                                 [ 94%]
tests/test_store.py .................................................... [ 95%]
..........                                                               [ 95%]
tests/test_swarm_owner.py .................                              [ 96%]
tests/test_swarm_preview.py ............................................ [ 97%]
........                                                                 [ 97%]
tests/test_takeover.py .....................................             [ 98%]
tests/test_task_types.py ..............................                  [ 98%]
tests/test_tick.py .......................                               [ 99%]
tests/test_tick_world.py ..                                              [ 99%]
tests/test_waits.py .........                                            [ 99%]
tests/test_withdrawal.py ..............................                  [100%]

=============================== warnings summary ===============================
tests/test_grant_harvest.py::test_real_bindings_restart_mid_launch_resumes_once_without_an_alert
tests/test_grant_harvest.py::test_real_bindings_expired_resume_alerts_exactly_once
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1327225) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746f1b100>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746dff1f0>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_accept_ignores_non_review
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4747c4ba60>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c456c0>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c455d0>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c47f10>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c472e0>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c47970>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_under_approved_revokes_grant
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1438: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b4040>
    return tuple(req for req in found if not req.is_terminal or req.cleanup_pending)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b45e0>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c466b0>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b4310>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b47c0>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b4a90>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_refuses_duplicate_approved_reservation_facts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/linked_copies.py:63: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b4d60>
    def plan_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:385: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b5c60>
    def observations(self, *states: LedgerState) -> tuple[Observation, ...]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:385: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b5f30>
    def observations(self, *states: LedgerState) -> tuple[Observation, ...]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:385: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b5990>
    def observations(self, *states: LedgerState) -> tuple[Observation, ...]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_does_not_cancel_other_shared_gate_members
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:385: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b6200>
    def observations(self, *states: LedgerState) -> tuple[Observation, ...]:
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b65c0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b6890>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b6b60>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_recovers_when_gate_cancel_commits_before_ledger_write
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b6e30>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b73d0>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b76a0>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b7970>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b7c40>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b7f10>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d04f0>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_mints_n_plus_one_with_feedback_and_link
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:668: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d0220>
    def unwrap(func, *, stop=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c46020>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b46d0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b53f0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b62f0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468b7100>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d07c0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d0a90>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d0d60>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d1030>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d1300>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d15d0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d18a0>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d1b70>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:299: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d1e40>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c46a70>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c47d30>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c47880>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c471f0>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c46890>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c45f30>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/tokens.py:98: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d2c50>
    def __init__(self, value, plain, start_mark, end_mark, style=None):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d2110>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d23e0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d34c0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d3b50>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47471172e0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4747114310>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4747115030>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47471154e0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c47790>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c46f20>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c454e0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746dffb50>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746c457b0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746dff6a0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba88b0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1432: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba84f0>
    rows = self._conn.execute(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba8220>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba8d60>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba9030>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba9300>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_rest.py::test_the_hourly_check_for_late_links_ends_a_rest
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47471146d0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_rest.py::test_the_hourly_check_for_late_links_ends_a_rest
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4746ba8b80>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d2f20>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d3970>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4747114a90>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d3a60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f47468d3790>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_a_broken_store_leaves_the_other_projects_harvest_unchanged
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_14/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f4747d974c0>
    payload = binding(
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
src/bob_sase/block_reservation.py     147      3     68      3    97%   71, 176, 284
src/bob_sase/bob_client.py            496     23    156     19    94%   282-283, 286, 292-293, 302-303, 356, 364, 393, 456, 458, 471, 480, 486, 990->992, 1053, 1065, 1069, 1075, 1080, 1082, 1086, 1169
src/bob_sase/bridge.py                188      3     58      3    98%   308, 315, 479
src/bob_sase/cancel.py                308     14    102      6    94%   402-403, 406-409, 414-415, 438-440, 466, 527, 533
src/bob_sase/capture.py                96      6     36      5    92%   35, 95, 105, 110-111, 183
src/bob_sase/claim.py                 730     41    340     27    92%   339, 725, 784->788, 785->784, 894, 1264->1266, 1346, 1372, 1424, 1465, 1529, 1549-1553, 1643, 1713, 1746, 1753, 1773, 1779, 1799, 1804-1818, 1882-1884, 1937->1943, 1981->2040, 1987, 2122, 2132, 2230, 2237-2244, 2321
src/bob_sase/claim_bead.py            330      2    140      4    99%   474->493, 895->893, 897, 982
src/bob_sase/cli.py                   251      6     82      6    96%   495, 497, 518, 735-736, 742, 769->772
src/bob_sase/commands.py              904     49    330     25    93%   350, 354, 358->exit, 671->673, 674-675, 686-689, 692, 694, 749, 1138->1140, 1190->1192, 1254-1255, 1303->1305, 1354, 1379, 1392-1393, 1480-1481, 1487-1488, 1499, 1569, 1623, 1651-1653, 1694-1699, 1720, 1768-1771, 1789->1797, 1852, 2044-2045, 2083-2084, 2086, 2112-2116, 2118, 2130
src/bob_sase/config.py                329      3    116      2    99%   358-361, 662
src/bob_sase/draft.py                 831     52    370     41    92%   378-380, 383-385, 468-470, 555, 610, 612, 753, 760, 768, 1516, 1584, 1598, 1687, 1699, 1703, 1705, 1716, 1720, 1758, 1770, 1791, 1793, 1809, 1871, 1891->1893, 1909, 1947, 1955, 1962-1963, 1979, 2003-2004, 2006, 2066, 2076->2078, 2087, 2091-2092, 2096, 2125-2129, 2131, 2136-2138, 2140->2149, 2143->2149, 2147-2148, 2150->exit, 2276->2273
src/bob_sase/enforcement.py           264     19    100      5    93%   153-154, 399, 450, 468, 492-493, 500-501, 508-509, 516-517, 524-525, 536-537, 542-543
src/bob_sase/for_bead.py              203      4     82      4    97%   254, 268, 286, 292
src/bob_sase/handoff.py               345    116    172     44    63%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 174-178, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py              2216    198   1042    113    90%   392, 434->432, 439, 457, 504-505, 539, 553->555, 579->exit, 747, 756, 777, 784, 822->828, 857-858, 861-862, 904, 931, 933, 961-962, 965-967, 976-977, 982-983, 990, 1006, 1015-1016, 1050-1054, 1064, 1158-1159, 1165, 1179-1180, 1210, 1316, 1347-1348, 1349->1356, 1395-1396, 1402, 1415-1417, 1421-1424, 1427, 1434, 1472-1475, 1512-1513, 1518, 1525-1526, 1547, 1605, 1606->1608, 1633, 1672, 1811, 1823, 1851, 1880-1897, 1993, 2007-2019, 2046, 2056-2059, 2066-2067, 2094-2095, 2160-2161, 2181-2195, 2200-2213, 2351, 2386, 2438-2439, 2478-2480, 2507, 2511, 2689, 2747, 2780, 2806, 2817-2818, 2957-2958, 2966-2976, 3100, 3105, 3123, 3132-3137, 3165-3166, 3169-3170, 3190, 3192->3197, 3251-3252, 3305-3306, 3334, 3335->3337, 3342-3353, 3364-3366, 3370-3371, 3372->3380, 3380->3382, 3398->3406, 3406->3408, 3415-3416, 3431-3432, 3455, 3546-3547, 3557-3562, 3595-3596, 3625, 3668, 3685, 3703, 3734->exit, 3787, 3861-3862, 3864, 3867->3866, 3892, 3900, 3902, 3904, 3907, 3910, 3913, 3920-3921, 3961, 4263, 4352, 4399, 4402->4401, 4437, 4456, 4457->4466, 4561, 4581, 4604-4611, 4770-4771
src/bob_sase/health.py                367     12    134     18    94%   155->157, 225, 239, 373, 597, 603, 792->794, 794->796, 830, 832, 851->853, 853->855, 867, 882, 904, 906, 929, 958->960
src/bob_sase/intake.py                435     14    190     18    94%   372->374, 560-561, 579, 631->exit, 774, 776->781, 855, 858, 865, 871->880, 874->876, 880->exit, 949-953, 962->938, 971->exit, 983->985, 1041->1043, 1062, 1070
src/bob_sase/journal.py               109      3     18      1    97%   71-72, 97
src/bob_sase/lane.py                  161      6     42      5    95%   153, 239, 319, 322->324, 329-331
src/bob_sase/late_links.py            269     10     80      6    95%   320-321, 371, 374, 410-411, 472, 549, 599-600
src/bob_sase/launch_gate.py           906     80    382     44    90%   329, 348, 499, 512->521, 562, 574, 590-591, 595-597, 614-615, 624-625, 635, 640-641, 678-680, 687, 719-720, 732-734, 737, 750-756, 780, 789-790, 793-794, 800, 803-805, 822->828, 824->828, 831-832, 844, 901, 947-949, 952, 956, 964-965, 967-968, 1013->exit, 1026, 1052, 1074-1083, 1168, 1206->exit, 1215, 1220-1222, 1235-1246, 1298, 1308, 1351, 1370, 1401, 1495-1496, 1538->1540, 1553, 1566, 1571, 1573, 1598
src/bob_sase/launch_refusal.py         38      3     10      1    92%   33, 38-39
src/bob_sase/ledger/rows.py           317      5     22      1    98%   143-144, 152-153, 224
src/bob_sase/ledger/store.py          666     12    180     10    97%   229, 454, 467, 469, 739-740, 867-868, 1022, 1363, 1369->1376, 1372, 1491
src/bob_sase/linked_copies.py         163      5     54      1    97%   123-124, 173-174, 245
src/bob_sase/linked_reports.py        114      6     44      6    92%   36, 79, 112->117, 127, 130-131, 157->159, 173
src/bob_sase/linked_section.py         91      3     28      3    95%   150, 171, 175
src/bob_sase/linked_tasks.py          381      3    130      4    99%   327->312, 442-443, 449->447, 541, 561->570
src/bob_sase/linked_walk.py            77      5     34      3    93%   67-68, 89, 125-127, 160->152
src/bob_sase/live_reach.py            236      5     82      4    97%   175, 324, 332, 371-372
src/bob_sase/live_updates.py          352     21     92     11    92%   257, 286, 290, 351, 367-369, 371, 377, 380-383, 428, 437, 669, 673-674, 678, 686-687, 772
src/bob_sase/logged_runs.py           186      8     72      7    94%   195->199, 239->243, 251-252, 264, 287, 291->281, 315-316, 348-349
src/bob_sase/macro_steps.py           321     29     76      9    90%   287-288, 299-300, 330-336, 352-355, 357-359, 403, 477-478, 489-490, 496, 544, 561-562, 567, 702-714, 893
src/bob_sase/mirror.py                480     17    184     11    95%   140-141, 148, 237, 239, 290, 320, 326, 393, 399, 477-478, 534-536, 567, 680
src/bob_sase/models.py                986     19    170     17    97%   133, 178, 216->220, 218->216, 448, 534, 536, 837, 852-853, 857, 861, 867, 1166, 1610, 1614, 1640, 1649, 1669->1665, 1815-1816, 1933
src/bob_sase/preclaim.py              125     18     66     13    81%   80, 120, 150, 172, 176->181, 180, 189-191, 195-196, 198, 219, 221, 232, 238, 246-254
src/bob_sase/previous_run.py           75      1     28      2    97%   162->157, 170
src/bob_sase/prompt.py                 76      0     26      1    99%   88->90
src/bob_sase/reactions.py             523     88    232     41    83%   180->exit, 202-205, 223, 251, 315-319, 324, 346-347, 356, 359-360, 362, 396, 411, 429-430, 460, 470, 474, 483, 513-515, 516->518, 530, 536-537, 540, 543, 547, 562-563, 565, 569, 571, 602-604, 610, 636->646, 650, 657-658, 717-720, 729, 749, 755, 775-776, 794-795, 803-804, 810-811, 839-840, 844-845, 855-857, 864, 867, 875-876, 878-879, 911-913, 928-929, 931-932, 937-939, 948, 955, 969-971, 985
src/bob_sase/relink.py                213     41     84     19    78%   98, 103, 114, 123-144, 161->168, 164-165, 171->173, 206->215, 209, 212, 218, 282-283, 371, 374-375, 386->385, 388, 398, 401, 408, 414->416, 417, 429, 434
src/bob_sase/rest.py                  225      3     46      4    97%   262, 277, 413->exit, 504
src/bob_sase/returns.py               134      1     44      1    99%   73
src/bob_sase/sase_api.py             2519    187    576     65    91%   219, 226-227, 233, 247-248, 255-256, 258->268, 282, 297-298, 304-305, 323-324, 337-338, 412, 434-435, 510-511, 610, 641, 644-645, 665->663, 679->677, 735, 739, 1299-1300, 1304, 1387-1388, 1395-1396, 1401, 1447, 1546, 1579, 1817, 1825, 1853->1881, 1858, 1863->1865, 1890, 1956, 2211, 2279-2280, 2362->2361, 2427, 2507, 2659->exit, 2673, 2790-2791, 2871-2873, 3013, 3038-3047, 3058-3072, 3163-3164, 3300, 3364, 3367, 3406, 3466, 3509->3511, 3567-3568, 3581-3586, 3604, 3607-3608, 3610, 3613, 3617->3619, 3619->3621, 3803-3804, 3850, 3856, 3897->3901, 3899->3898, 3934, 3954, 4042, 4105-4112, 4139-4140, 4271, 4275-4285, 4289, 4291, 4308, 4311, 4327, 4329, 4342-4356, 4367, 4371, 4383-4394, 4418, 4442-4460, 4490-4498, 4504-4507, 4544, 4550, 4561, 4563, 4586, 4588, 4593-4599, 4676, 4686, 4732, 4848-4850, 4871-4875, 4882-4886, 4923-4924, 4932-4933, 4941-4942, 4948-4952, 4966-4970, 5255-5256, 5265-5266
src/bob_sase/sase_block.py            344     13    150      8    96%   192, 307->317, 414->413, 500->502, 505, 531, 581-584, 694, 708-711, 717
src/bob_sase/sase_client.py           210      5     52      4    97%   85, 179, 204, 339, 402
src/bob_sase/scan.py                  290      5    112      4    97%   407-409, 432->450, 533-534, 566
src/bob_sase/store.py                 334     13    114     11    94%   173, 382, 529, 546, 560, 564, 568-572, 640, 660, 690, 734->733, 779
src/bob_sase/swarm_owner.py            60      3     20      1    95%   115, 123-124
src/bob_sase/task_types.py             92      2     40      2    97%   262->268, 265-267
src/bob_sase/tick.py                  287      4     44      1    98%   232, 709-711
src/bob_sase/visibility.py            315     16    124      8    95%   221, 260, 271, 299->298, 327->333, 360-361, 429-430, 453, 470-471, 480, 486-487, 498, 505-506
-------------------------------------------------------------------------------
TOTAL                               21392   1218   7304    678    93%

18 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.94%
========= 4782 passed, 200 skipped, 81 warnings in 1494.45s (0:24:54) ==========
succeeded  exit=0  duration=1500263ms

