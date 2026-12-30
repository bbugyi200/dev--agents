# Chat History - ace-run (dev-48.1.6--mon)

- **TIMESTAMP:** 2026-12-30 16:02:25 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** dev-48.1.6--mon

## Prompt

sase monitor start --command 'rc=0; (cd /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts && SASE_RESEARCH_ARTIFACTS_SASE_SOURCE_DIR=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase SASE_RESEARCH_ARTIFACTS_SASE_CORE_SOURCE_DIR=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core sase tool run check) || rc=$?; (cd /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob && SASE_PYTHON_PATH=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase SASE_RUST_CORE_PATH=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core SASE_RESEARCH_ARTIFACTS_PATH=/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts just install-venv && GIT_EDITOR=true sase tool run check) || rc=$?; exit "$rc"' --reason 'Run sase tool run check in sase-research-artifacts and sase-bob for dev-48.1.6'

## Response

sase tool run 71e552887ac1e4260d6a08e217b44e5b
sase tool run 33a348f7f2e5145cd7fce9df48a0fdc3
Using CPython 3.14.7
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 58 packages in 94ms
   Building sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
      Built sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
Prepared 2 packages in 754ms
Installed 58 packages in 80ms
 + ast-serialize==0.13.1
 + attrs==26.1.0
 + bracex==3.4
 + build==1.6.1
 + coverage==7.18.1
 + iniconfig==2.3.1
 + jinja2==3.1.6
 + jsonschema==4.26.0
 + jsonschema-specifications==2025.9.1
 + librt==0.17.0
 + linkify-it-py==2.2.3
 + markdown-it-py==4.4.0
 + markupsafe==3.0.4
 + mdit-py-plugins==0.8.0
 + mdurl==0.1.2
 + mypy==2.5.0
 + mypy-extensions==1.2.0
 + packaging==26.4
 + pathspec==1.1.1
 + pillow==13.0.0
 + platformdirs==4.16.0
 + pluggy==1.7.0
 + pygments==2.19.2
 + pyinstrument==5.1.4
 + pyproject-hooks==1.3.3
 + pytest==9.2.0
 + pytest-cov==7.1.0
 + pytest-mock==3.17.0
 + pyyaml==6.0.5
 + referencing==0.37.0
 + resvg-py==0.3.3
 + rich==15.0.0
 + rpds-py==2026.12.2
 + ruamel-yaml==0.19.1
 + ruff==0.17.8
 + sase==0.20.0 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase)
 + sase-core-rs==0.47.4
 + sase-research-artifacts==0.3.1 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts)
 + schedule==1.2.2
 + textual==8.2.8
 + tree-sitter==0.27.0
 + tree-sitter-bash==0.25.1
 + tree-sitter-css==0.25.0
 + tree-sitter-go==0.25.0
 + tree-sitter-html==0.23.2
 + tree-sitter-java==0.23.5
 + tree-sitter-javascript==0.25.0
 + tree-sitter-json==0.24.8
 + tree-sitter-markdown==0.5.4
 + tree-sitter-python==0.25.0
 + tree-sitter-regex==0.25.0
 + tree-sitter-rust==0.24.2
 + tree-sitter-sql==0.3.13
 + tree-sitter-toml==0.7.0
 + tree-sitter-xml==0.7.0
 + tree-sitter-yaml==0.8.0
 + typing-extensions==4.16.0
 + wcmatch==13.0.2
just _install-local-sase-core
Resolved 1 package in 75ms
Installed 1 package in 11ms
 + maturin==1.17.3
cd '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py' && VIRTUAL_ENV='/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv' PYO3_USE_ABI3_FORWARD_COMPATIBILITY=1 '/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv/bin/maturin' develop --release
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling libc v0.2.186
   Compiling cfg-if v1.0.4
   Compiling find-msvc-tools v0.1.9
   Compiling shlex v1.3.0
   Compiling zerocopy v0.8.48
   Compiling serde_core v1.0.228
   Compiling memchr v2.8.0
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling crossbeam-utils v0.8.21
   Compiling once_cell v1.21.4
   Compiling pin-project-lite v0.2.17
   Compiling serde v1.0.228
   Compiling bytes v1.11.1
   Compiling zmij v1.0.21
   Compiling regex-syntax v0.8.10
   Compiling log v0.4.29
   Compiling smallvec v1.15.1
   Compiling cc v1.2.61
   Compiling siphasher v1.0.4
   Compiling futures-core v0.3.32
   Compiling num-traits v0.2.19
   Compiling version_check v0.9.5
   Compiling aho-corasick v1.1.4
   Compiling serde_json v1.0.149
   Compiling crossbeam-epoch v0.9.21
   Compiling crossbeam-deque v0.8.8
   Compiling equivalent v1.0.2
   Compiling target-lexicon v0.12.16
   Compiling hashbrown v0.17.0
   Compiling futures-sink v0.3.32
   Compiling errno v0.3.14
   Compiling stable_deref_trait v1.2.1
   Compiling getrandom v0.2.17
   Compiling mio v1.2.0
   Compiling psm v0.1.24
   Compiling socket2 v0.6.3
   Compiling tracing-core v0.1.36
   Compiling typenum v1.20.0
   Compiling phf_shared v0.11.3
   Compiling futures-channel v0.3.32
   Compiling indexmap v2.14.0
   Compiling regex-automata v0.4.14
   Compiling ppv-lite86 v0.2.21
   Compiling rand_core v0.6.4
   Compiling signal-hook-registry v1.4.8
   Compiling stacker v0.1.25
   Compiling phf v0.11.3
   Compiling rand_chacha v0.3.1
   Compiling ring v0.17.14
   Compiling iana-time-zone v0.1.65
   Compiling regex v1.12.3
   Compiling futures-io v0.3.32
   Compiling ucd-trie v0.1.7
   Compiling tower-service v0.3.3
   Compiling rand v0.8.6
   Compiling slab v0.4.12
   Compiling futures-task v0.3.32
   Compiling chrono v0.4.44
   Compiling parse-zoneinfo v0.3.1
   Compiling pyo3-build-config v0.22.6
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling pest v2.9.4
   Compiling bitflags v2.11.1
   Compiling phf_generator v0.11.3
   Compiling ahash v0.8.12
   Compiling generic-array v0.14.7
   Compiling bstr v1.13.1
   Compiling anstyle v1.0.14
   Compiling same-file v1.0.6
   Compiling litemap v0.8.2
   Compiling writeable v0.6.3
   Compiling untrusted v0.9.0
   Compiling pest_meta v2.9.4
   Compiling phf_codegen v0.11.3
   Compiling httparse v1.10.1
   Compiling libm v0.2.16
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling displaydoc v0.2.5
   Compiling futures-macro v0.3.32
   Compiling heck v0.5.0
   Compiling globset v0.4.19
   Compiling pest_generator v2.9.4
   Compiling walkdir v2.5.0
   Compiling chrono-tz-build v0.3.0
   Compiling tokio v1.52.2
   Compiling futures-util v0.3.32
   Compiling tracing v0.1.44
   Compiling http v1.4.0
   Compiling encoding_rs v0.8.35
   Compiling icu_properties_data v2.2.0
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling icu_normalizer_data v2.2.0
   Compiling utf8_iter v1.0.4
   Compiling ignore v0.4.32
   Compiling pest_derive v2.9.4
   Compiling zerofrom v0.1.7
   Compiling chrono-tz v0.9.0
   Compiling http-body v1.0.1
   Compiling tokio-util v0.7.18
   Compiling hybrid-array v0.4.16
   Compiling deunicode v1.6.2
   Compiling tower-layer v0.3.3
   Compiling yoke v0.8.2
   Compiling fnv v1.0.7
   Compiling thiserror v2.0.18
   Compiling httpdate v1.0.3
   Compiling parking_lot_core v0.9.12
   Compiling lazy_static v1.5.0
   Compiling globwalk v0.9.1
   Compiling hashbrown v0.14.5
   Compiling encoding_rs_io v0.1.8
   Compiling http v0.2.12
   Compiling thiserror-impl v2.0.18
   Compiling humansize v2.1.3
   Compiling slug v0.1.6
   Compiling scopeguard v1.2.0
   Compiling percent-encoding v2.3.2
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling unicode-segmentation v1.13.3
   Compiling ref-cast v1.0.27
   Compiling getrandom v0.4.2
   Compiling rustix v1.1.4
   Compiling either v1.19.0
   Compiling base64 v0.21.7
   Compiling vcpkg v0.2.15
   Compiling rayon-core v1.13.0
   Compiling clap_lex v1.1.1
   Compiling sync_wrapper v1.0.2
   Compiling thiserror v1.0.69
   Compiling pkg-config v0.3.33
   Compiling ryu v1.0.23
   Compiling cpufeatures v0.3.2
   Compiling rustls v0.21.12
   Compiling lock_api v0.4.14
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.3
   Compiling block-buffer v0.10.4
   Compiling crypto-common v0.1.7
   Compiling libsqlite3-sys v0.30.1
   Compiling clap_builder v4.6.7
   Compiling form_urlencoded v1.2.2
   Compiling rustls-webpki v0.101.7
   Compiling sct v0.7.1
   Compiling json5 v0.4.1
   Compiling clap_derive v4.6.7
   Compiling thiserror-impl v1.0.69
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling icu_locale_core v2.2.0
   Compiling icu_collections v2.2.0
   Compiling linux-raw-sys v0.12.1
   Compiling const-oid v0.10.3
   Compiling rustversion v1.0.22
   Compiling time-core v0.1.8
   Compiling winnow v1.0.4
   Compiling unicode-width v0.2.2
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling try-lock v0.2.5
   Compiling schemars_derive v1.2.3
   Compiling digest v0.11.3
   Compiling clap v4.6.7
   Compiling icu_provider v2.2.0
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling annotate-snippets v0.12.18
   Compiling deranged v0.5.8
   Compiling want v0.3.1
   Compiling time-macros v0.2.27
   Compiling digest v0.10.7
   Compiling tower v0.5.3
   Compiling itertools v0.11.0
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling h2 v0.3.27
   Compiling http-body v0.4.6
   Compiling colored v2.2.0
   Compiling http-body-util v0.1.3
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_workspace_hack)
   Compiling pyo3-ffi v0.22.6
   Compiling pyo3-macros-backend v0.22.6
   Compiling derive_arbitrary v1.5.0
   Compiling num-integer v0.1.46
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling serde_spanned v1.1.2
   Compiling granit-parser v3.1.1
   Compiling idna_adapter v1.2.2
   Compiling socket2 v0.5.10
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling mime v0.3.17
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling atomic-waker v1.1.2
   Compiling fastrand v2.4.1
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling dyn-clone v1.0.20
   Compiling num-bigint v0.4.6
   Compiling grep-searcher v0.1.17
   Compiling hyper v1.9.0
   Compiling idna v1.1.0
   Compiling etcetera v0.8.0
   Compiling tempfile v3.27.0
   Compiling hyper v0.14.32
   Compiling arbitrary v1.5.0
   Compiling time v0.3.47
   Compiling schemars v1.2.3
   Compiling serde-saphyr v3.1.0
   Compiling table_formatter v0.6.1
   Compiling sha2 v0.11.3
   Compiling toml v0.9.12+spec-1.1.0
   Compiling rayon v1.12.0
   Compiling tokio-rustls v0.24.1
   Compiling clap-cargo v0.18.3
   Compiling serde_urlencoded v0.7.1
   Compiling parking_lot v0.12.5
   Compiling dashmap v6.1.0
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling similar v3.3.0
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling tinyvec v1.13.3
   Compiling tokei v15.0.0
   Compiling base64 v0.22.1
   Compiling unsafe-libyaml v0.2.11
   Compiling hex v0.4.3
   Compiling axum-core v0.4.5
   Compiling simple_asn1 v0.6.4
   Compiling hyper-rustls v0.24.2
   Compiling hyper-util v0.1.20
   Compiling url v2.5.8
   Compiling unicode-normalization v0.1.25
   Compiling sha2 v0.10.9
   Compiling sha1 v0.10.7
   Compiling pem v3.0.6
   Compiling serde_yaml v0.9.34+deprecated
   Compiling rustls-pemfile v1.0.4
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling pyo3 v0.22.6
   Compiling async-stream-impl v0.3.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling sync_wrapper v0.1.2
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling matchit v0.7.3
   Compiling webpki-roots v0.25.4
   Compiling ipnet v2.12.0
   Compiling jsonwebtoken v9.3.1
   Compiling async-stream v0.3.6
   Compiling tracing-subscriber v0.3.23
   Compiling axum v0.7.9
   Compiling tower-http v0.5.2
   Compiling unindent v0.2.4
   Compiling indoc v2.0.7
   Compiling reqwest v0.11.27
   Compiling pyo3-macros v0.22.6
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.48.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core)
athena-rustc-queue: admitted crate=sase_core prio=normal waited=0.0s mem=17GiB overlap=no
   Compiling sase_gateway v0.48.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_gateway)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=overlap-memory (15GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=overlap-memory (18GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=120s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=180s prio=normal reason=overlap-memory (16GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=240s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=292.1s mem=18GiB overlap=no
   Compiling sase_core_py v0.48.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=20GiB overlap=no
    Finished `release` profile [optimized] target(s) in 17m 13s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws0-261230_090108/.tmpkroMsO/sase_core_rs-0.48.0-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.48.0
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
collecting ... collected 237 items / 4 deselected / 233 selected

tests/test_bead_swarm_launch.py::test_visual_and_planned_swarm_has_one_bead_owner_and_ordered_dependencies PASSED [  0%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm-final-final] PASSED [  0%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(linker=true)-final-linker] PASSED [  1%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true)-plan-plan] PASSED [  1%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true, linker=true)-plan-plan] PASSED [  2%]
tests/test_bead_swarm_launch.py::test_one_member_owns_the_bead_and_one_returns_it[#research_swarm(plan=true, image=true)-plan-plan] PASSED [  2%]
tests/test_bead_swarm_launch.py::test_framing_and_literal_brief_survive_every_prompt_consumer PASSED [  3%]
tests/test_bead_swarm_launch.py::test_bare_swarm_closes_the_bead_from_the_lead_without_a_linker PASSED [  3%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[#research_swarm\n#plan-plan=true] PASSED [  3%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[#research_swarm(bead_id=other-1)-conflicts with task] PASSED [  4%]
tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved] PASSED [  4%]
tests/test_ci_install_contract.py::test_ci_builds_coordinated_sase_sources PASSED [  5%]
tests/test_ci_install_contract.py::test_justfile_requires_both_source_overrides_together PASSED [  5%]
tests/test_ci_install_contract.py::test_pyproject_floor_matches_expected_first_supporting_release PASSED [  6%]
tests/test_ci_install_contract.py::test_release_smoke_builds_coordinated_sase_sources_and_uses_overrides PASSED [  6%]
tests/test_ci_install_contract.py::test_release_smoke_requires_clean_published_minimum_wheels PASSED [  6%]
tests/test_ci_install_contract.py::test_wheel_contract_is_source_coordination_not_published_minimum PASSED [  7%]
tests/test_ci_install_contract.py::test_shared_wheel_smoke_is_referenced_by_both_lanes PASSED [  7%]
tests/test_ci_install_contract.py::test_plugin_core_window_accepts_installed_sase_floor PASSED [  8%]
tests/test_ci_install_contract.py::test_plugin_never_imports_core_directly PASSED [  8%]
tests/test_ci_install_contract.py::test_entry_points_declared_once_each_to_avoid_double_registration PASSED [  9%]
tests/test_default_config.py::test_default_config_loads_expected_model_aliases_and_bucket PASSED [  9%]
tests/test_default_config.py::test_lead_and_image_aliases_use_unique_roles PASSED [  9%]
tests/test_default_config.py::test_xxlarge_alias_balances_fable_and_carbon_with_astra_fallback PASSED [ 10%]
tests/test_default_config.py::test_xxlarge_pool_rotates_equally_between_eligible_providers PASSED [ 10%]
tests/test_default_config.py::test_xxlarge_pool_serves_the_single_eligible_provider PASSED [ 11%]
tests/test_default_config.py::test_xxlarge_fallback_resolves_to_the_concrete_astra_tail PASSED [ 11%]
tests/test_default_config.py::test_image_alias_balances_astra_and_neon_without_fallback PASSED [ 12%]
tests/test_default_config.py::test_default_config_declares_research_tribe PASSED [ 12%]
tests/test_default_config.py::test_default_config_validates_against_config_schema PASSED [ 12%]
tests/test_filters.py::test_ref_inventory_globs_keep_swarm_drafts PASSED [ 13%]
tests/test_filters.py::test_file_hook_globs_exclude_swarm_drafts PASSED  [ 13%]
tests/test_filters.py::test_file_hook_globs_exclude_asset_folders_and_deeper_notes PASSED [ 14%]
tests/test_filters.py::test_file_hook_template_rejects_moved_asset_readme_from_lead PASSED [ 14%]
tests/test_filters.py::test_file_hook_filters_restrict_to_committed_routes PASSED [ 15%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.cdx-False] PASSED [ 15%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.cld-False] PASSED [ 15%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.grk-False] PASSED [ 16%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.mus-False] PASSED [ 16%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.gem-False] PASSED [ 17%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.final-True] PASSED [ 17%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.linker-True] PASSED [ 18%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.cdx-False] PASSED [ 18%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.gem-False] PASSED [ 18%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.final-True] PASSED [ 19%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[km.linker-True] PASSED [ 19%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.cdx-False] PASSED [ 20%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.cld-False] PASSED [ 20%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.grk-False] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.mus-False] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.gem-False] PASSED [ 21%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.final-True] PASSED [ 22%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[research.26.linker-True] PASSED [ 22%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[foo.cld-False] PASSED [ 23%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[cld-True] PASSED [ 23%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[foo-cld-True] PASSED [ 24%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[dev-7.2.1-True] PASSED [ 24%]
tests/test_filters.py::test_file_hook_agent_veto_covers_every_swarm_researcher[None-True] PASSED [ 24%]
tests/test_frontmatter.py::test_declared_properties_match_provider_spec PASSED [ 25%]
tests/test_frontmatter.py::test_sample_frontmatter_parses_into_declared_types PASSED [ 25%]
tests/test_frontmatter.py::test_detail_fields_are_all_declared_properties PASSED [ 26%]
tests/test_frontmatter.py::test_pane_declaration_references_safe_declared_fields PASSED [ 26%]
tests/test_macro_loading.py::test_all_eight_research_macros_load PASSED  [ 27%]
tests/test_macro_loading.py::test_research_plan_macro_contract_loads PASSED [ 27%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_loads_from_plugin_resources PASSED [ 27%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_expansion_preserves_mermaid_syntax PASSED [ 28%]
tests/test_macro_loading.py::test_mermaid_diagram_skill_generated_round_trip PASSED [ 28%]
tests/test_macro_loading.py::test_research_swarm_lead_chooses_visuals_and_researchers_hand_off PASSED [ 29%]
tests/test_macro_loading.py::test_input_types_yml_is_importable_from_the_package PASSED [ 29%]
tests/test_macro_loading.py::test_research_audio_declares_typed_input PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_omitted_edition_uses_brief_guide PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_explicit_full_uses_full_guide PASSED [ 30%]
tests/test_macro_loading.py::test_research_audio_prefers_sase_listen_then_standalone_then_uvx PASSED [ 31%]
tests/test_macro_loading.py::test_research_audio_rejects_misspelled_edition_with_brief_suggestion PASSED [ 31%]
tests/test_macro_loading.py::test_research_audio_colon_shorthand_rejects_breif PASSED [ 32%]
tests/test_macro_loading.py::test_research_audio_covers_guide_lint_render_and_delivery PASSED [ 32%]
tests/test_macro_loading.py::test_research_diagrams_takes_no_inputs PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_manifest_stem_and_label_contract PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_manifest_id_defines_figure_anchor PASSED [ 33%]
tests/test_macro_loading.py::test_research_diagrams_always_sets_the_status_variable PASSED [ 34%]
tests/test_macro_loading.py::test_research_diagrams_answers_reader_questions PASSED [ 34%]
tests/test_macro_loading.py::test_research_diagrams_draws_and_validates_by_the_guide PASSED [ 35%]
tests/test_macro_loading.py::test_research_diagrams_manifest_gains_audit_fields PASSED [ 35%]
tests/test_macro_loading.py::test_rendered_image_segment_inlines_guide_only_with_diagrams PASSED [ 36%]
tests/test_macro_loading.py::test_linker_treats_question_and_review_as_audit_notes PASSED [ 36%]
tests/test_macro_loading.py::test_research_diagrams_cap_scales_to_five_for_complex_reports PASSED [ 36%]
tests/test_macro_loading.py::test_research_diagrams_candidate_list_precedes_decision PASSED [ 37%]
tests/test_macro_loading.py::test_research_diagrams_records_considered_count PASSED [ 37%]
tests/test_macro_loading.py::test_research_diagrams_final_response_lists_every_candidate PASSED [ 38%]
tests/test_macro_loading.py::test_research_diagrams_fails_open PASSED    [ 38%]
tests/test_macro_loading.py::test_standalone_research_image_never_mentions_diagrams PASSED [ 39%]
tests/test_macro_loading.py::test_research_prompt_declares_typed_input PASSED [ 39%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args0] PASSED [ 39%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args1] PASSED [ 40%]
tests/test_macro_loading.py::test_research_diagrams_off_by_default[named_args2] PASSED [ 40%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args0] PASSED [ 41%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args1] PASSED [ 41%]
tests/test_macro_loading.py::test_research_diagrams_true_points_to_the_skill[named_args2] PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_declares_typed_input PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_declares_task_dispatch PASSED [ 42%]
tests/test_macro_loading.py::test_research_swarm_disabled_plan_preserves_existing_expansions PASSED [ 43%]
tests/test_macro_loading.py::test_research_swarm_plan_true_adds_independent_planner PASSED [ 43%]
tests/test_macro_loading.py::test_research_swarm_plan_nudges_only_the_lead PASSED [ 44%]
tests/test_macro_loading.py::test_research_swarm_plan_model_routes_only_to_planner PASSED [ 44%]
tests/test_macro_loading.py::test_research_swarm_planner_carries_capacity_and_priority PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_plan_ignores_inbound_wait_and_supports_solo_lead PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_rejects_unroutable_model_with_suggestion PASSED [ 45%]
tests/test_macro_loading.py::test_research_swarm_has_nine_top_level_segments PASSED [ 46%]
tests/test_macro_loading.py::test_research_swarm_plan_true_full_fanout_is_ten_segments PASSED [ 46%]
tests/test_macro_loading.py::test_research_swarm_defaults_to_three_expanded_agents PASSED [ 47%]
tests/test_macro_loading.py::test_research_swarm_can_opt_into_image_agent PASSED [ 47%]
tests/test_macro_loading.py::test_research_swarm_dependency_graph_preserved PASSED [ 48%]
tests/test_macro_loading.py::test_research_swarm_lead_and_linker_omit_false_link_derivation_claim PASSED [ 48%]
tests/test_macro_loading.py::test_research_swarm_wait_argument_gates_researchers_only PASSED [ 48%]
tests/test_macro_loading.py::test_research_swarm_omitted_models_use_per_provider_defaults PASSED [ 49%]
tests/test_macro_loading.py::test_research_swarm_custom_models_route_to_matching_roles_only PASSED [ 49%]
tests/test_macro_loading.py::test_research_swarm_omitted_wait_leaves_researchers_ungated PASSED [ 50%]
tests/test_macro_loading.py::test_research_swarm_researchers_carry_distinct_suffixes PASSED [ 50%]
tests/test_macro_loading.py::test_research_swarm_planners_carry_distinct_clans PASSED [ 51%]
tests/test_macro_loading.py::test_research_swarm_grok_and_muse_opt_in_add_segments PASSED [ 51%]
tests/test_macro_loading.py::test_research_swarm_gemini_opt_in_adds_segment PASSED [ 51%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_agy_drops_gemini_segment PASSED [ 52%]
tests/test_macro_loading.py::test_research_swarm_explicit_grok_true_adds_opt_in_researcher PASSED [ 52%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_grok_drops_opt_in_segment PASSED [ 53%]
tests/test_macro_loading.py::test_research_swarm_xxlarge_lead_reaches_only_final_with_expanded_roles PASSED [ 53%]
tests/test_macro_loading.py::test_research_swarm_codex_false_drops_cdx PASSED [ 54%]
tests/test_macro_loading.py::test_research_swarm_hard_disabled_provider_drops_segment PASSED [ 54%]
tests/test_macro_loading.py::test_research_swarm_soft_disabled_provider_keeps_segment PASSED [ 54%]
tests/test_macro_loading.py::test_research_swarm_soft_disabled_agy_keeps_gemini_segment PASSED [ 55%]
tests/test_macro_loading.py::test_research_swarm_all_researchers_off_yields_lead_only PASSED [ 55%]
tests/test_macro_loading.py::test_research_swarm_reports_use_provider_suffixes PASSED [ 56%]
tests/test_macro_loading.py::test_research_swarm_clan_resolves_from_lead_declaration PASSED [ 56%]
tests/test_macro_loading.py::test_research_prompt_suffix_branch_renders_without_artifacts PASSED [ 57%]
tests/test_macro_loading.py::test_research_swarm_omitted_queue_options_author_no_queue PASSED [ 57%]
tests/test_macro_loading.py::test_research_swarm_supplied_zero_runners_renders_on_every_agent PASSED [ 57%]
tests/test_macro_loading.py::test_research_swarm_supplied_runners_renders_on_every_agent PASSED [ 58%]
tests/test_macro_loading.py::test_research_swarm_supplied_priority_renders_on_every_agent PASSED [ 58%]
tests/test_macro_loading.py::test_research_swarm_priority_zero_is_not_omission PASSED [ 59%]
tests/test_macro_loading.py::test_research_swarm_priority_composes_with_wait PASSED [ 59%]
tests/test_macro_loading.py::test_research_registers_report_in_every_branch PASSED [ 60%]
tests/test_macro_loading.py::test_research_swarm_lead_lists_wait_artifacts_not_transcripts PASSED [ 60%]
tests/test_macro_loading.py::test_research_swarm_lead_renders_registered_reports_via_wait_artifacts PASSED [ 60%]
tests/test_macro_loading.py::test_research_plan_renders_waited_reports_in_both_naming_modes PASSED [ 61%]
tests/test_macro_loading.py::test_research_swarm_linker_opt_in_adds_segment PASSED [ 61%]
tests/test_macro_loading.py::test_research_swarm_plan_without_linker_registers_plain_lead_report PASSED [ 62%]
tests/test_macro_loading.py::test_research_swarm_plan_with_linker_registers_for_both_consumers PASSED [ 62%]
tests/test_macro_loading.py::test_research_swarm_linker_model_routes_to_linker_only PASSED [ 63%]
tests/test_macro_loading.py::test_research_swarm_image_model_routes_to_image_only PASSED [ 63%]
tests/test_macro_loading.py::test_research_swarm_image_implies_linker_without_duplicates PASSED [ 63%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-None] PASSED [ 64%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-None] PASSED [ 64%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-True] PASSED [ 65%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-True] PASSED [ 65%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[False-False] PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_diagrams_image_matrix[True-False] PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_audio_false_adds_nothing PASSED [ 66%]
tests/test_macro_loading.py::test_research_swarm_audio_opt_in_adds_segment_with_linker PASSED [ 67%]
tests/test_macro_loading.py::test_research_swarm_audio_opt_in_waits_only_for_lead PASSED [ 67%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[False-False] PASSED [ 68%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[True-False] PASSED [ 68%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[False-True] PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_planner_edges_and_lead_source[True-True] PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_expanded_uses_generated_cover_across_editions PASSED [ 69%]
tests/test_macro_loading.py::test_research_swarm_audio_implies_linker PASSED [ 70%]
tests/test_macro_loading.py::test_research_swarm_audio_model_routes_to_audio_only PASSED [ 70%]
tests/test_macro_loading.py::test_research_swarm_audio_ignores_swarm_wait_argument PASSED [ 71%]
tests/test_macro_loading.py::test_research_swarm_audio_carries_queue_options PASSED [ 71%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_defaults_to_brief PASSED [ 72%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_propagates_explicit_values PASSED [ 72%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_reaches_guide_command PASSED [ 72%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_alone_launches_no_audio PASSED [ 73%]
tests/test_macro_loading.py::test_research_swarm_audio_edition_with_linker_and_image PASSED [ 73%]
tests/test_macro_loading.py::test_research_swarm_linker_listen_card_only_when_audio PASSED [ 74%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_audio_handoff_at_launch PASSED [ 74%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_diagram_handoff_at_launch PASSED [ 75%]
tests/test_macro_loading.py::test_research_swarm_linker_diagram_rules_present_when_diagrams_off PASSED [ 75%]
tests/test_macro_loading.py::test_research_swarm_figure_anchor_text_is_gated PASSED [ 75%]
tests/test_macro_loading.py::test_research_swarm_figure_reference_sentence_rules PASSED [ 76%]
tests/test_macro_loading.py::test_research_swarm_figure_links_do_not_look_like_macro_syntax PASSED [ 76%]
tests/test_macro_loading.py::test_research_swarm_linker_ignores_swarm_wait_argument PASSED [ 77%]
tests/test_macro_loading.py::test_research_swarm_linker_carries_queue_options PASSED [ 77%]
tests/test_macro_loading.py::test_research_swarm_linker_final_layout_publishes_report PASSED [ 78%]
tests/test_macro_loading.py::test_research_swarm_linker_opens_with_research_query_then_infographic PASSED [ 78%]
tests/test_macro_loading.py::test_research_swarm_linker_converts_tables_to_lists PASSED [ 78%]
tests/test_macro_loading.py::test_research_swarm_linker_keeps_tables_by_default PASSED [ 79%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_diagram_text_follows_flag PASSED [ 79%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_step3_hygiene PASSED [ 80%]
tests/test_macro_loading.py::test_research_swarm_tables_to_lists_alone_launches_no_linker PASSED [ 80%]
tests/test_macro_loading.py::test_research_swarm_linker_renders_registered_lead_via_wait_artifacts PASSED [ 81%]
tests/test_macro_loading.py::test_research_image_strips_final_stem PASSED [ 81%]
tests/test_macro_loading.py::test_research_swarm_handoff_fields_render_values_at_launch PASSED [ 81%]
tests/test_macro_loading.py::test_research_swarm_handoff_fields_survive_prompt_formatting PASSED [ 82%]
tests/test_macro_loading.py::test_research_macros_keep_deferred_jinja_out_of_inline_code PASSED [ 82%]
tests/test_macro_loading.py::test_research_swarm_summary_neutralizes_text_block_closers PASSED [ 83%]
tests/test_macro_loading.py::test_research_swarm_omitted_bead_id_keeps_placeholder_clan PASSED [ 83%]
tests/test_macro_loading.py::test_research_swarm_dotted_bead_id_owns_members_and_lead PASSED [ 84%]
tests/test_macro_loading.py::test_research_swarm_bead_id_linker_keeps_lead_open PASSED [ 84%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_and_linker_leave_the_bead_to_the_planner[False] PASSED [ 84%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_and_linker_leave_the_bead_to_the_planner[True] PASSED [ 85%]
tests/test_macro_loading.py::test_research_swarm_bead_id_gemini_grok_image_matrix PASSED [ 85%]
tests/test_macro_loading.py::test_research_swarm_bead_id_diagrams_and_audio_separately PASSED [ 86%]
tests/test_macro_loading.py::test_research_swarm_bead_id_plan_true_alone_binds_the_planner PASSED [ 86%]
tests/test_macro_loading.py::test_research_swarm_planner_bead_delivery_covers_every_exit PASSED [ 87%]
tests/test_macro_loading.py::test_research_swarm_planner_without_a_bead_has_no_delivery_section PASSED [ 87%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[False-False] PASSED [ 87%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[True-False] PASSED [ 88%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[False-True] PASSED [ 88%]
tests/test_macro_loading.py::test_research_swarm_lead_links_report_to_bead_when_bound[True-True] PASSED [ 89%]
tests/test_macro_loading.py::test_research_swarm_bead_id_model_overrides_and_framing PASSED [ 89%]
tests/test_macro_loading.py::test_research_swarm_bead_id_hard_disabled_provider_still_filters PASSED [ 90%]
tests/test_macro_loading.py::test_research_swarm_unbound_launch_passes_unconfirmed_name_preflight PASSED [ 90%]
tests/test_macro_loading.py::test_research_swarm_bound_launch_keeps_all_forced_owners PASSED [ 90%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[flowchart-<svg width="603" height="600" viewBox="0 0 603 600"/>-603\xd7600 px, fit 100.0%] PASSED [ 91%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[state-<svg width="500px" height="800px" viewBox="0 0 500 800"/>-500\xd7800 px, fit 100.0%] PASSED [ 91%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_reads_diagram_dimensions[sequence-<svg width="100%" height="900" viewBox="0 0 700 900"/>-700\xd7900 px, fit 93.3%] PASSED [ 92%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_fails_visibly_below_fit_floor PASSED [ 92%]
tests/test_mermaid_skill.py::test_shipped_measurement_command_rejects_unusable_dimensions PASSED [ 93%]
tests/test_mermaid_skill.py::test_skill_pins_the_renderer_and_fit_contract PASSED [ 93%]
tests/test_no_bob_dependency.py::test_plugin_sources_and_docs_do_not_depend_on_bob PASSED [ 93%]
tests/test_provider_specs.py::test_research_ref_provider_discovered_with_provenance PASSED [ 94%]
tests/test_provider_specs.py::test_research_highlights_hook_discovered_with_required_command PASSED [ 94%]
tests/test_provider_specs.py::test_duplicate_ref_kind_is_reported_and_skipped PASSED [ 95%]
tests/test_provider_specs.py::test_use_and_inline_normalize_identically PASSED [ 95%]
tests/test_provider_specs.py::test_pane_only_override_preserves_provider_digest PASSED [ 96%]
tests/test_provider_specs.py::test_use_missing_provider_fails_soft PASSED [ 96%]
tests/test_provider_specs.py::test_research_highlights_use_resolves_with_local_command PASSED [ 96%]
tests/test_provider_specs.py::test_research_highlights_use_without_command_fails_soft PASSED [ 97%]
tests/test_provider_specs.py::test_research_highlights_local_filters_replace_not_concatenate PASSED [ 97%]
tests/test_provider_specs.py::test_spec_literals_match_schema_version_1 PASSED [ 98%]
tests/test_provider_specs.py::test_research_ref_expansion_format_is_a_pointer_not_path_bound PASSED [ 98%]
tests/test_provider_specs.py::test_diagram_manifests_are_excluded_from_inventory_and_hook PASSED [ 99%]
tests/test_release_dependency_floor.py::test_floor_check_caller_triggers_and_never_skips PASSED [ 99%]
tests/test_research_paths.py::test_research_xprompts_resolve_checkout_at_agent_runtime PASSED [100%]

====================== 233 passed, 4 deselected in 34.59s ======================
succeeded  exit=0  duration=1076110ms
triage unavailable: git show 65935e83821e11ed5a7f1015619ef59f3034febb:tests/reproducible_flake_baseline.txt failed: fatal: path 'tests/reproducible_flake_baseline.txt' does not exist in '65935e83821e11ed5a7f1015619ef59f3034febb'
Resolved 56 packages in 146ms
   Building sase-bob @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob
      Built sase-bob @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob
Prepared 1 package in 442ms
Uninstalled 2 packages in 586ms
Installed 2 packages in 18ms
 - sase==0.20.0
 + sase==0.20.0 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase)
 ~ sase-bob==0.1.0 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob)
Resolved 44 packages in 5ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
Prepared 1 package in 716ms
Uninstalled 1 package in 2ms
Installed 1 package in 6ms
 ~ sase==0.20.0 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase)
Resolved 1 package in 84ms
Installed 1 package in 13ms
 + maturin==1.17.3
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling pyo3-build-config v0.22.6
athena-rustc-queue: admitted crate=sase_core prio=normal waited=0.0s mem=17GiB overlap=no
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=overlap-memory (15GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=overlap-memory (18GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=120s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=180s prio=normal reason=overlap-memory (16GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=240s prio=normal reason=overlap-memory (17GiB available)
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=292.1s mem=18GiB overlap=no
   Compiling pyo3-ffi v0.22.6
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3 v0.22.6
   Compiling pyo3-macros v0.22.6
   Compiling sase_core_py v0.48.0 (/home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=23GiB overlap=no
    Finished `release` profile [optimized] target(s) in 8m 35s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws0-261230_090108/.tmpactKO1/sase_core_rs-0.48.0-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.48.0
Resolved 1 package in 20ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase
Prepared 1 package in 1.62s
Uninstalled 1 package in 10ms
Installed 1 package in 63ms
 ~ sase==0.20.0 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase)
Resolved 1 package in 1ms
   Building sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts
      Built sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts
Prepared 1 package in 613ms
Installed 1 package in 8ms
 + sase-research-artifacts==0.3.1 (from file:///home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-research-artifacts)
sase-core-rs: built from source /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/gh/sase-org/sase-core
sase tool run fab43ab9c3b9127cabb6e8f7ca350458
.venv/bin/ruff check src/ tests/
All checks passed!
.venv/bin/ruff format --check src/ tests/
222 files already formatted
.venv/bin/mypy
Success: no issues found in 72 source files
.venv/bin/pytest --cov --cov-report=term-missing 
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob
configfile: pyproject.toml
testpaths: tests
plugins: cov-7.1.0, platformdirs-4.16.0
collected 4901 items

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
tests/e2e/test_real_sase_plans.py sssssssssss                            [  2%]
tests/e2e/test_real_sase_privacy.py sssssss                              [  2%]
tests/e2e/test_real_sase_redo.py s                                       [  2%]
tests/e2e/test_real_sase_research.py ssssssssss                          [  3%]
tests/e2e/test_real_sase_routes.py ssss                                  [  3%]
tests/e2e/test_real_sase_sandbox.py sss                                  [  3%]
tests/e2e/test_real_sase_takeover.py sssssssss                           [  3%]
tests/e2e/test_real_sase_works_on.py sssssssssssssssssssssss             [  3%]
tests/e2e/test_takeover.py sssss                                         [  3%]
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
tests/test_bob_client.py ............................................... [ 14%]
........................................................................ [ 15%]
.................................................                        [ 16%]
tests/test_bridge.py ....................                                [ 17%]
tests/test_cancel.py ................................................... [ 18%]
..........................................                               [ 18%]
tests/test_claim.py .................................................... [ 19%]
........................................................................ [ 21%]
.............................................................            [ 22%]
tests/test_claim_bead.py ............................................... [ 23%]
................................                                         [ 24%]
tests/test_claim_integration.py ...........                              [ 24%]
tests/test_cli.py ...................................................... [ 25%]
......................                                                   [ 26%]
tests/test_config.py ................................................... [ 27%]
.................................                                        [ 27%]
tests/test_draft.py .................................................... [ 28%]
........................................................................ [ 30%]
........................................................................ [ 31%]
............................................................             [ 33%]
tests/test_enforcement.py ..............................                 [ 33%]
tests/test_entry_points.py ...........                                   [ 33%]
tests/test_evidence_links.py ...............................             [ 34%]
tests/test_for_bead.py ................................................. [ 35%]
.....................................................................    [ 36%]
tests/test_gateway.py ..............                                     [ 37%]
tests/test_grant_harvest.py ............................................ [ 38%]
........................................                                 [ 38%]
tests/test_handoff.py ......................                             [ 39%]
tests/test_harvest.py .................................................. [ 40%]
........................................................................ [ 41%]
........................................................................ [ 43%]
........................................................................ [ 44%]
........................................................................ [ 46%]
..............................................................           [ 47%]
tests/test_install_recipe.py .........................                   [ 48%]
tests/test_intake.py ................................................... [ 49%]
................................................                         [ 50%]
tests/test_lane.py .................................                     [ 50%]
tests/test_late_links.py ............................................... [ 51%]
.......................................                                  [ 52%]
tests/test_launch_and_fanout.py ........................................ [ 53%]
...........                                                              [ 53%]
tests/test_launch_gate.py .............................................. [ 54%]
.......................................................................  [ 55%]
tests/test_launch_refusal.py ....................................        [ 56%]
tests/test_ledger.py ................................................... [ 57%]
........................................................................ [ 59%]
............................................................             [ 60%]
tests/test_linked_copies.py ........................                     [ 60%]
tests/test_linked_plans.py ...............                               [ 61%]
tests/test_linked_reports.py ........................................... [ 62%]
....                                                                     [ 62%]
tests/test_linked_section.py .....................................       [ 62%]
tests/test_linked_tasks.py ............................................. [ 63%]
.                                                                        [ 63%]
tests/test_linked_walk.py ..................                             [ 64%]
tests/test_live_reach.py ............................................... [ 65%]
..                                                                       [ 65%]
tests/test_live_updates.py ............................................. [ 66%]
...................................                                      [ 66%]
tests/test_logged_runs.py .............................................. [ 67%]
.................................................                        [ 68%]
tests/test_machine_routing.py ............................               [ 69%]
tests/test_macro_steps.py .............................................. [ 70%]
...............................                                          [ 70%]
tests/test_macro_workflow.py ..............                              [ 71%]
tests/test_mail.py ...........                                           [ 71%]
tests/test_mirror.py ................................................... [ 72%]
...........................................................              [ 73%]
tests/test_mirror_tooling.py ....................                        [ 74%]
tests/test_models.py ................................................... [ 75%]
............................................................             [ 76%]
tests/test_next_run.py ................................................. [ 77%]
.                                                                        [ 77%]
tests/test_preview_area_check.py ....................................... [ 78%]
.................                                                        [ 78%]
tests/test_prompt_and_journal.py ................................        [ 79%]
tests/test_quiet_heartbeats.py ............                              [ 79%]
tests/test_reactions.py ................................................ [ 80%]
.............................                                            [ 80%]
tests/test_relink.py ....................                                [ 81%]
tests/test_rest.py ..................................................... [ 82%]
.......................................                                  [ 83%]
tests/test_returns.py ............................                       [ 83%]
tests/test_run_reads.py ..........................                       [ 84%]
tests/test_sase_api.py ................................................. [ 85%]
........................................................................ [ 86%]
........................................................................ [ 88%]
.......................................................                  [ 89%]
tests/test_sase_block.py .............................................   [ 90%]
tests/test_sase_client.py ....................                           [ 90%]
tests/test_scan.py ..................................................... [ 91%]
.......................................................                  [ 92%]
tests/test_section_round_trip.py ............                            [ 93%]
tests/test_section_split.py ............................................ [ 94%]
............................................................             [ 95%]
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
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=2946224) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96263c48b0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96263c47c0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96263c4220>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_before_launch_closes_bead_and_ledger
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625a980>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4d60>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b5300>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b54e0>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4f40>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4a90>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_retries_revoke_before_closing_bead
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:376: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4220>
    conn.execute(f"PRAGMA user_version = {int(version)}")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b7880>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b75b0>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b7c40>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b7100>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b6980>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_defers_when_approved_grant_client_is_unavailable
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:386: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4400>
    rows = self._conn.execute("SELECT * FROM observations ORDER BY id")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:375: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b6200>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:375: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b5030>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:375: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b6110>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:375: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b4e50>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[pending]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:375: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b66b0>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/linked_walk.py:28: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b7f10>
    def walk_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/linked_walk.py:28: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b6a70>
    def walk_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/linked_walk.py:28: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db8310>
    def walk_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_of_an_answered_question_says_how_to_replace_it[True]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/linked_walk.py:28: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db8040>
    def walk_copies(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625a110>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b71f0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b6890>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96260b5f30>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db85e0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db88b0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db8b80>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db8e50>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db9120>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db93f0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db96c0>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_holds_for_pause_and_trip
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/models.py:206: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db9990>
    if not all(isinstance(item, str) for item in items):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625b880>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625b3d0>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625b2e0>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9626259a80>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625b5b0>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625bd30>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9626258b80>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_refuses_bead_owned_by_another_generation
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/tests/fakes/fake_beads.py:114: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96262595d0>
    return tuple(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/error.py:6: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dba4d0>
    def __init__(self, name, index, line, column, buffer, pointer):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/error.py:6: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbad40>
    def __init__(self, name, index, line, column, buffer, pointer):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/.venv/lib/python3.14/site-packages/yaml/error.py:6: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbb010>
    def __init__(self, name, index, line, column, buffer, pointer):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbaa70>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbbf10>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625db9c60>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbb2e0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-None]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbbb50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-research.bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f96262596c0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625ba60>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625bb50>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625a7a0>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625b6a0>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9626dbf5b0>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3039: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625a5c0>
    self._parameters = types.MappingProxyType(params)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e3b4c0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e38b80>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e39990>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e3a020>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e3b100>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e3b790>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e389a0>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_redo_with_an_unchanged_recipe_recovers_after_a_failed_draft
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:296: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e38d60>
    self._conn.execute("COMMIT")
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e396c0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e395d0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e39300>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_relink.py::test_cli_dry_run_writes_nothing
  <frozen os>:709: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e398a0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_rest.py::test_a_new_tag_is_taken_as_fast_as_without_a_rest[False]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9626dbf2e0>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_rest.py::test_a_new_tag_is_taken_as_fast_as_without_a_rest[False]
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1422: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625e394e0>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_returning_agent_is_read_in_the_same_single_index_read
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f9625dbb880>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_returning_agent_is_read_in_the_same_single_index_read
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625ae30>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_returning_agent_is_read_in_the_same_single_index_read
  /home/bryan/.local/state/sase/workspaces/bugyi-life/dev/dev_12/sase/repos/external/projects/sase/src/sase/config/loading.py:93: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f962625a890>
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
src/bob_sase/block_reservation.py     146      3     68      3    97%   70, 175, 283
src/bob_sase/bob_client.py            496     23    156     19    94%   282-283, 286, 292-293, 302-303, 356, 364, 393, 456, 458, 471, 480, 486, 990->992, 1053, 1065, 1069, 1075, 1080, 1082, 1086, 1169
src/bob_sase/bridge.py                188      3     58      3    98%   308, 315, 479
src/bob_sase/cancel.py                308     14    102      6    94%   402-403, 406-409, 414-415, 438-440, 466, 527, 533
src/bob_sase/capture.py                96      6     36      5    92%   35, 95, 105, 110-111, 183
src/bob_sase/claim.py                 730     41    340     27    92%   339, 725, 784->788, 785->784, 894, 1264->1266, 1346, 1372, 1424, 1465, 1529, 1549-1553, 1643, 1713, 1746, 1753, 1773, 1779, 1799, 1804-1818, 1882-1884, 1937->1943, 1981->2040, 1987, 2122, 2132, 2230, 2237-2244, 2321
src/bob_sase/claim_bead.py            330      2    140      4    99%   474->493, 895->893, 897, 982
src/bob_sase/cli.py                   251      6     82      6    96%   495, 497, 518, 735-736, 742, 769->772
src/bob_sase/commands.py              818     50    288     24    93%   349, 353, 357->exit, 670->672, 673-674, 685-688, 691, 693, 748, 777, 1092-1093, 1132->1134, 1183, 1208, 1221-1222, 1309-1310, 1316-1317, 1328, 1398, 1452, 1480-1482, 1523-1528, 1549, 1597-1600, 1618->1626, 1681, 1873-1874, 1912-1913, 1915, 1941-1945, 1947, 1959
src/bob_sase/config.py                329      3    116      2    99%   358-361, 662
src/bob_sase/draft.py                 808     60    362     41    91%   377-379, 382-384, 467-469, 554, 609, 611, 766, 773, 781, 1505, 1554-1564, 1577, 1666, 1678, 1682, 1684, 1693-1697, 1699, 1737, 1749, 1770, 1772, 1788, 1849, 1869->1871, 1887, 1925, 1933, 1940-1941, 1957, 1981-1982, 1984, 2044, 2054->2056, 2065, 2069-2070, 2074, 2103-2107, 2109, 2114-2116, 2118->2127, 2121->2127, 2125-2126, 2128->exit, 2228->2225
src/bob_sase/enforcement.py           264     19    100      5    93%   153-154, 399, 450, 468, 492-493, 500-501, 508-509, 516-517, 524-525, 536-537, 542-543
src/bob_sase/for_bead.py              203      4     82      4    97%   254, 268, 286, 292
src/bob_sase/handoff.py               345    116    172     44    63%   37, 78-79, 81-82, 94-95, 100-101, 123-124, 126-127, 132-134, 141-142, 157-158, 174-178, 182-186, 194-198, 200-208, 210-213, 218-221, 234-236, 246-249, 256-259, 262-266, 272-283, 285-286, 291, 301-304, 311-312, 328-348, 351-354, 364-365, 374-375, 384-385, 390, 394-407, 410-429, 436, 439->434, 483-484, 490, 506, 530, 538, 540, 562-568, 579, 580->588, 589, 590->exit
src/bob_sase/harvest.py              2206    203   1038    114    89%   390, 432->430, 437, 455, 494-495, 529, 543->545, 569->exit, 737, 746, 767, 774, 812->818, 847-848, 851-852, 894, 921, 923, 950-951, 954-956, 965-966, 971-972, 979, 995, 1004-1005, 1007-1008, 1031-1035, 1045, 1139-1140, 1146, 1160-1161, 1191, 1297, 1328-1329, 1330->1337, 1376-1377, 1383, 1396-1398, 1402-1405, 1408, 1412-1415, 1453-1456, 1493-1494, 1499, 1506-1507, 1528, 1586, 1587->1589, 1614, 1653, 1792, 1804, 1832, 1861-1878, 1974, 1988-2000, 2027, 2037-2040, 2047-2048, 2075-2076, 2141-2142, 2162-2176, 2181-2194, 2332, 2367, 2419-2420, 2459-2461, 2488, 2492, 2670, 2728, 2761, 2787, 2798-2799, 2938-2939, 2947-2957, 3081, 3086, 3104, 3113-3118, 3146-3147, 3150-3151, 3171, 3173->3178, 3232-3233, 3286-3287, 3315, 3316->3318, 3323-3334, 3345-3347, 3351-3352, 3353->3361, 3361->3363, 3379->3387, 3387->3389, 3396-3397, 3412-3413, 3436, 3527-3528, 3538-3543, 3576-3577, 3606, 3649, 3666, 3684, 3715->exit, 3768, 3842-3843, 3845, 3848->3847, 3873, 3881, 3883, 3885, 3888, 3891, 3894, 3901-3902, 3942, 4244, 4333, 4380, 4383->4382, 4418, 4437, 4438->4447, 4542, 4562, 4585-4592, 4751-4752
src/bob_sase/health.py                367     12    134     18    94%   155->157, 225, 239, 373, 597, 603, 792->794, 794->796, 830, 832, 851->853, 853->855, 867, 882, 904, 906, 929, 958->960
src/bob_sase/intake.py                435     14    190     18    94%   363->365, 551-552, 570, 622->exit, 765, 767->772, 846, 849, 856, 862->871, 865->867, 871->exit, 940-944, 953->929, 962->exit, 974->976, 1032->1034, 1053, 1061
src/bob_sase/journal.py               109      3     18      1    97%   71-72, 97
src/bob_sase/lane.py                  161      6     42      5    95%   153, 239, 319, 322->324, 329-331
src/bob_sase/late_links.py            269     10     80      6    95%   320-321, 371, 374, 410-411, 472, 549, 599-600
src/bob_sase/launch_gate.py           886     80    370     45    90%   327, 346, 497, 510->518, 555, 567, 583-584, 588-590, 607-608, 617-618, 634, 639-640, 674, 677-679, 686, 718-719, 731-733, 736, 749-755, 779, 788-789, 792-793, 799, 802-804, 821->827, 823->827, 830-831, 843, 900, 932-934, 939, 947-948, 950-951, 979->981, 996->exit, 1009, 1035, 1055-1064, 1149, 1187->exit, 1196, 1201-1203, 1216-1227, 1277, 1287, 1332, 1351, 1383, 1477-1478, 1520->1522, 1535, 1548, 1553, 1555, 1580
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
src/bob_sase/reactions.py             523     97    232     40    81%   178->exit, 200-203, 221, 249, 313-317, 322, 344-345, 354, 357-358, 360, 394, 409, 427-428, 458, 468, 472, 481, 511-513, 514->516, 528, 534-535, 538, 541, 545, 560-561, 563, 567, 569, 600-602, 608, 634->644, 648, 655-656, 715-718, 727, 747, 753, 773-774, 792-793, 801-802, 808-809, 826-828, 841-842, 846-847, 857-859, 866, 868-875, 878, 882-884, 912-914, 929-930, 932-933, 938-940, 949, 956, 970-972, 986
src/bob_sase/relink.py                213     41     84     19    78%   98, 103, 114, 123-144, 161->168, 164-165, 171->173, 206->215, 209, 212, 218, 282-283, 371, 374-375, 386->385, 388, 398, 401, 408, 414->416, 417, 429, 434
src/bob_sase/rest.py                  225      3     46      4    97%   262, 277, 413->exit, 504
src/bob_sase/returns.py               134      1     44      1    99%   73
src/bob_sase/sase_api.py             2398    183    558     65    91%   218, 225-226, 232, 246-247, 254-255, 257->267, 281, 296-297, 303-304, 322-323, 336-337, 411, 433-434, 509-510, 609, 640, 643-644, 664->662, 678->676, 734, 738, 1290-1291, 1295, 1378-1379, 1386-1387, 1392, 1438, 1537, 1570, 1808, 1816, 1844->1872, 1849, 1854->1856, 1881, 1947, 2202, 2270-2271, 2353->2352, 2418, 2498, 2650->exit, 2664, 2781-2782, 2862-2864, 3004, 3029-3038, 3049-3063, 3154-3155, 3291, 3355, 3358, 3397, 3457, 3500->3502, 3558-3559, 3572-3577, 3595, 3598-3599, 3601, 3604, 3608->3610, 3610->3612, 3794-3795, 3841, 3847, 3888->3892, 3890->3889, 3925, 3945, 4033, 4096-4103, 4130-4131, 4262, 4266-4276, 4280, 4282, 4299, 4302, 4318, 4320, 4333-4347, 4358, 4362, 4374-4385, 4409, 4433-4451, 4481-4489, 4495-4498, 4535, 4541, 4552, 4554, 4577, 4579, 4584-4590, 4667, 4677, 4723, 4839-4841, 4862-4866, 4873-4877, 4914-4915, 4923-4924, 4932-4933, 4939-4943, 4957-4961
src/bob_sase/sase_block.py            280      7    124      6    97%   146, 253->263, 357->356, 436->438, 441, 467, 500-503
src/bob_sase/sase_client.py           210      5     52      4    97%   85, 179, 204, 339, 402
src/bob_sase/scan.py                  285      6    110      5    97%   402-404, 427->445, 528-529, 561, 674
src/bob_sase/store.py                 334     13    114     11    94%   173, 382, 529, 546, 560, 564, 568-572, 640, 660, 690, 734->733, 779
src/bob_sase/swarm_owner.py            60      3     20      1    95%   115, 123-124
src/bob_sase/task_types.py             92      2     40      2    97%   262->268, 265-267
src/bob_sase/tick.py                  287      4     44      1    98%   232, 709-711
src/bob_sase/visibility.py            315     16    124      8    95%   221, 260, 271, 299->298, 327->333, 360-361, 429-430, 453, 470-471, 480, 486-487, 498, 505-506
-------------------------------------------------------------------------------
TOTAL                               21062   1232   7192    677    93%

18 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.74%
========= 4705 passed, 196 skipped, 79 warnings in 1617.30s (0:26:57) ==========
succeeded  exit=0  duration=1647779ms
succeeded  exit=0  duration=3250955ms

