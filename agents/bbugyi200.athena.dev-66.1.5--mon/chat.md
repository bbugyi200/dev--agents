# Chat History - ace-run (dev-66.1.5--mon)

- **TIMESTAMP:** 2027-01-02 02:24:27 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-66.1.5--mon

## Prompt

sase monitor start --command 'rc=0; echo "=== sase-research-artifacts check ==="; (cd /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts && CARGO_TARGET_DIR=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bbugyi200__dev-ws0-270101_142225 CARGO_BUILD_BUILD_DIR=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bbugyi200__dev-ws0-270101_142225/build SASE_RESEARCH_ARTIFACTS_SASE_SOURCE_DIR=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase SASE_RESEARCH_ARTIFACTS_SASE_CORE_SOURCE_DIR=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core sase tool run check) || rc=$?; echo "=== sase check ==="; (cd /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase && SASE_CORE_DIR=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core GIT_EDITOR=true sase tool run check) || rc=$?; exit "$rc"' --reason 'Verify sase and sase-research-artifacts for dev-66.1.5'

## Response

sase tool run 15db0c9db648aaa8f36cff5c4bdd63d4
=== sase-research-artifacts check ===
sase tool run 96fd7452bf453fd5bc3e4350cc599654
just _install-local-sase-core
cd '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py' && VIRTUAL_ENV='/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv' PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv/bin/maturin' develop --release
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=0s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=60s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=120s prio=normal reason=memory (13GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_core elapsed=180s prio=normal reason=overlap-memory (14GiB available)
athena-rustc-queue: admitted crate=sase_core prio=normal waited=212.3s mem=17GiB overlap=no
   Compiling sase_gateway v0.50.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_gateway)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=120s prio=normal reason=memory (13GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=180s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=240s prio=normal reason=earlier
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=300s prio=normal reason=earlier
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=322.3s mem=39GiB overlap=yes
   Compiling sase_core_py v0.50.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=35GiB overlap=no
    Finished `release` profile [optimized] target(s) in 14m 56s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws0-270101_142225/.tmpvKGz0P/sase_core_rs-0.50.0-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.50.0
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/mypy
Success: no issues found in 2 source files
.venv/bin/pytest 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0 -- /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv/bin/python
cachedir: .pytest_cache
rootdir: /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts
configfile: pyproject.toml
testpaths: tests
plugins: mock-3.17.0, cov-7.1.0, platformdirs-4.16.0
collecting ... collected 246 items / 4 deselected / 242 selected

tests/test_bead_swarm_launch.py::test_visual_and_planned_swarm_has_one_bead_owner_and_ordered_dependencies PASSED [  0%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm-final-final] PASSED [  0%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(linker=true)-final-linker] PASSED [  1%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true)-plan-plan] PASSED [  1%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true, linker=true)-plan-plan] PASSED [  2%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true, image=true)-plan-plan] PASSED [  2%]
tests/test_bead_swarm_launch.py::test_framing_and_literal_brief_survive_every_prompt_consumer PASSED [  2%]
tests/test_bead_swarm_launch.py::test_bare_swarm_closes_the_bead_from_the_lead_without_a_linker PASSED [  3%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[#research_swarm\n#plan-plan=true] PASSED [  3%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[#research_swarm(bead_id=other-1)-conflicts with task] PASSED [  4%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved] FAILED [  4%]
tests/test_ci_install_contract.py::test_ci_builds_coordinated_sase_sources PASSED [  4%]
tests/test_ci_install_contract.py::test_justfile_requires_both_source_overrides_together PASSED [  5%]
tests/test_ci_install_contract.py::test_pyproject_floor_matches_expected_first_supporting_release PASSED [  5%]
tests/test_ci_install_contract.py::test_release_smoke_builds_coordinated_sase_sources_and_uses_overrides PASSED [  6%]
tests/test_ci_install_contract.py::test_release_smoke_requires_clean_published_minimum_wheels PASSED [  6%]
tests/test_ci_install_contract.py::test_wheel_contract_is_source_coordination_not_published_minimum PASSED [  7%]
tests/test_ci_install_contract.py::test_shared_wheel_smoke_is_referenced_by_both_lanes PASSED [  7%]
tests/test_ci_install_contract.py::test_plugin_core_window_accepts_installed_sase_floor PASSED [  7%]
tests/test_ci_install_contract.py::test_plugin_never_imports_core_directly PASSED [  8%]
tests/test_ci_install_contract.py::test_entry_points_declared_once_each_to_avoid_double_registration PASSED [  8%]
tests/test_default_config.py::test_default_config_loads_expected_model_aliases_and_bucket PASSED [  9%]
tests/test_default_config.py::test_lead_and_image_aliases_use_unique_roles PASSED [  9%]
tests/test_default_config.py::test_xxlarge_alias_balances_fable_and_carbon_with_astra_fallback PASSED [  9%]
tests/test_default_config.py::test_xxlarge_pool_rotates_equally_between_eligible_providers PASSED [ 10%]
tests/test_default_config.py::test_xxlarge_pool_serves_the_single_eligible_provider PASSED [ 10%]
tests/test_default_config.py::test_xxlarge_fallback_resolves_to_the_concrete_astra_tail PASSED [ 11%]
tests/test_default_config.py::test_image_alias_balances_astra_and_neon_without_fallback PASSED [ 11%]
tests/test_default_config.py::test_default_config_declares_research_tribe PASSED [ 11%]
tests/test_default_config.py::test_default_config_validates_against_config_schema PASSED [ 12%]
tests/test_filters.py::test_ref_inventory_globs_keep_swarm_drafts PASSED [ 12%]
tests/test_filters.py::test_file_hook_globs_exclude_swarm_drafts PASSED  [ 13%]
tests/test_filters.py::test_file_hook_globs_exclude_asset_folders_and_deeper_notes PASSED [ 13%]
tests/test_filters.py::test_file_hook_template_rejects_moved_asset_readme_from_lead PASSED [ 14%]
tests/test_filters.py::test_file_hook_filters_restrict_to_committed_routes PASSED [ 14%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.cdx-False] PASSED [ 14%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.cld-False] PASSED [ 15%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.grk-False] PASSED [ 15%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.mus-False] PASSED [ 16%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.gem-False] PASSED [ 16%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.final-True] PASSED [ 16%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.linker-True] PASSED [ 17%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.cdx-False] PASSED [ 17%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.gem-False] PASSED [ 18%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.final-True] PASSED [ 18%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.linker-True] PASSED [ 19%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.cdx-False] PASSED [ 19%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.cld-False] PASSED [ 19%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.grk-False] PASSED [ 20%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.mus-False] PASSED [ 20%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.gem-False] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.final-True] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.linker-True] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[foo.cld-False] PASSED [ 22%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[cld-True] PASSED [ 22%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[foo-cld-True] PASSED [ 23%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.1-True] PASSED [ 23%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[None-True] PASSED [ 23%]
tests/test_frontmatter.py::test_declared_properties_match_provider_spec PASSED [ 24%]
tests/test_frontmatter.py::test_sample_frontmatter_parses_into_declared_types PASSED [ 24%]
tests/test_frontmatter.py::test_detail_fields_are_all_declared_properties PASSED [ 25%]
tests/test_frontmatter.py::test_pane_declaration_references_safe_declared_fields PASSED [ 25%]
tests/test_macro_loading.py::test_all_eight_research_macros_load PASSED  [ 26%]
tests/test_macro_loading.py::test_research_plan_macro_contract_loads PASSED [ 26%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_loads_from_plugin_resources PASSED [ 26%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_expansion_preserves_mermaid_syntax PASSED [ 27%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_generated_round_trip PASSED [ 27%]
tests/test_macro_loading.py::test_research_swarm_lead_chooses_visuals_and_researchers_hand_off PASSED [ 28%]
tests/test_macro_loading.py::test_input_types_yml_is_importable_from_the_package PASSED [ 28%]
tests/test_macro_loading.py::test_research_audio_declares_typed_input PASSED [ 28%]
tests/test_macro_loading.py::test_research_audio_omitted_edition_uses_brief_guide PASSED [ 29%]
tests/test_macro_loading.py::test_research_audio_explicit_full_uses_full_guide PASSED [ 29%]
tests/test_macro_loading.py::test_research_audio_prefers_sase_listen_then_standalone_then_uvx PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_rejects_misspelled_edition_with_brief_suggestion PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_colon_shorthand_rejects_breif PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_covers_guide_lint_render_and_delivery PASSED [ 31%]
tests/test_macro_loading.py::test_research_diagrams_takes_no_inputs PASSED [ 31%]
tests/test_macro_loading.py::test_research_diagrams_manifest_stem_and_label_contract PASSED [ 32%]
tests/test_macro_loading.py::test_research_diagrams_manifest_id_defines_figure_anchor PASSED [ 32%]
tests/test_macro_loading.py::test_research_diagrams_always_sets_the_status_variable PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_answers_reader_questions PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_draws_and_validates_by_the_guide PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_manifest_gains_audit_fields PASSED [ 34%]
tests/test_macro_loading.py::test_rendered_image_segment_inlines_guide_only_with_diagrams PASSED [ 34%]
tests/test_macro_loading.py::test_linker_treats_question_and_review_as_audit_notes PASSED [ 35%]
tests/test_macro_loading.py::test_research_diagrams_cap_scales_to_five_for_complex_reports PASSED [ 35%]
tests/test_macro_loading.py::test_research_diagrams_candidate_list_precedes_decision PASSED [ 35%]
tests/test_macro_loading.py::test_research_diagrams_records_considered_count PASSED [ 36%]
tests/test_macro_loading.py::test_research_diagrams_final_response_lists_every_candidate PASSED [ 36%]
tests/test_macro_loading.py::test_research_diagrams_fails_open PASSED    [ 37%]
tests/test_macro_loading.py::test_standalone_research_image_never_mentions_diagrams PASSED [ 37%]
tests/test_macro_loading.py::test_research_prompt_declares_typed_input PASSED [ 38%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args0] PASSED [ 38%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args1] PASSED [ 38%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args2] PASSED [ 39%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args0] PASSED [ 39%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args1] PASSED [ 40%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args2] PASSED [ 40%]
tests/test_macro_loading.py::test_research_swarm_declares_typed_input PASSED [ 40%]
tests/test_macro_loading.py::test_research_swarm_declares_task_dispatch PASSED [ 41%]
tests/test_macro_loading.py::test_research_swarm_disabled_plan_preserves_existing_expansions PASSED [ 41%]
tests/test_macro_loading.py::test_research_swarm_plan_true_adds_independent_planner PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_plan_nudges_only_the_lead PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_plan_model_routes_only_to_planner PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_planner_carries_capacity_and_priority PASSED [ 43%]
tests/test_macro_loading.py::test_research_swarm_plan_ignores_inbound_wait_and_supports_solo_lead PASSED [ 43%]
tests/test_macro_loading.py::test_research_swarm_rejects_unroutable_model_with_suggestion PASSED [ 44%]
tests/test_macro_loading.py::test_research_swarm_has_nine_top_level_segments PASSED [ 44%]
tests/test_macro_loading.py::test_research_swarm_plan_true_full_fanout_is_ten_segments PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_defaults_to_three_expanded_agents PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_can_opt_into_image_agent PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_dependency_graph_preserved PASSED [ 46%]
tests/test_macro_loading.py::test_research_swarm_lead_and_linker_omit_false_link_derivation_claim PASSED [ 46%]
tests/test_macro_loading.py::test_research_swarm_wait_argument_gates_researchers_only PASSED [ 47%]
tests/test_macro_loading.py::test_research_swarm_omitted_models_use_per_provider_defaults PASSED [ 47%]
tests/test_macro_loading.py::test_research_swarm_custom_models_route_to_matching_roles_only PASSED [ 47%]
tests/test_macro_loading.py::test_research_swarm_omitted_wait_leaves_researchers_ungated PASSED [ 48%]
tests/test_macro_loading.py::test_research_swarm_researchers_carry_distinct_suffixes PASSED [ 48%]
tests/test_macro_loading.py::test_research_swarm_planners_carry_distinct_clans PASSED [ 49%]
tests/test_macro_loading.py::test_research_swarm_grok_and_muse_opt_in_add_segments PASSED [ 49%]
tests/test_macro_loading.py::test_research_swarm_gemini_opt_in_adds_segment PASSED [ 50%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_agy_drops_gemini_segment PASSED [ 50%]
tests/test_macro_loading.py::test_research_swarm_explicit_grok_true_adds_opt_in_researcher PASSED [ 50%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_grok_drops_opt_in_segment PASSED [ 51%]
tests/test_macro_loading.py::test_research_swarm_xxlarge_lead_reaches_only_final_with_expanded_roles PASSED [ 51%]
tests/test_macro_loading.py::test_research_swarm_codex_false_drops_cdx PASSED [ 52%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_provider_drops_segment PASSED [ 52%]
tests/test_macro_loading.py::test_research_swarm_soft_disabled_provider_keeps_segment PASSED [ 52%]
tests/test_macro_loading.py::test_research_swarm_soft_disabled_agy_keeps_gemini_segment PASSED [ 53%]
tests/test_macro_loading.py::test_research_swarm_all_researchers_off_yields_lead_only PASSED [ 53%]
tests/test_macro_loading.py::test_research_swarm_reports_use_provider_suffixes PASSED [ 54%]
tests/test_macro_loading.py::test_research_swarm_clan_resolves_from_lead_declaration PASSED [ 54%]
tests/test_macro_loading.py::test_research_prompt_suffix_branch_renders_without_artifacts PASSED [ 54%]
tests/test_macro_loading.py::test_research_swarm_omitted_queue_options_author_no_queue PASSED [ 55%]
tests/test_macro_loading.py::test_research_swarm_supplied_zero_runners_renders_on_every_agent PASSED [ 55%]
tests/test_macro_loading.py::test_research_swarm_supplied_runners_renders_on_every_agent PASSED [ 56%]
tests/test_macro_loading.py::test_research_swarm_supplied_priority_renders_on_every_agent PASSED [ 56%]
tests/test_macro_loading.py::test_research_swarm_priority_zero_is_not_omission PASSED [ 57%]
tests/test_macro_loading.py::test_research_swarm_priority_composes_with_wait PASSED [ 57%]
tests/test_macro_loading.py::test_research_registers_report_in_every_branch PASSED [ 57%]
tests/test_macro_loading.py::test_research_swarm_lead_lists_wait_artifacts_not_transcripts PASSED [ 58%]
tests/test_macro_loading.py::test_research_swarm_lead_renders_registered_reports_via_wait_artifacts PASSED [ 58%]
tests/test_macro_loading.py::test_research_plan_renders_waited_reports_in_both_naming_modes PASSED [ 59%]
tests/test_macro_loading.py::test_research_swarm_linker_opt_in_adds_segment PASSED [ 59%]
tests/test_macro_loading.py::test_research_swarm_plan_without_linker_registers_plain_lead_report PASSED [ 59%]
tests/test_macro_loading.py::test_research_swarm_plan_with_linker_registers_for_both_consumers PASSED [ 60%]
tests/test_macro_loading.py::test_research_swarm_linker_model_routes_to_linker_only PASSED [ 60%]
tests/test_macro_loading.py::test_research_swarm_image_model_routes_to_image_only PASSED [ 61%]
tests/test_macro_loading.py::test_research_swarm_image_implies_linker_without_duplicates PASSED [ 61%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-None] PASSED [ 61%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-None] PASSED [ 62%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-True] PASSED [ 62%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-True] PASSED [ 63%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-False] PASSED [ 63%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-False] PASSED [ 64%]
tests/test_macro_loading.py::test_research_swarm_audio_false_adds_nothing PASSED [ 64%]
tests/test_macro_loading.py::test_research_swarm_audio_opt_in_adds_segment_with_linker PASSED [ 64%]
tests/test_macro_loading.py::test_research_swarm_audio_opt_in_waits_only_for_lead PASSED [ 65%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[False-False] PASSED [ 65%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[True-False] PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[False-True] PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[True-True] PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_audio_expanded_uses_generated_cover_across_editions PASSED [ 67%]
tests/test_macro_loading.py::test_research_swarm_audio_implies_linker PASSED [ 67%]
tests/test_macro_loading.py::test_research_swarm_audio_model_routes_to_audio_only PASSED [ 68%]
tests/test_macro_loading.py::test_research_swarm_audio_ignores_swarm_wait_argument PASSED [ 68%]
tests/test_macro_loading.py::test_research_swarm_audio_carries_queue_options PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_defaults_to_brief PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_propagates_explicit_values PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_reaches_guide_command PASSED [ 70%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_alone_launches_no_audio PASSED [ 70%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_with_linker_and_image PASSED [ 71%]
tests/test_macro_loading.py::test_research_swarm_linker_listen_card_only_when_audio PASSED [ 71%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_audio_handoff_at_launch PASSED [ 71%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_diagram_handoff_at_launch PASSED [ 72%]
tests/test_macro_loading.py::test_research_swarm_linker_diagram_rules_present_when_diagrams_off PASSED [ 72%]
tests/test_macro_loading.py::test_research_swarm_figure_anchor_text_is_gated PASSED [ 73%]
tests/test_macro_loading.py::test_research_swarm_figure_reference_sentence_rules PASSED [ 73%]
tests/test_macro_loading.py::test_research_swarm_figure_links_do_not_look_like_macro_syntax PASSED [ 73%]
tests/test_macro_loading.py::test_research_swarm_linker_ignores_swarm_wait_argument PASSED [ 74%]
tests/test_macro_loading.py::test_research_swarm_linker_carries_queue_options PASSED [ 74%]
tests/test_macro_loading.py::test_research_swarm_linker_final_layout_publishes_report PASSED [ 75%]
tests/test_macro_loading.py::test_research_swarm_linker_opens_with_research_query_then_infographic PASSED [ 75%]
tests/test_macro_loading.py::test_research_swarm_linker_converts_tables_to_lists PASSED [ 76%]
tests/test_macro_loading.py::test_research_swarm_linker_keeps_tables_by_default PASSED [ 76%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_diagram_text_follows_flag PASSED [ 76%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_step3_hygiene PASSED [ 77%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_alone_launches_no_linker PASSED [ 77%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_registered_lead_via_wait_artifacts PASSED [ 78%]
tests/test_macro_loading.py::test_research_image_strips_final_stem PASSED [ 78%]
tests/test_macro_loading.py::test_research_swarm_handoff_fields_render_values_at_launch PASSED [ 78%]
tests/test_macro_loading.py::test_research_swarm_handoff_fields_survive_prompt_formatting PASSED [ 79%]
tests/test_macro_loading.py::test_research_macros_keep_deferred_jinja_out_of_inline_code PASSED [ 79%]
tests/test_macro_loading.py::test_research_swarm_summary_neutralizes_text_block_closers PASSED [ 80%]
tests/test_macro_loading.py::test_research_swarm_omitted_bead_id_keeps_placeholder_clan PASSED [ 80%]
tests/test_macro_loading.py::test_research_swarm_dotted_bead_id_owns_members_and_lead PASSED [ 80%]
tests/test_macro_loading.py::test_research_swarm_bead_id_linker_keeps_lead_open PASSED [ 81%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_and_linker_leave_the_bead_to_the_planner[False] PASSED [ 81%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_and_linker_leave_the_bead_to_the_planner[True] PASSED [ 82%]
tests/test_macro_loading.py::test_research_swarm_bead_id_gemini_grok_image_matrix PASSED [ 82%]
tests/test_macro_loading.py::test_research_swarm_bead_id_diagrams_and_audio_separately PASSED [ 83%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_true_alone_binds_the_planner PASSED [ 83%]
tests/test_macro_loading.py::test_research_swarm_planner_bead_delivery_covers_every_exit PASSED [ 83%]
tests/test_macro_loading.py::test_research_swarm_planner_without_a_bead_has_no_delivery_section PASSED [ 84%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[False-False] PASSED [ 84%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[True-False] PASSED [ 85%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[False-True] PASSED [ 85%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[True-True] PASSED [ 85%]
tests/test_macro_loading.py::test_research_swarm_bead_id_model_overrides_and_framing PASSED [ 86%]
tests/test_macro_loading.py::test_research_swarm_bead_id_hard_disabled_provider_still_filters PASSED [ 86%]
tests/test_macro_loading.py::test_research_swarm_unbound_launch_passes_unconfirmed_name_preflight PASSED [ 87%]
tests/test_macro_loading.py::test_research_swarm_bound_launch_keeps_all_forced_owners PASSED [ 87%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[flowchart-<svg width="603" height="600" viewBox="0 0 603 600"/>-603\xd7600 px, fit 100.0%] PASSED [ 88%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[state-<svg width="500px" height="800px" viewBox="0 0 500 800"/>-500\xd7800 px, fit 100.0%] PASSED [ 88%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[sequence-<svg width="100%" height="900" viewBox="0 0 700 900"/>-700\xd7900 px, fit 93.3%] PASSED [ 88%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_fails_visibly_below_fit_floor PASSED [ 89%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_rejects_unusable_dimensions PASSED [ 89%]
tests/test_mermaid_skill.py::test_skill_pins_the_renderer_and_fit_contract PASSED [ 90%]
tests/test_no_bob_dependency.py::test_plugin_sources_and_docs_do_not_depend_on_bob PASSED [ 90%]
tests/test_provider_specs.py::test_research_ref_provider_discovered_with_provenance PASSED [ 90%]
tests/test_provider_specs.py::test_research_highlights_hook_discovered_with_required_command PASSED [ 91%]
tests/test_provider_specs.py::test_duplicate_ref_kind_is_reported_and_skipped PASSED [ 91%]
tests/test_provider_specs.py::test_use_and_inline_normalize_identically PASSED [ 92%]
tests/test_provider_specs.py::test_pane_only_override_preserves_provider_digest PASSED [ 92%]
tests/test_provider_specs.py::test_use_missing_provider_fails_soft PASSED [ 92%]
tests/test_provider_specs.py::test_research_highlights_use_resolves_with_local_command PASSED [ 93%]
tests/test_provider_specs.py::test_research_highlights_use_without_command_fails_soft PASSED [ 93%]
tests/test_provider_specs.py::test_research_highlights_local_filters_replace_not_concatenate PASSED [ 94%]
tests/test_provider_specs.py::test_spec_literals_match_schema_version_1 PASSED [ 94%]
tests/test_provider_specs.py::test_research_ref_expansion_format_is_a_pointer_not_path_bound PASSED [ 95%]
tests/test_provider_specs.py::test_diagram_manifests_are_excluded_from_inventory_and_hook PASSED [ 95%]
tests/test_release_dependency_floor.py::test_floor_check_caller_triggers_and_never_skips PASSED [ 95%]
tests/test_research_paths.py::test_research_xprompts_resolve_checkout_at_agent_runtime PASSED [ 96%]
tests/test_researcher_role.py::test_swarm_gives_every_non_planner_segment_the_researcher_role PASSED [ 96%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[Investigate caching #research-researcher] PASSED [ 97%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[Extend @research:202701/topic.md #research/more-researcher] PASSED [ 97%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[#research/prompt(Compare caching strategies)-researcher] PASSED [ 97%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[@research:202701/topic.md #research/image-researcher] PASSED [ 98%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[#research/diagrams-researcher] PASSED [ 98%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[@research:202701/topic.md #research/audio-researcher] PASSED [ 99%]
tests/test_researcher_role.py::test_single_researcher_macros_set_researcher_role_and_plan_stays_planner[@research:202701/topic.md #research/plan-planner] PASSED [ 99%]
tests/test_researcher_role.py::test_u4_research_swarm_plan_leaves_researchers_at_machine_limit PASSED [100%]

=================================== FAILURES ===================================
__ test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved] ___

block = '%id(!mine)\n#research_swarm', message = 'reserved'

    @pytest.mark.parametrize(
        ("block", "message"),
        [
            ("#research_swarm\n#plan", "plan=true"),
            ("#research_swarm(bead_id=other-1)", "conflicts with task"),
            ("%id(!mine)\n#research_swarm", "reserved"),
        ],
    )
    def test_conflicting_blocks_are_refused(block: str, message: str) -> None:
>       with pytest.raises(SaseBlockCompileError, match=message):
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       AssertionError: Regex pattern did not match.
E         Expected regex: 'reserved'
E         Actual message: 'Invalid SASE block for task dev-7.2: [user_identity_directive] SASE manages agent identities. Remove identity directives from the SASE block.'

tests/test_bead_swarm_launch.py:209: AssertionError
=========================== short test summary info ============================
FAILED tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved]
================= 1 failed, 241 passed, 4 deselected in 35.42s =================
error: recipe `test` failed on line 107 with exit code 1
failed  exit=1  duration=936384ms
verdict: undetermined; exit 1
=== sase check ===
Local commands in /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/sase/sase.yml were skipped (no-acknowledgment); run `sase config trust allow /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase` after review.
sase tool run 27847a66b4fdc2f163fda2ba4cad5a7f
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.50.0 from /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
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
[core-floor-probe] blocked_unpublished: sase-core-rs==0.47.4 is missing 44 capability(s), and at least one has no containing sase-core release tag yet.
[core-floor-probe] agent_hijack_provenance: first appears in sase-core d1ec1d4 (feat(agent-hijack): record whether a person or a restart holds a turn); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_expiry: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_hijack_reboot_pause: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] agent_name_sources_signature: first appears in sase-core b486a81 (feat(agent-names): cache parsed artifact and dismissed bundle fields); release v0.49.0 contains it.
[core-floor-probe] analyze_swarm_shape: first appears in sase-core 75afad7 (feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis); release v0.49.0 contains it.
[core-floor-probe] artifact_link_project_identity_accepted_keys: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_adopt: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_parse: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] artifact_link_project_identity_wire_schema_version: first appears in sase-core a08d086 (feat(artifact-link): add the project identity record for renamed projects); release v0.48.0 contains it.
[core-floor-probe] bead_delivered_by: first appears in sase-core 37a8d4d (feat(bead): close the bead a run works on together with the run); release v0.48.0 contains it.
[core-floor-probe] bead_record_contribution: first appears in sase-core c8457d3 (feat(beads): add the contribution event and read it everywhere); release v0.49.0 contains it.
[core-floor-probe] bead_reviewed_verdict: first appears in sase-core 63aa51d (feat(bead): store causes and the verdicts of reviewed runs); no release tag contains it yet.
[core-floor-probe] bead_runs: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_hold: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_pause: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_resume: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_settle: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_standing_start: first appears in sase-core 0e5a669 (feat(bead): enforce standing task and run lifecycles); release v0.48.0 contains it.
[core-floor-probe] bead_store_reviewed_verdict: first appears in sase-core 63aa51d (feat(bead): store causes and the verdicts of reviewed runs); no release tag contains it yet.
[core-floor-probe] bead_takeover_evaluate: first appears in sase-core 6d3e483 (feat(bead-takeover): add pure bead takeover rule and Python binding); release v0.48.0 contains it.
[core-floor-probe] check_automatic_project_add: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] decide_claim_growth: first appears in sase-core 642ff75 (feat(runner-capacity): decide whether a running claim may grow); release v0.50.0 contains it.
[core-floor-probe] decide_standing_start: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] decide_standing_verdict: first appears in sase-core 6304777 (feat(axe-chop): validate standing job findings and decide run starts and verdicts); release v0.48.0 contains it.
[core-floor-probe] machine_restart_hold: first appears in sase-core 1b483da (feat(machine-restart)!: bind continuation to a verified reboot hold); release v0.48.0 contains it.
[core-floor-probe] machine_restart_next: first appears in sase-core b93cd57 (feat(reboot): verify unsaved holds and decide when a planned restart can proceed); release v0.48.0 contains it.
[core-floor-probe] match_configured_projects: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] match_project_onboarding_record: first appears in sase-core 1803e80 (feat(project-onboarding): match configured projects and guard automatic adds); release v0.48.0 contains it.
[core-floor-probe] memory_read_owner: first appears in sase-core df733e6 (feat(memory-reads): summarize target reads and return outgoing ones); release v0.48.0 contains it.
[core-floor-probe] memory_target_reads_query: first appears in sase-core 542a5e4 (feat(memory-reads): carry and query the target of a memory read); release v0.48.0 contains it.
[core-floor-probe] merge_agent_role: first appears in sase-core 7e0e25e (feat(directives): parse %role and carry it through typed launch units); release v0.50.0 contains it.
[core-floor-probe] merge_queue_roles: first appears in sase-core 54d39af (feat(queue): parse role= on %queue and look it up for each turn); release v0.50.0 contains it.
[core-floor-probe] merge_urgency_level: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
[core-floor-probe] pick_urgency_profile: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
[core-floor-probe] provider_disable_clear_if_matches: first appears in sase-core defa23f (feat(provider): clear a disable only if it matches the reviewed record); release v0.48.0 contains it.
[core-floor-probe] provider_usage_project_pacing: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] provider_usage_validate_pacing_config: first appears in sase-core d8e891b (feat(provider-usage): pace size alias choices against weekly allowances); release v0.48.0 contains it.
[core-floor-probe] read_urgency_config: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
[core-floor-probe] resolve_turn_queue_weight: first appears in sase-core 5307ec6 (feat(runner-capacity): lift small launch budgets to weight and add role weight resolver); release v0.48.0 contains it.
[core-floor-probe] scan_agent_name_sources: first appears in sase-core b486a81 (feat(agent-names): cache parsed artifact and dismissed bundle fields); release v0.49.0 contains it.
[core-floor-probe] update_agent_artifact_index_dismissals: first appears in sase-core 29f37b4 (feat(agent-scan): reconcile affected dismissals and guard full syncs against stale writes); release v0.49.0 contains it.
[core-floor-probe] urgency_choice_clear: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
[core-floor-probe] urgency_choice_get: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
[core-floor-probe] urgency_choice_set: first appears in sase-core cab7ffb (feat(queue): add urgency levels and profiles); no release tag contains it yet.
{"cache_hit": true, "capabilities": [{"commit": "d1ec1d4", "name": "agent_hijack_provenance", "release": "v0.48.0", "subject": "feat(agent-hijack): record whether a person or a restart holds a turn"}, {"commit": "1b483da", "name": "agent_hijack_reboot_expiry", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "1b483da", "name": "agent_hijack_reboot_pause", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b486a81", "name": "agent_name_sources_signature", "release": "v0.49.0", "subject": "feat(agent-names): cache parsed artifact and dismissed bundle fields"}, {"commit": "75afad7", "name": "analyze_swarm_shape", "release": "v0.49.0", "subject": "feat(sase-block): resolve swarm ownership and opt in to multi-agent analysis"}, {"commit": "a08d086", "name": "artifact_link_project_identity_accepted_keys", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_adopt", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_parse", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "a08d086", "name": "artifact_link_project_identity_wire_schema_version", "release": "v0.48.0", "subject": "feat(artifact-link): add the project identity record for renamed projects"}, {"commit": "37a8d4d", "name": "bead_delivered_by", "release": "v0.48.0", "subject": "feat(bead): close the bead a run works on together with the run"}, {"commit": "c8457d3", "name": "bead_record_contribution", "release": "v0.49.0", "subject": "feat(beads): add the contribution event and read it everywhere"}, {"commit": "63aa51d", "name": "bead_reviewed_verdict", "release": null, "subject": "feat(bead): store causes and the verdicts of reviewed runs"}, {"commit": "0e5a669", "name": "bead_runs", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_hold", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_pause", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_resume", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_settle", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "0e5a669", "name": "bead_standing_start", "release": "v0.48.0", "subject": "feat(bead): enforce standing task and run lifecycles"}, {"commit": "63aa51d", "name": "bead_store_reviewed_verdict", "release": null, "subject": "feat(bead): store causes and the verdicts of reviewed runs"}, {"commit": "6d3e483", "name": "bead_takeover_evaluate", "release": "v0.48.0", "subject": "feat(bead-takeover): add pure bead takeover rule and Python binding"}, {"commit": "1803e80", "name": "check_automatic_project_add", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "642ff75", "name": "decide_claim_growth", "release": "v0.50.0", "subject": "feat(runner-capacity): decide whether a running claim may grow"}, {"commit": "6304777", "name": "decide_standing_start", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "6304777", "name": "decide_standing_verdict", "release": "v0.48.0", "subject": "feat(axe-chop): validate standing job findings and decide run starts and verdicts"}, {"commit": "1b483da", "name": "machine_restart_hold", "release": "v0.48.0", "subject": "feat(machine-restart)!: bind continuation to a verified reboot hold"}, {"commit": "b93cd57", "name": "machine_restart_next", "release": "v0.48.0", "subject": "feat(reboot): verify unsaved holds and decide when a planned restart can proceed"}, {"commit": "1803e80", "name": "match_configured_projects", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "1803e80", "name": "match_project_onboarding_record", "release": "v0.48.0", "subject": "feat(project-onboarding): match configured projects and guard automatic adds"}, {"commit": "df733e6", "name": "memory_read_owner", "release": "v0.48.0", "subject": "feat(memory-reads): summarize target reads and return outgoing ones"}, {"commit": "542a5e4", "name": "memory_target_reads_query", "release": "v0.48.0", "subject": "feat(memory-reads): carry and query the target of a memory read"}, {"commit": "7e0e25e", "name": "merge_agent_role", "release": "v0.50.0", "subject": "feat(directives): parse %role and carry it through typed launch units"}, {"commit": "54d39af", "name": "merge_queue_roles", "release": "v0.50.0", "subject": "feat(queue): parse role= on %queue and look it up for each turn"}, {"commit": "cab7ffb", "name": "merge_urgency_level", "release": null, "subject": "feat(queue): add urgency levels and profiles"}, {"commit": "cab7ffb", "name": "pick_urgency_profile", "release": null, "subject": "feat(queue): add urgency levels and profiles"}, {"commit": "defa23f", "name": "provider_disable_clear_if_matches", "release": "v0.48.0", "subject": "feat(provider): clear a disable only if it matches the reviewed record"}, {"commit": "d8e891b", "name": "provider_usage_project_pacing", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "d8e891b", "name": "provider_usage_validate_pacing_config", "release": "v0.48.0", "subject": "feat(provider-usage): pace size alias choices against weekly allowances"}, {"commit": "cab7ffb", "name": "read_urgency_config", "release": null, "subject": "feat(queue): add urgency levels and profiles"}, {"commit": "5307ec6", "name": "resolve_turn_queue_weight", "release": "v0.48.0", "subject": "feat(runner-capacity): lift small launch budgets to weight and add role weight resolver"}, {"commit": "b486a81", "name": "scan_agent_name_sources", "release": "v0.49.0", "subject": "feat(agent-names): cache parsed artifact and dismissed bundle fields"}, {"commit": "29f37b4", "name": "update_agent_artifact_index_dismissals", "release": "v0.49.0", "subject": "feat(agent-scan): reconcile affected dismissals and guard full syncs against stale writes"}, {"commit": "cab7ffb", "name": "urgency_choice_clear", "release": null, "subject": "feat(queue): add urgency levels and profiles"}, {"commit": "cab7ffb", "name": "urgency_choice_get", "release": null, "subject": "feat(queue): add urgency levels and profiles"}, {"commit": "cab7ffb", "name": "urgency_choice_set", "release": null, "subject": "feat(queue): add urgency levels and profiles"}], "declared_floor": "0.47.4", "exit_code": 4, "message": "sase-core-rs==0.47.4 is missing 44 capability(s), and at least one has no containing sase-core release tag yet.", "status": "blocked_unpublished"}
✓ committed plans
✓ docs (build + links)
✗ test (scoped)
[validate_sase_core_rs_version] sase-core checkout is ahead of sase's compatibility window: source version 0.50.0 from /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/Cargo.toml does not satisfy `sase`'s `sase-core-rs==0.47.4` dependency in pyproject.toml. No action is needed: editable installs build from the checkout regardless, and `tools/ratchet_core_pin` moves the published pin on the release branch at release time.
[setup] Note: the sase-core checkout is ahead of the published sase-core-rs pin in pyproject.toml; dev installs build from /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core regardless. This is normal — the release-branch reconciler ratchets the published pin at release time, so no action is needed here.
.venv/bin/python tools/setup_required_plugins
[setup] Installing required plugin sase-github>=0.2.24.
[setup] Installing required plugin sase-research-artifacts>=0.2.0.

┌───────────────────────────────────────────────────────┐
│                RUNNING: just test-scoped              │
└───────────────────────────────────────────────────────┘

---------- Running diff-scoped pytest selection... ----------
test selection escalated to the full suite (rules: context-baseline-stale, contract-set-always, marker-audit, no-baseline-depth-boost, serial-budget-exceeded); 6759 test files in scope
coverage contexts: baseline 96183d71b3ef (stale, 6331 commits behind HEAD) matched 0 changed file(s) and contributed 0 test file(s)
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
4 workers [41510 items]

........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  0%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  1%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  2%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  3%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  4%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  5%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  6%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  7%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  8%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [  9%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 10%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 11%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 12%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 13%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 14%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 15%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 16%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 17%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 18%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 19%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 20%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 21%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 22%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................................ [ 23%]
........................................................s............... [ 23%]
........................................................................ [ 23%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 24%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 25%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 26%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 27%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 28%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 29%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 30%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 31%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 32%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 33%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 34%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 35%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 36%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 37%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 38%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 39%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 40%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 41%]
........................................................................ [ 42%]
........................................................................ [ 42%]
........................................................................ [ 42%]
....................................................................s... [ 42%]
........................................................................ [ 42%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 43%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 44%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 45%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 46%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 47%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 48%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 49%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 50%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 51%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 52%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 53%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 54%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 55%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 56%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 57%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 58%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 59%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 60%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 61%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 62%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 63%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 64%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 65%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 66%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
........................................................................ [ 67%]
...........................................s............................ [ 67%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 68%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 69%]
........................................................................ [ 70%]
.........s.............................................................. [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 70%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 71%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 72%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 73%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 74%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
........................................................................ [ 75%]
.........................................................ssss........... [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 76%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 77%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 78%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 79%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 80%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 81%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 82%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 83%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 84%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 85%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 86%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 87%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
........................................................................ [ 88%]
................s....................................................... [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
........................................................................ [ 89%]
..........s............................................................. [ 89%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 90%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
........................................................................ [ 91%]
..............................s..............ss......................... [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 92%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 93%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 94%]
........................................................................ [ 95%]
..............sssss..................................................... [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 95%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 96%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 97%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 98%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
........................................................................ [ 99%]
......................................                                   [100%]

═══════════════════════════════ inline-snapshot ════════════════════════════════
INFO: inline-snapshot was disabled because you used xdist. This means that tests
with snapshots will continue to run, but snapshot(x) will only return x and 
inline-snapshot will not be able to fix snapshots or generate reports.


=============================== warnings summary ===============================
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui.command_line._completion_sources_shared
    self.import_plugin(import_spec, consider_entry_points=True)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.ace.tui._bench_tui_jk_helpers
    self.import_plugin(import_spec, consider_entry_points=True)

.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/config/__init__.py:915: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; tests.monitor._no_new_receipt
    self.import_plugin(import_spec, consider_entry_points=True)

tests/ace/tui/command_line/test_panel_shell_submit.py::test_tail_polling_never_touches_message_pump
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/ace/tui/command_line/test_panel_shell_submit.py:175: DeprecationWarning: 'asyncio.iscoroutinefunction' is deprecated and slated for removal in Python 3.16; use inspect.iscoroutinefunction() instead
    assert asyncio.iscoroutinefunction(CommandLineTranscript._tail_loop)

tests/ace/tui/command_line/test_run_policies.py::test_foreground_submit_runs_in_terminal_and_records
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/json/decoder.py:361: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._record_local_history.<locals>._record' was never awaited
    obj, end = self.scan_once(s, idx)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/command_line/test_transcript_scroll.py::test_panel_opens_anchored_at_bottom
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:94: RuntimeWarning: coroutine 'CommandLineScreenSubmissionMixin._submit_worker' was never awaited
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[0-settled_ok-True]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-False]
tests/test_agent_auto_restart_readopt_e2e.py::test_a_torn_monitor_handoff_starts_again_by_itself[7-settled_failed-True]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[job]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_during_lease_preparation_ends_with_one_proc[triage]
tests/test_axe_chop_bead_task_triage_admission_resume.py::test_kill_just_after_the_marker_never_submits_again
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1093324) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_caller_named_args
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_explicit_named_args_override_caller
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_flatten_preserves_wrapper_model_override
tests/test_macro_processor_workflow_execute.py::test_execute_workflow_passes_inherited_vcs_tag_without_context_leak
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/macro/workflow_runner_execute.py:254: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    flattened = flatten_anonymous_workflow(workflow, project=project)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_returns_workflow_for_pure_multistep
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/test_macro_processor_workflow_flatten.py:114: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_macro_and_workflow
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#batch_split' is deprecated; use '#!batch_split' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_slow_path_with_args
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/macro/workflow_runner_flatten.py:297: UserWarning: Standalone workflow '#deploy' is deprecated; use '#!deploy' instead.
    standalone = _find_standalone_workflow_ref(prompt_text, prompts)

tests/test_macro_processor_workflow_flatten.py::test_flatten_anonymous_workflow_preserves_wrapper_model_directive
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/test_macro_processor_workflow_flatten.py:421: UserWarning: Standalone workflow '#split' is deprecated; use '#!split' instead.
    result = flatten_anonymous_workflow(workflow)

tests/ace/tui/test_agent_archive_column_actions_interaction.py::test_J_and_K_switch_pulse_and_list_focus_without_moving_the_inbox
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/ace/tui/_agent_archive_column_helpers.py:78: RuntimeWarning: coroutine 'AgentMetadataPagerMixin._open_agent_metadata_pager' was never awaited
    by_container.setdefault(row["container_key"], []).append(row)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_column_app.py::test_open_mounts_the_archive_column_without_a_flag
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/unraisableexception.py:63: PytestUnraisableExceptionWarning: Exception ignored while finalizing coroutine <coroutine object open_archive_chooser.<locals>._hydrate_and_present at 0x7faa7b7ac640>: None
  
  Traceback (most recent call last):
    File "<string>", line 1, in <lambda>
  KeyError: '__import__'
  
  
    warnings.warn(pytest.PytestUnraisableExceptionWarning(msg))

tests/ace/tui/test_agent_archive_controller_lookup.py::test_lookup_miss_clears_pending_and_publishes_missing
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/main.py:503: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    def __init__(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/ace/tui/test_agent_archive_controller_prewarm.py::test_complete_idle_prewarms_once_and_idle_tick_skips_compile
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/_weakrefset.py:46: RuntimeWarning: coroutine '_run_archive_request' was never awaited
    self.data.add(ref(item, self._remove))
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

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

tests/agents_sync/test_publication_job.py::test_sigkilled_publisher_leaves_request_active_and_releases_locks
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1093330) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[admitted] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[killed] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_queue_role_weight_turns.py::test_the_loop_admits_a_turn_before_its_provider_runs[canceled] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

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

tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[False]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[False] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_role_grant_lifecycle.py::test_the_loop_ends_a_grant_before_it_finalizes[True] changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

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

tests/ace/tui/test_launchable_mru.py::test_launch_marks_pending_synchronously
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/ace/tui/actions/agent_workflow/_launch_submit_helpers.py:161: RuntimeWarning: coroutine 'schedule_submit_time_vcs_replay.<locals>.record_off_thread' was never awaited
    task = spawn_pump_free_task(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_staged_reconcile_crashes.py::test_gate_publication_survives_process_death_before_outer_receipt
tests/test_staged_reconcile_crashes.py::test_monitor_submit_survives_process_death_and_scheduler_reuses_proc
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1093327) is multi-threaded, use of fork() may lead to deadlocks in the child.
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

tests/sdd/test_artifact_link_event_acceptance_process_death.py::test_real_killed_publisher_process_leaves_no_corrupt_object_and_recovers
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/tests/sdd/test_artifact_link_event_acceptance_process_death.py:57: DeprecationWarning: This process (pid=1093327) is multi-threaded, use of fork() may lead to deadlocks in the child.
    child = os.fork()

tests/test_capacity_queue_waits.py::test_a_first_turn_that_queued_is_counted
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_capacity_queue_waits.py::test_a_first_turn_that_queued_is_counted changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/history/test_continuation_replay_hydration_retry.py::test_retry_then_fork_replay_end_to_end changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

tests/test_capacity_queue_waits.py::test_a_first_turn_canceled_in_the_queue_is_not
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/.venv/lib/python3.14/site-packages/_pytest/fixtures.py:1083: RuntimeWarning: tests/test_capacity_queue_waits.py::test_a_first_turn_canceled_in_the_queue_is_not changed the process working directory from '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase' to '<deleted>'; restored it.
    next(it)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
============================= system temp leakage ==============================
The test suite left new entries in a watched temp directory:
  /home/bryan/.cache/sase/tmp (1 new):
    - bob-cli-1by13-check
Route temporary files through pytest's tmp_path/tmp_path_factory, or pass an explicit dir= so sase's sibling files are collected with them. Entries under the managed SASE temp root mean something bypassed get_sase_managed_tmpdir(), which sandboxes itself under pytest.
Set SASE_TMP_LEAK_GUARD_DISABLED=1 to bypass this guard while debugging.
============================= slowest 20 durations =============================
139.08s call     tests/test_run_pytest_main.py::test_main_serial_snapshot_mode_never_acquires
128.04s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown]
113.86s call     tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows
89.83s call     tests/fakey/test_reboot_command_e2e.py::test_a_planned_reboot_brings_everybody_back_once
65.56s call     tests/fakey/test_reboot_command_e2e.py::test_whoever_is_stopped_or_held_stays_down
64.21s call     tests/test_launch_request_staging.py::test_typed_plan_and_continuation_survive_adoption
64.19s call     tests/history/test_continuation_replay_hydration_basic.py::test_hundred_handoff_from_final_monitor_result_grows_linearly
63.80s call     tests/fakey/test_bead_change_e2e.py::test_an_interrupt_starts_one_follow_up_however_the_command_ends[when noted]
59.85s call     tests/fakey/test_reboot_pause_e2e.py::test_dismissal_and_cancellation_win_before_admission
58.92s call     tests/fakey/test_bead_change_e2e.py::test_a_change_during_a_prepared_completion_goes_to_an_agent_first
52.26s call     tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[power-cut]
51.03s setup    tests/test_agent_artifact_marker_mutation_audit.py::test_tracked_marker_mutation_sites_are_reviewed
50.35s call     tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[shutdown]
50.29s call     tests/fakey/test_bead_change_e2e.py::test_an_interrupt_starts_one_follow_up_however_the_command_ends[never]
50.18s call     tests/ace/tui/modals/test_new_project_create_intent.py::test_plan_create_display_builds_mode_create_document
49.34s call     tests/test_project_display_presentation_audit.py::test_project_display_name_fallback_lives_only_in_chokepoint
47.76s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[order]
42.97s call     tests/fakey/test_reboot_command_e2e.py::test_a_killed_command_is_undone_by_the_job[undo]
41.52s call     tests/continuation/test_launch_local_capture_chain.py::test_twenty_launch_agent_monitor_cycles_keep_only_local_authored_text
39.87s call     tests/fakey/test_bead_change_e2e.py::test_an_agent_that_ignores_everything_gets_one_more_turn[None]
========= 41492 passed, 18 skipped, 156 warnings in 4611.09s (1:16:51) =========
error: recipe `test-scoped` failed on line 783 with exit code 1
error: recipe `check` failed on line 1071 with exit code 1
failed  exit=1  duration=7652907ms
unattrib  25.6s
triage test (scoped): 1 UNKNOWN stopped
UNKNOWN test (scoped): error: recipe `test-scoped` failed on line 783 with exit code 1 — extractor_generic; no owner
verdict: undetermined — 1 UNKNOWN; exit 1
failed  exit=1  duration=8597849ms

