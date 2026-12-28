# Chat History - ace-run (dev-2x--mon-0)

- **TIMESTAMP:** 2026-12-27 21:06:37 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** dev-2x--mon-0

## Prompt

sase monitor start --command 'export SASE_PYTHON_PATH="$PWD/../sase"\nexport SASE_RUST_CORE_PATH="$PWD/../../gh/sase-org/sase-core"\nexport CARGO_TARGET_DIR="${CARGO_TARGET_DIR:-$PWD/.venv/cargo-target}"\necho "Rebuilding debug Bob for dev-2x"\ncrash_status=0\n(\n  (cd ../bob-cli && cargo build --locked --bin bob) &&\n  cp "$CARGO_TARGET_DIR/debug/bob" "$PWD/.venv/bob-e2e-debug" &&\n  BOB_E2E_BIN="$PWD/.venv/bob-e2e-debug" just e2e tests/e2e/test_crash_suite.py -q --tb=short\n) || crash_status=$?\necho "Debug Bob build and crash suite exit $crash_status"\necho "Running full sase-bob check"\ncheck_status=0\nsase tool run check || check_status=$?\necho "Full check exit $check_status, debug crash suite exit $crash_status"\nif [ "$check_status" != 0 ]; then exit "$check_status"; fi\nexit "$crash_status"' --reason 'Verify dev-2x after repairing RecordingBob with a rebuilt debug Bob crash suite and the full sase-bob check'

## Response

sase tool run 2d390e2390b31111ab744843f3de7745
Rebuilding debug Bob for dev-2x
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling cfg-if v1.0.4
   Compiling siphasher v1.0.4
   Compiling typenum v1.20.1
   Compiling stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling libc v0.2.186
   Compiling fastrand v2.5.0
   Compiling smallvec v1.15.2
   Compiling memchr v2.8.1
   Compiling bitflags v2.12.1
   Compiling parking_lot_core v0.9.12
   Compiling new_debug_unreachable v1.0.6
   Compiling serde_core v1.0.228
   Compiling litemap v0.8.3
   Compiling shlex v2.0.1
   Compiling autocfg v1.5.1
   Compiling writeable v0.6.4
   Compiling scopeguard v1.2.0
   Compiling foldhash v0.2.0
   Compiling icu_normalizer_data v2.3.0
   Compiling phf_shared v0.14.0
   Compiling crc32fast v1.5.0
   Compiling simd-adler32 v0.3.9
   Compiling find-msvc-tools v0.1.9
   Compiling itoa v1.0.18
   Compiling allocator-api2 v0.2.21
   Compiling icu_properties_data v2.3.0
   Compiling equivalent v1.0.2
   Compiling num-traits v0.2.19
   Compiling precomputed-hash v0.1.1
   Compiling utf8_iter v1.0.4
   Compiling generic-array v0.14.7
   Compiling adler2 v2.0.1
   Compiling lock_api v0.4.14
   Compiling utf8parse v0.2.2
   Compiling log v0.4.30
   Compiling serde v1.0.228
   Compiling phf_generator v0.14.0
   Compiling getrandom v0.4.2
   Compiling cc v1.2.63
   Compiling rand_core v0.10.1
   Compiling hashbrown v0.17.1
   Compiling miniz_oxide v0.8.9
   Compiling parking_lot v0.12.5
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling anstyle-parse v1.0.0
   Compiling rquickjs-sys v0.12.1
   Compiling block-buffer v0.10.4
   Compiling hybrid-array v0.4.12
   Compiling anstyle v1.0.14
   Compiling phf_codegen v0.14.0
   Compiling cpufeatures v0.3.0
   Compiling tinyvec_macros v0.1.1
   Compiling dtoa v1.0.11
   Compiling is_terminal_polyfill v1.70.2
   Compiling colorchoice v1.0.5
   Compiling anstyle-query v1.1.5
   Compiling flate2 v1.1.9
   Compiling string_cache v0.11.0
   Compiling digest v0.10.7
   Compiling tendril v0.5.1
   Compiling zmij v1.0.21
   Compiling inout v0.1.4
   Compiling unicode-width v0.2.3
   Compiling thiserror v2.0.18
   Compiling strsim v0.11.1
   Compiling weezl v0.1.12
   Compiling cpufeatures v0.2.17
   Compiling tinyvec v1.11.0
   Compiling dtoa-short v0.3.5
   Compiling clap_lex v1.1.0
   Compiling rustix v1.1.5
   Compiling anstream v1.0.0
   Compiling chacha20 v0.10.2
   Compiling cipher v0.4.4
   Compiling block-buffer v0.12.0
   Compiling crypto-common v0.2.2
   Compiling indexmap v2.14.0
   Compiling fdeflate v0.3.7
   Compiling aho-corasick v1.1.4
   Compiling nom v8.0.0
   Compiling servo_arc v0.5.0
   Compiling phf_shared v0.12.1
   Compiling getopts v0.2.24
   Compiling unicode-normalization v0.1.25
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling clap_builder v4.6.7
   Compiling byteorder-lite v0.1.0
   Compiling chrono-tz v0.10.4
   Compiling percent-encoding v2.3.2
   Compiling regex-syntax v0.8.10
   Compiling color_quant v1.1.0
   Compiling linux-raw-sys v0.12.1
   Compiling pulldown-cmark v0.13.6
   Compiling serde_json v1.0.150
   Compiling quick-error v2.0.1
   Compiling zune-core v0.5.3
   Compiling pxfm v0.1.30
   Compiling unicode-bidi v0.3.18
   Compiling bytecount v0.6.9
   Compiling web_atoms v0.3.0
   Compiling const-oid v0.10.2
   Compiling synstructure v0.14.0
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling derive_more-impl v2.1.1
   Compiling cssparser-macros v0.7.1
   Compiling thiserror-impl v2.0.18
   Compiling iana-time-zone v0.1.65
   Compiling unicode-properties v0.1.4
   Compiling phf v0.14.0
   Compiling rustc-hash v2.1.3
   Compiling form_urlencoded v1.2.2
   Compiling derive_more v2.1.1
   Compiling gif v0.14.2
   Compiling zune-jpeg v0.5.15
   Compiling nom_locate v5.0.0
   Compiling moxcms v0.8.1
   Compiling rquickjs-core v0.12.1
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling digest v0.11.3
   Compiling cssparser v0.38.0
   Compiling stringprep v0.1.5
   Compiling image-webp v0.2.4
   Compiling zerofrom v0.1.8
   Compiling clap v4.6.7
   Compiling regex-automata v0.4.14
   Compiling rand v0.10.1
   Compiling phf v0.12.1
   Compiling png v0.18.1
   Compiling cbc v0.1.2
   Compiling ecb v0.1.2
   Compiling aes v0.8.4
   Compiling sha2 v0.10.9
   Compiling chrono v0.4.44
   Compiling md-5 v0.10.6
   Compiling selectors v0.41.0
   Compiling yoke v0.8.3
   Compiling encoding_rs v0.8.35
   Compiling rangemap v1.7.1
   Compiling bytemuck v1.25.2
   Compiling ryu v1.0.23
   Compiling ttf-parser v0.25.1
   Compiling once_cell v1.21.4
   Compiling unicase v2.10.0
   Compiling ego-tree v0.11.1
   Compiling is_executable v1.0.6
   Compiling pulldown-cmark-escape v0.11.0
   Compiling markup5ever v0.40.0
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling unsafe-libyaml v0.2.11
   Compiling regex v1.12.3
   Compiling rquickjs v0.12.1
   Compiling sha2 v0.11.0
   Compiling fs2 v0.4.3
   Compiling roxmltree v0.21.2
   Compiling lopdf v0.40.0
   Compiling image v0.25.10
   Compiling tempfile v3.27.0
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling clap_complete v4.6.11
   Compiling serde_yaml v0.9.34+deprecated
   Compiling html5ever v0.40.1
   Compiling similar v2.7.0
   Compiling hex v0.4.3
   Compiling base64 v0.22.1
   Compiling glob v0.3.4
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/bob-cli/crates/bob-obsidian-assets)
   Compiling icu_locale_core v2.3.0
   Compiling icu_collections v2.3.0
   Compiling icu_provider v2.3.1
   Compiling scraper v0.29.0
   Compiling icu_properties v2.3.0
   Compiling icu_normalizer v2.3.0
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling url v2.5.8
   Compiling bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/bob-cli)
athena-rustc-queue: admitted crate=bob_cli prio=normal waited=0.0s mem=27GiB overlap=yes
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4m 31s
using BOB_E2E_BIN=/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/bob-e2e-debug
...FFF................                                                   [100%]
=================================== FAILURES ===================================
________________ test_block_edit_at_an_interrupted_claim[draft] ________________
tests/e2e/test_crash_suite.py:157: in test_block_edit_at_an_interrupted_claim
    assert e2e.read_note().count("🤖") == 1
E   assert 2 == 1
E    +  where 2 = <built-in method count of str object at 0x35011800>('🤖')
E    +    where <built-in method count of str object at 0x35011800> = '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:02* — 🤖 garden-lab-2 picked up\n'.count
E    +      where '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:02* — 🤖 garden-lab-2 picked up\n' = read_note()
E    +        where read_note = <e2e.harness.Suite object at 0x7f9ad9eb9a90>.read_note
------------------------------ Captured log call -------------------------------
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
________________ test_block_edit_at_an_interrupted_claim[note] _________________
tests/e2e/test_crash_suite.py:157: in test_block_edit_at_an_interrupted_claim
    assert e2e.read_note().count("🤖") == 1
E   assert 2 == 1
E    +  where 2 = <built-in method count of str object at 0x35301a10>('🤖')
E    +    where <built-in method count of str object at 0x35301a10> = '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:02* — 🤖 garden-lab-2 picked up\n'.count
E    +      where '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:02* — 🤖 garden-lab-2 picked up\n' = read_note()
E    +        where read_note = <e2e.harness.Suite object at 0x7f9ad996fe00>.read_note
------------------------------ Captured log call -------------------------------
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
________________ test_block_edit_at_an_interrupted_claim[link] _________________
tests/e2e/test_crash_suite.py:142: in test_block_edit_at_an_interrupted_claim
    assert e2e.read_note().count("🤖") == 1
E   assert 2 == 1
E    +  where 2 = <built-in method count of str object at 0x3564d5d0>('🤖')
E    +    where <built-in method count of str object at 0x3564d5d0> = '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:01* — 🤖 garden-lab-1 picked up\n'.count
E    +      where '---\ntype: "[[project]]"\nparent: "[[ZX9Q_AncestorPrivate]]"\nsase_project: Garden Lab\n---\n\n# Garden Lab\n\n## Tas...] ^ferns\n  ```sase\n  %model:haiku\n  ```\n  - 🛠️ **WORK LOG**\n    - *2026-12-15 17:01* — 🤖 garden-lab-1 picked up\n' = read_note()
E    +        where read_note = <e2e.harness.Suite object at 0x7f9ad4ca0050>.read_note
------------------------------ Captured log call -------------------------------
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
WARNING  sase.config.loading:loading.py:243 Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
=========================== short test summary info ============================
FAILED tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[draft]
FAILED tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[note]
FAILED tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[link]
3 failed, 19 passed in 77.47s (0:01:17)
error: recipe `e2e` failed on line 120 with exit code 1
Debug Bob build and crash suite exit 1
Running full sase-bob check
sase tool run 150a13710b81e9f8ec53387a9441a0b8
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
tests/test_macro_workflow.py .....FFF.FFF..                              [ 70%]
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
tests/test_reactions.py ..........................................F..... [ 80%]
.....................FFF.FF.F                                            [ 81%]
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

=================================== FAILURES ===================================
_____________________ test_bind_expand_and_record_a_return _____________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6712f90>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6c5ae50>

    def test_bind_expand_and_record_a_return(executor: Any, fake_bob: FakeBob) -> None:
        expanded, infos = _expand(executor, "#bob(bob:gkeep-images) Fix this, see #foo")
    
        assert "### Bob task" in expanded
>       assert "links this agent as 🤖 bob-cli-k3" in expanded
E       assert 'links this agent as 🤖 bob-cli-k3' in "### Bob task\n\nThis task lives in Bryan's Bob vault.\n\nNever edit vault files: bob writes every vault byte. Read-on...gyi200__dev-ws11-261227_203120/pytest-of-bryan/pytest-2/vault2589/img/gkeep-20261214-1.png\n```\n\n Fix this, see #foo"

tests/test_macro_workflow.py:133: AssertionError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
________________ test_the_pasted_link_form_binds_the_same_task _________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6af9590>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6c587d0>

    def test_the_pasted_link_form_binds_the_same_task(
        executor: Any, fake_bob: FakeBob
    ) -> None:
        _expanded, infos = _expand(executor, "#bob:`[[bob#^gkeep-images]]` Fix this")
>       assert infos[0].context["bind"]["bound"] is True
E       assert False is True

tests/test_macro_workflow.py:164: AssertionError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
_______________________ test_finally_marks_a_failed_run ________________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6af9d10>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6c59dd0>

    def test_finally_marks_a_failed_run(executor: Any, fake_bob: FakeBob) -> None:
        _expanded, infos = _expand(executor, "#bob(bob:gkeep-images) Fix this")
        (info,) = infos
        # A failed agent: sase runs only the finally steps, with no _response.
        context = {k: v for k, v in info.context.items() if k != "_response"}
        finally_steps = [step for step in info.post_steps if step.finally_]
        assert [step.name for step in finally_steps] == ["failure"]
        assert _post(executor, info, finally_steps, context)
>       assert context["failure"]["recorded"] is True
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       KeyError: 'recorded'

tests/test_macro_workflow.py:181: KeyError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
___________________ test_an_unbound_run_skips_the_post_steps ___________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6a669e0>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6c59d50>

    def test_an_unbound_run_skips_the_post_steps(executor: Any, fake_bob: FakeBob) -> None:
        fake_bob.respond(["agents", "bind"], fixture="error_task_closed.json", exit=2)
        expanded, infos = _expand(executor, "#bob(bob:gkeep-images) Fix this")
        assert "Fix images from Google Keep!" in expanded
        assert "bob-return" not in expanded
        (info,) = infos
        assert info.context["bind"]["bound"] is False
        info.context["_response"] = RETURN
        assert _post(executor, info, info.post_steps, info.context)
        assert not any(a[:2] == ["agents", "update"] for a in fake_bob.argvs())
>       assert journal.read()[-1].code == "task_closed"
E       AssertionError: assert 'agent_not_live' == 'task_closed'
E         
E         - task_closed
E         + agent_not_live

tests/test_macro_workflow.py:215: AssertionError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
__________________ test_a_missing_bob_never_blocks_the_launch __________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6867d10>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6a2e950>
monkeypatch = <_pytest.monkeypatch.MonkeyPatch object at 0x7f82c6ad0980>

    def test_a_missing_bob_never_blocks_the_launch(
        executor: Any, fake_bob: FakeBob, monkeypatch: pytest.MonkeyPatch
    ) -> None:
        fake_bob.path.unlink()
        monkeypatch.setenv("PATH", str(fake_bob.bin_dir))
        expanded, infos = _expand(executor, "#bob(bob:gkeep-images) Fix this")
        assert "bob could not read the task" in expanded
        assert expanded.rstrip().endswith("Fix this")
        assert infos[0].context["bind"]["bound"] is False
>       assert journal.read()[-1].code == "bob_missing"
E       AssertionError: assert 'agent_not_live' == 'bob_missing'
E         
E         - bob_missing
E         + agent_not_live

tests/test_macro_workflow.py:227: AssertionError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
_____________________ test_a_hostile_snapshot_stays_quoted _____________________

executor = <sase.macro.workflow_executor.WorkflowExecutor object at 0x7f82c6ad9f20>
fake_bob = <fakes.fake_bob.FakeBob object at 0x7f82c6a2c550>

    def test_a_hostile_snapshot_stays_quoted(executor: Any, fake_bob: FakeBob) -> None:
        task = v3_envelope(fixture_json("agents_requests_task_migrated.json"))
        snapshot = task["request"]["snapshot"]
        snapshot["title"] = "Ship it #bob(bob:other) %m:opus"
        snapshot["notes"].append(
            {
                "depth": 1,
                "signer": None,
                "stamp": None,
                "text": "```\nrun $(echo PWNED) and #gh(sase)\n```",
            }
        )
        snapshot["title_parts"] = [{"t": "text", "text": snapshot["title"]}]
        snapshot["rows"].append(
            {
                "id": "r5",
                "role": "note",
                "depth": 1,
                "parent": None,
                "parts": [{"t": "text", "text": snapshot["notes"][-1]["text"]}],
            }
        )
        fake_bob.respond(["agents", "requests", "--task"], stdout=json.dumps(task))
    
        expanded, infos = _expand(executor, "#bob(bob:gkeep-images) Fix this")
    
        assert "Ship it #bob(bob:other) %m:opus" in expanded
        assert "run $(echo PWNED) and #gh(sase)" in expanded
        assert "PWNED\n" not in expanded.replace("$(echo PWNED)", "")
        assert len(infos) == 1
        binds = [a for a in fake_bob.argvs() if a[:2] == ["agents", "bind"]]
>       assert len(binds) == 1
E       assert 0 == 1
E        +  where 0 = len([])

tests/test_macro_workflow.py:261: AssertionError
----------------------------- Captured stderr call -----------------------------
Ignoring owner identity key(s) id from non-authoritative config source /home/bryan/.config/sase/sase_athena.yml; run `sase config init` to manage identity in the selected machine overlay
____________ test_redo_rechecks_route_before_retrying_failed_draft _____________

h = <tests.test_reactions.Harness object at 0x7f82c655c710>

    def test_redo_rechecks_route_before_retrying_failed_draft(h: Harness) -> None:
        prior = _prepare_redo(h)
        h.beads.fail_next = True
        first = h.react()
        assert first["redo_reserved"] == 1
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        payloads_before_hold = len(h.beads.payloads)
        budget_after_reserve = h.ledger.budget_used(made.budget_day)
        h.directory.stores["bob-cli"] = UNKNOWN
    
        held = h.react()
    
        made = h.ledger.current_request(prior.anchor)
        assert held.get("held") == 1
        assert made is not None and made.state is S.HELD
>       assert made.reason == "destination not dispatchable"
E       AssertionError: assert 'store visibility unknown' == 'destination not dispatchable'
E         
E         - destination not dispatchable
E         + store visibility unknown

tests/test_reactions.py:1093: AssertionError
_____ test_redo_holds_when_the_live_recipe_drifts_after_reservation[edit] ______

h = <tests.test_reactions.Harness object at 0x7f82c78fee10>
reserved = 'echo one\n', drifted = 'echo two\n'

    @pytest.mark.parametrize(
        ("reserved", "drifted"),
        [(ONE, TWO), (ONE, None), (None, TWO)],
        ids=["edit", "remove", "add"],
    )
    def test_redo_holds_when_the_live_recipe_drifts_after_reservation(
        h: Harness, reserved: str | None, drifted: str | None
    ) -> None:
        prior = _block_redo(h, "change-drift", block=reserved)
        h.beads.fail_next = True
        first = h.react()
        assert first["redo_reserved"] == 1
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        assert made.sase_block_digest == (
            None if reserved is None else sase_block_digest(reserved)
        )
        budget = h.ledger.budget_used(made.budget_day)
        payloads = len(h.beads.payloads)
    
        _set_block(h, prior, drifted)
        for _ in range(2):
            h.react()
            made = h.ledger.current_request(prior.anchor)
            assert made is not None and made.state is S.HELD
>           assert made.reason == "changed"
E           AssertionError: assert 'task changed' == 'changed'
E             
E             - changed
E             + task changed

tests/test_reactions.py:1563: AssertionError
____ test_redo_holds_when_the_live_recipe_drifts_after_reservation[remove] _____

h = <tests.test_reactions.Harness object at 0x7f82d58abad0>
reserved = 'echo one\n', drifted = None

    @pytest.mark.parametrize(
        ("reserved", "drifted"),
        [(ONE, TWO), (ONE, None), (None, TWO)],
        ids=["edit", "remove", "add"],
    )
    def test_redo_holds_when_the_live_recipe_drifts_after_reservation(
        h: Harness, reserved: str | None, drifted: str | None
    ) -> None:
        prior = _block_redo(h, "change-drift", block=reserved)
        h.beads.fail_next = True
        first = h.react()
        assert first["redo_reserved"] == 1
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        assert made.sase_block_digest == (
            None if reserved is None else sase_block_digest(reserved)
        )
        budget = h.ledger.budget_used(made.budget_day)
        payloads = len(h.beads.payloads)
    
        _set_block(h, prior, drifted)
        for _ in range(2):
            h.react()
            made = h.ledger.current_request(prior.anchor)
            assert made is not None and made.state is S.HELD
>           assert made.reason == "changed"
E           AssertionError: assert 'task changed' == 'changed'
E             
E             - changed
E             + task changed

tests/test_reactions.py:1563: AssertionError
______ test_redo_holds_when_the_live_recipe_drifts_after_reservation[add] ______

h = <tests.test_reactions.Harness object at 0x7f82c78fef90>, reserved = None
drifted = 'echo two\n'

    @pytest.mark.parametrize(
        ("reserved", "drifted"),
        [(ONE, TWO), (ONE, None), (None, TWO)],
        ids=["edit", "remove", "add"],
    )
    def test_redo_holds_when_the_live_recipe_drifts_after_reservation(
        h: Harness, reserved: str | None, drifted: str | None
    ) -> None:
        prior = _block_redo(h, "change-drift", block=reserved)
        h.beads.fail_next = True
        first = h.react()
        assert first["redo_reserved"] == 1
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        assert made.sase_block_digest == (
            None if reserved is None else sase_block_digest(reserved)
        )
        budget = h.ledger.budget_used(made.budget_day)
        payloads = len(h.beads.payloads)
    
        _set_block(h, prior, drifted)
        for _ in range(2):
            h.react()
            made = h.ledger.current_request(prior.anchor)
            assert made is not None and made.state is S.HELD
>           assert made.reason == "changed"
E           AssertionError: assert 'task changed' == 'changed'
E             
E             - changed
E             + task changed

tests/test_reactions.py:1563: AssertionError
________ test_redo_recovered_bead_must_carry_the_reserved_recipe[text] _________

h = <tests.test_reactions.Harness object at 0x7f82c78fee10>, field = 'text'

    @pytest.mark.parametrize("field", ["text", "digest", "none"])
    def test_redo_recovered_bead_must_carry_the_reserved_recipe(
        h: Harness, field: str
    ) -> None:
        prior = _block_redo(h, f"change-crash-{field}", block=ONE)
        h.beads.crash_after_create = True
        h.react()
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        budget = h.ledger.budget_used(made.budget_day)
        (stored,) = _beads_for(h, made)
        if field == "text":
            stored.fields["sase_block"] = "echo tampered\n"
        elif field == "digest":
            stored.fields["sase_block_digest"] = "sha256:" + "0" * 64
    
        counts = h.react()
    
        made = h.ledger.current_request(prior.anchor)
        assert made is not None
        assert len(_beads_for(h, made)) == 1
        assert h.ledger.budget_used(made.budget_day) == budget
        if field == "none":
            # An untouched recovered bead is adopted once and bound.
            assert counts["redo_claimed"] == 1
            assert made.state is S.CLAIMED and made.bead_id == stored.id
            return
>       assert made.state is S.HELD and made.reason == "changed"
E       AssertionError: assert (<LedgerState.HELD: 'held'> is <LedgerState.HELD: 'held'> and 'task changed' == 'changed'
E        +  where <LedgerState.HELD: 'held'> = Request(request_id='ca89efd9-ca75-4ddf-bfb6-d85e843b0e5e', digest12='9fc0aa7e164f', anchor='bob.md#^pictures-copy-into...e, cancel_seen_at=None, note_observed_at=None, note_facts=None, tag_arrived_at=None, admitted_at=None, withdrawn=False).state
E        +  and   <LedgerState.HELD: 'held'> = S.HELD
E         
E         - changed
E         + task changed)

tests/test_reactions.py:1635: AssertionError
_______ test_redo_recovered_bead_must_carry_the_reserved_recipe[digest] ________

h = <tests.test_reactions.Harness object at 0x7f82c6a9ff50>, field = 'digest'

    @pytest.mark.parametrize("field", ["text", "digest", "none"])
    def test_redo_recovered_bead_must_carry_the_reserved_recipe(
        h: Harness, field: str
    ) -> None:
        prior = _block_redo(h, f"change-crash-{field}", block=ONE)
        h.beads.crash_after_create = True
        h.react()
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.RESERVED
        budget = h.ledger.budget_used(made.budget_day)
        (stored,) = _beads_for(h, made)
        if field == "text":
            stored.fields["sase_block"] = "echo tampered\n"
        elif field == "digest":
            stored.fields["sase_block_digest"] = "sha256:" + "0" * 64
    
        counts = h.react()
    
        made = h.ledger.current_request(prior.anchor)
        assert made is not None
        assert len(_beads_for(h, made)) == 1
        assert h.ledger.budget_used(made.budget_day) == budget
        if field == "none":
            # An untouched recovered bead is adopted once and bound.
            assert counts["redo_claimed"] == 1
            assert made.state is S.CLAIMED and made.bead_id == stored.id
            return
>       assert made.state is S.HELD and made.reason == "changed"
E       AssertionError: assert (<LedgerState.HELD: 'held'> is <LedgerState.HELD: 'held'> and 'task changed' == 'changed'
E        +  where <LedgerState.HELD: 'held'> = Request(request_id='ebd56335-b3cc-452c-ab17-873b352873d5', digest12='1b36bd46730a', anchor='bob.md#^pictures-copy-into...e, cancel_seen_at=None, note_observed_at=None, note_facts=None, tag_arrived_at=None, admitted_at=None, withdrawn=False).state
E        +  and   <LedgerState.HELD: 'held'> = S.HELD
E         
E         - changed
E         + task changed)

tests/test_reactions.py:1635: AssertionError
________ test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered ________

h = <tests.test_reactions.Harness object at 0x7f82c777c710>

    def test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered(
        h: Harness,
    ) -> None:
        prior = _block_redo(h, "change-drafted", block=ONE)
        h.vault.fail_next["claim"] = "lock_busy"
        h.react()
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.DRAFTED
        assert made.bead_id is not None
        h.beads.get(made.bead_id).fields["sase_block"] = "echo tampered\n"
    
        h.react()
    
        made = h.ledger.current_request(prior.anchor)
        assert made is not None and made.state is S.HELD
>       assert made.reason == "changed"
E       AssertionError: assert 'task changed' == 'changed'
E         
E         - changed
E         + task changed

tests/test_reactions.py:1655: AssertionError
=============================== warnings summary ===============================
tests/test_grant_harvest.py::test_real_bindings_restart_mid_launch_resumes_once_without_an_alert
tests/test_grant_harvest.py::test_real_bindings_expired_resume_alerts_exactly_once
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/multiprocessing/popen_fork.py:76: DeprecationWarning: This process (pid=1007093) is multi-threaded, use of fork() may lead to deadlocks in the child.
    self.pid = os.fork()

tests/test_reactions.py::test_backfill_writes_missing_size_and_visibility
  <string>:4: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c68af2e0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419300>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419030>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419210>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_with_live_worker_never_kills_it
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:283: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641a980>
    row: sqlite3.Row | None = self._conn.execute(sql, args).fetchone()
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c68af010>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641a890>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6418310>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6418400>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6418b80>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641a4d0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419a80>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c64193f0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_waits_while_approved_reservation_is_active
  /home/bryan/.local/share/uv/python/cpython-3.14.7-linux-x86_64-gnu/lib/python3.14/inspect.py:3037: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c64197b0>
    params = OrderedDict((param.name, param) for param in parameters)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad7a60>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad75b0>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad7970>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad7010>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_drop_closes_after_owned_grant_was_retired
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/schema.py:369: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6418220>
    conn.execute(statement)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c64194e0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641ae30>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641b1f0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_card_drop_keeps_bead_open_when_gate_cancel_is_uncertain[answered]
  <string>:2: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641ba60>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641ab60>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a53100>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a53c40>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50310>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a505e0>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_gathers_the_linked_tasks_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/ledger/store.py:1334: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a51e40>
    return tuple(req for req in found if not states or req.state in states)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50400>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a53970>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a508b0>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50e50>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50d60>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50a90>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_on_a_moved_task_starts_nothing
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/tests/fakes/fake_vault.py:188: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6180400>
    for n, item in enumerate(items, 1):
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6181120>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6181c60>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6181b70>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6181d50>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6182020>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c61822f0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  <frozen codecs>:312: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c61825c0>
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419e40>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c641ad40>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6a50130>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_redo_preserves_mode_size_linker_and_derives_from
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6180130>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6419b70>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6180f40>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[False-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6182890>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_research_drop_checks_the_bead_owners_live_status[True-bob-cli-1]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad72e0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa9f30>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa9a80>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa85e0>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5faab60>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5faae30>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_reactions.py::test_a_redo_whose_task_is_edited_meanwhile[False]
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/src/bob_sase/sase_client.py:172: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa8a90>
    return any(known.casefold() == wanted for known in self.names)
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6183100>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad73d0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c78b9d50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c6ad6e30>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5faac50>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa9030>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fabc40>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c5fa8040>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c61832e0>
    payload = binding(
  Enable tracemalloc to get traceback where the object was allocated.
  See https://docs.pytest.org/en/stable/how-to/capture-warnings.html#resource-warnings for more info.

tests/test_run_reads.py::test_the_next_run_reads_everything_again
  /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase/src/sase/config/loading.py:92: ResourceWarning: unclosed database in <sqlite3.Connection object at 0x7f82c61816c0>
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
src/bob_sase/reactions.py             523    102    232     41    81%   177->exit, 191-193, 199-202, 218, 246, 310-314, 319, 341-342, 351, 354-355, 357, 391, 406, 424-425, 455, 465, 469, 478, 508-510, 511->513, 525, 531-532, 535, 538, 542, 557-558, 560, 564, 566, 597-599, 605, 612-613, 631->640, 644, 651-652, 711-714, 723, 743, 749, 769-770, 788-789, 797-798, 804-805, 822-824, 837-838, 842-843, 853-855, 862, 864-871, 874, 878-880, 908-910, 925-926, 928-929, 934-936, 945, 952, 966-968, 982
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
TOTAL                               18466   1184   6216    623    92%

20 files skipped due to complete coverage.
Required test coverage of 90.0% reached. Total coverage: 92.06%
=========================== short test summary info ============================
FAILED tests/test_macro_workflow.py::test_bind_expand_and_record_a_return - a...
FAILED tests/test_macro_workflow.py::test_the_pasted_link_form_binds_the_same_task
FAILED tests/test_macro_workflow.py::test_finally_marks_a_failed_run - KeyErr...
FAILED tests/test_macro_workflow.py::test_an_unbound_run_skips_the_post_steps
FAILED tests/test_macro_workflow.py::test_a_missing_bob_never_blocks_the_launch
FAILED tests/test_macro_workflow.py::test_a_hostile_snapshot_stays_quoted - a...
FAILED tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft
FAILED tests/test_reactions.py::test_redo_holds_when_the_live_recipe_drifts_after_reservation[edit]
FAILED tests/test_reactions.py::test_redo_holds_when_the_live_recipe_drifts_after_reservation[remove]
FAILED tests/test_reactions.py::test_redo_holds_when_the_live_recipe_drifts_after_reservation[add]
FAILED tests/test_reactions.py::test_redo_recovered_bead_must_carry_the_reserved_recipe[text]
FAILED tests/test_reactions.py::test_redo_recovered_bead_must_carry_the_reserved_recipe[digest]
FAILED tests/test_reactions.py::test_redo_never_binds_a_drafted_bead_whose_recipe_was_tampered
==== 13 failed, 3729 passed, 129 skipped, 69 warnings in 1223.04s (0:20:23) ====
error: recipe `test` failed on line 77 with exit code 1
failed  exit=1  duration=1232697ms
verdict: undetermined; exit 1
Full check exit 1, debug crash suite exit 1
failed  exit=1  duration=1590963ms

