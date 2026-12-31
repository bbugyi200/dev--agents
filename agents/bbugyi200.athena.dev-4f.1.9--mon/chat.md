# Chat History - ace-run (dev-4f.1.9--mon)

- **TIMESTAMP:** 2026-12-31 03:54:44 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-4f.1.9--mon

## Prompt

sase monitor start --command 'sase tool run check' --reason 'Run sase tool run check for dev-4f.1.9 swarm-owner return/close guard'

## Response

Local commands in /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/sase/sase.yml were skipped (no-acknowledgment); run `sase config trust allow /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase` after review.
sase tool run 1e570ef9bc0a9d35f19b9b086882c530
sase: waiting for a check slot (limit 2: 2 running, 3 ahead)
sase: waiting for a check slot (limit 2: 1 running, 3 ahead)
sase: waiting for a check slot (limit 2: 2 running, 2 ahead)
sase: waiting for a check slot (limit 2: 2 running, 1 ahead)
sase: waiting for a check slot (limit 2: 2 running, 0 ahead)
sase: check slot granted after 51m 56s
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.
✓ epic-symbol freshness
✓ fmt (python)
✓ fmt (markdown)
✓ fmt (generated docs)
✓ fmt (sase-backed docs)
✓ model policy
✓ lint (keep-sorted)
✓ lint (ruff)
✓ lint (mypy)
✓ lint (feature flags)
✓ lint (pyscripts)
✓ lint (test waits)
✓ lint (shared utilities)
✓ lint (eager annotations)
✓ lint (changelog)
✓ lint (patch/stitch terminology)
✓ lint (symvision)
✓ lint (docs contract)
✓ SASE validation
[core-floor-probe] blocked_unpublished: sase-core-rs==0.47.4 is missing 29 capability(s), and at least one has no containing sase-core release tag yet.
[core-floor-probe] agent_hijack_provenance: first appears in sase-core d1ec1d4 (feat(agent-hijack): record whether a person or a restart holds a turn); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_expiry: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_pause: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] analyze_swarm_shape: first appears in sase-core 75afad7 (feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis); no release tag contains it yet.
[core-floor-probe] artifact_link_project_identity_accepted_keys: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_adopt: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_parse: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_wire_schema_version: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] bead_delivered_by: first appears in sase-core 37a8d4d (feat(bead): close the bead a run works on together with the run); release v0.48.0 contains it.
[core-floor-probe] bead_runs: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_hold: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_pause: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_resume: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_settle: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_start: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_takeover_evaluate: first appears in sase-core 6d3e483 (feat(bead-takeover): add pure bead takeover rule and Python binding); release v0.48.0 contains it.
[core-floor-probe] check_automatic_project_add: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] decide_standing_start: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] decide_standing_verdict: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] machine_restart_hold: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] machine_restart_next: first appears in sase-core b93cd57 (feat(reboot): verify unsaved holds and decide when a planned restart can proceed); release v0.48.0 contains it.
[core-floor-probe] match_configured_projects: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] match_project_onboarding_record: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] memory_read_owner: first appears in sase-core df733e6 (feat(memory-reads): summarize target reads and return outgoing ones); release v0.48.0 contains it.
[core-floor-probe] memory_target_reads_query: first appears in sase-core 542a5e4 (feat(memory-reads): carry and query the target of a memory read); release v0.48.0 contains it.
[core-floor-probe] provider_disable_clear_if_matches: first appears in sase-core defa23f (feat(provider): clear a disable only if it matches the reviewed record); release v0.48.0 contains it.
[core-floor-probe] provider_usage_project_pacing: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] provider_usage_validate_pacing_config: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] resolve_turn_queue_weight: first appears in sase-core 5307ec6 (feat(runner-capacity): lift small launch budgets to weight and add role weight resolver); release v0.48.0 contains it.
{"cache_hit": true, "capabilities": [{"commit": "d1ec1d4", "name": "agent_hijack_provenance", "release": "v0.48.0", "subject": "feat(agent-hijack): record whether a person or a restart holds a turn"}, {"commit": "1b483da", "name": "agent_hijack_reboot_expiry", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "1b483da", "name": "agent_hijack_reboot_pause", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "75afad7", "name": "analyze_swarm_shape", "release": null, "subject": "feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis"}, {"commit": "a08d086", "name": "artifact_link_project_identity_accepted_keys", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_adopt", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_parse", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_wire_schema_version", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "37a8d4d", "name": "bead_delivered_by", "release": "v0.48.0", "subject": "feat(bead): close the bead a run works on together with the run"}, {"commit": "0e5a669", "name": "bead_runs", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_hold", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_pause", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_resume", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_settle", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_start", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "6d3e483", "name": "bead_takeover_evaluate", "release": "v0.48.0", "subject": "feat(bead-takeover): add pure bead takeover rule and Python binding"}, {"commit": "1803e80", "name": "check_automatic_project_add", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "6304777", "name": "decide_standing_start", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "6304777", "name": "decide_standing_verdict", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "1b483da", "name": "machine_restart_hold", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b93cd57", "name": "machine_restart_next", "release": "v0.48.0", "subject": "feat(reboot): verify unsaved holds and decide when a planned restart can proceed"}, {"commit": "1803e80", "name": "match_configured_projects", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "1803e80", "name": "match_project_onboarding_record", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "df733e6", "name": "memory_read_owner", "release": "v0.48.0", "subject": "feat(memory-reads): summarize target reads and return outgoing ones"}, {"commit": "542a5e4", "name": "memory_target_reads_query", "release": "v0.48.0", "subject": "feat(memory-reads): carry and query the target of a memory read"}, {"commit": "defa23f", "name": "provider_disable_clear_if_matches", "release": "v0.48.0", "subject": "feat(provider): clear a disable only if it matches the reviewed record"}, {"commit": "d8e891b", "name": "provider_usage_project_pacing", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "d8e891b", "name": "provider_usage_validate_pacing_config", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "5307ec6", "name": "resolve_turn_queue_weight", "release": "v0.48.0", "subject": "feat(runner-capacity): lift small launch budgets to weight and add role weight resolver"}], "declared_floor": "0.47.4", "exit_code": 4, "message": "sase-core-rs==0.47.4 is missing 29 capability(s), and at least one has no containing sase-core release tag yet.", "status": "blocked_unpublished"}
✓ committed plans
✓ docs (build + links)
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.48.0 from sase/repos/linked/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from sase/repos/linked/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: context-baseline-stale, context-selection, contract-set-always, marker-audit, no-baseline-depth-boost, serial-budget-exceeded); 6689 test files in scope
coverage contexts: baseline 96183d71b3ef (stale, 6276 commits behind HEAD) matched 1 changed file(s) and contributed 12 test file(s)
middle gear: running the over-budget selection at 4 worker(s), leased from the suite gate (ceiling 4)
/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/pytest_asyncio/plugin.py:306: PytestDeprecationWarning: The configuration option "asyncio_default_fixture_loop_scope" is unset.
The event loop scope for asynchronous fixtures will default to the fixture scope. Future versions of pytest-asyncio will default the loop scope for asynchronous fixtures to "function" scope. Set the default fixture loop scope explicitly in order to avoid unexpected behavior in the future. Valid fixture loop scopes are: "function", "class", "module", "package", "session". Set it to "fixture-scope" to keep the current behavior.

  warnings.warn(PytestDeprecationWarning(_DEFAULT_FIXTURE_LOOP_SCOPE_UNSET))
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
configfile: pyproject.toml
plugins: hypothesis-6.179.0, mock-3.17.0, cov-7.1.0, asyncio-1.5.0, inline-snapshot-0.38.0, platformdirs-4.16.0, xdist-3.9.0
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 4/4 workers
4 workers [26017 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
...........ss.ss........................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
...................................................................F.... [ 34%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........F............................................................... [ 61%]
........................................................................ [ 61%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
.......................................s................................ [ 68%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 78%]
........................................................................ [ 78%]
...................................s.................................... [ 78%]
........................................................................ [ 78%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
...............................................................ssss..... [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
...s.................................................................... [ 92%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
...................................s....ss.............................. [ 97%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
..................................................................s..... [ 99%]
.........................                                                [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=================================== FAILURES ===================================
________________________ test_member_slot_gives_members ________________________
[gw2] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/bin/python

    async def test_member_slot_gives_members() -> None:
        result = build_jinja_completion_result("{{ wait.", len("{{ wait."), PROMPT_SCOPE)
    
        assert result is not None
        assert result.slot == "member"
>       assert [candidate.name for candidate in result.candidates] == [
            "chats",
            "artifacts",
        ]
E       AssertionError: assert ['chats', 'ar...s', 'results'] == ['chats', 'artifacts']
E         
E         Left contains one more item: 'results'
E         Use -v to get more diff

tests/ace/tui/widgets/test_prompt_jinja_menu.py:186: AssertionError
______ test_publication_without_target_warns_but_keeps_primary_successful ______
[gw3] linux -- Python 3.14.7 /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/bin/python

mock_get = <MagicMock name='get_vcs_provider' id='140111667817376'>
artifacts_dir = PosixPath('/var/tmp/sase-fcf62b22/pytest-of-bryan/pytest-1/popen-gw3/test_publication_without_targe0')
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f6e5a610c90>
capsys = <_pytest.capture.CaptureFixture object at 0x7f6e2b3a1e50>

    @patch(_PROVIDER_TARGET)
    def test_publication_without_target_warns_but_keeps_primary_successful(
        mock_get: MagicMock,
        artifacts_dir: Path,
        monkeypatch: pytest.MonkeyPatch,
        capsys: pytest.CaptureFixture[str],
    ) -> None:
        _, resolve_link_store = _configure_publication(mock_get, monkeypatch)
    
        with (
            patch(
                "sase.agents_sync.commit_publication.publish_committed_agent_hood",
                return_value=CommitPublicationOutcome(
                    skip_reason="repository does not map to a publishable project",
                ),
            ) as publish,
            patch(
                "sase.workflows.commit._workflow_tracking.append_commits_entry",
                return_value=None,
            ),
        ):
            assert CommitWorkflow({"message": "fix: bug"}, "create_commit").run() == (
                RunResult.OK
            )
    
        resolve_link_store.assert_called_once()
        publish.assert_called_once_with(
            "foo--code",
            "a" * 40,
            commit_cwd=os.getcwd(),
            artifacts_dir=str(artifacts_dir),
            run_id=None,
        )
        output = " ".join(capsys.readouterr().out.split())
>       assert f"skipped for repository {os.getcwd()!r}" in output
E       assert "skipped for repository '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase'" in "⚠️ Local commands in /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/extern al/projects/sas...ytest-of-bryan/pytest-1/popen-gw3/home-x2rbkbgc/.sase/projects/sase/sase.sase' ✅ create_commit completed successfully!"

tests/test_commit_workflow_publication_outcomes.py:326: AssertionError
=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec, consider_entry_points=True)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests._axe_lumberjack_fixtures
    self.import_plugin(import_spec, consider_entry_points=True)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/ace/tui/_agent_archive_column_helpers.py:78: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    by_container.setdefault(row["container_key"], []).append(row)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_remaining_proof.py::test_mounted_inbox_detail_repaints_after_archive_round_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: RuntimeWarning: coroutine 'open_archive_chooser.<locals>._hydrate_and_present' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_procs_supervisor.py::test_starter_exit_does_not_kill_a_released_proc
  <frozen os>:898: DeprecationWarning: This process (pid=2499797) is multi-threaded, use of fork() may lead to deadlocks in the child.

tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_after_the_dispatch_stops_the_runner_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_person_may_launch_on_a_canceled_bead_again changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_cancel_during_an_automatic_recovery_stops_it_at_boot changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_boot.py::test_a_recovery_that_a_person_asks_for_runs_after_the_cancel changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_canceling_an_epic_wakes_none_of_its_waiting_agents changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_cancel_in_the_runner_queue_stops_the_start changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_waiter_on_another_bead_still_starts changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[before the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[during the wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_cancel_runner.py::test_a_provider_error_is_not_retried[fallback] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[at work-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_bead_stop_finish.py::test_a_killed_runner_says_whether_the_cancel_stopped_it[waiting to retry-False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2499803) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=2499800) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/axe/test_axe_chop_batch_store.py::test_stale_and_live_ownership
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/axe/test_axe_chop_batch_store.py:220: DeprecationWarning: This process (pid=2499803) is multi-threaded, use of fork() may lead to deadlocks in the child.
    pid = os.fork()

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_snapshots_failed_attempt changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_retry_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_releases_attempt_continuation_pointers changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/axe/test_run_agent_exec_attempts_integration.py::test_fallback_branch_snapshots_with_primary_model_marker changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-True]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-True]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[job]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[triage]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_just_after_the_marker_never_submits_again
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2499800) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_preprocessing_failure_records_failed_done_and_finalizes changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_refreshed_bootstrap_preserves_phase_launch_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_bootstrap_errors.py::test_user_kill_during_bootstrap_preserves_exit_and_skips_error_recording changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_post_preparation_summary_survives_later_metadata_write changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_unsuccessful_post_preparation_summary_keeps_earlier_success changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_failed_task_refresh_keeps_the_card_when_the_record_is_unreadable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_run_agent_runner_clan_summary_refresh.py::test_successful_refresh_upgrades_a_first_fallback_everywhere changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_does_not_double_prepend_on_repeated_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorContinuation::test_prepends_nudge_on_zero_wait_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorNoNudge::test_no_nudge_leaves_prompt_untouched changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorCodexDefaults::test_codex_transient_default_retries_with_preserved_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorHostFinalizer::test_genuine_provider_500_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry.py::TestHandleWorkflowErrorPostPhaseTransition::test_retry_fires_for_coder_after_plan_approval changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_transient_429_not_a_usage_limit_match_still_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_to_different_non_disabled_provider changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_fallback_allowed_when_fallback_provider_carries_soft_disable changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_usage_limits.py::TestHandleWorkflowErrorUsageLimitPrecedence::test_known_codex_attempt_does_not_scan_quoted_claude_limit_prose changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_preserve_workspace_skips_prepare_on_fallback changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorPreserveWorkspace::test_default_preserve_workspace_false_still_calls_prepare changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_exec_retry_workspace.py::TestHandleWorkflowErrorGrokRetryDeadline::test_real_grok_defaults_retry_once_per_invocation_then_exhaust changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_failed_fork_admission.py::TestFailedForkParentAdmission::test_runner_admits_and_claims_real_workspace_for_failed_fork_parent changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info0-0-None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_runner_slot_only_deferred_wait_gates_then_claims_workspace[wait_info1-None-20] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[None] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_deferred_wait_gates_before_claim_and_prepares_claimed_workspace[hostile ambient value] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_incomplete_clan_fork_expands_after_wait_before_slot_and_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_combined_wait_runs_dependencies_then_gate_then_claim changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_flow.py::TestDeferredWorkspaceFlow::test_home_mode_deferred_wait_keeps_directory_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_repeat_stop_exits_before_workspace_claim_and_run_loop changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_deferred_workspace_without_extracted_wait_still_claims_real_workspace changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_claim_failure_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_bead_environment_mismatch_writes_error_and_skips_model_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_deferred_workspace_outcomes.py::TestDeferredWorkspaceOutcomes::test_launch_without_bead_never_invokes_claim_helper changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_when_config_is_none changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_non_retryable_error_raises_immediately changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_on_retryable_error changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_written_during_wait changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_retry_state_deleted_on_completion changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_fallback_model_tried_after_max_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_was_killed_during_wait_aborts_retry changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_done_json_includes_retry_metadata changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_no_retry_metadata_when_no_retries changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_retry_loop.py::TestRetryLoop::test_cross_provider_retry_uses_fallback_config changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_agent_is_admitted_before_workspace_preparation changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_admitted_root_is_counted_when_workspace_preparation_fails changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_no_wait_runner_records_run_started_at_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_persists_sdd_base_sha_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_populates_multi_agent_prompt_file_from_env changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_error_after_slot_admission_records_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_linked_repo_prep_failure_stops_before_execution changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_killed_while_waiting_does_not_record_run_started_at changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_runner_passes_recorded_run_started_at_to_runtime_formatter changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_system_exit_from_execution_writes_failure_marker_and_notifies changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_axe_runner_workspace_reclone.py::TestRecreateEndToEnd::test_forced_verify_failure_recreates_then_launch_prep_succeeds changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2499797) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-during_wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-in_queue]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[attached-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-during_wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-in_queue]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_closed_bead_ends_its_recovery[standalone-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-during_wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-in_queue]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[attached-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-during_wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-in_queue]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_another_queued_member_keeps_the_bead[standalone-in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[during_wait]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[during_wait] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[in_queue]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launched_child_epic_ends_the_recovery[in_queue] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_failed_incident_still_matches[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_real_strand_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_unreadable_store_starts_the_recovery[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_persons_cancel_wins[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_followup_with_the_same_lineage_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_agent_without_lineage_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_launch_that_knows_the_close_starts[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2000-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2000-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2999-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[attached-2999-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2000-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2000-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2999-01-01T00:00:00Z]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_only_the_claim_sees_the_close[standalone-2999-01-01T00:00:00Z] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_cancel_that_only_the_claim_sees_stops_the_run[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_an_ordinary_queued_close_still_fails[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[attached]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[attached] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[standalone]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_strand_recovery_stand_down.py::test_a_deliberate_closed_launch_still_attaches[standalone] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= slowest 20 durations =============================
131.28s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown]
88.00s call     tests/fakey/test_reboot_command_e2e.py::test_a_planned_reboot_brings_everybody_back_once
69.30s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
67.52s call     tests/fakey/test_reboot_command_e2e.py::test_whoever_is_stopped_or_held_stays_down
63.34s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
58.24s call     tests/fakey/test_reboot_trouble_e2e.py::test_an_epic_from_an_older_sase_is_relaunched_once
57.90s call     tests/fakey/test_bead_change_e2e.py::test_a_change_during_a_prepared_completion_goes_to_an_agent_first
56.30s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[power-cut]
52.55s call     tests/test_project_display_presentation_audit.py::test_display_fallback_exemptions_name_existing_sites_and_rationales
50.15s call     tests/project_onboarding/test_cli_create.py::test_create_gate_option_allows_apply
45.87s setup    tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed
44.81s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
44.27s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[saved]
44.23s call     tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-boot]
42.41s call     tests/fakey/test_bead_change_e2e.py::test_an_agent_that_ignores_everything_gets_one_more_turn[None]
41.26s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[order]
40.92s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[pause]
40.44s call     tests/test_patch_stitch_terminology_audit.py::test_real_repositories_keep_required_retained_categories
40.37s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
40.03s call     tests/fakey/test_reboot_command_e2e.py::test_a_person_calls_it_off_while_agents_are_paused[hang-up]
=========================== short test summary info ============================
FAILED tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members
FAILED tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful
==== 2 failed, 26000 passed, 15 skipped, 136 warnings in 3215.35s (0:53:35) ====
error: recipe `test-scoped` failed on line 776 with exit code 1
scoped: selected 2223 of 6689 test files (33.2%; rules: context-baseline-stale, context-selection, contract-set-always, marker-audit, no-baseline-depth-boost, serial-budget-exceeded); contexts baseline stale; est 9046s/444s; gear 4 workers
✗ 1 stage(s) failed; continued past them (first exit 1)
error: recipe `check` failed on line 1066 with exit code 1
failed  exit=1  duration=3659918ms
unattrib  18.3s
triage test (scoped): 2 KNOWN continued
KNOWN test (scoped): FAILED tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful — witness 3dd6a0897cf4ac3b4e088d7cace13d89; possible owner dev-12
KNOWN test (scoped): FAILED tests/ace/tui/widgets/test_prompt_jinja_menu.py::test_member_slot_gives_members — witness 07b3484791b523afc530aae6b8a4b65a; possible owner dev-12
verdict: no_new_failures — 2 KNOWN; exit 1

