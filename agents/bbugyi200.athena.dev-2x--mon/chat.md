# Chat History - ace-run (dev-2x--mon)

- **TIMESTAMP:** 2026-12-27 20:31:05 EST
- **MODEL:** codex/gpt-6.3-astra
- **AGENT:** dev-2x--mon

## Prompt

sase monitor start --command 'set -e\nexport CARGO_TARGET_DIR="${CARGO_TARGET_DIR:-$PWD/.venv/cargo-target}"\nexport SASE_PYTHON_PATH="$PWD/../sase"\nexport SASE_RUST_CORE_PATH="$PWD/../../gh/sase-org/sase-core"\njust install-venv\nuv pip install --python .venv/bin/python --no-deps ../../gh/sase-org/sase-research-artifacts\necho "Building debug Bob from bob-cli"\n(cd ../bob-cli && cargo build --locked --bin bob)\necho "Running debug Bob crash suite"\nBOB_E2E_BIN="$CARGO_TARGET_DIR/debug/bob" just e2e tests/e2e/test_crash_suite.py -q --tb=short\necho "Running full sase-bob check"\nsase tool run check' --reason 'Build matching SASE bindings and debug Bob, run the crash suite and full sase-bob check for dev-2x'

## Response

sase tool run 3441cd5858560e3d354166a2bd66451d
Resolved 56 packages in 112ms
   Building sase-bob @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob
      Built sase-bob @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob
Prepared 1 package in 392ms
Uninstalled 2 packages in 2ms
Installed 2 packages in 2ms
 ~ sase-bob==0.1.0 (from file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob)
 - sase-core-rs==0.47.4
 + sase-core-rs==0.44.2
Resolved 44 packages in 5ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase
Prepared 1 package in 586ms
Uninstalled 1 package in 4ms
Installed 1 package in 6ms
 ~ sase==0.19.0 (from file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase)
Resolved 1 package in 93ms
Installed 1 package in 11ms
 + maturin==1.17.1
🍹 Building a mixed python/rust project
🐍 Found CPython 3.14 at /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase-bob/.venv/bin/python
🔗 Found pyo3 bindings with abi3-py3.12 support
📡 Using build options features from pyproject.toml
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
   Compiling libc v0.2.186
   Compiling cfg-if v1.0.4
   Compiling shlex v1.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling zerocopy v0.8.48
   Compiling serde_core v1.0.228
   Compiling memchr v2.8.0
   Compiling autocfg v1.5.0
   Compiling itoa v1.0.18
   Compiling crossbeam-utils v0.8.21
   Compiling once_cell v1.21.4
   Compiling serde v1.0.228
   Compiling pin-project-lite v0.2.17
   Compiling zmij v1.0.21
   Compiling regex-syntax v0.8.10
   Compiling bytes v1.11.1
   Compiling smallvec v1.15.1
   Compiling log v0.4.29
   Compiling num-traits v0.2.19
   Compiling siphasher v1.0.4
   Compiling version_check v0.9.5
   Compiling serde_json v1.0.149
   Compiling futures-core v0.3.32
   Compiling cc v1.2.61
   Compiling crossbeam-epoch v0.9.21
   Compiling futures-sink v0.3.32
   Compiling aho-corasick v1.1.4
   Compiling crossbeam-deque v0.8.8
   Compiling errno v0.3.14
   Compiling equivalent v1.0.2
   Compiling hashbrown v0.17.0
   Compiling stable_deref_trait v1.2.1
   Compiling target-lexicon v0.12.16
   Compiling getrandom v0.2.17
   Compiling socket2 v0.6.3
   Compiling phf_shared v0.11.3
   Compiling mio v1.2.0
   Compiling tracing-core v0.1.36
   Compiling typenum v1.20.0
   Compiling psm v0.1.24
   Compiling stacker v0.1.25
   Compiling regex-automata v0.4.14
   Compiling signal-hook-registry v1.4.8
   Compiling futures-channel v0.3.32
   Compiling rand_core v0.6.4
   Compiling indexmap v2.14.0
   Compiling phf v0.11.3
   Compiling ppv-lite86 v0.2.21
   Compiling ring v0.17.14
   Compiling regex v1.12.3
   Compiling ucd-trie v0.1.7
   Compiling slab v0.4.12
   Compiling tower-service v0.3.3
   Compiling rand_chacha v0.3.1
   Compiling pyo3-build-config v0.22.6
   Compiling futures-task v0.3.32
   Compiling iana-time-zone v0.1.65
   Compiling futures-io v0.3.32
   Compiling bitflags v2.11.1
   Compiling parse-zoneinfo v0.3.1
   Compiling pest v2.9.4
   Compiling syn v2.0.117
   Compiling syn v3.0.9
   Compiling rand v0.8.6
   Compiling generic-array v0.14.7
   Compiling chrono v0.4.44
   Compiling ahash v0.8.12
   Compiling bstr v1.13.1
   Compiling anstyle v1.0.14
   Compiling same-file v1.0.6
   Compiling litemap v0.8.2
   Compiling pest_meta v2.9.4
   Compiling phf_generator v0.11.3
   Compiling writeable v0.6.3
   Compiling heck v0.5.0
   Compiling untrusted v0.9.0
   Compiling libm v0.2.16
   Compiling httparse v1.10.1
   Compiling serde_derive v1.0.228
   Compiling synstructure v0.13.2
   Compiling tokio-macros v2.7.0
   Compiling zerovec-derive v0.11.3
   Compiling tracing-attributes v0.1.31
   Compiling phf_codegen v0.11.3
   Compiling displaydoc v0.2.5
   Compiling futures-macro v0.3.32
   Compiling pest_generator v2.9.4
   Compiling tokio v1.52.2
   Compiling globset v0.4.19
   Compiling walkdir v2.5.0
   Compiling tracing v0.1.44
   Compiling http v1.4.0
   Compiling futures-util v0.3.32
   Compiling encoding_rs v0.8.35
   Compiling chrono-tz-build v0.3.0
   Compiling zerofrom-derive v0.1.7
   Compiling yoke-derive v0.8.2
   Compiling icu_normalizer_data v2.2.0
   Compiling utf8_iter v1.0.4
   Compiling icu_properties_data v2.2.0
   Compiling pest_derive v2.9.4
   Compiling http-body v1.0.1
   Compiling zerofrom v0.1.7
   Compiling ignore v0.4.32
   Compiling chrono-tz v0.9.0
   Compiling hybrid-array v0.4.16
   Compiling tokio-util v0.7.18
   Compiling httpdate v1.0.3
   Compiling tower-layer v0.3.3
   Compiling thiserror v2.0.18
   Compiling fnv v1.0.7
   Compiling parking_lot_core v0.9.12
   Compiling lazy_static v1.5.0
   Compiling deunicode v1.6.2
   Compiling yoke v0.8.2
   Compiling hashbrown v0.14.5
   Compiling globwalk v0.9.1
   Compiling encoding_rs_io v0.1.8
   Compiling humansize v2.1.3
   Compiling thiserror-impl v2.0.18
   Compiling http v0.2.12
   Compiling base64 v0.21.7
   Compiling thiserror v1.0.69
   Compiling zerovec v0.11.6
   Compiling zerotrie v0.2.4
   Compiling slug v0.1.6
   Compiling rayon-core v1.13.0
   Compiling clap_lex v1.1.1
   Compiling sync_wrapper v1.0.2
   Compiling pkg-config v0.3.33
   Compiling percent-encoding v2.3.2
   Compiling ryu v1.0.23
   Compiling cpufeatures v0.3.2
   Compiling rustls v0.21.12
   Compiling scopeguard v1.2.0
   Compiling unicode-segmentation v1.13.3
   Compiling ref-cast v1.0.27
   Compiling getrandom v0.4.2
   Compiling rustix v1.1.4
   Compiling vcpkg v0.2.15
   Compiling tinystr v0.8.3
   Compiling potential_utf v0.1.5
   Compiling either v1.19.0
   Compiling clap_builder v4.6.7
   Compiling form_urlencoded v1.2.2
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.3
   Compiling json5 v0.4.1
   Compiling lock_api v0.4.14
   Compiling rustls-webpki v0.101.7
   Compiling sct v0.7.1
   Compiling libsqlite3-sys v0.30.1
   Compiling icu_locale_core v2.2.0
   Compiling icu_collections v2.2.0
   Compiling crypto-common v0.1.7
   Compiling block-buffer v0.10.4
   Compiling clap_derive v4.6.7
   Compiling thiserror-impl v1.0.69
   Compiling ref-cast-impl v1.0.27
   Compiling serde_derive_internals v0.30.0
   Compiling time-core v0.1.8
   Compiling winnow v1.0.4
   Compiling unicode-width v0.2.2
   Compiling powerfmt v0.2.0
   Compiling num-conv v0.2.1
   Compiling icu_provider v2.2.0
   Compiling try-lock v0.2.5
   Compiling linux-raw-sys v0.12.1
   Compiling const-oid v0.10.3
   Compiling rustversion v1.0.22
   Compiling digest v0.10.7
   Compiling schemars_derive v1.2.3
   Compiling deranged v0.5.8
   Compiling toml_parser v1.1.5+spec-1.1.0
   Compiling clap v4.6.7
   Compiling want v0.3.1
   Compiling annotate-snippets v0.12.18
   Compiling time-macros v0.2.27
   Compiling digest v0.11.3
   Compiling icu_properties v2.2.0
   Compiling icu_normalizer v2.2.0
   Compiling itertools v0.11.0
   Compiling http-body v0.4.6
   Compiling h2 v0.3.27
   Compiling tower v0.5.3
   Compiling colored v2.2.0
   Compiling http-body-util v0.1.3
   Compiling idna_adapter v1.2.2
   Compiling pyo3-macros-backend v0.22.6
   Compiling pyo3-ffi v0.22.6
   Compiling derive_arbitrary v1.5.0
   Compiling serde_spanned v1.1.2
   Compiling toml_datetime v0.7.5+spec-1.1.0
   Compiling num-integer v0.1.46
   Compiling granit-parser v3.1.1
   Compiling socket2 v0.5.10
   Compiling memmap2 v0.9.11
   Compiling grep-matcher v0.1.9
   Compiling fastrand v2.4.1
   Compiling toml_writer v1.1.3+spec-1.1.0
   Compiling tera v1.20.1
   Compiling sase_workspace_hack v0.1.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-core/crates/sase_workspace_hack)
   Compiling winnow v0.7.15
   Compiling nohash-hasher v0.2.0
   Compiling dyn-clone v1.0.20
   Compiling atomic-waker v1.1.2
   Compiling mime v0.3.17
   Compiling cpufeatures v0.2.17
   Compiling home v0.5.12
   Compiling grep-searcher v0.1.17
   Compiling hyper v0.14.32
   Compiling tempfile v3.27.0
   Compiling time v0.3.47
   Compiling num-bigint v0.4.6
   Compiling idna v1.1.0
   Compiling serde-saphyr v3.1.0
   Compiling hyper v1.9.0
   Compiling toml v0.9.12+spec-1.1.0
   Compiling schemars v1.2.3
   Compiling table_formatter v0.6.1
   Compiling arbitrary v1.5.0
   Compiling etcetera v0.8.0
   Compiling rayon v1.12.0
   Compiling sha2 v0.11.3
   Compiling tokio-rustls v0.24.1
   Compiling clap-cargo v0.18.3
   Compiling dashmap v6.1.0
   Compiling parking_lot v0.12.5
   Compiling serde_urlencoded v0.7.1
   Compiling hashlink v0.9.1
   Compiling async-trait v0.1.89
   Compiling tokei v15.0.0
   Compiling crossbeam-channel v0.5.17
   Compiling term_size v0.3.2
   Compiling memoffset v0.9.1
   Compiling tinyvec v1.13.3
   Compiling base64 v0.22.1
   Compiling hex v0.4.3
   Compiling unsafe-libyaml v0.2.11
   Compiling fallible-iterator v0.3.0
   Compiling fallible-streaming-iterator v0.1.9
   Compiling similar v3.3.0
   Compiling axum-core v0.4.5
   Compiling pem v3.0.6
   Compiling hyper-rustls v0.24.2
   Compiling hyper-util v0.1.20
   Compiling unicode-normalization v0.1.25
   Compiling simple_asn1 v0.6.4
   Compiling url v2.5.8
   Compiling serde_yaml v0.9.34+deprecated
   Compiling sha2 v0.10.9
   Compiling sha1 v0.10.7
   Compiling rustls-pemfile v1.0.4
   Compiling sharded-slab v0.1.7
   Compiling matchers v0.2.0
   Compiling pyo3 v0.22.6
   Compiling async-stream-impl v0.3.6
   Compiling serde_path_to_error v0.1.20
   Compiling tracing-log v0.2.0
   Compiling fs2 v0.4.3
   Compiling thread_local v1.1.9
   Compiling semver v1.0.28
   Compiling unicode-casefold v0.2.0
   Compiling nu-ansi-term v0.50.3
   Compiling matchit v0.7.3
   Compiling webpki-roots v0.25.4
   Compiling ipnet v2.12.0
   Compiling sync_wrapper v0.1.2
   Compiling jsonwebtoken v9.3.1
   Compiling async-stream v0.3.6
   Compiling tracing-subscriber v0.3.23
   Compiling tower-http v0.5.2
   Compiling unindent v0.2.4
   Compiling reqwest v0.11.27
   Compiling indoc v2.0.7
   Compiling pyo3-macros v0.22.6
   Compiling axum v0.7.9
   Compiling snipstop-core v0.1.0 (https://github.com/bbugyi200/snipstop?rev=021c9fccb5f1d30163c4a0cae42efc8ddd72d4c5#021c9fcc)
   Compiling rusqlite v0.32.1
   Compiling sase_core v0.47.4 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-core/crates/sase_core)
athena-rustc-queue: admitted crate=sase_core prio=normal waited=0.0s mem=27GiB overlap=no
   Compiling sase_gateway v0.47.4 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-core/crates/sase_gateway)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=0s prio=normal reason=overlap-memory (20GiB available)
athena-rustc-queue: waiting for compile slot crate=sase_gateway elapsed=60s prio=normal reason=overlap-memory (22GiB available)
athena-rustc-queue: admitted crate=sase_gateway prio=normal waited=70.0s mem=24GiB overlap=yes
   Compiling sase_core_py v0.47.4 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-core/crates/sase_core_py)
athena-rustc-queue: admitted crate=sase_core_rs prio=normal waited=0.0s mem=24GiB overlap=yes
    Finished `release` profile [optimized] target(s) in 16m 18s
📦 Built wheel for abi3 Python ≥ 3.12 to /home/bryan/.cache/sase/tmp/agent-tmp/gh_bbugyi200__dev-ws11-261227_194449/.tmpBGS2GH/sase_core_rs-0.47.4-cp312-abi3-linux_x86_64.whl
✏️ Setting installed package as editable
🛠 Installed sase-core-rs-0.47.4
Resolved 1 package in 3ms
   Building sase @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase
      Built sase @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase
Prepared 1 package in 676ms
Uninstalled 1 package in 4ms
Installed 1 package in 11ms
 ~ sase==0.19.0 (from file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/sase)
Resolved 1 package in 1ms
   Building sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-research-artifacts
      Built sase-research-artifacts @ file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-research-artifacts
Prepared 1 package in 328ms
Uninstalled 1 package in 3ms
Installed 1 package in 3ms
 ~ sase-research-artifacts==0.3.1 (from file:///home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/gh/sase-org/sase-research-artifacts)
Building debug Bob from bob-cli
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
   Compiling litemap v0.8.3
   Compiling autocfg v1.5.1
   Compiling writeable v0.6.4
   Compiling scopeguard v1.2.0
   Compiling new_debug_unreachable v1.0.6
   Compiling phf_shared v0.14.0
   Compiling shlex v2.0.1
   Compiling generic-array v0.14.7
   Compiling serde_core v1.0.228
   Compiling equivalent v1.0.2
   Compiling utf8_iter v1.0.4
   Compiling num-traits v0.2.19
   Compiling simd-adler32 v0.3.9
   Compiling crc32fast v1.5.0
   Compiling allocator-api2 v0.2.21
   Compiling icu_normalizer_data v2.3.0
   Compiling icu_properties_data v2.3.0
   Compiling find-msvc-tools v0.1.9
   Compiling itoa v1.0.18
   Compiling lock_api v0.4.14
   Compiling precomputed-hash v0.1.1
   Compiling foldhash v0.2.0
   Compiling phf_generator v0.14.0
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.2
   Compiling utf8parse v0.2.2
   Compiling adler2 v2.0.1
   Compiling cc v1.2.63
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling log v0.4.30
   Compiling serde v1.0.228
   Compiling block-buffer v0.10.4
   Compiling hashbrown v0.17.1
   Compiling phf_codegen v0.14.0
   Compiling parking_lot v0.12.5
   Compiling miniz_oxide v0.8.9
   Compiling inout v0.1.4
   Compiling anstyle-parse v1.0.0
   Compiling hybrid-array v0.4.12
   Compiling cpufeatures v0.3.0
   Compiling anstyle-query v1.1.5
   Compiling anstyle v1.0.14
   Compiling dtoa v1.0.11
   Compiling rquickjs-sys v0.12.1
   Compiling is_terminal_polyfill v1.70.2
   Compiling tinyvec_macros v0.1.1
   Compiling string_cache v0.11.0
   Compiling colorchoice v1.0.5
   Compiling flate2 v1.1.9
   Compiling digest v0.10.7
   Compiling cipher v0.4.4
   Compiling tendril v0.5.1
   Compiling thiserror v2.0.18
   Compiling weezl v0.1.12
   Compiling zmij v1.0.21
   Compiling dtoa-short v0.3.5
   Compiling clap_lex v1.1.0
   Compiling unicode-width v0.2.3
   Compiling cpufeatures v0.2.17
   Compiling tinyvec v1.11.0
   Compiling anstream v1.0.0
   Compiling strsim v0.11.1
   Compiling rustix v1.1.5
   Compiling chacha20 v0.10.2
   Compiling crypto-common v0.2.2
   Compiling block-buffer v0.12.0
   Compiling indexmap v2.14.0
   Compiling fdeflate v0.3.7
   Compiling aho-corasick v1.1.4
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling unicode-normalization v0.1.25
   Compiling getopts v0.2.24
   Compiling nom v8.0.0
   Compiling clap_builder v4.6.7
   Compiling phf_shared v0.12.1
   Compiling servo_arc v0.5.0
   Compiling unicode-bidi v0.3.18
   Compiling quick-error v2.0.1
   Compiling zune-core v0.5.3
   Compiling regex-syntax v0.8.10
   Compiling unicode-properties v0.1.4
   Compiling synstructure v0.14.0
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling web_atoms v0.3.0
   Compiling derive_more-impl v2.1.1
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling cssparser-macros v0.7.1
   Compiling thiserror-impl v2.0.18
   Compiling bytecount v0.6.9
   Compiling chrono-tz v0.10.4
   Compiling color_quant v1.1.0
   Compiling percent-encoding v2.3.2
   Compiling serde_json v1.0.150
   Compiling iana-time-zone v0.1.65
   Compiling const-oid v0.10.2
   Compiling linux-raw-sys v0.12.1
   Compiling phf v0.14.0
   Compiling byteorder-lite v0.1.0
   Compiling pulldown-cmark v0.13.6
   Compiling derive_more v2.1.1
   Compiling rustc-hash v2.1.3
   Compiling pxfm v0.1.30
   Compiling regex-automata v0.4.14
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling cssparser v0.38.0
   Compiling form_urlencoded v1.2.2
   Compiling gif v0.14.2
   Compiling image-webp v0.2.4
   Compiling zerofrom v0.1.8
   Compiling nom_locate v5.0.0
   Compiling stringprep v0.1.5
   Compiling clap v4.6.7
   Compiling digest v0.11.3
   Compiling zune-jpeg v0.5.15
   Compiling moxcms v0.8.1
   Compiling phf v0.12.1
   Compiling yoke v0.8.3
   Compiling rand v0.10.1
   Compiling selectors v0.41.0
   Compiling png v0.18.1
   Compiling sha2 v0.10.9
   Compiling aes v0.8.4
   Compiling ecb v0.1.2
   Compiling cbc v0.1.2
   Compiling md-5 v0.10.6
   Compiling encoding_rs v0.8.35
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling markup5ever v0.40.0
   Compiling chrono v0.4.44
   Compiling unsafe-libyaml v0.2.11
   Compiling pulldown-cmark-escape v0.11.0
   Compiling unicase v2.10.0
   Compiling is_executable v1.0.6
   Compiling once_cell v1.21.4
   Compiling rangemap v1.7.1
   Compiling ttf-parser v0.25.1
   Compiling bytemuck v1.25.2
   Compiling ryu v1.0.23
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling ego-tree v0.11.1
   Compiling sha2 v0.11.0
   Compiling tempfile v3.27.0
   Compiling regex v1.12.3
   Compiling roxmltree v0.21.2
   Compiling clap_complete v4.6.11
   Compiling serde_yaml v0.9.34+deprecated
   Compiling image v0.25.10
   Compiling html5ever v0.40.1
   Compiling icu_collections v2.3.0
   Compiling icu_locale_core v2.3.0
   Compiling lopdf v0.40.0
   Compiling fs2 v0.4.3
   Compiling hex v0.4.3
   Compiling similar v2.7.0
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/bob-cli/crates/bob-obsidian-assets)
   Compiling base64 v0.22.1
   Compiling glob v0.3.4
   Compiling icu_provider v2.3.1
   Compiling rquickjs-core v0.12.1
   Compiling scraper v0.29.0
   Compiling icu_normalizer v2.3.0
   Compiling icu_properties v2.3.0
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling rquickjs v0.12.1
   Compiling url v2.5.8
   Compiling bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/external/projects/bob-cli)
athena-rustc-queue: admitted crate=bob_cli prio=normal waited=0.0s mem=22GiB overlap=no
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 3m 28s
Running debug Bob crash suite
using BOB_E2E_BIN=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bbugyi200__dev-ws11-261227_194449/debug/bob
EEEEEEEEEEEEEEEEEEEEEE                                                   [100%]
==================================== ERRORS ====================================
________ ERROR at setup of test_crash_after_draft_adopts_the_same_bead _________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
____ ERROR at setup of test_crash_between_bob_writes_reuses_the_orphan_note ____
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
___ ERROR at setup of test_crash_after_claim_keeps_the_link_and_records_once ___
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_______ ERROR at setup of test_block_edit_at_an_interrupted_claim[draft] _______
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_______ ERROR at setup of test_block_edit_at_an_interrupted_claim[note] ________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_______ ERROR at setup of test_block_edit_at_an_interrupted_claim[link] ________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_____ ERROR at setup of test_launch_ack_crash_before_ack_harvest_recovers ______
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
____ ERROR at setup of test_launch_ack_crash_after_ack_preserves_the_submit ____
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
___________ ERROR at setup of test_lost_handoff_holds_unproven_once ____________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
________________ ERROR at setup of test_double_submit_is_a_noop ________________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_____________ ERROR at setup of test_digest_race_then_fresh_settle _____________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_______ ERROR at setup of test_claim_race_with_warning_reuses_the_draft ________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
____ ERROR at setup of test_restored_tag_reclaims_without_a_new_generation _____
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
__________ ERROR at setup of test_restored_idless_block_holds_changed __________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_____________ ERROR at setup of test_identical_twins_are_isolated ______________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_____________ ERROR at setup of test_two_writers_refuse_then_busy ______________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_ ERROR at setup of test_a_gated_task_that_moves_is_dropped_and_never_launches _
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_____ ERROR at setup of test_requests_count_per_new_york_day_without_a_cap _____
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_ ERROR at setup of test_an_older_builds_limit_row_clears_and_the_task_runs[daily_cap-daily cap of 12 reached \xb7 runs after midnight] _
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
_ ERROR at setup of test_an_older_builds_limit_row_clears_and_the_task_runs[unreviewed_hold-12 returns await review \xb7 review one to resume] _
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
________ ERROR at setup of test_public_store_refuses_until_allow_public ________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
________ ERROR at setup of test_mid_flight_close_lets_the_worker_finish ________
tests/e2e/conftest.py:232: in e2e
    suite.setup()
tests/e2e/harness.py:247: in setup
    self.tick()  # first-enable baseline, no tags
    ^^^^^^^^^^^
tests/e2e/harness.py:480: in tick
    result = run_tick(
src/bob_sase/tick.py:457: in run_tick
    return run_pass(
src/bob_sase/tick.py:538: in run_pass
    return _run_stages(ctx, stages, record_as)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/tick.py:643: in _run_stages
    counts.update(stage.run(ctx))
                  ^^^^^^^^^^^^^^
src/bob_sase/tick.py:234: in _intake_stage
    report = run_intake(
src/bob_sase/intake.py:1008: in run_intake
    ).run()
      ^^^^^
src/bob_sase/intake.py:432: in run
    lines = self._observe()
            ^^^^^^^^^^^^^^^
src/bob_sase/intake.py:496: in _observe
    report = self.bob.requests()
             ^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:344: in requests
    data, version = self._run_json("agents requests", ())
                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:902: in _run_json
    data = self._json_object(verb, extra, operands=operands, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
src/bob_sase/bob_client.py:880: in _json_object
    proc = self._run(args, payload=payload)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   TypeError: RecordingBob._run() got an unexpected keyword argument 'payload'
=========================== short test summary info ============================
ERROR tests/e2e/test_crash_suite.py::test_crash_after_draft_adopts_the_same_bead
ERROR tests/e2e/test_crash_suite.py::test_crash_between_bob_writes_reuses_the_orphan_note
ERROR tests/e2e/test_crash_suite.py::test_crash_after_claim_keeps_the_link_and_records_once
ERROR tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[draft]
ERROR tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[note]
ERROR tests/e2e/test_crash_suite.py::test_block_edit_at_an_interrupted_claim[link]
ERROR tests/e2e/test_crash_suite.py::test_launch_ack_crash_before_ack_harvest_recovers
ERROR tests/e2e/test_crash_suite.py::test_launch_ack_crash_after_ack_preserves_the_submit
ERROR tests/e2e/test_crash_suite.py::test_lost_handoff_holds_unproven_once - ...
ERROR tests/e2e/test_crash_suite.py::test_double_submit_is_a_noop - TypeError...
ERROR tests/e2e/test_crash_suite.py::test_digest_race_then_fresh_settle - Typ...
ERROR tests/e2e/test_crash_suite.py::test_claim_race_with_warning_reuses_the_draft
ERROR tests/e2e/test_crash_suite.py::test_restored_tag_reclaims_without_a_new_generation
ERROR tests/e2e/test_crash_suite.py::test_restored_idless_block_holds_changed
ERROR tests/e2e/test_crash_suite.py::test_identical_twins_are_isolated - Type...
ERROR tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy - Type...
ERROR tests/e2e/test_crash_suite.py::test_a_gated_task_that_moves_is_dropped_and_never_launches
ERROR tests/e2e/test_crash_suite.py::test_requests_count_per_new_york_day_without_a_cap
ERROR tests/e2e/test_crash_suite.py::test_an_older_builds_limit_row_clears_and_the_task_runs[daily_cap-daily cap of 12 reached \xb7 runs after midnight]
ERROR tests/e2e/test_crash_suite.py::test_an_older_builds_limit_row_clears_and_the_task_runs[unreviewed_hold-12 returns await review \xb7 review one to resume]
ERROR tests/e2e/test_crash_suite.py::test_public_store_refuses_until_allow_public
ERROR tests/e2e/test_crash_suite.py::test_mid_flight_close_lets_the_worker_finish
22 errors in 9.29s
error: recipe `e2e` failed on line 120 with exit code 1
failed  exit=1  duration=1202674ms

