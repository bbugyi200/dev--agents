# Chat History - ace-run (dev-1e.1.1--mon)

- **TIMESTAMP:** 2026-12-21 14:37:49 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** dev-1e.1.1--mon

## Prompt

sase monitor start --command 'just check' --reason 'Verify bob-cli just check before closing phase dev-1e.1.1'

## Response

sase tool run c90ff3b4c3d7ab0793cbde6044834679

✅  CHECK
────────────────────────────────────────────────
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator
    Checking cfg-if v1.0.4
    Checking typenum v1.20.1
    Checking stable_deref_trait v1.2.1
    Checking smallvec v1.15.2
   Compiling siphasher v1.0.4
    Checking memchr v2.8.1
    Checking bitflags v2.12.1
   Compiling shlex v2.0.1
    Checking foldhash v0.2.0
    Checking allocator-api2 v0.2.21
    Checking equivalent v1.0.2
    Checking libc v0.2.186
    Checking zerofrom v0.1.8
    Checking rand_core v0.10.1
    Checking new_debug_unreachable v1.0.6
    Checking writeable v0.6.4
    Checking litemap v0.8.3
    Checking scopeguard v1.2.0
   Compiling cc v1.2.63
    Checking serde_core v1.0.228
    Checking precomputed-hash v0.1.1
    Checking yoke v0.8.3
    Checking simd-adler32 v0.3.9
   Compiling phf_shared v0.14.0
    Checking itoa v1.0.18
    Checking utf8_iter v1.0.4
    Checking hashbrown v0.17.1
    Checking lock_api v0.4.14
    Checking num-traits v0.2.19
    Checking adler2 v2.0.1
    Checking cpufeatures v0.3.0
    Checking log v0.4.30
    Checking utf8parse v0.2.2
    Checking icu_normalizer_data v2.3.0
    Checking zerovec v0.11.8
    Checking zerotrie v0.2.5
    Checking crc32fast v1.5.0
    Checking icu_properties_data v2.3.0
   Compiling phf_generator v0.14.0
    Checking colorchoice v1.0.5
    Checking anstyle-parse v1.0.0
    Checking miniz_oxide v0.8.9
    Checking tinyvec_macros v0.1.1
    Checking anstyle v1.0.14
    Checking linux-raw-sys v0.12.1
    Checking anstyle-query v1.1.5
    Checking generic-array v0.14.7
    Checking hybrid-array v0.4.12
    Checking is_terminal_polyfill v1.70.2
   Compiling phf_macros v0.14.0
    Checking parking_lot_core v0.9.12
   Compiling string_cache_codegen v0.11.2
   Compiling phf_codegen v0.14.0
    Checking getrandom v0.4.2
    Checking dtoa v1.0.11
    Checking indexmap v2.14.0
    Checking anstream v1.0.0
    Checking tinystr v0.8.4
    Checking potential_utf v0.1.6
    Checking flate2 v1.1.9
   Compiling rquickjs-sys v0.12.1
    Checking tinyvec v1.11.0
    Checking parking_lot v0.12.5
    Checking phf v0.14.0
    Checking dtoa-short v0.3.5
    Checking rustix v1.1.5
    Checking chacha20 v0.10.2
   Compiling web_atoms v0.3.0
    Checking tendril v0.5.1
    Checking icu_collections v2.3.0
    Checking crypto-common v0.1.7
    Checking icu_locale_core v2.3.0
    Checking block-padding v0.3.3
    Checking block-buffer v0.10.4
    Checking string_cache v0.11.0
    Checking regex-syntax v0.8.10
    Checking fastrand v2.5.0
    Checking once_cell v1.21.4
    Checking weezl v0.1.12
    Checking strsim v0.11.1
    Checking inout v0.1.4
    Checking clap_lex v1.1.0
    Checking digest v0.10.7
    Checking cpufeatures v0.2.17
    Checking unicode-width v0.2.3
    Checking rand v0.10.1
    Checking unicode-normalization v0.1.25
    Checking derive_more v2.1.1
    Checking cipher v0.4.4
    Checking cssparser v0.38.0
    Checking serde v1.0.228
    Checking crypto-common v0.2.2
    Checking block-buffer v0.12.0
    Checking clap_builder v4.6.7
    Checking getopts v0.2.24
    Checking fdeflate v0.3.7
    Checking nom v8.0.0
    Checking aho-corasick v1.1.4
    Checking icu_provider v2.3.1
    Checking phf_shared v0.12.1
    Checking servo_arc v0.5.0
    Checking color_quant v1.1.0
    Checking byteorder-lite v0.1.0
    Checking const-oid v0.10.2
    Checking percent-encoding v2.3.2
    Checking zune-core v0.5.3
    Checking iana-time-zone v0.1.65
    Checking rustc-hash v2.1.3
    Checking icu_normalizer v2.3.0
    Checking icu_properties v2.3.0
    Checking quick-error v2.0.1
    Checking unicode-bidi v0.3.18
    Checking unicode-properties v0.1.4
    Checking pxfm v0.1.30
    Checking bytecount v0.6.9
    Checking tempfile v3.27.0
    Checking selectors v0.41.0
    Checking markup5ever v0.40.0
    Checking image-webp v0.2.4
    Checking zune-jpeg v0.5.15
    Checking chrono v0.4.44
    Checking form_urlencoded v1.2.2
    Checking digest v0.11.3
    Checking regex-automata v0.4.14
    Checking gif v0.14.2
    Checking stringprep v0.1.5
    Checking html5ever v0.40.1
    Checking phf v0.12.1
    Checking thiserror v2.0.18
    Checking png v0.18.1
    Checking clap v4.6.7
    Checking aes v0.8.4
    Checking ecb v0.1.2
    Checking cbc v0.1.2
    Checking sha2 v0.10.9
    Checking md-5 v0.10.6
    Checking zmij v1.0.21
    Checking encoding_rs v0.8.35
    Checking ttf-parser v0.25.1
    Checking rangemap v1.7.1
    Checking idna_adapter v1.2.2
    Checking is_executable v1.0.6
    Checking bytemuck v1.25.2
    Checking base64 v0.22.1
    Checking ego-tree v0.11.1
    Checking unsafe-libyaml v0.2.11
    Checking idna v1.1.0
    Checking ryu v1.0.23
    Checking pulldown-cmark-escape v0.11.0
    Checking unicase v2.10.0
    Checking chrono-tz v0.10.4
    Checking serde_json v1.0.150
    Checking clap_complete v4.6.11
    Checking scraper v0.29.0
    Checking sha2 v0.11.0
    Checking fs2 v0.4.3
    Checking url v2.5.8
    Checking nom_locate v5.0.0
    Checking roxmltree v0.21.2
    Checking pulldown-cmark v0.13.6
    Checking bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_18/sase/repos/external/projects/bob-cli/crates/bob-obsidian-assets)
    Checking regex v1.12.3
    Checking serde_yaml v0.9.34+deprecated
    Checking similar v2.7.0
    Checking glob v0.3.4
    Checking hex v0.4.3
    Checking moxcms v0.8.1
   Compiling libsqlite3-sys v0.38.1
    Checking wait-timeout v0.2.1
    Checking time-core v0.1.9
    Checking bit-vec v0.10.2
    Checking deranged v0.5.8
    Checking quick-error v1.2.3
    Checking num-conv v0.2.2
    Checking powerfmt v0.2.0
    Checking fnv v1.0.7
    Checking hashlink v0.12.1
    Checking quick-xml v0.41.0
    Checking bit-set v0.11.1
    Checking rand_xorshift v0.5.0
    Checking core_detect v1.0.0
    Checking lopdf v0.40.0
    Checking fallible-streaming-iterator v0.1.9
    Checking rusty-fork v0.3.1
    Checking fallible-iterator v0.3.0
    Checking unarray v0.1.4
    Checking proptest v1.12.0
    Checking time v0.3.53
    Checking image v0.25.10
    Checking plist v1.10.0
    Checking rusqlite v0.40.1
    Checking rquickjs-core v0.12.1
    Checking rquickjs v0.12.1
    Checking bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_18/sase/repos/external/projects/bob-cli)
warning: redundant field names in struct initialization
    --> src/native/bank/config_update/ops.rs:2350:13
     |
2350 |             op_index: op_index,
     |             ^^^^^^^^^^^^^^^^^^ help: replace it with: `op_index`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_field_names
     = note: `#[warn(clippy::redundant_field_names)]` on by default

warning: unnecessary `>= y + 1` or `x - 1 >=`
   --> src/native/capture_task_toggle/ledger.rs:619:12
    |
619 |         if child_end >= entry_line_index + 1 {
    |            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: change it to: `child_end > entry_line_index`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#int_plus_one
    = note: `#[warn(clippy::int_plus_one)]` on by default

warning: unnecessary `>= y + 1` or `x - 1 >=`
   --> src/native/capture_task_toggle/links.rs:388:20
    |
388 |                 && entry.line - 1 >= entry_line_index
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: change it to: `entry.line > entry_line_index`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#int_plus_one

warning: this `else` branch is empty
   --> src/native/task_cancel/prune.rs:141:15
    |
141 |               } else {
    |  _______________^
142 | |             }
    | |_____________^ help: you can remove it
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_else
    = note: `#[warn(clippy::needless_else)]` on by default

error[E0425]: cannot find type `SaseDirectiveExpansion` in this scope
  --> src/native/capture_language/tests/sase_expand.rs:13:13
   |
13 | ) -> Option<SaseDirectiveExpansion> {
   |             ^^^^^^^^^^^^^^^^^^^^^^ not found in this scope
   |
help: consider importing this struct
   |
 3 + use crate::native::capture_language::sase_expand::SaseDirectiveExpansion;
   |

warning: large size difference between variants
   --> src/native/agents/bind.rs:608:1
    |
608 | /  enum Slot {
609 | |      /// A note for this run already exists, with its facts. `adopted` when a
610 | |      /// manual bind matched a dispatch claim on its task rather than by run.
611 | |/     Existing {
612 | ||         located: Located,
613 | ||         facts: AgentFacts,
614 | ||         adopted: bool,
615 | ||     },
    | ||_____- the largest variant contains at least 745 bytes
616 | |      /// The first stem no note uses yet.
617 | |      Free(String),
    | |      ------------ the second-largest variant contains at least 24 bytes
618 | |  }
    | |__^ the entire enum is at least 752 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
    = note: `#[warn(clippy::large_enum_variant)]` on by default
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
613 -         facts: AgentFacts,
613 +         facts: Box<AgentFacts>,
    |

warning: manual implementation of `Option::as_slice`
   --> src/native/albums/create.rs:624:18
    |
624 |     let fields = root_field.as_ref().map(std::slice::from_ref).unwrap_or(&[]);
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_option_as_slice
    = note: `#[warn(clippy::manual_option_as_slice)]` on by default
help: use `Option::as_slice` directly
    |
624 -     let fields = root_field.as_ref().map(std::slice::from_ref).unwrap_or(&[]);
624 +     let fields = root_field.as_slice();
    |

warning: this function has too many arguments (9/7)
   --> src/native/albums/index.rs:121:1
    |
121 | / pub(crate) fn plan_index(
122 | |     path: &str,
123 | |     contents: Option<&str>,
124 | |     album_stem: &str,
...   |
130 | |     folder_complete: bool,
131 | | ) -> IndexPlan {
    | |______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments
    = note: `#[warn(clippy::too_many_arguments)]` on by default

warning: this boolean expression can be simplified
   --> src/native/albums/projection.rs:176:13
    |
176 | /             matches!(field.kind, FieldKind::Text)
177 | |                 && !field.list
178 | |                 && !field.suggest
179 | |                 && !(prose && contract_field(&field.key).is_some())
    | |___________________________________________________________________^ help: try: `!(!matches!(field.kind, FieldKind::Text) || field.list || field.suggest || prose && contract_field(&field.key).is_some())`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
    = note: `#[warn(clippy::nonminimal_bool)]` on by default

warning: this boolean expression can be simplified
   --> src/native/albums/sync.rs:460:21
    |
460 | /                     !(is_record_path(&existing.edit.path)
461 | |                         && !is_record_path(&edit.path)
462 | |                         || !is_record_path(&existing.edit.path)
463 | |                             && is_record_path(&edit.path)),
    | |__________________________________________________________^ help: try: `(!is_record_path(&edit.path) || is_record_path(&existing.edit.path)) && (is_record_path(&edit.path) || !is_record_path(&existing.edit.path))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: doc list item overindented
  --> src/native/albums/update/mod.rs:17:5
   |
17 | //!    key keeps its current value, and null returns it to the default)
   |     ^^^ help: try using `  ` (2 spaces)
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#doc_overindented_list_items
   = note: `#[warn(clippy::doc_overindented_list_items)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:224:6
    |
224 | ) -> Result<OpOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err
    = note: `#[warn(clippy::result_large_err)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:316:6
    |
316 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:363:6
    |
363 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:483:6
    |
483 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:677:6
    |
677 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:759:6
    |
759 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:810:6
    |
810 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1173:6
     |
1173 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1532:6
     |
1532 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1568:6
     |
1568 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1660:6
     |
1660 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1910:6
     |
1910 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (11/7)
    --> src/native/albums/update/ops.rs:1898:1
     |
1898 | / fn apply_choice_add(
1899 | |     field: &str,
1900 | |     label: &str,
1901 | |     emoji: Option<&str>,
...    |
1909 | |     inputs: &ApplyInputs<'_>,
1910 | | ) -> Result<OpResult, OpError> {
     | |______________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2050:6
     |
2050 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2316:6
     |
2316 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2403:6
     |
2403 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2529:6
     |
2529 | ) -> Result<(RecordType, Option<String>), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2676:6
     |
2676 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:3245:6
     |
3245 | ) -> Result<Option<String>, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:3265:6
     |
3265 | ) -> Result<String, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:3280:6
     |
3280 | ) -> Result<String, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:3395:6
     |
3395 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:3416:6
     |
3416 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this loop could be written as a `while let` loop
    --> src/native/albums/update/ops.rs:3456:5
     |
3456 | /     loop {
3457 | |         let Some(next) = choice_parent_in_map(field_map, &cursor) else {
3458 | |             break;
3459 | |         };
...    |
3473 | |         cursor = next;
3474 | |     }
     | |_____^ help: try: `while let Some(next) = choice_parent_in_map(field_map, &cursor) { .. }`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#while_let_loop
     = note: `#[warn(clippy::while_let_loop)]` on by default

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/albums/update/ops.rs:3929:6
     |
3929 |   ) -> (
     |  ______^
3930 | |     Option<(String, String, String)>,
3931 | |     Option<(String, String, String)>,
3932 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity
     = note: `#[warn(clippy::type_complexity)]` on by default

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:4241:6
     |
4241 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:4329:6
     |
4329 | ) -> Result<String, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:4351:6
     |
4351 | ) -> Result<bool, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:4373:6
     |
4373 | ) -> Result<f64, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:137:6
    |
137 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:278:6
    |
278 | ) -> Result<ProseSelection, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:351:6
    |
351 | ) -> Result<SectionHeading, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:382:6
    |
382 | ) -> Result<(Vec<Scaffolded>, usize), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:441:6
    |
441 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:521:6
    |
521 | ) -> Result<Removal, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/prose_op.rs:610:6
    |
610 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:243:6
    |
243 | ) -> Result<String, UpdateFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:260:20
    |
260 | fn read_stdin() -> Result<String, UpdateFailure> {
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:274:6
    |
274 | ) -> Result<(VaultSnapshot, AlbumRegistry), UpdateFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:812:10
    |
812 |     ) -> Result<UpdatePlan, UpdatePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::albums::update::plan::UpdatePlanError`, for example by boxing large elements or replacing it with `Box<native::albums::update::plan::UpdatePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: iterating on a map's keys
   --> src/native/areas/graph.rs:210:29
    |
210 |           let mut top_level = nodes
    |  _____________________________^
211 | |             .iter()
212 | |             .filter_map(|(path, _node)| {
213 | |                 (edges.get(path).and_then(|edge| edge.parent.as_ref())
214 | |                     == Some(root_path))
215 | |                 .then_some(path.clone())
216 | |             })
    | |______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#iter_kv_map
    = note: `#[warn(clippy::iter_kv_map)]` on by default
help: try
    |
210 ~         let mut top_level = nodes.keys().filter_map(|path| {
211 +                 (edges.get(path).and_then(|edge| edge.parent.as_ref())
212 +                     == Some(root_path))
213 +                 .then_some(path.clone())
214 +             })
    |

warning: this function has too many arguments (10/7)
   --> src/native/areas/graph.rs:305:1
    |
305 | / fn resolve_edge(
306 | |     current: &Path,
307 | |     header: &str,
308 | |     raw: &Option<String>,
...   |
315 | |     issues: &mut Vec<AreaIssue>,
316 | | ) -> ParentEdge {
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/areas/report.rs:318:1
    |
318 | / fn push_tree(
319 | |     snapshot: &VaultSnapshot,
320 | |     graph: &AreaGraph,
321 | |     path: &Path,
...   |
326 | |     areas: &mut Vec<AreaEntry>,
327 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/attachments/journal.rs:108:1
    |
108 | / pub(crate) fn append_event(
109 | |     vault: &Path,
110 | |     host: &str,
111 | |     saved: &str,
...   |
116 | |     ts: DateTime<FixedOffset>,
117 | | ) -> io::Result<String> {
    | |_______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/bank/cli.rs:1317:13
     |
1317 |             || Ok(()),
     |             ^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/bank/cli.rs:1535:13
     |
1535 |             || Ok(()),
     |             ^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: used `expect()` on `Some` value
   --> src/native/bank/config.rs:408:22
    |
408 |         let config = config.expect("parsed bank config is present");
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
help: remove the `Some` and `expect()`
   --> src/native/bank/config.rs:399:18
    |
399 |       let config = Some(BankConfig {
    |  __________________^
400 | |         accounts,
401 | |         categories,
402 | |         rules,
...   |
405 | |         stale_after_line: line_by_path.get("bank.stale_after").copied(),
406 | |     });
    | |______^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_literal_unwrap
    = note: `#[warn(clippy::unnecessary_literal_unwrap)]` on by default

warning: the loop variable `index` is used to index `lines`
   --> src/native/bank/config_spans.rs:996:18
    |
996 |     for index in (key_line + 1)..stop_before.min(lines.len()) {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
    = note: `#[warn(clippy::needless_range_loop)]` on by default
help: consider using an iterator and enumerate()
    |
996 -     for index in (key_line + 1)..stop_before.min(lines.len()) {
996 +     for (index, <item>) in lines.iter().enumerate().take(stop_before.min(lines.len())).skip((key_line + 1)) {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:237:6
    |
237 | ) -> Result<(String, Vec<OpResult>, Vec<InverseOp>), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:265:6
    |
265 | ) -> Result<OneOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:458:6
    |
458 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:581:6
    |
581 | ) -> Result<OneOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:691:6
    |
691 | ) -> Result<String, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:790:6
    |
790 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:853:6
    |
853 | ) -> Result<Option<Anchor>, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:879:6
    |
879 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/ops.rs:909:6
    |
909 | ) -> Result<OneOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1081:6
     |
1081 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1163:6
     |
1163 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1247:6
     |
1247 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1311:6
     |
1311 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1340:6
     |
1340 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1404:6
     |
1404 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1559:6
     |
1559 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1589:6
     |
1589 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1669:6
     |
1669 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
    --> src/native/bank/config_update/ops.rs:1658:1
     |
1658 | / fn set_account(
1659 | |     markdown: &str,
1660 | |     config: &BankConfig,
1661 | |     usage: &UsageIndex,
...    |
1668 | |     index: usize,
1669 | | ) -> Result<OneOutcome, OpError> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1805:6
     |
1805 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1844:6
     |
1844 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:1888:6
     |
1888 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2024:6
     |
2024 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2100:6
     |
2100 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/bank/config_update/ops.rs:2091:1
     |
2091 | / fn add_rule(
2092 | |     markdown: &str,
2093 | |     config: &BankConfig,
2094 | |     match_text: &str,
...    |
2099 | |     index: usize,
2100 | | ) -> Result<OneOutcome, OpError> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2167:6
     |
2167 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
    --> src/native/bank/config_update/ops.rs:2156:1
     |
2156 | / fn set_rule(
2157 | |     markdown: &str,
2158 | |     config: &BankConfig,
2159 | |     index_in_rules: usize,
...    |
2166 | |     op_index: usize,
2167 | | ) -> Result<OneOutcome, OpError> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2285:6
     |
2285 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2343:6
     |
2343 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2381:6
     |
2381 | ) -> Result<&'a Rule, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2417:6
     |
2417 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2488:6
     |
2488 | ) -> Result<OneOutcome, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2529:32
     |
2529 | fn parse_ok(markdown: &str) -> Result<BankConfig, OpError> {
     |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/bank/config_update/ops.rs:2910:45
     |
2910 | pub(crate) fn parse_live(markdown: &str) -> Result<BankConfig, OpError> {
     |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
     |
     = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/bank/config_update/plan.rs:55:53
   |
55 | pub(crate) fn load_scan(vault: &std::path::Path) -> Result<BankScan, OpError> {
   |                                                     ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
   |
   = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/bank/config_update/plan.rs:76:6
   |
76 | ) -> Result<UpdatePlan, OpError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
   |
   = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/bank/config_update/protocol.rs:883:6
    |
883 |   ) -> Result<
    |  ______^
884 | |     (Option<String>, Option<String>, Option<char>, Option<bool>),
885 | |     ProtocolError,
886 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/bank/config_update/protocol.rs:1094:6
     |
1094 |   ) -> Result<
     |  ______^
1095 | |     (
1096 | |         Option<String>,
1097 | |         Option<String>,
...    |
1101 | |     ProtocolError,
1102 | | > {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/bank/config_update/protocol.rs:1307:6
     |
1307 |   ) -> Result<
     |  ______^
1308 | |     (
1309 | |         Option<String>,
1310 | |         Option<String>,
...    |
1314 | |     ProtocolError,
1315 | | > {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/run.rs:181:6
    |
181 | ) -> Result<String, UpdateFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 152 bytes
    |
    = help: try reducing the size of `native::bank::config_update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/run.rs:201:20
    |
201 | fn read_stdin() -> Result<String, UpdateFailure> {
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 152 bytes
    |
    = help: try reducing the size of `native::bank::config_update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
   --> src/native/bank/flag.rs:931:1
    |
931 | / fn append_to_task(
932 | |     contents: &str,
933 | |     task: &NoteTask,
934 | |     rows: &[SelectedRow],
...   |
941 | |     bank_scan: &BankScan,
942 | | ) -> Result<(String, String), FlagError> {
    | |________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/bank/flag.rs:1463:49
     |
1463 |     capture::write_staged_files_guarded(&files, || Ok(()))
     |                                                 ^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: large size difference between variants
   --> src/native/bank/grammar.rs:118:1
    |
118 | / pub(crate) enum RowParse {
119 | |     Stub,
    | |     ---- the second-largest variant carries no data at all
120 | |     Unparsed,
121 | |     Parsed(ParsedRow),
    | |     ----------------- the largest variant contains at least 208 bytes
122 | | }
    | |_^ the entire enum is at least 208 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
121 -     Parsed(ParsedRow),
121 +     Parsed(Box<ParsedRow>),
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/bank/import_run.rs:359:6
    |
359 |   ) -> Result<
    |  ______^
360 | |     (
361 | |         BatchPlan,
362 | |         BankConfig,
...   |
369 | |     TxnFailure,
370 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: large size difference between variants
  --> src/native/bank/month.rs:24:1
   |
24 | / pub(crate) enum LocatedRowKind {
25 | |     Parsed(ParsedRow),
   | |     ----------------- the largest variant contains at least 208 bytes
26 | |     Unparsed,
   | |     -------- the second-largest variant carries no data at all
27 | |     NoCheckbox,
28 | | }
   | |_^ the entire enum is at least 208 bytes
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
   |
25 -     Parsed(ParsedRow),
25 +     Parsed(Box<ParsedRow>),
   |

warning: the loop variable `index` is used to index `logical`
   --> src/native/bank/month.rs:321:18
    |
321 |     for index in day.heading_line..logical.len() {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
321 -     for index in day.heading_line..logical.len() {
321 +     for (index, <item>) in logical.iter().enumerate().skip(day.heading_line) {
    |

warning: this loop could be written as a `while let` loop
   --> src/native/bank/subscriptions/cadence.rs:96:5
    |
 96 | /     loop {
 97 | |         let Some(prev) = n.checked_sub(1) else {
 98 | |             break;
 99 | |         };
...   |
106 | |         n = prev;
107 | |     }
    | |_____^ help: try: `while let Some(prev) = n.checked_sub(1) { .. }`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#while_let_loop

warning: casting to the same type is unnecessary (`i32` -> `i32`)
   --> src/native/bank/subscriptions/ledger.rs:452:45
    |
452 |         let Some(n) = current_n.checked_add(offset as i32 - 11) else {
    |                                             ^^^^^^^^^^^^^ help: try: `offset`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_cast
    = note: `#[warn(clippy::unnecessary_cast)]` on by default

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/bank/subscriptions/loader.rs:150:6
    |
150 | ) -> Result<Vec<(PathBuf, Option<Vec<u8>>)>, TxnFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/bank/subscriptions/loader.rs:287:6
    |
287 |   ) -> Result<
    |  ______^
288 | |     (
289 | |         Vec<RestaurantEntry>,
290 | |         Vec<ReadDep>,
...   |
294 | |     TxnFailure,
295 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/bank/subscriptions/loader.rs:400:6
    |
400 |   ) -> Result<
    |  ______^
401 | |     (
402 | |         SubscriptionRegistry,
403 | |         Vec<ReadDep>,
...   |
408 | |     TxnFailure,
409 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: `format!` in `format!` args
   --> src/native/bank/subscriptions_report.rs:600:19
    |
600 |       out.push_str(&format!(
    |  ___________________^
601 | |         "   {} a month · {}\n",
602 | |         format!("≈ {}", display_money(report.monthly_cents)),
603 | |         yearly
604 | |     ));
    | |_____^
    |
    = help: combine the `format!(..)` arguments with the outer `format!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args
    = note: `#[warn(clippy::format_in_format_args)]` on by default

warning: matching on `Some` with `ok()` is redundant
   --> src/native/books/sources/pdf_toc.rs:154:5
    |
154 |     if let Some(dest) = dict.get(b"Dest").ok() {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_result_ok
    = note: `#[warn(clippy::match_result_ok)]` on by default
help: consider matching on `Ok(dest)` and removing the call to `ok` instead
    |
154 -     if let Some(dest) = dict.get(b"Dest").ok() {
154 +     if let Ok(dest) = dict.get(b"Dest") {
    |

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch.rs:44:54
   |
44 |     pub(super) fn validate(&self, bob_dir: &Path) -> Result<(), CaptureError> {
   |                                                      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:102:10
    |
102 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:145:10
    |
145 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:201:10
    |
201 |     ) -> Result<bool, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:209:10
    |
209 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:225:10
    |
225 |     ) -> Result<Option<String>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:240:10
    |
240 |     ) -> Result<Option<String>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:280:10
    |
280 |     ) -> Result<VaultSnapshot, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:327:10
    |
327 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:346:10
    |
346 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:504:10
    |
504 |     ) -> Result<usize, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:529:10
    |
529 |     ) -> Result<Vec<StagedTextFile>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:574:10
    |
574 |     ) -> Result<ExistingOpenTask, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:619:10
    |
619 |     ) -> Result<ExistingTaskTagOutcome, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: `format!` in `format!` args
   --> src/native/capture/batch.rs:670:25
    |
670 | /                         format!(
671 | |                             "cannot add `{}` to `{target_label}` while `{}` is in the same {} group; use Task Card Tags to swap it",
672 | |                             entry.tag,
673 | |                             format!("#{}", member.name),
674 | |                             group.as_str(),
675 | |                         ),
    | |_________________________^
    |
    = help: combine the `format!(..)` arguments with the outer `format!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:765:10
    |
765 |     ) -> Result<(ExistingTaskTagOutcome, bool, String, usize, bool), CaptureError>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/batch.rs:777:65
    |
777 |           let sase_result: Result<(String, bool), CaptureError> = (|| {
    |  _________________________________________________________________^
778 | |             let scan = note_tasks::scan(&post_tag, task_settings);
779 | |             let task = scan
780 | |                 .lookup_capture_task(route, block_id)
...   |
825 | |         })();
    | |__________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:881:6
    |
881 | ) -> Result<(usize, usize, &'a str), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:905:6
    |
905 | ) -> Result<Vec<usize>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:957:6
    |
957 | ) -> Result<CaptureWritePlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch_move.rs:25:6
   |
16 |     Capture(CaptureError),
   |     --------------------- the largest variant contains at least 248 bytes
...
25 | ) -> Result<MovePlan, BatchMoveError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: try reducing the size of `native::capture::batch_move::BatchMoveError`, for example by boxing large elements or replacing it with `Box<native::capture::batch_move::BatchMoveError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch_move.rs:40:6
   |
16 |     Capture(CaptureError),
   |     --------------------- the largest variant contains at least 248 bytes
...
40 | ) -> Result<MovePlan, BatchMoveError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: try reducing the size of `native::capture::batch_move::BatchMoveError`, for example by boxing large elements or replacing it with `Box<native::capture::batch_move::BatchMoveError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch_move.rs:70:6
   |
70 | ) -> Result<VaultSnapshot, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch_move.rs:110:6
    |
110 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch_move.rs:130:6
    |
130 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/blocked_tasks.rs:38:6
   |
38 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/blocked_tasks.rs:91:6
   |
91 | ) -> Result<DependentRef, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocked_tasks.rs:231:6
    |
231 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocked_tasks.rs:258:6
    |
258 | ) -> Result<Vec<PlannedDependencyUpdate>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/blocked_tasks.rs:249:1
    |
249 | / pub(super) fn plan_blocked_task_writes(
250 | |     ctx: &mut DependencyContext,
251 | |     planner: &mut CaptureBatchPlanner,
252 | |     bob_dir: &Path,
...   |
257 | |     options: ExistingDependencyOptions,
258 | | ) -> Result<Vec<PlannedDependencyUpdate>, CaptureError> {
    | |_______________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/blocks_mirror.rs:52:6
   |
52 | ) -> Result<Option<(BlocksLineUpdateJson, TaskBlockRef)>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocks_mirror.rs:237:6
    |
237 | ) -> Result<TaskBlockRef, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocks_mirror.rs:266:6
    |
266 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocks_mirror.rs:301:6
    |
301 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/budget.rs:348:6
    |
348 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1114:10
     |
1114 |     ) -> Result<Self, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1157:22
     |
1157 |                   .map(|values| {
     |  ______________________^
1158 | |                     values.map(|raw| parse_inbox_route_pick(raw)).collect()
1159 | |                 })
     | |_________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1158:32
     |
1158 |                     values.map(|raw| parse_inbox_route_pick(raw)).collect()
     |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1165:26
     |
1165 |                       .map(|vals| {
     |  __________________________^
1166 | |                         vals.map(|raw| {
1167 | |                             super::move_choice::parse_move_in_picks(raw)
1168 | |                         })
1169 | |                         .collect::<Result<Vec<_>, _>>()
1170 | |                     })
     | |_____________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1166:34
     |
1166 |                           vals.map(|raw| {
     |  __________________________________^
1167 | |                             super::move_choice::parse_move_in_picks(raw)
1168 | |                         })
     | |_________________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1180:22
     |
1180 |                 .map(|raw| parse_pull_in_picks(raw))
     |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1208:26
     |
1208 |                     .map(|raw| parse_took_answer(raw))
     |                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1223:6
     |
1223 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1239:6
     |
1239 | ) -> Result<super::took::TookAnswer, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1313:6
     |
1313 | ) -> Result<PullInPicks, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1349:6
     |
1349 | ) -> Result<InboxRoutePick, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1378:6
     |
1378 | ) -> Result<Option<SubBulletTarget>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1389:14
     |
1389 |         .map(|task_ref| parse_task_ref(task_ref).map(Some))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1396:6
     |
1396 | ) -> Result<SubBulletTarget, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1409:6
     |
1409 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1458:6
     |
1458 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1489:6
     |
1489 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/clip_sites.rs:169:6
    |
169 | ) -> Result<capture_clip::ClipPlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/clip_sites.rs:235:6
    |
235 | ) -> Result<Vec<PlannedClipSite>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/clip_sites.rs:509:6
    |
509 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/clip_sites.rs:543:6
    |
543 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/clip_sites.rs:545:45
    |
545 |     let mut take_site = |ordinal: usize| -> Result<&[String], CaptureError> {
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/commit.rs:44:6
   |
44 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/commit.rs:60:6
   |
60 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
  --> src/native/capture/commit.rs:75:55
   |
75 |           write_staged_files_guarded(&batch.text_files, || {
   |  _______________________________________________________^
76 | |             batch.read_guards.validate(bob_dir)
77 | |         })
   | |_________^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:159:6
    |
159 | ) -> Result<Vec<PathBuf>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:188:6
    |
188 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:245:6
    |
245 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/commit.rs:246:39
    |
246 |     write_staged_files_guarded(files, || Ok(()))
    |                                       ^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:256:6
    |
256 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/commit.rs:303:35
    |
303 |         validate_reads().and_then(|()| validate_disk_preimages(files))
    |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:366:6
    |
366 | ) -> Result<Vec<PathBuf>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:460:6
    |
460 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:480:6
    |
480 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:507:6
    |
507 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:593:6
    |
593 | ) -> Result<PathBuf, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/commit.rs:662:45
    |
662 | pub(super) fn read_target(target: &Path) -> Result<String, CaptureError> {
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/copy_text.rs:30:6
   |
30 | ) -> Result<CopyTextJson, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/capture/dependencies.rs:79:19
   |
79 |       close_policy: OnceLock<(
   |  ___________________^
80 | |         Vec<config::relations::CancelLabel>,
81 | |         Vec<config::relations::CompleteLabel>,
82 | |         Vec<config::relations::CancelLabel>,
83 | |         Vec<config::relations::CancelLabel>,
84 | |         Option<String>,
85 | |     )>,
   | |______^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture/dependencies.rs:336:10
    |
336 |       ) -> &(
    |  __________^
337 | |         Vec<config::relations::CancelLabel>,
338 | |         Vec<config::relations::CompleteLabel>,
339 | |         Vec<config::relations::CancelLabel>,
340 | |         Vec<config::relations::CancelLabel>,
341 | |         Option<String>,
342 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1065:6
     |
1065 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1250:6
     |
1250 | ) -> Result<(Vec<AbsorbedPlainLinkJson>, Vec<BlocksLineUpdateJson>), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1408:6
     |
1408 | ) -> Result<PathBuf, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1525:6
     |
1525 | ) -> Result<&'a note_tasks::NoteTask, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1577:6
     |
1577 | ) -> Result<(String, Option<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1688:6
     |
1688 | ) -> Result<(Vec<ResolvedPrerequisite>, usize, Vec<TargetTouch>), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/capture/dependencies.rs:1679:1
     |
1679 | / fn resolve_prerequisites(
1680 | |     ctx: &DependencyContext,
1681 | |     planner: &mut CaptureBatchPlanner,
1682 | |     bob_dir: &Path,
...    |
1687 | |     dependent_desc: &str,
1688 | | ) -> Result<(Vec<ResolvedPrerequisite>, usize, Vec<TargetTouch>), CaptureError>
     | |_______________________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1778:10
     |
1778 |     ) -> Result<Self, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture/dependencies.rs:2040:24
     |
2040 |         let mut stack: Vec<((String, String), Vec<(String, String)>)> =
     |                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2130:6
     |
2130 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2273:6
     |
2273 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2294:6
     |
2294 | ) -> Result<Vec<TaskBlockRef>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2307:6
     |
2307 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2346:6
     |
2346 | ) -> Result<Vec<TargetTouch>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2446:6
     |
2446 | ) -> Result<Option<(PathBuf, String)>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2626:6
     |
2626 | ) -> Result<(Vec<MergedMember>, BTreeSet<(String, String)>, bool), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture/dependencies.rs:2626:6
     |
2626 | ) -> Result<(Vec<MergedMember>, BTreeSet<(String, String)>, bool), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2835:6
     |
2835 | ) -> Result<PlannedDependencyUpdate, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3364:6
     |
3364 | ) -> Result<(AugmentedNewTask, PlannedDependencyUpdateParts), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3622:6
     |
3622 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3773:6
     |
3773 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/dependency_drop.rs:42:6
   |
42 | ) -> Result<ResolvedLinkGuard, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/dependency_drop.rs:79:6
   |
79 | ) -> Result<DropAttempt, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/ensure_next.rs:24:6
   |
24 | ) -> Result<(CaptureWritePlan, Option<LinkGuardJson>), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/event_conflict.rs:305:1
    |
305 | / pub(crate) fn default_fit_start_with<V: CloseVault + ?Sized>(
306 | |     contents: &str,
307 | |     date: NaiveDate,
308 | |     spec: &PomodoroStartSpec,
...   |
314 | |     day_relative: Option<&Path>,
315 | | ) -> Option<DefaultFitPlan> {
    | |___________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/event_conflict.rs:372:6
    |
372 | ) -> Result<Option<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/event_conflict.rs:362:1
    |
362 | / pub(super) fn apply_default_fit_to_item<V: CloseVault + ?Sized>(
363 | |     item: &mut PlannedCaptureItem,
364 | |     spec: &PomodoroStartSpec,
365 | |     typed_name: Option<&str>,
...   |
371 | |     day_relative: Option<&Path>,
372 | | ) -> Result<Option<String>, CaptureError> {
    | |_________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture/event_conflict.rs:492:1
    |
492 | / pub(super) fn detect_event_conflict(
493 | |     contents: &str,
494 | |     date: NaiveDate,
495 | |     session_name: Option<&str>,
...   |
500 | |     fit: &FitKind,
501 | | ) -> Option<EventConflictJson> {
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
   --> src/native/capture/event_conflict.rs:516:1
    |
516 | / pub(super) fn detect_event_conflict_with<V: CloseVault + ?Sized>(
517 | |     contents: &str,
518 | |     date: NaiveDate,
519 | |     session_name: Option<&str>,
...   |
526 | |     day_relative: Option<&Path>,
527 | | ) -> Option<EventConflictJson> {
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/existing_task_link.rs:57:6
   |
57 | ) -> Result<ExistingTaskLinkOutcome, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/gap_note.rs:80:6
   |
80 | ) -> Result<Option<GapNoteWrittenJson>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/inbox_route.rs:144:6
    |
144 | ) -> Result<InboxRouteReport, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/inbox_route.rs:345:6
    |
345 | ) -> Result<AppliedInboxRoutes, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/link_guard.rs:327:6
    |
327 | ) -> Result<LinkGuardVerdict, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/link_guard.rs:597:6
    |
597 | ) -> Result<Option<ConsumePlan>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/link_guard.rs:709:6
    |
709 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mail_close.rs:457:6
    |
457 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:203:6
    |
203 | ) -> Result<i64, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:352:6
    |
352 | ) -> Result<(i64, i64), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:438:6
    |
438 | ) -> Result<(i64, i64), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:742:6
    |
742 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/meet_event_run.rs:733:1
    |
733 | / pub(super) fn restamp_session_clock(
734 | |     planner: &mut CaptureBatchPlanner,
735 | |     bob_dir: &Path,
736 | |     day_file: &Path,
...   |
741 | |     warnings: &mut Vec<CaptureWarning>,
742 | | ) -> Result<(), CaptureError> {
    | |_____________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:765:6
    |
765 | ) -> Result<Option<MeetFinish>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:812:6
    |
812 | ) -> Result<(String, Option<MeetFinish>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:831:6
    |
831 | ) -> Result<Option<MeetFinish>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/meet_event_run.rs:1041:6
     |
1041 | ) -> Result<Option<MeetFinish>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/merge_in.rs:37:6
   |
37 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/merge_in.rs:107:6
    |
107 | ) -> Result<MergeInExecution, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/merge_in.rs:191:6
    |
191 | ) -> Result<Vec<(lexer::TransferSource, PathBuf)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/merge_in.rs:195:14
    |
195 |           .map(|source| {
    |  ______________^
196 | |             let transfer_source = source_as_transfer(source);
197 | |             let path = transfer::resolve_transfer_note(snapshot, &source.route)
198 | |                 .map_err(|error| {
...   |
202 | |             Ok((transfer_source, path))
203 | |         })
    | |_________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/move_choice.rs:40:6
   |
40 | ) -> Result<MoveInPicks, super::output::CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/move_choice.rs:367:6
    |
367 | ) -> Result<Option<MoveChoiceSlot>, super::output::CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/move_choice.rs:462:14
    |
462 |         .map(|off| super::plan::scheduled_date_string(today, off))
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/move_choice.rs:961:6
    |
961 | ) -> Result<Vec<Option<char>>, super::output::CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1172:6
     |
1172 | ) -> Result<MoveChoiceReport, super::output::CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1388:6
     |
1388 | ) -> Result<MoveChoiceReport, super::output::CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1570:6
     |
1570 | ) -> Result<(), super::output::CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/note_pull.rs:58:6
   |
58 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/notebook_create.rs:25:6
   |
25 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
  --> src/native/capture/notebook_create.rs:14:1
   |
14 | / pub(super) fn plan_notebook_create_item(
15 | |     request: &CaptureRequest,
16 | |     parsed_item: ParsedCaptureItem,
17 | |     now: chrono::NaiveDateTime,
...  |
24 | |     warnings: &mut Vec<CaptureWarning>,
25 | | ) -> Result<PlannedCaptureItem, CaptureError> {
   | |_____________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_create.rs:241:6
    |
241 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_create.rs:317:6
    |
317 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_create.rs:399:6
    |
399 | ) -> Result<&'a [String], CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_note.rs:161:6
    |
161 | ) -> Result<(usize, String), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_note.rs:384:6
    |
384 | ) -> Result<Vec<PlannedClipSite>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_note.rs:426:6
    |
426 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_note.rs:546:6
    |
546 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_note.rs:836:6
    |
836 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (12/7)
    --> src/native/capture/notebook_note.rs:996:1
     |
 996 | / pub(super) fn notebook_item_result(
 997 | |     request: &CaptureRequest,
 998 | |     route: &str,
 999 | |     relative_str: &str,
...    |
1008 | |     kind: &'static str,
1009 | | ) -> crate::native::capture::output::CaptureItemResult {
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/offer_verdicts.rs:41:6
   |
41 | ) -> Result<Vec<String>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/offer_verdicts.rs:61:6
   |
61 | ) -> Result<Vec<(String, String)>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:124:6
    |
124 | ) -> Result<Vec<OfferVerdictRequest>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:302:6
    |
302 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:314:6
    |
314 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:322:17
    |
322 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs
    = note: `#[warn(clippy::cloned_ref_to_slice_refs)]` on by default

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:363:21
    |
363 |                     &[verdict.key.clone()],
    |                     ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:378:6
    |
378 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:462:6
    |
462 | ) -> Result<Vec<super::output::OfferCloseJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:505:17
    |
505 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:515:17
    |
515 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:573:29
    |
573 | ...                   &[verdict.key.clone()],
    |                       ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: the loop variable `position` is used to index `attributed`
   --> src/native/capture/offer_verdicts.rs:709:25
    |
709 |         for position in 0..verdicts.len() {
    |                         ^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
709 -         for position in 0..verdicts.len() {
709 +         for (position, <item>) in attributed.iter_mut().enumerate().take(verdicts.len()) {
    |

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:770:17
    |
770 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this function has too many arguments (8/7)
   --> src/native/capture/open_notes.rs:138:1
    |
138 | / fn open_note_for_item(
139 | |     bob_dir: &Path,
140 | |     item: &CaptureItemResult,
141 | |     path: &Path,
...   |
146 | |     settings: &note_tasks::NoteTaskSettings,
147 | | ) -> OpenNoteJson {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (19/7)
   --> src/native/capture/output.rs:696:5
    |
696 | /     pub(super) fn from_items(
697 | |         items: Vec<CaptureItemResult>,
698 | |         global_destination: Option<GlobalDestinationSummary>,
699 | |         template: Option<capture_language::template::TemplateSummary>,
...   |
715 | |         walk_files: Vec<WalkFileJson>,
716 | |     ) -> Self {
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `to_string` applied to a type that implements `Display` in `print!` args
   --> src/native/capture/output.rs:797:22
    |
797 |                       )
    |  ______________________^
798 | |                     .to_string()
    | |________________________________^ help: remove this
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args
    = note: `#[warn(clippy::to_string_in_format_args)]` on by default

warning: `to_string` applied to a type that implements `Display` in `print!` args
   --> src/native/capture/output.rs:825:22
    |
825 |                       )
    |  ______________________^
826 | |                     .to_string()
    | |________________________________^ help: remove this
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: this function has too many arguments (8/7)
    --> src/native/capture/output.rs:8908:5
     |
8908 | /     pub(super) fn pull_in_choice_required(
8909 | |         extra: serde_json::Map<String, serde_json::Value>,
8910 | |         human_unblocked: Vec<TaskCompleteUnblockedJson>,
8911 | |         human_keep_moving_folds: Vec<
...    |
8920 | |         human_note_pull_groups: Vec<PullInGroupJson>,
8921 | |     ) -> Self {
     | |_____________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:263:6
    |
263 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:280:6
    |
280 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:288:6
    |
288 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:298:6
    |
298 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:1634:6
     |
1634 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
    --> src/native/capture/plan.rs:1623:1
     |
1623 | / fn settle_capture_notes(
1624 | |     planner: &mut CaptureBatchPlanner,
1625 | |     bob_dir: &Path,
1626 | |     block_tracker: &mut super::pomodoro_blocks::PomodoroBlockTracker,
...    |
1633 | |     move_choice: &mut super::move_choice::MoveChoiceReport,
1634 | | ) -> Result<(), CaptureError> {
     | |_____________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2703:6
     |
2703 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2746:6
     |
2746 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2803:6
     |
2803 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2899:6
     |
2899 | ) -> Result<FanoutClipboardRead, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3003:6
     |
3003 | ) -> Result<(PlannedCaptureItem, Option<ref_jobs::NewJob>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3256:6
     |
3256 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3369:6
     |
3369 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (19/7)
    --> src/native/capture/plan.rs:3349:1
     |
3349 | / pub(super) fn plan_capture_item(
3350 | |     request: &CaptureRequest,
3351 | |     mut parsed_item: ParsedCaptureItem,
3352 | |     now: chrono::NaiveDateTime,
...    |
3368 | |     recorded_past_windows: &[(i64, i64)],
3369 | | ) -> Result<PlannedCaptureItem, CaptureError> {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:3399:14
     |
3399 |         .map(|_| super::snooze::clock(now))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3593:6
     |
3593 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture/plan.rs:3643:5
     |
3643 |     result.ok = true;
     |     ^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture::output::CaptureItemResult { ok: true, dry_run: request.dry_run, routed: true, route: Some(route.to_string()), route_label: route_label(route), relative_target: open.relative.to_string_lossy().into_owned(), target: open.target.display().to_string(), text: summary, task_line: tag_edit.current_task_line, kind: "task_tag", fanout: parsed_item.fanout.clone(), created: date_string(today), placement: if tag_edit.changed {
              Placement::Updated
          } else {
              Placement::Unchanged
          }, block_id: Some(block_id.to_string()), previous_task_line: Some(open.previous_task_line), ..Default::default() }` and removing relevant reassignments
    --> src/native/capture/plan.rs:3642:5
     |
3642 |     let mut result = CaptureItemResult::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default
     = note: `#[warn(clippy::field_reassign_with_default)]` on by default

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3684:6
     |
3684 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3794:6
     |
3794 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture/plan.rs:3858:5
     |
3858 |     result.ok = true;
     |     ^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture::output::CaptureItemResult { ok: true, dry_run: request.dry_run, routed: true, route: Some(route.to_string()), route_label: route_label(route), relative_target: relative_str, target: open.target.display().to_string(), text: existing_sase_summary(
              request.dry_run,
              &target_label,
              &tag_edit.changed_tags,
              &parsed.sase_block,
              sase_changed,
              preloaded,
          ), task_line: final_line, kind: "task_sase_block", fanout: parsed_item.fanout.clone(), created: date_string(today), placement: if changed {
              Placement::Updated
          } else {
              Placement::Unchanged
          }, block_id: Some(block_id.to_string()), previous_task_line: Some(open.previous_task_line), ..Default::default() }` and removing relevant reassignments
    --> src/native/capture/plan.rs:3857:5
     |
3857 |     let mut result = CaptureItemResult::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3916:6
     |
3916 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (19/7)
    --> src/native/capture/plan.rs:3896:1
     |
3896 | / fn plan_capture_item_inner(
3897 | |     request: &CaptureRequest,
3898 | |     mut parsed_item: ParsedCaptureItem,
3899 | |     now: chrono::NaiveDateTime,
...    |
3915 | |     recorded_past_windows: &[(i64, i64)],
3916 | | ) -> Result<PlannedCaptureItem, CaptureError> {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:4903:14
     |
4903 |         .map(|offset| scheduled_date_string(today, offset))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:5135:15
     |
5135 |         .then(|| child_indent_unit(planner, &target))
     |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7124:6
     |
7124 | ) -> Result<Vec<AuthoredSubBullet>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7229:6
     |
7229 | ) -> Result<Vec<Vec<BlockRow>>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7282:6
     |
7282 | ) -> Result<Vec<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7308:6
     |
7308 | ) -> Result<Option<MultiNoteBlock>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7462:6
     |
7462 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7524:6
     |
7524 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7553:6
     |
7553 | ) -> Result<ResolvedPriority, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7635:6
     |
7635 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7688:6
     |
7688 | ) -> Result<Vec<BlockRow>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7825:6
     |
7825 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:7895:6
     |
7895 | ) -> Result<DependentRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:8129:6
     |
8129 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:8176:6
     |
8176 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:8284:9
     |
8284 |      -> Result<(), CaptureError> {
     |         ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: usage of `&String::new()` for a function expecting a `&str` argument
    --> src/native/capture/plan.rs:8612:13
     |
8612 |             &String::new(),
     |             ^^^^^^^^^^^^^^ help: try: `""`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_owned_empty_strings
     = note: `#[warn(clippy::unnecessary_owned_empty_strings)]` on by default

warning: the `Err`-variant returned from this function is very large
 --> src/native/capture/pomodoro_adjust.rs:8:6
  |
8 | ) -> Result<(), CaptureError> {
  |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
  |
  = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
  = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_adjust.rs:37:6
   |
37 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_adjust.rs:75:6
   |
75 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_adjust.rs:144:6
    |
144 | ) -> Result<RunningSessionTarget, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_adjust.rs:228:6
    |
228 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_adjust.rs:284:6
    |
284 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_adjust.rs:532:6
    |
532 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:734:6
    |
734 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:774:6
    |
774 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:988:6
    |
988 | ) -> Result<CloseSuccessorOutcome, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1531:6
     |
1531 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1567:6
     |
1567 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1743:6
     |
1743 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1932:6
     |
1932 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2257:6
     |
2257 | ) -> Result<Option<SizedCloseStaging>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2408:6
     |
2408 | ) -> Result<CloseLogClipOutcome, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture/pomodoro_close.rs:2398:1
     |
2398 | / pub(super) fn plan_and_expand_close_log_clips(
2399 | |     log: &mut Vec<capture_language::CloseLogEntry>,
2400 | |     body: &str,
2401 | |     _kind: &CaptureKind,
...    |
2407 | |     warnings: &mut Vec<CaptureWarning>,
2408 | | ) -> Result<CloseLogClipOutcome, CaptureError> {
     | |______________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2581:6
     |
2581 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3133:6
     |
3133 | ) -> Result<(String, Placement), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3209:6
     |
3209 | ) -> Result<RunningLinkOutcome, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3322:6
     |
3322 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3954:6
     |
3954 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_insert.rs:56:6
   |
56 | ) -> Result<PomodoroBlockLinkInsertion, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:127:6
    |
127 | ) -> Result<PomodoroBlockLinkInsertion, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:264:6
    |
264 | ) -> Result<DefaultPomodoroPick, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:356:6
    |
356 | ) -> Result<(String, Placement, usize, String), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:468:6
    |
468 | ) -> Result<NamedPomodoroResolution<'a>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:499:6
    |
499 | ) -> Result<(String, Placement, usize, String), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/pomodoro_insert.rs:489:1
    |
489 | / pub(super) fn insert_named_pomodoro_child_block(
490 | |     contents: &str,
491 | |     block: &str,
492 | |     selector: &str,
...   |
498 | |     open: &[(usize, &str)],
499 | | ) -> Result<(String, Placement, usize, String), CaptureError> {
    | |_____________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_insert.rs:575:6
    |
575 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_link.rs:20:6
   |
20 | ) -> Result<CaptureWritePlan, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_link.rs:233:6
    |
233 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_link.rs:302:6
    |
302 | ) -> Result<(CaptureWritePlan, Option<LinkGuardJson>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_link.rs:742:6
    |
742 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_link.rs:839:6
    |
839 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_link.rs:1033:6
     |
1033 | ) -> Result<(String, Option<MeetFinish>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_link.rs:1078:6
     |
1078 | ) -> Result<CaptureWritePlan, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_link.rs:1885:6
     |
1885 | ) -> Result<&str, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_merge.rs:14:6
   |
14 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is only used to index `lines`
  --> src/native/capture/pomodoro_merge.rs:94:18
   |
94 |     for index in (entry_index + 1)..=end {
   |                  ^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
   |
94 -     for index in (entry_index + 1)..=end {
94 +     for <item> in lines.iter().take(end + 1).skip((entry_index + 1)) {
   |

warning: the loop variable `index` is used to index `lines`
   --> src/native/capture/pomodoro_merge.rs:114:18
    |
114 |     for index in (entry_index + 1)..=end {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
114 -     for index in (entry_index + 1)..=end {
114 +     for (index, <item>) in lines.iter().enumerate().take(end + 1).skip((entry_index + 1)) {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_merge.rs:250:6
    |
250 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_merge.rs:448:6
    |
448 | ) -> Result<ResolvedMerge, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_merge.rs:664:6
    |
664 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/pomodoro_merge.rs:655:1
    |
655 | / pub(super) fn plan_pomodoro_merge_item(
656 | |     request: &CaptureRequest,
657 | |     parsed: ParsedCaptureText,
658 | |     spec: PomodoroMergeSpec,
...   |
663 | |     warnings: &mut Vec<CaptureWarning>,
664 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_past.rs:122:6
    |
122 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: manual `!RangeInclusive::contains` implementation
   --> src/native/capture/pomodoro_past.rs:206:24
    |
206 |         if t > 1440 || end > 1440 || end < 0 {
    |                        ^^^^^^^^^^^^^^^^^^^^^ help: use: `!(0..=1440).contains(&end)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_range_contains
    = note: `#[warn(clippy::manual_range_contains)]` on by default

warning: this function has too many arguments (11/7)
   --> src/native/capture/pomodoro_past.rs:232:1
    |
232 | / fn make_member_window(
233 | |     idx: usize,
234 | |     spec: &PomodoroPastSpec,
235 | |     blocks: u32,
...   |
243 | |     now_min: i64,
244 | | ) -> MemberWindow {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_past.rs:576:6
    |
576 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_past.rs:684:6
    |
684 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/pomodoro_past.rs:675:1
    |
675 | / fn compute_clock_preflight(
676 | |     specs: &[PomodoroPastSpec],
677 | |     truncated: NaiveDateTime,
678 | |     today: NaiveDate,
...   |
683 | |     segment: &crate::native::capture_language::PastSegment,
684 | | ) -> Result<PastPreflight, CaptureError> {
    | |________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1033:6
     |
1033 | ) -> Result<Vec<TrimPlan>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1336:6
     |
1336 | ) -> Result<MemberPlacement, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1386:6
     |
1386 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1401:6
     |
1401 | ) -> Result<(usize, String, PastTargetSource, Option<String>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1449:6
     |
1449 | ) -> Result<(usize, String, PastTargetSource, Option<String>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1468:6
     |
1468 | ) -> Result<(usize, String, PastTargetSource, Option<String>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1607:6
     |
1607 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1662:6
     |
1662 | ) -> Result<(String, usize), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the variable `idx` is used as a loop counter
    --> src/native/capture/pomodoro_past.rs:1683:5
     |
1683 |     for line in &block_lines {
     |     ^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using: `for (idx, line) in (insert_at..).zip(block_lines.iter())`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#explicit_counter_loop
     = note: `#[warn(clippy::explicit_counter_loop)]` on by default

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1701:6
     |
1701 | ) -> Result<(String, usize, usize, Option<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1771:6
     |
1771 | ) -> Result<super::plan::PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_split.rs:14:6
   |
14 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is only used to index `lines`
   --> src/native/capture/pomodoro_split.rs:194:18
    |
194 |     for index in (entry_index + 1)..=end {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
194 -     for index in (entry_index + 1)..=end {
194 +     for <item> in lines.iter().take(end + 1).skip((entry_index + 1)) {
    |

warning: the loop variable `index` is used to index `lines`
   --> src/native/capture/pomodoro_split.rs:214:18
    |
214 |     for index in (entry_index + 1)..=end {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
214 -     for index in (entry_index + 1)..=end {
214 +     for (index, <item>) in lines.iter().enumerate().take(end + 1).skip((entry_index + 1)) {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_split.rs:295:6
    |
295 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/pomodoro_split.rs:286:1
    |
286 | / pub(super) fn plan_pomodoro_split_item(
287 | |     request: &CaptureRequest,
288 | |     parsed: ParsedCaptureText,
289 | |     spec: PomodoroSplitSpec,
...   |
294 | |     warnings: &mut Vec<CaptureWarning>,
295 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_start.rs:10:6
   |
10 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pomodoro_start.rs:46:6
   |
46 | ) -> Result<(String, String, u64, String), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:130:6
    |
130 |   ) -> Result<
    |  ______^
131 | |     (String, Placement, PomodoroStartSummary, PomodoroBlockBefore),
132 | |     CaptureError,
133 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:183:6
    |
183 |   ) -> Result<
    |  ______^
184 | |     (String, Placement, PomodoroStartSummary, PomodoroBlockBefore),
185 | |     CaptureError,
186 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:525:6
    |
525 |   ) -> Result<
    |  ______^
526 | |     (String, Placement, PomodoroStartSummary, PomodoroBlockBefore),
527 | |     CaptureError,
528 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:622:6
    |
622 | ) -> Result<(String, Placement), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:674:6
    |
674 | ) -> Result<(String, Placement), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:733:6
    |
733 | ) -> Result<(String, usize), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:752:6
    |
752 | ) -> Result<(String, usize, Vec<usize>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:910:6
    |
910 | ) -> Result<(String, usize), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:920:6
    |
920 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:949:6
    |
949 | ) -> Result<(String, Placement, usize), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:994:6
    |
994 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:1020:6
     |
1020 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:1391:6
     |
1391 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:1669:6
     |
1669 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2336:6
     |
2336 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2439:6
     |
2439 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2504:6
     |
2504 | ) -> Result<(String, usize, Vec<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2680:6
     |
2680 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:105:6
    |
105 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:292:6
    |
292 | ) -> Result<LiveLinkConsumption, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:311:6
    |
311 | ) -> Result<LiveLinkConsumption, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:512:6
    |
512 | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/project_deps.rs:503:1
    |
503 | / pub(super) fn restamp_changed_timed_entries(
504 | |     planner: &mut CaptureBatchPlanner,
505 | |     bob_dir: &Path,
506 | |     day_file: &Path,
...   |
511 | |     warnings: &mut Vec<CaptureWarning>,
512 | | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    | |________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:537:6
    |
537 | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/project_deps.rs:528:1
    |
528 | / pub(super) fn restamp_retyped_timed_entries(
529 | |     planner: &mut CaptureBatchPlanner,
530 | |     bob_dir: &Path,
531 | |     day_file: &Path,
...   |
536 | |     warnings: &mut Vec<CaptureWarning>,
537 | | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    | |________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_deps.rs:561:6
    |
561 | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/project_deps.rs:551:1
    |
551 | / fn restamp_changed_or_retyped_timed_entries(
552 | |     planner: &mut CaptureBatchPlanner,
553 | |     bob_dir: &Path,
554 | |     day_file: &Path,
...   |
560 | |     include_renamed_or_moved: bool,
561 | | ) -> Result<Vec<PomodoroBlockRef>, CaptureError> {
    | |________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/project_note.rs:21:6
   |
21 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/project_note.rs:57:6
   |
57 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/project_note.rs:97:6
   |
97 | ) -> Result<Option<ProjectNoteParentCatalogJson>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/project_note.rs:172:6
    |
172 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/project_note.rs:404:14
    |
404 |         .map(|offset| scheduled_date_string(today, offset))
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:2478:6
     |
2478 | ) -> Result<Vec<ResolvedProjectMove>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:2643:6
     |
2643 | ) -> Result<ProjectMoveExecution, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/project_note.rs:2655:14
     |
2655 |           .map(|movement| {
     |  ______________^
2656 | |             slot_by_source.get(&movement.source_index).copied().ok_or_else(
2657 | |                 || {
2658 | |                     CaptureError::io(
...    |
2663 | |         })
     | |_________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:3264:6
     |
3264 | ) -> Result<(String, Vec<PlacedProjectLink>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pull_in.rs:11:6
   |
11 | ) -> Result<(PlannedCaptureBatch, PullInJson), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
  --> src/native/capture/pull_in.rs:12:38
   |
12 |     plan_with_pull_in_using(request, |req| plan_capture_batch(req, routing))
   |                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pull_in.rs:22:6
   |
22 | ) -> Result<(PlannedCaptureBatch, PullInJson), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/pull_in.rs:31:6
   |
31 | ) -> Result<(PlannedCaptureBatch, PullInJson), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/pull_in.rs:133:22
    |
133 |                   .map(|selector| {
    |  ______________________^
134 | |                     resolve_jump_offer(&probe.items, &selector, &probe_pull_in)
135 | |                 })
    | |_________________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:181:6
    |
181 | ) -> Result<(PlannedCaptureBatch, PullInJson), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:251:6
    |
251 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:262:6
    |
262 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:286:6
    |
286 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:316:6
    |
316 | ) -> Result<(PlannedCaptureBatch, PullInJson), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pull_in.rs:650:6
    |
650 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/record_note.rs:40:6
   |
40 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
  --> src/native/capture/record_note.rs:30:1
   |
30 | / pub(super) fn plan_record_note_item(
31 | |     request: &CaptureRequest,
32 | |     parsed_item: ParsedCaptureItem,
33 | |     now: chrono::NaiveDateTime,
...  |
39 | |     warnings: &mut Vec<CaptureWarning>,
40 | | ) -> Result<PlannedCaptureItem, CaptureError> {
   | |_____________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/record_note.rs:97:6
   |
97 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
  --> src/native/capture/record_note.rs:87:1
   |
87 | / fn plan_record_create_item(
88 | |     request: &CaptureRequest,
89 | |     intent: RecordNoteIntent,
90 | |     clip_sites: Vec<PlannedClipSite>,
...  |
96 | |     warnings: &mut Vec<CaptureWarning>,
97 | | ) -> Result<PlannedCaptureItem, CaptureError> {
   | |_____________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: unneeded late initialization
   --> src/native/capture/record_note.rs:116:5
    |
116 |       let synthetic;
    |       ^^^^^^^^^^^^^^ created here
117 | /     synthetic = records::RecordsConfig {
118 | |         types: vec![record_type.clone()],
119 | |     };
    | |_____^ initialised here
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_late_init
    = note: `#[warn(clippy::needless_late_init)]` on by default
help: move the declaration `synthetic` here
    |
116 ~     
117 ~     let synthetic = records::RecordsConfig {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:303:6
    |
303 | ) -> Result<Vec<super::output::WalkFileJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:476:6
    |
476 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/record_note.rs:466:1
    |
466 | / fn plan_record_update_item(
467 | |     request: &CaptureRequest,
468 | |     intent: RecordNoteIntent,
469 | |     clip_sites: Vec<PlannedClipSite>,
...   |
475 | |     warnings: &mut Vec<CaptureWarning>,
476 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:669:6
    |
669 | ) -> Result<(Vec<records::RecordNoteInput>, Vec<RecordRefLink>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:702:6
    |
702 | ) -> Result<(Vec<PlannedClipSite>, HashMap<usize, Vec<String>>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture/record_note.rs:702:6
    |
702 | ) -> Result<(Vec<PlannedClipSite>, HashMap<usize, Vec<String>>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:971:6
    |
971 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/record_note.rs:1050:6
     |
1050 | ) -> Result<AlbumDeclaration, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/record_note.rs:1073:6
     |
1073 | ) -> Result<bool, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/record_note.rs:1101:6
     |
1101 | ) -> Result<Result<RecordUpdatePlan, records::RecordUpdateError>, CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/record_note.rs:1125:6
     |
1125 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:173:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
173 | ) -> Result<String, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:202:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
202 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:210:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
210 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/relation_gesture.rs:223:66
    |
223 |       let (batch, pull_in) = plan_with_pull_in_using(&mut capture, |req| {
    |  __________________________________________________________________^
224 | |         plan_capture_batch_from_items(req, items.clone())
225 | |     })?;
    | |_____^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:245:32
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
245 | fn parse_locator(raw: &str) -> Result<TaskLocator, RelationGestureError> {
    |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:262:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
262 | ) -> Result<Vec<ParsedCaptureItem>, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:356:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
356 | ) -> Result<Option<String>, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:372:32
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
372 | fn note_index(vault: &Path) -> Result<NoteIndex, RelationGestureError> {
    |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:388:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
388 | ) -> Result<String, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:411:43
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
411 | fn reject_unsupported_note(note: &str) -> Result<(), RelationGestureError> {
    |                                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:470:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
470 | ) -> Result<Option<String>, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:499:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
499 | ) -> Result<CaptureRequest, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:546:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
546 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:726:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
726 | ) -> Result<WritePlan, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:784:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
784 | ) -> Result<InputSnapshot, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relation_sources.rs:55:6
   |
55 | ) -> Result<Option<RelationSourceRead>, super::CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_sources.rs:364:6
    |
364 | ) -> Result<(), super::CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:165:6
    |
165 | ) -> Result<PlannedRelationReports, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:231:6
    |
231 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:289:10
    |
289 |     ) -> Result<Self, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:318:6
    |
318 | ) -> Result<RelationOwner, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:378:6
    |
378 | ) -> Result<ResolvedRelation, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:455:6
    |
455 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:480:6
    |
480 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:525:6
    |
525 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:602:6
    |
602 | ) -> Result<RelationUpdateJson, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:648:6
    |
648 | ) -> Result<RelationEndpointJson, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:677:6
    |
677 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:753:6
    |
753 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:851:6
    |
851 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:900:6
    |
900 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations.rs:992:6
    |
992 | ) -> Result<(RelationAction, Option<String>, String, usize), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/capture/relations.rs:1100:1
     |
1100 | / fn relation_update_json(
1101 | |     direction: RelationDirection,
1102 | |     source_relative: &Path,
1103 | |     source_line: usize,
...    |
1108 | |     previous_label: Option<String>,
1109 | | ) -> RelationUpdateJson {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/relations.rs:1146:6
     |
1146 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_cancel.rs:36:6
   |
36 | ) -> Result<Vec<RelationCancelJson>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_cancel.rs:112:6
    |
112 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_cancel.rs:148:6
    |
148 | ) -> Result<Option<RelationCancelJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_cancel.rs:397:6
    |
397 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_close.rs:236:6
    |
236 | ) -> Result<ItemRelationReports, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/relations_close.rs:227:1
    |
227 | / pub(super) fn plan_item_relations(
228 | |     ctx: &mut DependencyContext,
229 | |     planner: &mut CaptureBatchPlanner,
230 | |     request: &CaptureRequest,
...   |
235 | |     warnings: &mut Vec<CaptureWarning>,
236 | | ) -> Result<ItemRelationReports, CaptureError> {
    | |______________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_close.rs:283:6
    |
283 | ) -> Result<RelationCloseReports, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_close.rs:518:6
    |
518 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this boolean expression can be simplified
   --> src/native/capture/relations_close.rs:542:14
    |
542 |         if !(cancel && complete || cancel && merge || complete && merge) {
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
542 -         if !(cancel && complete || cancel && merge || complete && merge) {
542 +         if !(!(!cancel || !complete && !merge) || complete && merge) {
    |
542 -         if !(cancel && complete || cancel && merge || complete && merge) {
542 +         if !((merge || complete) && cancel || complete && merge) {
    |

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_complete.rs:40:6
   |
40 | ) -> Result<RelationCompleteReports, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_complete.rs:150:6
    |
150 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_complete.rs:186:6
    |
186 | ) -> Result<Option<PlannedSourceComplete>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_dependents.rs:37:6
   |
37 | ) -> Result<DependentsBySource, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_dependents.rs:96:6
   |
96 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_dependents.rs:593:6
    |
593 | ) -> Result<Option<((String, String), RelationDependentsJson)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture/relations_dependents.rs:593:6
    |
593 | ) -> Result<Option<((String, String), RelationDependentsJson)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_dependents.rs:738:6
    |
738 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_mentions.rs:56:6
   |
56 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is used to index `lines`
   --> src/native/capture/relations_mentions.rs:445:22
    |
445 |         for index in task.line_index + 1..lines.len() {
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
445 -         for index in task.line_index + 1..lines.len() {
445 +         for (index, <item>) in lines.iter().enumerate().skip(task.line_index + 1) {
    |

warning: the loop variable `index` is used to index `lines`
   --> src/native/capture/relations_mentions.rs:464:22
    |
464 |         for index in start..end.min(lines.len()) {
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
464 -         for index in start..end.min(lines.len()) {
464 +         for (index, <item>) in lines.iter().enumerate().take(end.min(lines.len())).skip(start) {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mentions.rs:731:6
    |
731 | ) -> Result<Option<(usize, String)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mentions.rs:778:6
    |
778 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mentions.rs:819:6
    |
819 | ) -> Result<Option<MirrorSkipReason>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mentions.rs:851:6
    |
851 | ) -> Result<Option<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/relations_mentions.rs:842:1
    |
842 | / fn source_block_id(
843 | |     ctx: &mut DependencyContext,
844 | |     planner: &mut CaptureBatchPlanner,
845 | |     bob_dir: &Path,
...   |
850 | |     minted_sources: &mut BTreeMap<(PathBuf, usize), String>,
851 | | ) -> Result<Option<String>, CaptureError> {
    | |_________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mentions.rs:965:6
    |
965 | ) -> Result<bool, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/relations_merge.rs:45:6
   |
45 | ) -> Result<RelationMergeReports, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_merge.rs:262:6
    |
262 | ) -> Result<TaskLocator, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_merge.rs:302:6
    |
302 | ) -> Result<VaultSnapshot, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_merge.rs:553:6
    |
553 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/capture/relations_mirror.rs:54:38
   |
54 |   pub(super) fn load_close_policy() -> (
   |  ______________________________________^
55 | |     Vec<config::relations::CancelLabel>,
56 | |     Vec<config::relations::CompleteLabel>,
57 | |     Vec<config::relations::CancelLabel>,
58 | |     Vec<config::relations::CancelLabel>,
59 | |     Option<String>,
60 | | ) {
   | |_^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mirror.rs:159:6
    |
159 | ) -> Result<Option<BlocksLineUpdateJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mirror.rs:278:6
    |
278 | ) -> Result<Option<BlocksLineUpdateJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mirror.rs:434:6
    |
434 | ) -> Result<bool, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_mirror.rs:463:6
    |
463 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:132:6
    |
132 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:177:6
    |
177 | ) -> Result<CardPick, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:215:6
    |
215 | ) -> Result<SplitCard, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/req_choice.rs:206:1
    |
206 | / pub(super) fn split_card_selection(
207 | |     owners: &[ReqCloseOwner],
208 | |     offer_keys: &[String],
209 | |     carry: &[String],
...   |
214 | |     req_aware: bool,
215 | | ) -> Result<SplitCard, CaptureError> {
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:446:6
    |
446 |   ) -> Result<
    |  ______^
447 | |     (Vec<ReqCloseOwner>, ReqWritePlan, Option<ReqCardTarget>),
448 | |     CaptureError,
449 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/req_close.rs:53:6
   |
53 | ) -> Result<ReqWritePlan, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/req_placement.rs:93:6
   |
93 | ) -> Result<ReqLinkPlan, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_placement.rs:153:6
    |
153 | ) -> Result<Option<(CaptureJumpJson, ReqLanding)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_placement.rs:175:6
    |
175 | ) -> Result<Option<(CaptureJumpJson, ReqLanding)>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/sections.rs:46:6
   |
46 | ) -> Result<capture_language::ParsedCaptureDraft, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sections.rs:572:6
    |
572 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:44:6
   |
44 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:62:6
   |
62 | ) -> Result<SnoozeClock, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:76:6
   |
76 | ) -> Result<ResolvedTime, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:87:6
   |
87 | ) -> Result<(PathBuf, String), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:109:6
    |
109 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:133:6
    |
133 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:178:6
    |
178 | ) -> Result<PathBuf, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:197:6
    |
197 | ) -> Result<TaskFact, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/snooze.rs:188:1
    |
188 | / fn task_fact(
189 | |     request: &CaptureRequest,
190 | |     relative: &Path,
191 | |     block_id: &str,
...   |
196 | |     warnings: &mut Vec<CaptureWarning>,
197 | | ) -> Result<TaskFact, CaptureError> {
    | |___________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:276:6
    |
276 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/snooze.rs:267:1
    |
267 | / pub(super) fn add_to_item(
268 | |     request: &CaptureRequest,
269 | |     item: &mut PlannedCaptureItem,
270 | |     clock: SnoozeClock,
...   |
275 | |     warnings: &mut Vec<CaptureWarning>,
276 | | ) -> Result<(), CaptureError> {
    | |_____________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:357:6
    |
357 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/snooze.rs:347:1
    |
347 | / pub(super) fn plan_existing(
348 | |     request: &CaptureRequest,
349 | |     parsed: &ParsedCaptureText,
350 | |     block_id: &str,
...   |
356 | |     warnings: &mut Vec<CaptureWarning>,
357 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:448:6
    |
448 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:524:6
    |
524 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
 --> src/native/capture/sub_bullet.rs:9:6
  |
9 | ) -> Result<CaptureWritePlan, CaptureError> {
  |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
  |
  = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
  = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/sub_bullet.rs:52:6
   |
52 | ) -> Result<CaptureWritePlan, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
  --> src/native/capture/sub_bullet.rs:42:1
   |
42 | / pub(super) fn plan_sub_bullet_capture(
43 | |     planner: &mut CaptureBatchPlanner,
44 | |     bob_dir: &Path,
45 | |     target: &Path,
...  |
51 | |     warnings: &mut Vec<CaptureWarning>,
52 | | ) -> Result<CaptureWritePlan, CaptureError> {
   | |___________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:309:6
    |
309 | ) -> Result<bool, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:351:6
    |
351 | ) -> Result<(CaptureWritePlan, RequirementWriteJson), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:437:6
    |
437 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:448:6
    |
448 | ) -> Result<&'a note_tasks::NoteTask, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:520:6
    |
520 | ) -> Result<CaptureWritePlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:564:6
    |
564 | ) -> Result<CaptureWritePlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/sub_bullet.rs:554:1
    |
554 | / fn plan_prj_section_capture(
555 | |     planner: &mut CaptureBatchPlanner,
556 | |     bob_dir: &Path,
557 | |     target: &Path,
...   |
563 | |     warnings: &mut Vec<CaptureWarning>,
564 | | ) -> Result<CaptureWritePlan, CaptureError> {
    | |___________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:845:6
    |
845 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/task_complete.rs:58:6
   |
58 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_complete.rs:200:6
    |
200 | ) -> Result<CompleteExistingTaskOutcome, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_complete.rs:1130:6
     |
1130 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_complete.rs:1421:6
     |
1421 | ) -> Result<Vec<(PathBuf, String)>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_complete.rs:2732:6
     |
2732 |   ) -> Result<
     |  ______^
2733 | |     (
2734 | |         TookJson,
2735 | |         Option<TaskCompleteLedgerJson>,
...    |
2738 | |     CaptureError,
2739 | | > {
     | |_^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_complete.rs:2848:6
     |
2848 | ) -> Result<task_recur::RecurClosePlan, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:163:10
    |
163 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:205:10
    |
205 |     ) -> Result<AppliedTaskTheme, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:313:10
    |
313 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:330:10
    |
330 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:363:10
    |
363 |     ) -> Result<ExistingTypeMarkerApplication, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:504:10
    |
504 |     ) -> Result<ExistingTypeMarkerApplication, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:628:10
    |
628 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:673:10
    |
673 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:820:10
    |
820 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/task_theme.rs:811:5
    |
811 | /     fn apply_theme_change(
812 | |         &self,
813 | |         planner: &mut CaptureBatchPlanner,
814 | |         target: &Path,
...   |
819 | |         started: bool,
820 | |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    | |_____________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:867:10
    |
867 |     ) -> Result<Option<super::meet_event_run::MeetFinish>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/capture/task_theme.rs:882:27
    |
882 |           let Some(entry) = scan
    |  ___________________________^
883 | |             .entries
884 | |             .iter()
885 | |             .filter(|entry| entry.line <= link_one_based)
886 | |             .last()
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
    = note: `#[warn(clippy::double_ended_iterator_last)]` on by default
help: try
    |
886 -             .last()
886 +             .next_back()
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:919:10
    |
919 |     ) -> Result<Option<usize>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:976:10
    |
976 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_theme.rs:1226:10
     |
1226 |     ) -> Result<Option<AppliedMerge>, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_theme.rs:1291:10
     |
1291 |     ) -> Result<Option<AppliedRelocation>, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture/task_theme.rs:1281:5
     |
1281 | /     pub(super) fn relocate_for_retype(
1282 | |         &mut self,
1283 | |         planner: &mut CaptureBatchPlanner,
1284 | |         task_path: &Path,
...    |
1290 | |         warnings: &mut Vec<CaptureWarning>,
1291 | |     ) -> Result<Option<AppliedRelocation>, CaptureError> {
     | |________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/task_toggle.rs:20:6
   |
20 | ) -> Result<(CaptureWritePlan, Option<LinkGuardJson>), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_toggle.rs:449:6
    |
449 | ) -> Result<ToggleRelationPlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: large size difference between variants
   --> src/native/capture/took/assemble.rs:101:1
    |
101 | / pub(crate) enum TookAnswer {
102 | |     Zero,
    | |     ---- the second-largest variant carries no data at all
103 | |     Past(PomodoroPastSpec),
    | |     ---------------------- the largest variant contains at least 352 bytes
104 | | }
    | |_^ the entire enum is at least 352 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
103 -     Past(PomodoroPastSpec),
103 +     Past(Box<PomodoroPastSpec>),
    |

warning: consider using `sort_by_key`
   --> src/native/capture/took/offer.rs:381:5
    |
381 |     middles.sort_by(|a, b| b.0.cmp(&a.0));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
    = note: `#[warn(clippy::unnecessary_sort_by)]` on by default
help: try
    |
381 -     middles.sort_by(|a, b| b.0.cmp(&a.0));
381 +     middles.sort_by_key(|b| std::cmp::Reverse(b.0));
    |

warning: redundant pattern matching, consider using `is_none()`
   --> src/native/capture/took/offer.rs:661:26
    |
661 |               let better = match &before {
    |  __________________________^
662 | |                 Some(_) if bead_end(&before) >= row.end => false,
663 | |                 _ => true,
664 | |             };
    | |_____________^ help: try: `before.is_none()`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_pattern_matching
    = note: `#[warn(clippy::redundant_pattern_matching)]` on by default

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/transfer.rs:83:6
   |
83 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:693:6
    |
693 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:719:6
    |
719 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:784:6
    |
784 |   ) -> Result<
    |  ______^
785 | |     (
786 | |         RelationMergeOutput,
787 | |         Vec<crate::native::task_move::transplant::RepairedFile>,
788 | |     ),
789 | |     CaptureError,
790 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mod.rs:245:6
    |
245 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mod.rs:448:6
    |
448 | ) -> Result<CaptureResult, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mod.rs:477:6
    |
477 | ) -> Result<CaptureResult, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
   --> src/native/capture_active_tasks.rs:331:12
    |
331 |     tasks: &mut Vec<ActiveTask>,
    |            ^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
    = note: `#[warn(clippy::ptr_arg)]` on by default
help: change this to
    |
331 -     tasks: &mut Vec<ActiveTask>,
331 +     tasks: &mut [ActiveTask],
    |

warning: this `.filter_map(..)` can be written more simply using `.map(..)`
   --> src/native/capture_caret_goto.rs:397:10
    |
397 |           .filter_map(|hit| {
    |  __________^
398 | |             let line = lines.get(hit.line_index).copied().unwrap_or("");
399 | |             Some(row_from_hit(
400 | |                 note_path,
...   |
410 | |             ))
411 | |         })
    | |__________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_filter_map
    = note: `#[warn(clippy::unnecessary_filter_map)]` on by default

warning: this function has too many arguments (10/7)
   --> src/native/capture_caret_goto.rs:415:1
    |
415 | / fn row_from_hit(
416 | |     note_path: &str,
417 | |     abs: &Path,
418 | |     contents: &str,
...   |
425 | |     archived: bool,
426 | | ) -> GotoRow {
    | |____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/capture_caret_goto.rs:542:1
    |
542 | / fn suggestions_for(
543 | |     bob_dir: &Path,
544 | |     route: &str,
545 | |     note_path: &str,
...   |
551 | |     settings: &note_tasks::NoteTaskSettings,
552 | | ) -> Vec<GotoSuggestion> {
    | |________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_clip/clipboard.rs:382:1
    |
382 | / pub(super) fn read_agreed_history<R, N, S, P>(
383 | |     current: String,
384 | |     candidates: &[HistoryProvider],
385 | |     source: &SelectionSource,
...   |
398 | |     S: FnMut(Duration),
399 | |     P: FnMut(&HistoryProvider) -> Option<bool>,
    | |_______________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
  --> src/native/capture_complete/auto_apply.rs:66:13
   |
66 | /             !row.requires_name
67 | |                 && !(row.state == PomodoroState::Open
68 | |                     && row.time_range.is_some())
   | |________________________________________________^ help: try: `!(row.requires_name || row.state == PomodoroState::Open && row.time_range.is_some())`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (9/7)
  --> src/native/capture_complete/auto_apply.rs:84:1
   |
84 | / pub(super) fn decorate(
85 | |     candidates: &mut Candidates,
86 | |     configured: Option<&[ConfiguredType]>,
87 | |     today: &[TodayName],
...  |
93 | |     editor_options: &EditorParseOptions<'_>,
94 | | ) -> Option<AutoApply> {
   | |______________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_complete/auto_apply.rs:295:1
    |
295 | / pub(super) fn decorate_route_scope(
296 | |     candidates: &mut Candidates,
297 | |     scope: &RouteScopeExpansion<'_>,
298 | |     context: CompletionContext,
...   |
303 | |     options: &EditorParseOptions<'_>,
304 | | ) -> Option<AutoApply> {
    | |______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
    --> src/native/capture_complete/auto_apply.rs:1094:17
     |
1094 | /                 !row.requires_name
1095 | |                     && !row.hidden
1096 | |                     && !(row.state == PomodoroState::Open
1097 | |                         && row.time_range.is_some())
1098 | |                     && row.name.as_deref().is_some_and(|name| {
1099 | |                         normalize_component(name) == target.key
1100 | |                     })
     | |______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1094 ~                 !(row.requires_name || row.hidden || !row.name.as_deref().is_some_and(|name| {
1095 +                         normalize_component(name) == target.key
1096 +                     }) || row.state == PomodoroState::Open && row.time_range.is_some())
     |

warning: this boolean expression can be simplified
    --> src/native/capture_complete/auto_apply.rs:1094:17
     |
1094 | /                 !row.requires_name
1095 | |                     && !row.hidden
1096 | |                     && !(row.state == PomodoroState::Open
1097 | |                         && row.time_range.is_some())
     | |____________________________________________________^ help: try: `!(row.requires_name || row.hidden || row.state == PomodoroState::Open && row.time_range.is_some())`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (8/7)
    --> src/native/capture_complete/auto_apply.rs:1134:1
     |
1134 | / fn reparse_matches(
1135 | |     before_text: &str,
1136 | |     after_text: &str,
1137 | |     field: &CompletionField,
...    |
1142 | |     options: &EditorParseOptions<'_>,
1143 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/capture_complete/candidates.rs:2461:1
     |
2461 | / fn relationship_disabled_reason(
2462 | |     bob_dir: &Path,
2463 | |     discovered: &capture_dependency_tasks::DependencyTaskResult,
2464 | |     graph: &HashMap<
...    |
2473 | |     blocked_tasks: &[ResolvedRelationshipEntry],
2474 | | ) -> Option<String> {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/capture_complete/candidates.rs:2958:1
     |
2958 | / pub(super) fn relation_candidates(
2959 | |     bob_dir: &Path,
2960 | |     query: &str,
2961 | |     direction: RelationDirection,
...    |
2968 | |     closed_tasks: bool,
2969 | | ) -> (Candidates, Vec<String>, Option<usize>) {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_complete/candidates.rs:3216:6
     |
3216 |   ) -> (
     |  ______^
3217 | |     HashMap<capture_dependency_tasks::TaskIdentity, TaskLinks>,
3218 | |     Vec<String>,
3219 | |     Vec<(String, usize)>,
3220 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (10/7)
   --> src/native/capture_complete/directives.rs:701:1
    |
701 | / fn candidate(
702 | |     token: &str,
703 | |     name: String,
704 | |     summary: String,
...   |
711 | |     cursor_after: usize,
712 | | ) -> DirectiveCandidate {
    | |_______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `map(..).flatten()` on `Option`
    --> src/native/capture_complete/directives.rs:1546:10
     |
1546 |           .map(|line| {
     |  __________^
1547 | |             crate::native::freshness::placement::read_freshness(
1548 | |                 line.text,
1549 | |                 request.today,
...    |
1552 | |         })
1553 | |         .flatten();
     | |__________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_flatten
     = note: `#[warn(clippy::map_flatten)]` on by default
help: try replacing `map` with `and_then` and remove the `.flatten()`
     |
1546 ~         .and_then(|line| {
1547 +             crate::native::freshness::placement::read_freshness(
1548 +                 line.text,
1549 +                 request.today,
1550 +             )
1551 +             .refresh
1552 ~         });
     |

warning: this function has too many arguments (8/7)
   --> src/native/capture_complete/records.rs:558:5
    |
558 | /     fn record_section_menu(
559 | |         &mut self,
560 | |         dir: &str,
561 | |         action: capture_language::record::RecordAction,
...   |
566 | |         exact: bool,
567 | |     ) -> CaptureCompleteResult {
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/capture_complete/records.rs:2061:9
     |
2061 |         &[spelling.clone()],
     |         ^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&spelling)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this function has too many arguments (9/7)
   --> src/native/capture_complete/theme_menu.rs:226:1
    |
226 | / pub(super) fn compose_task_aware(
227 | |     scan: &PomodoroScan,
228 | |     query: &str,
229 | |     catalog: Option<&Catalog>,
...   |
235 | |     accelerators: Option<&crate::native::config::TypeAcceleratorsConfig>,
236 | | ) -> Vec<PomodoroNameCandidate> {
    | |_______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/capture_complete/theme_menu.rs:310:16
    |
310 |               || !row
    |  ________________^
311 | |                 .name
312 | |                 .as_deref()
313 | |                 .is_some_and(|name| normalize_component(name) == key)
    | |_____________________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
310 ~             || row
311 +                 .name
312 +                 .as_deref().is_none_or(|name| normalize_component(name) != key)
    |

warning: the loop variable `idx` is used to index `lines`
   --> src/native/capture_drawers.rs:975:16
    |
975 |     for idx in start_idx..end_idx.min(lines.len()) {
    |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
975 -     for idx in start_idx..end_idx.min(lines.len()) {
975 +     for (idx, <item>) in lines.iter().enumerate().take(end_idx.min(lines.len())).skip(start_idx) {
    |

warning: the following explicit lifetimes could be elided: 'a
    --> src/native/capture_drawers.rs:1212:35
     |
1212 | pub(crate) fn rank_drawer_catalog<'a>(
     |                                   ^^
1213 |     records: &'a BTreeMap<String, DrawerCatalogRecord>,
     |               ^^
1214 | ) -> Vec<&'a DrawerCatalogRecord> {
     |           ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
     = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
     |
1212 ~ pub(crate) fn rank_drawer_catalog(
1213 ~     records: &BTreeMap<String, DrawerCatalogRecord>,
1214 ~ ) -> Vec<&DrawerCatalogRecord> {
     |

warning: found call to `str::trim` before `str::split_whitespace`
    --> src/native/capture_language/clip_placement.rs:1346:22
     |
1346 |                       .trim()
     |  ______________________^
1347 | |                     .split_whitespace()
     | |_____________________^ help: remove `trim()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace
     = note: `#[warn(clippy::trim_split_whitespace)]` on by default

warning: found call to `str::trim` before `str::split_whitespace`
    --> src/native/capture_language/clip_placement.rs:1442:26
     |
1442 |                           .trim()
     |  __________________________^
1443 | |                         .split_whitespace()
     | |_________________________^ help: remove `trim()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/clip_placement.rs:1531:1
     |
1531 | / pub(crate) fn finish_line_owned_clips(
1532 | |     parsed: &mut ParsedCaptureText,
1533 | |     parent_line: usize,
1534 | |     parent_start: usize,
...    |
1540 | |     task_tag_catalog: &crate::native::task_tags::TaskTagCatalog,
1541 | | ) -> Result<Vec<ClipSitePlacement>, ClipRefusal> {
     | |________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: redundant guard
   --> src/native/capture_language/close_log.rs:365:23
    |
365 |         Some(list) if list.is_empty() => {
    |                       ^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_guards
    = note: `#[warn(clippy::redundant_guards)]` on by default
help: try
    |
365 -         Some(list) if list.is_empty() => {
365 +         Some([]) => {
    |

warning: this function has too many arguments (9/7)
   --> src/native/capture_language/close_log.rs:687:1
    |
687 | / fn check_index_loggable(
688 | |     index: u32,
689 | |     index_range: (usize, usize),
690 | |     close_token: &str,
...   |
696 | |     complete_all: bool,
697 | | ) -> Result<(), CloseLogError> {
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_language/close_log.rs:860:1
    |
860 | / pub(crate) fn lex_close_inline_entry_with_all(
861 | |     entry_tokens: &[Token<'_>],
862 | |     close_token: &str,
863 | |     in_progress: Option<&[u32]>,
...   |
868 | |     complete_all: bool,
869 | | ) -> Result<CloseInlineLex, CloseLogError> {
    | |__________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/close_log.rs:1170:1
     |
1170 | / pub(crate) fn lex_close_log_bullets_with_all(
1171 | |     child_lines: &[ItemLine<'_>],
1172 | |     close_token: &str,
1173 | |     in_progress: Option<&[u32]>,
...    |
1178 | |     complete_all: bool,
1179 | | ) -> Result<CloseLogLexed, CloseLogError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/close_log.rs:1500:1
     |
1500 | / pub(crate) fn lex_close_log_bullets_with_clips(
1501 | |     child_lines: &[ItemLine<'_>],
1502 | |     close_token: &str,
1503 | |     in_progress: Option<&[u32]>,
...    |
1509 | |     occurrences: &[super::directive::DirectiveOccurrence],
1510 | | ) -> Result<CloseLogLexed, CloseLogError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/close_log.rs:1772:1
     |
1772 | / pub(crate) fn attach_inline_close_clip(
1773 | |     log: &mut Vec<CloseLogEntry>,
1774 | |     parent_clip: Option<ClipRequest>,
1775 | |     parent_line: usize,
...    |
1780 | |     default_index: Option<u32>,
1781 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: casting to the same type is unnecessary (`usize` -> `usize`)
    --> src/native/capture_language/completion.rs:1421:19
     |
1421 |     let mut rel = (base_end - token_start) as usize;
     |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `(base_end - token_start)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_cast

warning: the following explicit lifetimes could be elided: 'i
    --> src/native/capture_language/completion.rs:1793:29
     |
1793 | fn merge_in_completion_slot<'i, 's>(
     |                             ^^
1794 |     item: &'i CaptureItem<'s>,
     |            ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
     |
1793 ~ fn merge_in_completion_slot<'s>(
1794 ~     item: &CaptureItem<'s>,
     |

warning: manual implementation of `Option::map`
    --> src/native/capture_language/draft.rs:2127:16
     |
2127 |           } else if let Some(outcomes) =
     |  ________________^
2128 | |             parse_merge_claim(view, forced_route, forced_section, options)?
2129 | |         {
2130 | |             Some(outcomes)
2131 | |         } else {
2132 | |             None
2133 | |         };
     | |_________^ help: try: `{ parse_merge_claim(view, forced_route, forced_section, options)?.map(|outcomes| outcomes) }`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
     = note: `#[warn(clippy::manual_map)]` on by default

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_language/draft.rs:2710:22
     |
2710 |       let mut targets: Vec<(
     |  ______________________^
2711 | |         String,
2712 | |         String,
2713 | |         &'static str,
2714 | |         Option<(usize, usize)>,
2715 | |     )> = Vec::new();
     | |______^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_language/draft.rs:3014:6
     |
3014 |   ) -> Result<
     |  ______^
3015 | |     Vec<(
3016 | |         ParsedCaptureText,
3017 | |         Option<RefParentSource>,
...    |
3020 | |     TemplateCodedError,
3021 | | > {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
   --> src/native/capture_language/editor_classify.rs:380:12
    |
380 |     spans: &mut Vec<Span>,
    |            ^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
380 -     spans: &mut Vec<Span>,
380 +     spans: &mut [Span],
    |

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
   --> src/native/capture_language/editor_classify.rs:438:12
    |
438 |     spans: &mut Vec<Span>,
    |            ^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
438 -     spans: &mut Vec<Span>,
438 +     spans: &mut [Span],
    |

warning: large size difference between variants
   --> src/native/capture_language/editor_model.rs:945:1
    |
945 | / pub(super) enum TokenParse {
946 | |     Marker(MarkerParse),
    | |     ------------------- the largest variant contains at least 520 bytes
947 | |     Invalid(Diagnostic),
    | |     ------------------- the second-largest variant contains at least 136 bytes
948 | | }
    | |_^ the entire enum is at least 520 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
946 -     Marker(MarkerParse),
946 +     Marker(Box<MarkerParse>),
    |

warning: this function has too many arguments (9/7)
   --> src/native/capture_language/editor_parse.rs:174:1
    |
174 | / pub(super) fn parse_editor_line_with<'a>(
175 | |     mut tokens: Vec<Token<'a>>,
176 | |     line_text: &str,
177 | |     line_base: usize,
...   |
183 | |     tag_catalog: &TaskTagCatalog,
184 | | ) -> LineEditorParse<'a> {
    | |________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/editor_parse.rs:3613:1
     |
3613 | / fn empty_editor_item(
3614 | |     item: &CaptureItem<'_>,
3615 | |     mode: EditorMode,
3616 | |     route: Option<String>,
...    |
3621 | |     diagnostics: Vec<Diagnostic>,
3622 | | ) -> EditorItemParse {
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/capture_language/editor_parse.rs:4556:1
     |
4556 | / fn attach_drawer_bullet_metadata(
4557 | |     item: &CaptureItem<'_>,
4558 | |     mode: &mut EditorMode,
4559 | |     parent_body: &str,
...    |
4566 | |     directive_occurrences: &[super::directive::DirectiveOccurrence],
4567 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: found call to `str::trim_start` before `str::split_whitespace`
    --> src/native/capture_language/editor_parse.rs:5402:35
     |
5402 |         let mut words = body_text.trim_start().split_whitespace();
     |                                   ^^^^^^^^^^^^^ help: remove `trim_start()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/editor_parse.rs:6247:1
     |
6247 | / pub(super) fn parse_editor_item_inner<'a>(
6248 | |     item: &CaptureItem<'a>,
6249 | |     options: &EditorParseOptions<'_>,
6250 | |     has_clip: bool,
...    |
6255 | |     has_sase_op: bool,
6256 | | ) -> EditorItemOutcome<'a> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/editor_parse.rs:6496:5
     |
6496 |     seen.clip = has_clip;
     |     ^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::editor_parse::SeenMarkers { clip: has_clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/editor_parse.rs:6495:5
     |
6495 |     let mut seen = SeenMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this function has too many arguments (9/7)
   --> src/native/capture_language/editor_pomodoro.rs:308:1
    |
308 | / pub(super) fn parse_editor_named_start_item<'a>(
309 | |     item: &CaptureItem<'a>,
310 | |     parent_trimmed: &str,
311 | |     suffix: String,
...   |
317 | |     spelling: NameSpelling,
318 | | ) -> Option<EditorItemOutcome<'a>> {
    | |__________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/editor_pomodoro.rs:3446:1
     |
3446 | / fn editor_past_outcome<'a>(
3447 | |     item: &CaptureItem<'a>,
3448 | |     parent_trimmed: &str,
3449 | |     mode: EditorMode,
...    |
3454 | |     diagnostics: Vec<Diagnostic>,
3455 | | ) -> EditorItemOutcome<'a> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture_language/item.rs:227:6
    |
227 |   ) -> Option<
    |  ______^
228 | |     Result<
229 | |         (
230 | |             LineOutcome<'a>,
...   |
235 | |     >,
236 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture_language/item.rs:329:6
    |
329 |   ) -> Option<
    |  ______^
330 | |     Result<
331 | |         (
332 | |             LineOutcome<'a>,
...   |
337 | |     >,
338 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/item.rs:1692:1
     |
1692 | / fn parse_list_bullet_item<'a>(
1693 | |     item: &CaptureItem<'a>,
1694 | |     clip: Option<ClipRequest>,
1695 | |     note: bool,
...    |
1700 | |     allow_empty_clip_slot: bool,
1701 | | ) -> Result<ParsedCaptureItemOutcome<'a>, CaptureItemParseError> {
     | |________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/item.rs:1938:5
     |
1938 |     aggregate.clip = clip;
     |     ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::line::AggregateMarkers { clip: clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/item.rs:1937:5
     |
1937 |     let mut aggregate = AggregateMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: found call to `str::trim_start` before `str::split_whitespace`
    --> src/native/capture_language/item.rs:1803:35
     |
1803 |         let mut words = body_text.trim_start().split_whitespace();
     |                                   ^^^^^^^^^^^^^ help: remove `trim_start()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: this function has too many arguments (10/7)
    --> src/native/capture_language/item.rs:2956:1
     |
2956 | / fn parse_capture_item_masked<'a>(
2957 | |     item: &CaptureItem<'a>,
2958 | |     forced_route: Option<&str>,
2959 | |     forced_section: Option<&str>,
...    |
2966 | |     sase_scan: Option<&super::sase_block::CollectedSaseItem>,
2967 | | ) -> Result<ParsedCaptureItemOutcome<'a>, String> {
     | |_________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/item.rs:3500:5
     |
3500 |     aggregate.clip = clip;
     |     ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::line::AggregateMarkers { clip: clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/item.rs:3499:5
     |
3499 |     let mut aggregate = AggregateMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/item.rs:6371:1
     |
6371 | / pub(super) fn named_shape_error_with_drop(
6372 | |     token: &str,
6373 | |     suffix: &str,
6374 | |     name: &str,
...    |
6379 | |     is_literal: bool,
6380 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: stripping a prefix manually
   --> src/native/capture_language/notebook.rs:924:63
    |
924 |         let parsed = super::tokens::parse_hash_section_and_id(&suffix[1..]);
    |                                                               ^^^^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/capture_language/notebook.rs:923:5
    |
923 |     if suffix.starts_with('#') {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
    = note: `#[warn(clippy::manual_strip)]` on by default
help: try using the `strip_prefix` method
    |
923 ~     if let Some(<stripped>) = suffix.strip_prefix('#') {
924 ~         let parsed = super::tokens::parse_hash_section_and_id(<stripped>);
    |

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_language/notebook.rs:1339:6
     |
 856 |     Supported(RouteMarker),
     |     ---------------------- the largest variant contains at least 160 bytes
...
1339 | ) -> Result<Option<NotebookRouteInfo>, RouteScan> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_language::notebook::RouteScan`, for example by boxing large elements or replacing it with `Box<native::capture_language::notebook::RouteScan>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_language/notebook.rs:1361:6
     |
 856 |     Supported(RouteMarker),
     |     ---------------------- the largest variant contains at least 160 bytes
...
1361 | ) -> Result<Option<NotebookClaim>, RouteScan> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_language::notebook::RouteScan`, for example by boxing large elements or replacing it with `Box<native::capture_language::notebook::RouteScan>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_language/past.rs:456:6
    |
137 |     Valid(PastEValid),
    |     ----------------- the largest variant contains at least 168 bytes
...
456 | ) -> Result<PastName, PastEOutcome> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_language::past::PastEOutcome`, for example by boxing large elements or replacing it with `Box<native::capture_language::past::PastEOutcome>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `idx` is used to index `members`
    --> src/native/capture_language/past.rs:1409:16
     |
1409 |     for idx in start..=end {
     |                ^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
     |
1409 -     for idx in start..=end {
1409 +     for (idx, <item>) in members.iter().enumerate().take(end + 1).skip(start) {
     |

warning: large size difference between variants
   --> src/native/capture_language/record.rs:402:1
    |
402 | /  pub(crate) enum RecordClaim {
403 | |      Note(RecordNoteIntent),
    | |      ---------------------- the largest variant contains at least 288 bytes
404 | |/     Refused {
405 | ||         code: &'static str,
406 | ||         message: String,
407 | ||         span: Option<(usize, usize)>,
408 | ||     },
    | ||_____- the second-largest variant contains at least 64 bytes
409 | |  }
    | |__^ the entire enum is at least 288 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
403 -     Note(RecordNoteIntent),
403 +     Note(Box<RecordNoteIntent>),
    |

warning: large size difference between variants
   --> src/native/capture_language/record.rs:733:1
    |
733 | / enum RouteResolution {
734 | |     /// A configured folder: claim creation.
735 | |     Configured,
    | |     ---------- the second-largest variant carries no data at all
736 | |     /// A teaching refusal (type id or existing
737 | |     /// non-record folder).
738 | |     Refused(RecordClaim),
    | |     -------------------- the largest variant contains at least 288 bytes
739 | |     /// An unknown folder: stay literal task text.
740 | |     Literal,
741 | | }
    | |_^ the entire enum is at least 288 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
738 -     Refused(RecordClaim),
738 +     Refused(Box<RecordClaim>),
    |

warning: this boolean expression can be simplified
   --> src/native/capture_language/record.rs:959:23
    |
959 |                 }) if !(selector.eq_ignore_ascii_case("hide") && !exact) => {
    |                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `!selector.eq_ignore_ascii_case("hide") || exact`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/record.rs:1425:1
     |
1425 | / fn note_line(
1426 | |     body: &str,
1427 | |     body_start: usize,
1428 | |     line_start: usize,
...    |
1433 | |     clip_range: Option<(usize, usize)>,
1434 | | ) -> RecordNoteLine {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `expect` on `separator` after checking its variant with `is_some`
   --> src/native/capture_language/relations.rs:689:13
    |
687 |         block_end: if separator.is_some() {
    |                    ---------------------- help: try: `if let Some(<item>) = separator`
688 |             // Block ID ends where `|` starts.
689 |             separator.expect("separator").0
    |             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_unwrap
    = note: `#[warn(clippy::unnecessary_unwrap)]` on by default

warning: this boolean expression can be simplified
    --> src/native/capture_language/rewrite.rs:3128:8
     |
3128 |       if !raw_text[..run_start]
     |  ________^
3129 | |         .chars()
3130 | |         .next_back()
3131 | |         .is_some_and(|before| !before.is_whitespace())
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
3128 ~     if raw_text[..run_start]
3129 +         .chars()
3130 +         .next_back().is_none_or(|before| before.is_whitespace())
     |

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/rewrite.rs:3343:1
     |
3343 | / fn candidate_selects_plain_marker(
3344 | |     candidate: &str,
3345 | |     start: usize,
3346 | |     end: usize,
...    |
3352 | |     id_part: &str,
3353 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/capture_language/sase_block.rs:585:16
    |
585 |               && !item
    |  ________________^
586 | |                 .lines
587 | |                 .first()
588 | |                 .is_some_and(|parent| span.end <= parent.raw.end);
    | |_________________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
585 ~             && item
586 +                 .lines
587 ~                 .first().is_none_or(|parent| span.end > parent.raw.end);
    |

warning: this `if` has identical blocks
   --> src/native/capture_language/target_runs.rs:483:12
    |
483 |           }) {
    |  ____________^
484 | |             break;
485 | |         } else {
    | |_________^
    |
note: same as this
   --> src/native/capture_language/target_runs.rs:485:16
    |
485 |           } else {
    |  ________________^
486 | |             break;
487 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else
    = note: `#[warn(clippy::if_same_then_else)]` on by default

warning: stripping a prefix manually
   --> src/native/capture_language/task_sources.rs:119:20
    |
119 |         let rest = &text[1..];
    |                    ^^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/capture_language/task_sources.rs:118:5
    |
118 |     if text.starts_with('@') {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_prefix` method
    |
118 ~     if let Some(rest) = text.strip_prefix('@') {
119 ~         if let Some(plus) = rest.find('+') {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_language/transfer.rs:467:6
    |
107 | /     Valid {
108 | |         sources: Vec<TransferSource>,
109 | |         arrow: TransferArrow,
110 | |         destination: TransferDestination,
111 | |     },
    | |_____- the largest variant contains at least 184 bytes
...
467 |   ) -> Result<TransferSource, TransferScan> {
    |        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_language::transfer::TransferScan`, for example by boxing large elements or replacing it with `Box<native::capture_language::transfer::TransferScan>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: redundant pattern matching, consider using `is_ok()`
   --> src/native/capture_language/transfer.rs:797:5
    |
797 |     matches!(parse_destination_token(&token), Ok(_))
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `parse_destination_token(&token).is_ok()`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_pattern_matching

warning: this `if` has identical blocks
   --> src/native/capture_language/type_marker.rs:470:45
    |
470 |           } else if lex.decoded.contains('+') {
    |  _____________________________________________^
471 | |             (
472 | |                 TypeMarkerOccurrence::Invalid {
473 | |                     span: start..raw_end,
...   |
478 | |         } else if marker_end != raw_end {
    | |_________^
    |
note: same as this
   --> src/native/capture_language/type_marker.rs:478:41
    |
478 |           } else if marker_end != raw_end {
    |  _________________________________________^
479 | |             (
480 | |                 TypeMarkerOccurrence::Invalid {
481 | |                     span: start..raw_end,
...   |
486 | |         } else {
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (8/7)
    --> src/native/capture_parse.rs:3407:1
     |
3407 | / fn refusal_diagnostic(
3408 | |     spans: &[Span],
3409 | |     mode: EditorMode,
3410 | |     pomodoro_start: &Option<PomodoroStartSpec>,
...    |
3415 | |     source: &str,
3416 | | ) -> Option<Diagnostic> {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/capture_pomodoro_close/ledger.rs:817:24
    |
817 |       let Some(anchor) = scan
    |  ________________________^
818 | |         .entries
819 | |         .iter()
820 | |         .filter(|entry| {
...   |
823 | |         })
824 | |         .last()
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
824 -         .last()
824 +         .next_back()
    |

warning: large size difference between variants
   --> src/native/capture_pomodoro_close/linked_tasks.rs:158:1
    |
158 | / pub(crate) enum PomodoroCloseOutcome {
159 | |     Close(PomodoroClosePlan),
    | |     ------------------------ the largest variant contains at least 736 bytes
160 | |     Reset(super::reset::ResetPlan),
    | |     ------------------------------ the second-largest variant contains at least 144 bytes
161 | | }
    | |_^ the entire enum is at least 736 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
159 -     Close(PomodoroClosePlan),
159 +     Close(Box<PomodoroClosePlan>),
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:331:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
331 |     ) -> Result<Option<String>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:378:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
378 |     ) -> Result<Option<TaskKey>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:566:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
566 |     ) -> Result<Option<NoteTask>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:583:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
583 |     ) -> Result<bool, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:603:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
603 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:626:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
626 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:691:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
691 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:786:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
786 |     ) -> Result<bool, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:817:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
817 |     ) -> Result<Option<TaskKey>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:872:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
872 |     ) -> Result<BTreeSet<usize>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1026:10
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1026 |     ) -> Result<(), PomodoroClosePlanError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1107:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1107 | ) -> Result<PomodoroCloseOutcome, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1144:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1144 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1176:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1176 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1166:1
     |
1166 | / pub(crate) fn plan_pomodoro_close_for_entry<V: CloseVault>(
1167 | |     day_path: &Path,
1168 | |     day_contents: &str,
1169 | |     entry: &RunningPomodoro,
...    |
1175 | |     policy: LedgerClosePolicy,
1176 | | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1206:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1206 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1195:1
     |
1195 | / pub(crate) fn plan_pomodoro_close_for_entry_at<V: CloseVault>(
1196 | |     day_path: &Path,
1197 | |     day_contents: &str,
1198 | |     entry: &RunningPomodoro,
...    |
1205 | |     policy: LedgerClosePolicy,
1206 | | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1502:1
     |
1502 | / fn resolve_close_clock_fact<V: CloseVault, S: HomeSource>(
1503 | |     vault: &V,
1504 | |     resolver: &mut HomeResolver<S>,
1505 | |     events: &[EventNoteRow],
...    |
1511 | |     all_settings: &NoteTaskSettings,
1512 | | ) -> CloseClockFact {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1917:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1917 | ) -> Result<(), PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture_pomodoro_start.rs:419:1
    |
419 | / fn resolve_clock_fact<V: CloseVault + ?Sized, S: HomeSource>(
420 | |     vault: Option<&V>,
421 | |     resolver: Option<&mut HomeResolver<S>>,
422 | |     events: &[EventNoteRow],
...   |
427 | |     all_settings: &note_tasks::NoteTaskSettings,
428 | | ) -> CountedLinkFact {
    | |____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_pomodoros_agenda.rs:912:1
    |
912 | / pub(crate) fn agenda_entries(
913 | |     notes: &mut AgendaNotes<'_>,
914 | |     contents: &str,
915 | |     entries: &[super::capture_pomodoros::PomodoroEntry],
...   |
920 | |     snooze_is_today: bool,
921 | | ) -> Vec<AgendaEntry> {
    | |_____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_pomodoros_agenda.rs:1822:1
     |
1822 | / fn build_lines(
1823 | |     line_text: &[&str],
1824 | |     fenced: &BTreeSet<usize>,
1825 | |     depths: &[usize],
...    |
1830 | |     reqs: &BTreeMap<usize, super::task_reqs::ReqLineJson>,
1831 | | ) -> Vec<AgendaLine> {
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: unneeded late initialization
   --> src/native/capture_record.rs:545:9
    |
545 |           let synthetic;
    |           ^^^^^^^^^^^^^^ created here
546 | /         synthetic = records::RecordsConfig {
547 | |             types: vec![record_type.clone()],
548 | |         };
    | |_________^ initialised here
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_late_init
help: move the declaration `synthetic` here
    |
545 ~         
546 ~         let synthetic = records::RecordsConfig {
    |

warning: this function has too many arguments (13/7)
   --> src/native/capture_related/corpus.rs:233:1
    |
233 | / fn collect_from_note(
234 | |     _bob_dir: &Path,
235 | |     relative: &str,
236 | |     absolute: &Path,
...   |
246 | |     _warnings: &mut Vec<String>,
247 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/corpus.rs:326:1
    |
326 | / fn collect_from_archives(
327 | |     bob_dir: &Path,
328 | |     settings: &note_tasks::NoteTaskSettings,
329 | |     today: NaiveDate,
...   |
334 | |     warnings: &mut Vec<String>,
335 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/draft.rs:506:1
    |
506 | / fn draft_match(
507 | |     ranked: bands::RankedMatch<'_>,
508 | |     item: &EditorItemParse,
509 | |     draft: &str,
...   |
514 | |     index: &NoteIndex,
515 | | ) -> RelatedMatch {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/draft.rs:647:1
    |
647 | / fn verify_link_action(
648 | |     action: &str,
649 | |     item: &EditorItemParse,
650 | |     draft: &str,
...   |
655 | |     options: &EditorParseOptions<'_>,
656 | | ) -> bool {
    | |_________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/capture_related/tokenize.rs:265:54
    |
265 |           if prev.is_lowercase() && cur.is_uppercase() {
    |  ______________________________________________________^
266 | |             starts.push(chars[i].0);
267 | |         } else if prev.is_uppercase()
    | |_________^
    |
note: same as this
   --> src/native/capture_related/tokenize.rs:270:9
    |
270 | /         {
271 | |             starts.push(chars[i].0);
272 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: stripping a prefix manually
   --> src/native/capture_related/tokenize.rs:387:21
    |
387 |         let close = rest[2..].find("]]")?;
    |                     ^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/capture_related/tokenize.rs:386:5
    |
386 |     if rest.starts_with("[[") {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_prefix` method
    |
386 ~     if let Some(<stripped>) = rest.strip_prefix("[[") {
387 ~         let close = <stripped>.find("]]")?;
    |

warning: manual implementation of `Option::map`
   --> src/native/capture_rewrite.rs:590:13
    |
590 | /             match album_alias {
591 | |                 Some(route) => Some(
592 | |                     super::capture_record::record_policy_for_rewrite_draft(
593 | |                         &bob_env::bob_dir(),
...   |
597 | |                 None => None,
598 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
help: try
    |
590 ~             album_alias.map(|route| super::capture_record::record_policy_for_rewrite_draft(
591 +                         &bob_env::bob_dir(),
592 +                         &format!("@{route}/"),
593 +                     ))
    |

warning: struct pattern is not needed for a unit variant
  --> src/native/capture_shape.rs:58:36
   |
58 |         | CaptureKind::PomodoroNote { .. } => CaptureShape::Note,
   |                                    ^^^^^^^ help: remove the struct pattern
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unneeded_struct_pattern
   = note: `#[warn(clippy::unneeded_struct_pattern)]` on by default

warning: this function has too many arguments (8/7)
   --> src/native/capture_targets.rs:957:1
    |
957 | / fn scan_root_entry(
958 | |     root: &Path,
959 | |     entry: fs::DirEntry,
960 | |     snapshot: &VaultSnapshot,
...   |
965 | |     notebook_routes: &mut Vec<String>,
966 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the following explicit lifetimes could be elided: 'a
   --> src/native/capture_task_toggle/ledger.rs:370:49
    |
370 | pub(crate) fn default_pomodoro_link_destination<'a>(
    |                                                 ^^
371 |     scan: &'a capture_pomodoros::PomodoroScan,
    |            ^^
372 |     queue_owner_line: Option<usize>,
373 | ) -> Option<&'a capture_pomodoros::PomodoroEntry> {
    |              ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
    |
370 ~ pub(crate) fn default_pomodoro_link_destination(
371 ~     scan: &capture_pomodoros::PomodoroScan,
372 |     queue_owner_line: Option<usize>,
373 ~ ) -> Option<&capture_pomodoros::PomodoroEntry> {
    |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/capture_task_toggle/relocation.rs:680:18
    |
680 |       let anchor = scan
    |  __________________^
681 | |         .entries
682 | |         .iter()
683 | |         .filter(|entry| entry.state == PomodoroState::Open)
684 | |         .last()
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
684 -         .last()
684 +         .next_back()
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/link_repair.rs:988:6
    |
988 | ) -> io::Result<Option<(String, BTreeSet<String>, BTreeSet<String>)>> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/collect_done/link_repair.rs:1504:1
     |
1504 | / fn skip_repaired_span(
1505 | |     skip_code: bool,
1506 | |     line_index: usize,
1507 | |     line: &str,
...    |
1512 | |     protect_frontmatter: bool,
1513 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/pair.rs:641:10
    |
641 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/pair.rs:660:10
    |
660 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/pair.rs:679:10
    |
679 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1238:21
     |
1238 |                     &[archive.clone()],
     |                     ^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(archive)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1266:21
     |
1266 |                     &[source.clone()],
     |                     ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(source)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1288:21
     |
1288 |                     &[archive.clone()],
     |                     ^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(archive)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1304:21
     |
1304 |                     &[source.clone()],
     |                     ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(source)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/day_span/start_now.rs:141:21
    |
141 |     let mut groups: Vec<(i64, i64, Option<(i64, i64)>)> = Vec::new();
    |                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: consider using `sort_by_key`
   --> src/native/dependent_moves/absorb.rs:155:5
    |
155 |     edits.sort_by(|left, right| right.0.cmp(&left.0));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
155 -     edits.sort_by(|left, right| right.0.cmp(&left.0));
155 +     edits.sort_by_key(|right| std::cmp::Reverse(right.0));
    |

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/dependent_moves/graph.rs:45:15
   |
45 |     repoints: &[((PathBuf, String), (PathBuf, String))],
   |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (9/7)
    --> src/native/dependent_moves/policy.rs:1614:1
     |
1614 | / fn push_stay(
1615 | |     stayed: &mut Vec<StayedRow>,
1616 | |     stay_meta: &mut Vec<((PathBuf, String), FrozenOccurrence)>,
1617 | |     stay_warnings: &mut Vec<StayWarning>,
...    |
1623 | |     message: &str,
1624 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/prose/convert/extract.rs:275:47
    |
275 |           } else if !slug.is_empty() || !in_gap {
    |  _______________________________________________^
276 | |             in_gap = true;
277 | |         } else {
    | |_________^
    |
note: same as this
   --> src/native/prose/convert/extract.rs:277:16
    |
277 |           } else {
    |  ________________^
278 | |             in_gap = true;
279 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this if-then-else expression assigns a bool literal
   --> src/native/prose/convert/extract.rs:275:16
    |
275 |           } else if !slug.is_empty() || !in_gap {
    |  ________________^
276 | |             in_gap = true;
277 | |         } else {
278 | |             in_gap = true;
279 | |         }
    | |_________^ help: you can reduce it to: `{ !slug.is_empty() || !in_gap; in_gap = true; }`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_bool_assign
    = note: `#[warn(clippy::needless_bool_assign)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/extract.rs:468:6
    |
468 | ) -> Result<Option<&str>, ExtractRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 256 bytes
    |
    = help: try reducing the size of `native::prose::convert::extract::ExtractRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::extract::ExtractRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/extract.rs:528:6
    |
528 | ) -> Result<ExtractPlan, ExtractRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 256 bytes
    |
    = help: try reducing the size of `native::prose::convert::extract::ExtractRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::extract::ExtractRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:169:52
    |
169 | fn unknown_frontmatter(text: &str, path: &Path) -> Result<(), InlineRefusal> {
    |                                                    ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:221:6
    |
221 | ) -> Result<Vec<PathBuf>, InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:263:6
    |
263 | ) -> Result<(PathBuf, String, HostKind), InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:329:6
    |
329 | ) -> Result<Vec<(ProseSection<'a>, section_model::StubTarget)>, InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:359:6
    |
359 | ) -> Result<(Vec<(String, String)>, usize), InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:398:6
    |
398 | ) -> Result<(), InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/convert/inline.rs:502:6
    |
502 | ) -> Result<InlinePlan, InlineRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 208 bytes
    |
    = help: try reducing the size of `native::prose::convert::inline::InlineRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::convert::inline::InlineRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is used to index `headings`
   --> src/native/prose/relocate.rs:938:26
    |
938 |             for index in parent + 1..headings.len() {
    |                          ^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
938 -             for index in parent + 1..headings.len() {
938 +             for (index, <item>) in headings.iter().enumerate().skip(parent + 1) {
    |

warning: `format!` in `format!` args
   --> src/native/prose/render.rs:183:19
    |
183 |       let mut out = format!(
    |  ___________________^
184 | |         "{} {} {}\n",
185 | |         styler.cyan("Prose notes"),
186 | |         styler.separator(),
187 | |         format!("{total} · {}", display_root(root))
188 | |     );
    | |_____^
    |
    = help: combine the `format!(..)` arguments with the outer `format!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:155:6
    |
155 | ) -> Result<ProseSection<'a>, SectionRefusal>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:198:6
    |
198 | ) -> Result<ProseSection<'a>, SectionRefusal>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:221:6
    |
221 | ) -> Result<Vec<ProseSection<'a>>, SectionRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:239:6
    |
239 | ) -> Result<ProseSection<'a>, SectionRefusal>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:370:6
    |
370 | ) -> Result<HostKind, SectionRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/prose/section_model.rs:527:6
    |
527 | ) -> Result<usize, SectionRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/gap_notes/cli.rs:989:1
    |
989 | / fn check_findings(
990 | |     contents: &str,
991 | |     sections: &[super::parse::GapsSection],
992 | |     _day: &DaySpan,
...   |
997 | |     vault: Option<&Path>,
998 | | ) -> Vec<CheckFinding> {
    | |______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/ack.rs:1083:1
     |
1083 | / fn select_candidate(
1084 | |     args: &AckArgs,
1085 | |     config: &GcalConfig,
1086 | |     vault: &Path,
...    |
1091 | |     warnings: &mut Vec<String>,
1092 | | ) -> Result<NoteCandidate, GcalError> {
     | |_____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/ack.rs:1394:1
     |
1394 | / fn print_selected_result(
1395 | |     args: &AckArgs,
1396 | |     config: &GcalConfig,
1397 | |     candidate: &NoteCandidate,
...    |
1402 | |     warnings: &[String],
1403 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: match expression looks like `matches!` macro
   --> src/native/gcal/bullet_block.rs:145:5
    |
145 | /     match structural_depth(spans, row_index, end) {
146 | |         Some(depth) if depth >= 2 => false,
147 | |         _ => true,
148 | |     }
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_like_matches_macro
    = note: `#[warn(clippy::match_like_matches_macro)]` on by default
help: use `matches!` directly
    |
145 -     match structural_depth(spans, row_index, end) {
146 -         Some(depth) if depth >= 2 => false,
147 -         _ => true,
148 -     }
145 +     !matches!(structural_depth(spans, row_index, end), Some(depth) if depth >= 2)
    |

warning: the loop variable `index` is used to index `lines`
   --> src/native/gcal/bullet_block.rs:159:18
    |
159 |     for index in start..end {
    |                  ^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
159 -     for index in start..end {
159 +     for (index, <item>) in lines.iter().enumerate().take(end).skip(start) {
    |

warning: methods called `from_*` usually take no `self`
  --> src/native/gcal/classify.rs:50:32
   |
50 |     pub(crate) fn from_rfc3339(&self) -> String {
   |                                ^^^^^
   |
   = help: consider choosing a less ambiguous name
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#wrong_self_convention
   = note: `#[warn(clippy::wrong_self_convention)]` on by default

warning: this function has too many arguments (9/7)
   --> src/native/gcal/note/write.rs:160:1
    |
160 | / pub(super) fn write_one<S: HomeSource>(
161 | |     args: &NoteArgs,
162 | |     config: &GcalConfig,
163 | |     vault: &std::path::Path,
...   |
169 | |     related_days: &[NaiveDate],
170 | | ) -> Result<WriteOutcome, GcalError> {
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:458:1
    |
458 | / pub(crate) fn save_session_note<S: HomeSource>(
459 | |     seed: &NoteSeed,
460 | |     vault: &std::path::Path,
461 | |     config: &GcalConfig,
...   |
466 | |     related_days: &[chrono::NaiveDate],
467 | | ) -> Result<SessionNoteSave, GcalError> {
    | |_______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:852:1
    |
852 | / pub(crate) fn rebuild_candidate<S: HomeSource>(
853 | |     original: &NoteCandidate,
854 | |     config: &GcalConfig,
855 | |     vault: &std::path::Path,
...   |
860 | |     replacement: Option<&str>,
861 | | ) -> Result<NoteCandidate, GcalError> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:877:1
    |
877 | / pub(crate) fn layer_candidate<S: HomeSource>(
878 | |     original: &NoteCandidate,
879 | |     config: &GcalConfig,
880 | |     vault: &std::path::Path,
...   |
885 | |     draft: Option<(NoteScope, Option<&str>)>,
886 | | ) -> Result<NoteCandidate, GcalError> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the loop variable `index` is used to index `tokens`
    --> src/native/gcal/note/write.rs:1674:22
     |
1674 |         for index in cursor..tokens.len() {
     |                      ^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
     |
1674 -         for index in cursor..tokens.len() {
1674 +         for (index, <item>) in tokens.iter().enumerate().skip(cursor) {
     |

warning: `format!` in `format!` args
    --> src/native/gcal/note/write.rs:1774:17
     |
1774 | /                 format!(
1775 | |                     "{} and {} set different {} buffer values",
1776 | |                     format!("{}{}", side.sign(), previous.minutes),
1777 | |                     format!("{}{}", side.sign(), minutes),
1778 | |                     side.name()
1779 | |                 ),
     | |_________________^
     |
     = help: combine the `format!(..)` arguments with the outer `format!(..)` call
     = help: or consider changing `format!` to `format_args!`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: this function has too many arguments (14/7)
    --> src/native/gcal/note/write.rs:2244:1
     |
2244 | / fn print_result(
2245 | |     args: &NoteArgs,
2246 | |     candidate: &NoteCandidate,
2247 | |     scope: NoteScope,
...    |
2258 | |     effect: Option<&str>,
2259 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/gcal/note.rs:671:1
    |
671 | / pub(crate) fn fetch_candidates<S: HomeSource>(
672 | |     config: &GcalConfig,
673 | |     vault: &std::path::Path,
674 | |     resolver: &mut HomeResolver<S>,
...   |
680 | |     day_filter: Option<NaiveDate>,
681 | | ) -> Result<(Vec<NoteCandidate>, Vec<String>), GcalError> {
    | |_________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note.rs:897:1
    |
897 | / pub(crate) fn lookup_exact<S: HomeSource>(
898 | |     config: &GcalConfig,
899 | |     vault: &std::path::Path,
900 | |     resolver: &mut HomeResolver<S>,
...   |
905 | |     pinned: Option<&str>,
906 | | ) -> Result<(Option<NoteCandidate>, Vec<String>), GcalError> {
    | |____________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this expression can be written more simply using `.retain()`
    --> src/native/gcal/note.rs:1174:9
     |
1174 | /         listed = listed
1175 | |             .into_iter()
1176 | |             .filter(|candidate| {
1177 | |                 matches_query(&candidate.event.title, &args.query)
1178 | |             })
1179 | |             .collect();
     | |______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_retain
     = note: `#[warn(clippy::manual_retain)]` on by default
help: consider calling `.retain()` instead
     |
1174 ~         listed.retain(|candidate| {
1175 +                 matches_query(&candidate.event.title, &args.query)
1176 ~             });
     |

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:1384:1
     |
1384 | / fn run_show<S: HomeSource>(
1385 | |     args: &NoteArgs,
1386 | |     config: &GcalConfig,
1387 | |     vault: &std::path::Path,
...    |
1392 | |     url_event: Option<String>,
1393 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/gcal/note.rs:1509:1
     |
1509 | / fn clear_live_series_by_master<S: HomeSource>(
1510 | |     args: &NoteArgs,
1511 | |     config: &GcalConfig,
1512 | |     vault: &std::path::Path,
...    |
1519 | |     day_filter: Option<NaiveDate>,
1520 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:1843:1
     |
1843 | / fn show_from_query<S: HomeSource>(
1844 | |     args: &NoteArgs,
1845 | |     config: &GcalConfig,
1846 | |     vault: &std::path::Path,
...    |
1851 | |     day_filter: Option<NaiveDate>,
1852 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:2230:1
     |
2230 | / fn present_candidate<S: HomeSource>(
2231 | |     args: &NoteArgs,
2232 | |     config: &GcalConfig,
2233 | |     vault: &std::path::Path,
...    |
2238 | |     related_days: Vec<NaiveDate>,
2239 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:2773:1
     |
2773 | / fn print_list_json(
2774 | |     all: bool,
2775 | |     window_from: &NaiveDate,
2776 | |     window_to: &NaiveDate,
...    |
2781 | |     warnings: &[String],
2782 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
    --> src/native/gcal/note.rs:2849:15
     |
2849 |     warnings: &mut Vec<String>,
     |               ^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
2849 -     warnings: &mut Vec<String>,
2849 +     warnings: &mut [String],
     |

warning: this `if` has identical blocks
   --> src/native/gcal/description.rs:509:45
    |
509 |       let first_ok = if first.is_alphabetic() {
    |  _____________________________________________^
510 | |         true
511 | |     } else if !first.is_ascii()
    | |_____^
    |
note: same as this
   --> src/native/gcal/description.rs:513:5
    |
513 | /     {
514 | |         true
515 | |     } else {
    | |_____^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this if-then-else expression returns a bool literal
   --> src/native/gcal/description.rs:511:12
    |
511 |       } else if !first.is_ascii()
    |  ____________^
512 | |         && !matches!(first, '\u{2010}'..='\u{2015}' | '\u{2212}')
513 | |     {
514 | |         true
515 | |     } else {
516 | |         false
517 | |     };
    | |_____^ help: you can reduce it to: `{ !first.is_ascii() && !matches!(first, '\u{2010}'..='\u{2015}' | '\u{2212}') }`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_bool
    = note: `#[warn(clippy::needless_bool)]` on by default

warning: this `if` has identical blocks
   --> src/native/gcal/diagnostics.rs:98:55
    |
 98 |       let inherited_advice: Option<String> = if on_wins {
    |  _______________________________________________________^
 99 | |         None
100 | |     } else if !input.root_only_off_clock {
    | |_____^
    |
note: same as this
   --> src/native/gcal/diagnostics.rs:100:42
    |
100 |       } else if !input.root_only_off_clock {
    |  __________________________________________^
101 | |         None
102 | |     } else {
    | |_____^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/gcal/journal.rs:677:6
    |
677 |   ) -> std::io::Result<(
    |  ______^
678 | |     BTreeMap<(String, String), OccurrenceState>,
679 | |     Vec<String>,
680 | |     Option<(DateTime<FixedOffset>, String)>,
681 | | )> {
    | |__^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: large size difference between variants
   --> src/native/gcal/journal.rs:743:1
    |
743 | / enum Update {
744 | |     Row(RowRecord),
    | |     -------------- the largest variant contains at least 320 bytes
745 | |     Link,
746 | |     Gone(Option<String>),
    | |     -------------------- the second-largest variant contains at least 24 bytes
747 | |     Flag(String),
748 | | }
    | |_^ the entire enum is at least 320 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
744 -     Row(RowRecord),
744 +     Row(Box<RowRecord>),
    |

warning: enclosing `Some` and `?` operator are unneeded
   --> src/native/gcal/lifecycle.rs:343:5
    |
343 |     Some(text.get(..open)?)
    |     ^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_question_mark
    = note: `#[warn(clippy::needless_question_mark)]` on by default
help: remove the enclosing `Some` and `?` operator
    |
343 -     Some(text.get(..open)?)
343 +     text.get(..open)
    |

warning: this function has too many arguments (8/7)
   --> src/native/gcal/refile.rs:228:1
    |
228 | / fn classify_filing<C: ClockLookup + ?Sized>(
229 | |     input: &SyncPlanInput<'_>,
230 | |     contents: &str,
231 | |     events: &[EventNoteRow],
...   |
236 | |     clock: &mut Option<&mut C>,
237 | | ) -> Filing {
    | |___________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `.as_mut().map(|clock| &mut **clock)` on an `Option` value
   --> src/native/gcal/refile.rs:336:9
    |
336 |         clock.as_mut().map(|clock| &mut **clock),
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using as_deref_mut: `clock.as_deref_mut()`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#option_as_ref_deref
    = note: `#[warn(clippy::option_as_ref_deref)]` on by default

warning: this function has too many arguments (8/7)
    --> src/native/gcal/refile.rs:1079:1
     |
1079 | / fn wanted_for_event<C: ClockLookup + ?Sized>(
1080 | |     input: &SyncPlanInput<'_>,
1081 | |     contents: &str,
1082 | |     event: &EventNoteRow,
...    |
1087 | |     clock: &mut Option<&mut C>,
1088 | | ) -> Option<WantedLink> {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: replacing a value of type `T` with `T::default()` is better expressed using `std::mem::take`
  --> src/native/gcal/render.rs:97:22
   |
97 |     let mut suffix = std::mem::replace(&mut spans.suffix, String::new());
   |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using: `std::mem::take(&mut spans.suffix)`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#mem_replace_with_default
   = note: `#[warn(clippy::mem_replace_with_default)]` on by default

warning: this boolean expression can be simplified
   --> src/native/gcal/render.rs:265:5
    |
265 | /     !result
266 | |         .suggestion
267 | |         .is_some_and(|suggestion| suggestion.theme.name == "MEET")
    | |__________________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
265 ~     result
266 +         .suggestion.is_none_or(|suggestion| suggestion.theme.name != "MEET")
    |

warning: this function has too many arguments (8/7)
   --> src/native/gcal/root.rs:94:1
    |
 94 | / pub(crate) fn choose_event_root<S: HomeSource>(
 95 | |     resolver: &mut HomeResolver<S>,
 96 | |     vault: &Path,
 97 | |     daily_rel: &Path,
...   |
102 | |     note: Option<&NoteRootCandidate>,
103 | | ) -> EventRoot {
    | |______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: redundant redefinition of a binding `plan`
   --> src/native/gcal/sync.rs:661:5
    |
661 |     let mut plan = plan;
    |     ^^^^^^^^^^^^^^^^^^^^
    |
help: `plan` is initially defined here
   --> src/native/gcal/sync.rs:555:9
    |
555 |     let mut plan = plan::plan_with_clock(
    |         ^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals
    = note: `#[warn(clippy::redundant_locals)]` on by default

warning: this function has too many arguments (9/7)
    --> src/native/gcal/sync.rs:1072:1
     |
1072 | / pub(super) fn build_occurrences<S: HomeSource>(
1073 | |     snapshot: &snapshot::DaySnapshot,
1074 | |     config: &GcalConfig,
1075 | |     vault: &std::path::Path,
...    |
1081 | |     resolver: &mut HomeResolver<S>,
1082 | | ) -> Vec<(PlannedOccurrence, Option<String>)> {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&PathBuf` instead of `&Path` involves a new object where a slice will do
    --> src/native/gcal/sync.rs:2516:47
     |
2516 | fn display_rel(vault: &std::path::Path, path: &PathBuf) -> String {
     |                                               ^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
2516 - fn display_rel(vault: &std::path::Path, path: &PathBuf) -> String {
2516 + fn display_rel(vault: &std::path::Path, path: &Path) -> String {
     |

warning: the following explicit lifetimes could be elided: 'a
   --> src/native/gkeep/imports.rs:539:26
    |
539 | pub(super) fn unfinished<'a>(
    |                          ^^
540 |     files: &'a [(PathBuf, TransactionFile)],
    |             ^^
541 | ) -> Vec<&'a (PathBuf, TransactionFile)> {
    |           ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
    |
539 ~ pub(super) fn unfinished(
540 ~     files: &[(PathBuf, TransactionFile)],
541 ~ ) -> Vec<&(PathBuf, TransactionFile)> {
    |

warning: consider using `sort_by_key`
    --> src/native/gkeep/migrate_tasks.rs:1952:5
     |
1952 |     ordered.sort_by(|left, right| right.start.cmp(&left.start));
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
     |
1952 -     ordered.sort_by(|left, right| right.start.cmp(&left.start));
1952 +     ordered.sort_by_key(|right| std::cmp::Reverse(right.start));
     |

warning: this function has too many arguments (8/7)
   --> src/native/gmail/compose/draft.rs:785:1
    |
785 | / fn persist_after_remote(
786 | |     vault: &Path,
787 | |     relative: &Path,
788 | |     note: &str,
...   |
793 | |     recovery_operation: Option<&str>,
794 | | ) -> Result<bool, GmailError> {
    | |_____________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/gmail/compose/draft.rs:875:1
    |
875 | / fn recover_create(
876 | |     vault: &Path,
877 | |     relative: &Path,
878 | |     note: &str,
...   |
884 | |     config: &GmailConfig,
885 | | ) -> Result<PreparedDraft, GmailError> {
    | |______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gmail/compose/draft.rs:967:1
    |
967 | / fn readback(
968 | |     gog: &Gog,
969 | |     account: &str,
970 | |     expected_draft_id: &str,
...   |
975 | |     verify_local: bool,
976 | | ) -> Result<Readback, GmailError> {
    | |_________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the following explicit lifetimes could be elided: 'a
    --> src/native/gmail/compose/draft.rs:1203:16
     |
1203 | fn unique_body<'a>(
     |                ^^
1204 |     candidates: &'a [body::BodyCandidate],
     |                  ^^
1205 |     kind: CandidateKind,
1206 | ) -> Result<&'a str, GmailError> {
     |              ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
     |
1203 ~ fn unique_body(
1204 ~     candidates: &[body::BodyCandidate],
1205 |     kind: CandidateKind,
1206 ~ ) -> Result<&str, GmailError> {
     |

warning: large size difference between variants
  --> src/native/gmail/compose/send.rs:28:1
   |
28 | /  enum SendResponse {
29 | |      Preview(super::draft::PreparedDraft),
   | |      ------------------------------------ the largest variant contains at least 664 bytes
30 | |/     State {
31 | ||         status: &'static str,
32 | ||         note: String,
33 | ||         draft_id: Option<String>,
34 | ||         thread_id: Option<String>,
35 | ||         sent_message_id: Option<String>,
36 | ||     },
   | ||_____- the second-largest variant contains at least 112 bytes
37 | |  }
   | |__^ the entire enum is at least 664 bytes
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
   |
29 -     Preview(super::draft::PreparedDraft),
29 +     Preview(Box<super::draft::PreparedDraft>),
   |

warning: a `Vec` of `Range` that is only one element
   --> src/native/gmail/compose/source.rs:271:19
    |
271 |     let regions = vec![start..end];
    |                   ^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
    = note: `#[warn(clippy::single_range_in_vec_init)]` on by default
help: if you wanted a `Vec` that contains the entire range, try
    |
271 -     let regions = vec![start..end];
271 +     let regions = (start..end).collect::<std::vec::Vec<usize>>();
    |

warning: a `Vec` of `Range` that is only one element
    --> src/native/gmail/compose/source.rs:1019:16
     |
1019 |         return vec![start..end];
     |                ^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
     |
1019 -         return vec![start..end];
1019 +         return (start..end).collect::<std::vec::Vec<usize>>();
     |

warning: this function has too many arguments (8/7)
    --> src/native/gmail/compose/source.rs:1061:1
     |
1061 | / fn source_fingerprint(
1062 | |     kind: &ComposeKind,
1063 | |     to: &[String],
1064 | |     cc: &[String],
...    |
1069 | |     target: Option<&ReplyTarget>,
1070 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/gmail/doctor.rs:424:20
    |
424 |                   && !scopes
    |  ____________________^
425 | |                     .iter()
426 | |                     .any(|scope| {
427 | |                         scope == super::config::MODIFY_SCOPE
...   |
430 | |                     .then_some(acct)
431 | |                     .is_some()
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
424 ~                 && scopes
425 +                     .iter()
426 +                     .any(|scope| {
427 +                         scope == super::config::MODIFY_SCOPE
428 +                             || scope.contains("gmail.modify")
429 +                     })
430 +                     .then_some(acct).is_none()
    |

warning: this function has too many arguments (8/7)
   --> src/native/gmail/link.rs:374:1
    |
374 | / fn resolve_url(
375 | |     gog: &Gog,
376 | |     account: &str,
377 | |     vault: &Path,
...   |
382 | |     url: &str,
383 | | ) -> Result<PreparedSave, GmailError> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/gmail/link.rs:655:6
    |
655 |   ) -> Result<
    |  ______^
656 | |     (
657 | |         Vec<StagedTextFile>,
658 | |         Vec<AppliedSwap>,
...   |
662 | |     GmailError,
663 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/gmail/link.rs:1198:1
     |
1198 | / fn commit_and_journal(
1199 | |     vault: &Path,
1200 | |     host: &str,
1201 | |     child_env: &ob::ChildEnv,
...    |
1206 | |     outcome: &mut LinkOutcome,
1207 | | ) -> Result<(), GmailError> {
     | |___________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/gmail/list.rs:352:6
    |
352 | ) -> Result<(MailIndex, BTreeMap<String, usize>, Option<String>), GmailError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/gmail/list.rs:594:5
    |
594 |     index.skipped_malformed = skipped_malformed;
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::gmail::note::index::MailIndex { skipped_malformed: skipped_malformed, ..Default::default() }` and removing relevant reassignments
   --> src/native/gmail/list.rs:593:5
    |
593 |     let mut index = MailIndex::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: the loop variable `index` is only used to index `masked`
    --> src/native/gmail/list.rs:1003:22
     |
1003 |         for index in cursor..end {
     |                      ^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
     |
1003 -         for index in cursor..end {
1003 +         for <item> in masked.iter_mut().take(end).skip(cursor) {
     |

warning: this function has too many arguments (9/7)
   --> src/native/gmail/note/layout.rs:255:1
    |
255 | / fn render_card(
256 | |     message: &GmailMessage,
257 | |     id: &str,
258 | |     body: &RenderedBody,
...   |
264 | |     attachment_number: &mut u32,
265 | | ) -> RenderedCard {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: consider using `sort_by_key`
   --> src/native/gmail/note/merge.rs:105:5
    |
105 |     replacements.sort_by(|left, right| right.0.start.cmp(&left.0.start));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
105 -     replacements.sort_by(|left, right| right.0.start.cmp(&left.0.start));
105 +     replacements.sort_by_key(|right| std::cmp::Reverse(right.0.start));
    |

warning: this loop could be written as a `while let` loop
  --> src/native/gmail/note/text.rs:13:5
   |
13 | /     loop {
14 | |         let Some((prefix, rest)) = subject.split_once(':') else {
15 | |             break;
16 | |         };
...  |
23 | |         subject = rest.trim_start();
24 | |     }
   | |_____^ help: try: `while let Some((prefix, rest)) = subject.split_once(':') { .. }`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#while_let_loop

warning: this function has too many arguments (9/7)
   --> src/native/gmail/save.rs:506:1
    |
506 | / pub(crate) fn plan_prepared_saves(
507 | |     vault: &Path,
508 | |     folder: &Path,
509 | |     link_template: &str,
...   |
515 | |     timezone: chrono_tz::Tz,
516 | | ) -> Result<Vec<StagedSaveNote>, GmailError> {
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
   --> src/native/gmail/save.rs:535:1
    |
535 | / pub(crate) fn plan_prepared_saves_with_parent_links(
536 | |     vault: &Path,
537 | |     folder: &Path,
538 | |     link_template: &str,
...   |
545 | |     timezone: chrono_tz::Tz,
546 | | ) -> Result<Vec<StagedSaveNote>, GmailError> {
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gmail/sync/archive_preview.rs:486:1
    |
486 | / pub(crate) fn remote_verdict_for_saved_ids<R: GmailRead>(
487 | |     reader: &R,
488 | |     account: &str,
489 | |     evidence: &ArchiveThreadEvidence,
...   |
494 | |     policy: &NeverSavePolicy,
495 | | ) -> Result<RemoteVerdict, GmailError> {
    | |______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: enclosing `Some` and `?` operator are unneeded
    --> src/native/gmail/sync/archive_state.rs:1262:17
     |
1262 | /                 Some(ThreadKey::new(
1263 | |                     value.get("account")?.as_str()?,
1264 | |                     value.get("thread_id")?.as_str()?,
1265 | |                 )?)
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_question_mark
help: remove the enclosing `Some` and `?` operator
     |
1262 ~                 ThreadKey::new(
1263 |                     value.get("account")?.as_str()?,
1264 |                     value.get("thread_id")?.as_str()?,
1265 ~                 )
     |

warning: this function has too many arguments (23/7)
    --> src/native/gmail/sync/file.rs:1052:1
     |
1052 | / fn build_attempt(
1053 | |     vault: &Path,
1054 | |     mail_folder: &Path,
1055 | |     link_template: &str,
...    |
1075 | |     pending_reopen: &[RecoveryReopen],
1076 | | ) -> Result<AttemptPlan, GmailError> {
     | |____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `map(f)` on an `Option` value where `f` is a closure that returns the unit type `()`
    --> src/native/gmail/sync/file.rs:1232:25
     |
1232 | /                         reopen_activity.as_mut().map(|(state, _)| {
1233 | |                             state.retry_thread_ids.remove(key.thread_id());
1234 | |                         });
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#option_map_unit_fn
     = note: `#[warn(clippy::option_map_unit_fn)]` on by default
help: use `if let` instead
     |
1232 -                         reopen_activity.as_mut().map(|(state, _)| {
1233 -                             state.retry_thread_ids.remove(key.thread_id());
1234 -                         });
1232 +                         if let Some((state, _)) = reopen_activity.as_mut() { state.retry_thread_ids.remove(key.thread_id()); }
     |

warning: this function has too many arguments (9/7)
    --> src/native/gmail/sync/file.rs:1924:1
     |
1924 | / fn apply_reopen_plan(
1925 | |     vault: &Path,
1926 | |     timezone: chrono_tz::Tz,
1927 | |     saves: &[StagedSaveNote],
...    |
1933 | |     outcome: &mut FilingOutcome,
1934 | | ) -> Vec<RecoveryReopen> {
     | |________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
    --> src/native/gmail/sync/file.rs:2204:12
     |
2204 |           if !file
     |  ____________^
2205 | |             .target
2206 | |             .extension()
2207 | |             .is_some_and(|extension| extension == "md")
     | |_______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
2204 ~         if file
2205 +             .target
2206 +             .extension().is_none_or(|extension| extension != "md")
     |

warning: this boolean expression can be simplified
    --> src/native/gmail/sync/file.rs:2256:12
     |
2256 |           if !file
     |  ____________^
2257 | |             .target
2258 | |             .extension()
2259 | |             .is_some_and(|extension| extension == "md")
     | |_______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
2256 ~         if file
2257 +             .target
2258 +             .extension().is_none_or(|extension| extension != "md")
     |

warning: this function has too many arguments (9/7)
    --> src/native/gmail/sync/file.rs:2279:1
     |
2279 | / fn apply_born_held(
2280 | |     vault: &Path,
2281 | |     timezone: chrono_tz::Tz,
2282 | |     reply_wait_days: u32,
...    |
2288 | |     works: &BTreeMap<(String, String), PreparedSave>,
2289 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
    --> src/native/gmail/sync/file.rs:2285:13
     |
2285 |     staged: &mut Vec<StagedTextFile>,
     |             ^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
2285 -     staged: &mut Vec<StagedTextFile>,
2285 +     staged: &mut [StagedTextFile],
     |

warning: this function has too many arguments (13/7)
    --> src/native/gmail/sync/file.rs:2369:1
     |
2369 | / fn apply_health_edits(
2370 | |     vault: &Path,
2371 | |     inbox: &str,
2372 | |     enrollment: &EnrollmentFold,
...    |
2382 | |     health_events: &mut Vec<HealthEvent>,
2383 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/gmail/sync/file.rs:2971:6
     |
2971 | ) -> Result<FilingOutcome, (GmailError, AttemptPlan)> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 800 bytes
     |
     = help: try reducing the size of `(native::google::error::GoogleError, native::gmail::sync::file::AttemptPlan)`, for example by boxing large elements or replacing it with `Box<(native::google::error::GoogleError, native::gmail::sync::file::AttemptPlan)>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this `.filter_map(..)` can be written more simply using `.map(..)`
    --> src/native/gmail/sync/file.rs:3132:51
     |
3132 |                       .chain(plan.watch_gone.iter().filter_map(|key| {
     |  ___________________________________________________^
3133 | |                         Some(RecoveryWatch {
3134 | |                             account: key.account().to_string(),
3135 | |                             thread_id: key.thread_id().to_string(),
...    |
3145 | |                         })
3146 | |                     })),
     | |______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_filter_map

warning: this function has too many arguments (8/7)
   --> src/native/gmail/sync/health.rs:568:1
    |
568 | / pub(crate) fn plan(
569 | |     vault: &Path,
570 | |     inbox: &str,
571 | |     enrollment: &super::enroll::EnrollmentFold,
...   |
576 | |     already_conflicted: &BTreeSet<ThreadKey>,
577 | | ) -> Vec<HealthIntent> {
    | |______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: large size difference between variants
   --> src/native/gmail/sync/reopen.rs:470:1
    |
470 | / enum PreparedOne {
471 | |     Candidate(PreparedReopenCandidate),
    | |     ---------------------------------- the largest variant contains at least 624 bytes
472 | |     NoChange,
473 | |     Gone,
474 | |     Failure(ReopenFailure, bool),
    | |     ---------------------------- the second-largest variant contains at least 97 bytes
475 | |     AuthAbort(ReopenFailure),
476 | | }
    | |_^ the entire enum is at least 624 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
471 -     Candidate(PreparedReopenCandidate),
471 +     Candidate(Box<PreparedReopenCandidate>),
    |

warning: this function has too many arguments (8/7)
   --> src/native/gmail/sync/report.rs:350:5
    |
350 | /     pub(crate) fn attach_live_archive(
351 | |         &mut self,
352 | |         rows: Vec<ArchiveRow>,
353 | |         digest: Option<String>,
...   |
358 | |         archive_kinds: BTreeSet<String>,
359 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/gmail/sync/watch_apply.rs:891:1
    |
891 | / pub(crate) fn plan_for_send(
892 | |     vault: &Path,
893 | |     timezone: chrono_tz::Tz,
894 | |     reply_wait_days: u32,
...   |
900 | |     pending: &[RecoveryWatch],
901 | | ) -> WatchPlan {
    | |______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `format!` in `println!` args
   --> src/native/gmail/unarchive.rs:915:9
    |
915 | /         println!(
916 | |             "{} {}{}{}",
917 | |             action_mark(row.action),
918 | |             row.action,
...   |
924 | |             format!("{label}{message}")
925 | |         );
    | |_________^
    |
    = help: combine the `format!(..)` arguments with the outer `println!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: consider using `sort_by_key`
   --> src/native/google/client_setup.rs:301:5
    |
301 |     paths.sort_by(|a, b| b.0.cmp(&a.0));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
301 -     paths.sort_by(|a, b| b.0.cmp(&a.0));
301 +     paths.sort_by_key(|b| std::cmp::Reverse(b.0));
    |

warning: large size difference between variants
   --> src/native/highlights_ref/create.rs:450:1
    |
450 | /  enum PreparedTarget {
451 | |      Url,
452 | |      Markdown(PathBuf),
    | |      ----------------- the second-largest variant contains at least 24 bytes
453 | |      Pdf(PathBuf),
454 | |/     VaultNote {
455 | ||         store: super::note_snapshot::SourceStore,
456 | ||         note: super::note_snapshot::ClassifiedNote,
457 | ||     },
    | ||_____- the largest variant contains at least 376 bytes
458 | |  }
    | |__^ the entire enum is at least 376 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
455 -         store: super::note_snapshot::SourceStore,
455 +         store: Box<super::note_snapshot::SourceStore>,
    |

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:2585:1
     |
2585 | / pub(super) fn stamp_overwrite_source(
2586 | |     config: &Config,
2587 | |     plan: &OverwritePreflight,
2588 | |     options: &CreateOptions,
...    |
2593 | |     info: &PdfInfo,
2594 | | ) -> Result<PathBuf> {
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:2628:1
     |
2628 | / pub(super) fn stage_overwrite_audio(
2629 | |     options: &CreateOptions,
2630 | |     plan: &OverwritePreflight,
2631 | |     request: &OverwriteRequest,
...    |
2636 | |     title: &str,
2637 | | ) -> Result<Option<StagedAudio>> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:3657:1
     |
3657 | / fn plan_target_for(
3658 | |     config: &Config,
3659 | |     stem: &str,
3660 | |     ref_type: &str,
...    |
3665 | |     source_display: &str,
3666 | | ) -> Result<TargetPlan> {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (13/7)
    --> src/native/highlights_ref/create.rs:5370:1
     |
5370 | / fn stage_overwrite_source_store(
5371 | |     _config: &Config,
5372 | |     plan: &OverwritePreflight,
5373 | |     scratch: &Path,
...    |
5383 | |     extras: super::source_store::StoreCatalogExtras,
5384 | | ) -> Result<super::source_store::StagedStoreFiles> {
     | |__________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:6170:1
     |
6170 | / fn overwrite_pdf_url(
6171 | |     config: &Config,
6172 | |     url: super::clip_url::WebUrl,
6173 | |     downloaded: PathBuf,
...    |
6178 | |     selection: &OverwriteSelection,
6179 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:6278:1
     |
6278 | / fn create_pdf_url_route(
6279 | |     config: &Config,
6280 | |     url: super::clip_url::WebUrl,
6281 | |     downloaded: PathBuf,
...    |
6286 | |     listen: Option<&super::listen::ListenCommand>,
6287 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (13/7)
    --> src/native/highlights_ref/create.rs:7278:1
     |
7278 | / fn print_pdf_dry_run(
7279 | |     config: &Config,
7280 | |     styler: &Styler,
7281 | |     source_display: &str,
...    |
7291 | |     ref_type: &str,
7292 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (12/7)
    --> src/native/highlights_ref/create.rs:7605:1
     |
7605 | / fn compose_markdown_marker(
7606 | |     status: &str,
7607 | |     parent: &str,
7608 | |     title: &str,
...    |
7617 | |     hidden_notes: Option<usize>,
7618 | | ) -> Result<String> {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:8022:1
     |
8022 | / fn attach_local_links(
8023 | |     pandoc: Option<&OsStr>,
8024 | |     frozen_source: &Path,
8025 | |     origin_source: &Path,
...    |
8030 | |     carry_store: Option<(&str, &str, &[u8])>,
8031 | | ) -> super::local_links::LocalLinksPass {
     | |_______________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/intake.rs:510:5
    |
510 | /     fn ingest(
511 | |         &self,
512 | |         config: &Config,
513 | |         unit: &IntakeUnit,
...   |
519 | |         birth_minute: Option<chrono::NaiveDateTime>,
520 | |     ) -> std::result::Result<Ingested, IngestFailure> {
    | |_____________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/attach.rs:332:1
    |
332 | / pub(super) fn run_attach(
333 | |     config: &Config,
334 | |     listen: &ListenCommand,
335 | |     attach: &AttachTarget,
...   |
340 | |     scratch: &mut super::ScratchDir,
341 | | ) -> Result<()> {
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/highlights_ref/audiobook/metadata.rs:602:5
    |
602 |     fields.title = person_text(product.get("title"));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::highlights_ref::audiobook::metadata::Fields { title: person_text(product.get("title")), subtitle: person_text(product.get("subtitle")), authors: people(product.get("authors")), narrators: people(product.get("narrators")), publisher: person_text(product.get("publisher_name")), format_type: person_text(product.get("format_type")), release_date: release_date(product), duration_minutes: product.get("runtime_length_min").and_then(Value::as_u64), language: product
              .get("language")
              .and_then(Value::as_str)
              .and_then(map_language), cover_url: catalog_cover(product), overview_html: product
              .get("publisher_summary")
              .and_then(Value::as_str)
              .map(clean_overview)
              .filter(|html| !html.is_empty()), series: catalog_series(product), genres: catalog_genres(product), rating: catalog_rating(product) }` and removing relevant reassignments
   --> src/native/highlights_ref/audiobook/metadata.rs:601:5
    |
601 |     let mut fields = Fields::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: clamp-like pattern without using clamp function
   --> src/native/highlights_ref/clip_adapter.rs:827:5
    |
827 | /     DIAGRAM_TIMEOUT_BASE_SECS
828 | |         .saturating_add(
829 | |             DIAGRAM_ITEM_TIMEOUT_SECS.saturating_mul(item_count as u64),
...   |
832 | |         .max(1)
    | |_______________^
    |
    = note: clamp will panic if max < min
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_clamp
    = note: `#[warn(clippy::manual_clamp)]` on by default
help: replace with clamp
    |
827 ~     DIAGRAM_TIMEOUT_BASE_SECS
828 +         .saturating_add(
829 +             DIAGRAM_ITEM_TIMEOUT_SECS.saturating_mul(item_count as u64),
830 +         ).clamp(1, DEFAULT_TIMEOUT_SECS)
    |

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/highlights_ref/link_gate.rs:67:9
   |
67 |         Option<&'a dyn Fn(Option<&str>, Option<&str>) -> bool>,
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: stripping a prefix manually
   --> src/native/highlights_ref/link_gate.rs:357:20
    |
357 |         let name = &uri[1..];
    |                    ^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/highlights_ref/link_gate.rs:356:5
    |
356 |     if uri.starts_with('#') {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_prefix` method
    |
356 ~     if let Some(name) = uri.strip_prefix('#') {
357 ~         if dests.contains_key(name) || dests.contains_key(uri) {
    |

warning: this `if` has identical blocks
   --> src/native/highlights_ref/local_links/carry.rs:496:57
    |
496 |           if error.kind() == std::io::ErrorKind::NotFound {
    |  _________________________________________________________^
497 | |             UnlinkReason::Missing
498 | |         } else {
    | |_________^
    |
note: same as this
   --> src/native/highlights_ref/local_links/carry.rs:498:16
    |
498 |           } else {
    |  ________________^
499 | |             UnlinkReason::Missing
500 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/local_links.rs:354:1
    |
354 | / pub(crate) fn prepare_with_carry(
355 | |     pandoc: Option<&OsStr>,
356 | |     collect_source: &Path,
357 | |     origin_source: &Path,
...   |
362 | |     dry_run: bool,
363 | | ) -> LocalLinksPass {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/reparent/plan.rs:1410:1
     |
1410 | / fn apply_book_reparent(
1411 | |     staged: &mut VaultSnapshot,
1412 | |     postimages: &mut BTreeMap<PathBuf, String>,
1413 | |     repaired_files: &mut BTreeMap<String, BTreeSet<String>>,
...    |
1420 | |     ref_path: &str,
1421 | | ) -> Result<BookReparentOutcome, Failure> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (12/7)
   --> src/native/highlights_ref/book_birth.rs:107:1
    |
107 | / pub(super) fn overlay_book_birth(
108 | |     config: &Config,
109 | |     pdf: &Path,
110 | |     options: &super::SyncOptions,
...   |
119 | |     reading_plan: &mut ReadingTaskPlan,
120 | | ) -> Result<Option<BookBirth>> {
    | |______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/highlights_ref/meet/prepare.rs:85:6
   |
85 | ) -> Result<PreparedFiling, PrepareError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
   |
   = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:375:6
    |
375 | ) -> Result<PreparedFiling, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:385:6
    |
385 | ) -> Result<MeetingListReport, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:434:6
    |
434 | ) -> Result<crate::native::config::MeetingsConfig, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:444:6
    |
444 | ) -> Result<u32, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:457:38
    |
457 | fn normalize_status(status: &str) -> Result<String, PrepareError> {
    |                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:489:6
    |
489 | ) -> Result<(MeetingRow, MatchEvidence), PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:566:6
    |
566 | ) -> Result<(MeetingRow, MatchEvidence), PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:645:6
    |
645 | ) -> Result<PreparedParent, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:862:6
    |
862 | ) -> Result<String, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:932:6
    |
932 | ) -> Result<Option<String>, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:939:6
    |
939 | ) -> Result<Option<String>, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:957:6
    |
957 | ) -> Result<GuardedRootEdit, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: large size difference between variants
   --> src/native/highlights_ref/model.rs:884:1
    |
884 | / pub(super) enum PdfSyncOutcome {
885 | |     Written(SyncWriteReport),
    | |     ------------------------ the largest variant contains at least 376 bytes
886 | |     Held(ScanHold),
    | |     -------------- the second-largest variant contains at least 104 bytes
887 | | }
    | |_^ the entire enum is at least 376 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
885 -     Written(SyncWriteReport),
885 +     Written(Box<SyncWriteReport>),
    |

warning: large size difference between variants
   --> src/native/highlights_ref/model.rs:958:1
    |
958 | / pub(super) enum ScanWriteOutcome {
959 | |     Written(SyncWriteReport),
    | |     ------------------------ the largest variant contains at least 376 bytes
960 | |     Held(ScanHold),
961 | |     Failed(ScanFailure),
    | |     ------------------- the second-largest variant contains at least 168 bytes
962 | | }
    | |_^ the entire enum is at least 376 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
959 -     Written(SyncWriteReport),
959 +     Written(Box<SyncWriteReport>),
    |

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/note_snapshot/album_projection.rs:1729:1
     |
1729 | / fn render_fields<L: SourceLoader>(
1730 | |     store: &mut SourceStore<L>,
1731 | |     attachments: &mut AttachmentIndex,
1732 | |     member_identity: &SourceIdentity,
...    |
1739 | |     warnings: &mut Vec<SnapshotWarning>,
1740 | | ) -> Result<(Vec<Inline>, Vec<EditionField>), String> {
     | |_____________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
    --> src/native/highlights_ref/note_snapshot/album_projection.rs:1930:13
     |
1930 |     blocks: &mut Vec<Block>,
     |             ^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
1930 -     blocks: &mut Vec<Block>,
1930 +     blocks: &mut [Block],
     |

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/note_snapshot/bob.rs:1275:1
     |
1275 | / fn push_schedule_group(
1276 | |     blocks: &mut Vec<Block>,
1277 | |     source: &SourceIdentity,
1278 | |     level: HeadingLevel,
...    |
1283 | |     used_ids: &mut BTreeSet<String>,
1284 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: large size difference between variants
   --> src/native/highlights_ref/note_snapshot/serialize.rs:157:1
    |
157 | / enum InlineFlowPart {
158 | |     Inlines(Vec<Inline>),
    | |     -------------------- the second-largest variant contains at least 24 bytes
159 | |     Block(Block),
    | |     ------------ the largest variant contains at least 336 bytes
160 | | }
    | |_^ the entire enum is at least 336 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
159 -     Block(Block),
159 +     Block(Box<Block>),
    |

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:502:17
    |
502 |         blocks: &mut Vec<Block>,
    |                 ^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
502 -         blocks: &mut Vec<Block>,
502 +         blocks: &mut [Block],
    |

warning: creating a new box
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:693:21
    |
693 |                     *block = Box::new(expanded);
    |                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: replace existing content with inner value instead: `**block = expanded`
    |
    = note: this creates a needless allocation
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#replace_box
    = note: `#[warn(clippy::replace_box)]` on by default

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:977:10
    |
977 |       ) -> (
    |  __________^
978 | |         BTreeMap<(AnchorIdentity, String), SnapshotAnchor>,
979 | |         BTreeMap<AnchorIdentity, String>,
980 | |         Vec<SnapshotAnchor>,
981 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/note_snapshot/transclusion.rs:1300:1
     |
1300 | / fn compose_bob_masthead<L: SourceLoader>(
1301 | |     masthead: &mut SnapshotMasthead,
1302 | |     source: &SourceIdentity,
1303 | |     kind: &NoteKind,
...    |
1310 | |     settings: &SnapshotSettings,
1311 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: variant name ends with the enum's name
   --> src/native/highlights_ref/note_snapshot/view.rs:235:5
    |
235 | /     FootnoteInline {
236 | |         content: Vec<Inline>,
237 | |     },
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#enum_variant_names
    = note: `#[warn(clippy::enum_variant_names)]` on by default

warning: creating a new box
   --> src/native/highlights_ref/note_snapshot/visibility.rs:202:21
    |
202 | /                     *inner = Box::new(
203 | |                         nested.into_iter().next().expect("embedded block"),
204 | |                     );
    | |_____________________^ help: replace existing content with inner value instead: `**inner = nested.into_iter().next().expect("embedded block")`
    |
    = note: this creates a needless allocation
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#replace_box

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/pdf_target.rs:133:1
    |
133 | / pub(super) fn plan_pdf_url(
134 | |     url: &WebUrl,
135 | |     downloaded: &Path,
136 | |     name_override: Option<&str>,
...   |
142 | |     progress: Option<&dyn Fn(&str)>,
143 | | ) -> Result<PdfPlan> {
    | |____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/pdf_target.rs:220:1
    |
220 | / pub(super) fn plan_arxiv(
221 | |     paper: &ArxivPaper,
222 | |     name_override: Option<&str>,
223 | |     title_override: Option<&str>,
...   |
229 | |     progress: Option<&dyn Fn(&str)>,
230 | | ) -> Result<PdfPlan> {
    | |____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: large size difference between variants
   --> src/native/highlights_ref/podcast/feed.rs:155:1
    |
155 | / pub(crate) enum FeedOutcome {
156 | |     /// Exactly one feed item agreed on at least two signals.
157 | |     Matched(FeedItem),
    | |     ----------------- the largest variant contains at least 248 bytes
158 | |     /// No usable feed: no iTunes candidate, or no candidate feed could be
159 | |     /// fetched and parsed.
160 | |     NoFeed(String),
    | |     -------------- the second-largest variant contains at least 24 bytes
...   |
167 | |     Off,
168 | | }
    | |_^ the entire enum is at least 248 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
157 -     Matched(FeedItem),
157 +     Matched(Box<FeedItem>),
    |

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/recapture.rs:851:1
    |
851 | / pub(super) fn preflight_for_url(
852 | |     config: &Config,
853 | |     rows: &[RefRow],
854 | |     recorded: &[RecordedSource],
...   |
859 | |     title_fallback: &str,
860 | | ) -> Result<Option<RereadPreflight>, CommandError> {
    | |__________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/recapture.rs:898:1
    |
898 | / pub(super) fn preflight_for_url_outcome(
899 | |     config: &Config,
900 | |     rows: &[RefRow],
901 | |     recorded: &[RecordedSource],
...   |
906 | |     title_fallback: &str,
907 | | ) -> Result<CaptureOutcome, CommandError> {
    | |_________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/highlights_ref/recapture.rs:975:9
    |
975 | /         hit.dedupe_key == final_dedupe
976 | |             && ((hit.is_ref_note && hit.source_pdf.is_some())
977 | |                 || !hit.is_ref_note)
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
975 -         hit.dedupe_key == final_dedupe
976 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
977 -                 || !hit.is_ref_note)
975 +         !(hit.dedupe_key != final_dedupe || hit.is_ref_note && hit.source_pdf.is_none())
    |
975 -         hit.dedupe_key == final_dedupe
976 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
977 -                 || !hit.is_ref_note)
975 +         (hit.source_pdf.is_some() || !hit.is_ref_note) && hit.dedupe_key == final_dedupe
    |

warning: this boolean expression can be simplified
   --> src/native/highlights_ref/recapture.rs:976:16
    |
976 |               && ((hit.is_ref_note && hit.source_pdf.is_some())
    |  ________________^
977 | |                 || !hit.is_ref_note)
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
976 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
977 -                 || !hit.is_ref_note)
976 +             && !(hit.is_ref_note && hit.source_pdf.is_none())
    |
976 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
977 -                 || !hit.is_ref_note)
976 +             && !hit.is_ref_note || hit.source_pdf.is_some()
    |

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/recapture.rs:1006:1
     |
1006 | / pub(super) fn preflight_for_stem(
1007 | |     config: &Config,
1008 | |     rows: &[RefRow],
1009 | |     stem: &str,
...    |
1014 | |     identity: StemIdentity<'_>,
1015 | | ) -> Result<CaptureOutcome, CommandError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/recapture.rs:1074:1
     |
1074 | / fn url_selection_from_selection(
1075 | |     config: &Config,
1076 | |     family: SelectedFamily,
1077 | |     name: Option<&str>,
...    |
1084 | |     overwrite_enabled: bool,
1085 | | ) -> Result<CaptureOutcome, CommandError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/highlights_ref/recapture.rs:1100:1
     |
1100 | / fn url_reread_from_selection(
1101 | |     config: &Config,
1102 | |     family: SelectedFamily,
1103 | |     name: Option<&str>,
...    |
1109 | |     attach_available: bool,
1110 | | ) -> Result<Option<RereadPreflight>, CommandError> {
     | |__________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/recapture.rs:1136:1
     |
1136 | / fn finish_selection(
1137 | |     config: &Config,
1138 | |     family: SelectedFamily,
1139 | |     name: Option<&str>,
...    |
1146 | |     overwrite_enabled: bool,
1147 | | ) -> Result<CaptureOutcome, CommandError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
    --> src/native/highlights_ref/recapture.rs:1460:9
     |
1460 | /         hit.dedupe_key == final_dedupe
1461 | |             && ((hit.is_ref_note && hit.source_pdf.is_some())
1462 | |                 || !hit.is_ref_note)
     | |____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1460 -         hit.dedupe_key == final_dedupe
1461 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1462 -                 || !hit.is_ref_note)
1460 +         !(hit.dedupe_key != final_dedupe || hit.is_ref_note && hit.source_pdf.is_none())
     |
1460 -         hit.dedupe_key == final_dedupe
1461 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1462 -                 || !hit.is_ref_note)
1460 +         (hit.source_pdf.is_some() || !hit.is_ref_note) && hit.dedupe_key == final_dedupe
     |

warning: this boolean expression can be simplified
    --> src/native/highlights_ref/recapture.rs:1461:16
     |
1461 |               && ((hit.is_ref_note && hit.source_pdf.is_some())
     |  ________________^
1462 | |                 || !hit.is_ref_note)
     | |____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1461 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1462 -                 || !hit.is_ref_note)
1461 +             && !(hit.is_ref_note && hit.source_pdf.is_none())
     |
1461 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1462 -                 || !hit.is_ref_note)
1461 +             && !hit.is_ref_note || hit.source_pdf.is_some()
     |

warning: the loop variable `index` is used to index `drop`
   --> src/native/highlights_ref/region.rs:433:30
    |
433 |                 for index in start..=end.min(lines.len().saturating_sub(1)) {
    |                              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
433 -                 for index in start..=end.min(lines.len().saturating_sub(1)) {
433 +                 for (index, <item>) in drop.iter_mut().enumerate().take(end.min(lines.len().saturating_sub(1)) + 1).skip(start) {
    |

warning: usage of `contains_key` followed by `insert` on a `BTreeMap`
   --> src/native/highlights_ref/overwrite/book.rs:461:5
    |
461 | /     if !notes.contains_key(&PathBuf::from(input.note_path)) {
462 | |         notes.insert(
463 | |             PathBuf::from(input.note_path),
464 | |             input.note_contents.to_string(),
465 | |         );
466 | |     }
    | |_____^ help: try: `notes.entry(PathBuf::from(input.note_path)).or_insert_with(|| input.note_contents.to_string());`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_entry
    = note: `#[warn(clippy::map_entry)]` on by default

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/highlights_ref/overwrite/book.rs:746:9
    |
746 |         &[dest_path.clone()],
    |         ^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&dest_path)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: manual implementation of `ok`
   --> src/native/highlights_ref/overwrite/book.rs:956:13
    |
956 | /             match crate::native::books::store::read_chapters_store(
957 | |                 &config.bob_dir,
958 | |                 input.stem,
959 | |                 pointer,
...   |
962 | |                 Err(_) => None,
963 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_ok_err
    = note: `#[warn(clippy::manual_ok_err)]` on by default
help: replace with
    |
956 ~             crate::native::books::store::read_chapters_store(
957 +                 &config.bob_dir,
958 +                 input.stem,
959 +                 pointer,
960 +             ).ok()
    |

warning: this `if` has identical blocks
    --> src/native/highlights_ref/overwrite/book.rs:1731:36
     |
1731 |           if !fresh_ids.contains(id) {
     |  ____________________________________^
1732 | |             at_risk.insert(id.clone());
1733 | |         } else if old_titles.get(id) != fresh_titles.get(id) {
     | |_________^
     |
note: same as this
    --> src/native/highlights_ref/overwrite/book.rs:1733:62
     |
1733 |           } else if old_titles.get(id) != fresh_titles.get(id) {
     |  ______________________________________________________________^
1734 | |             at_risk.insert(id.clone());
1735 | |         }
     | |_________^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/overwrite/execute.rs:415:1
    |
415 | / fn overwrite_inside_accessor(
416 | |     config: &Config,
417 | |     locked: &OverwritePreflight,
418 | |     request: &OverwriteRequest,
...   |
424 | |     mut pdf_move: Option<&mut MoveContext<'_>>,
425 | | ) -> Result<OverwriteResult, CommandError> {
    | |__________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
  --> src/native/highlights_ref/overwrite/local.rs:42:1
   |
42 | / pub(in crate::native::highlights_ref) fn print_dry_run_with_source(
43 | |     plan: &OverwritePreflight,
44 | |     title: &str,
45 | |     replacing_audio: bool,
...  |
50 | |     files_line: Option<&str>,
51 | | ) {
   | |_^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/highlights_ref/overwrite/recovery.rs:1198:1
     |
1198 | / fn plan_endpoint_pair(
1199 | |     vault: &Path,
1200 | |     intent: &OverwriteIntent,
1201 | |     source: &Path,
...    |
1207 | |     plan: &mut ReversalPlan,
1208 | | ) -> std::result::Result<(), CommandError> {
     | |__________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/highlights_ref/overwrite/recovery.rs:1315:16
     |
1315 |     reversals: Vec<(PathBuf, PathBuf, Option<String>, Option<String>, bool)>,
     |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/overwrite.rs:1335:1
     |
1335 | / pub(super) fn render_fresh_skeleton(
1336 | |     config: &Config,
1337 | |     note_rel: &str,
1338 | |     pdf: &Path,
...    |
1343 | |     audio_path: Option<&Path>,
1344 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/overwrite.rs:1532:1
     |
1532 | / fn render_frozen_note(
1533 | |     old_contents: &str,
1534 | |     live_note: &str,
1535 | |     date: &str,
...    |
1540 | |     annotated: Option<FrozenAnnotated<'_>>,
1541 | | ) -> Result<String, String> {
     | |___________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/overwrite.rs:1638:1
     |
1638 | / fn frozen_body(
1639 | |     body: &str,
1640 | |     live_note: &str,
1641 | |     title: &str,
...    |
1646 | |     annotated_pdf: Option<&str>,
1647 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (14/7)
    --> src/native/highlights_ref/overwrite.rs:1731:1
     |
1731 | / fn plan_annotated_archive(
1732 | |     config: &Config,
1733 | |     live_note: &str,
1734 | |     ref_type: &str,
...    |
1745 | |     assets_relative: Option<&Path>,
1746 | | ) -> Result<AnnotatedArchivePlan, OverwriteRefusal> {
     | |___________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/report.rs:652:1
    |
652 | / pub(super) fn print_concise_scan_write_report(
653 | |     plan_outcomes: &[ScanPlanOutcome],
654 | |     write_outcomes: &[ScanWriteOutcome],
655 | |     reports: &[SyncWriteReport],
...   |
660 | |     scoped: bool,
661 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/highlights_ref/scan_apply.rs:96:6
   |
96 | ) -> std::result::Result<AppliedFullScan, ApplyError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
   |
   = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/scan_apply.rs:179:6
    |
179 | ) -> std::result::Result<(), ApplyError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/highlights_ref/scan_apply.rs:226:5
    |
226 |     counts.unchanged = pdfs.len();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::highlights_ref::report::ScanCounts { unchanged: pdfs.len(), ..Default::default() }` and removing relevant reassignments
   --> src/native/highlights_ref/scan_apply.rs:225:5
    |
225 |     let mut counts = ScanCounts::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/scan_apply.rs:265:6
    |
265 | ) -> std::result::Result<AppliedFullScan, ApplyError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/scan_json.rs:981:1
    |
981 | / fn print_scan_error_envelope(
982 | |     config: &Config,
983 | |     options: SyncOptions,
984 | |     mode: &'static str,
...   |
989 | |     write_receipt: bool,
990 | | ) -> i32 {
    | |________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/scan_json.rs:1003:1
     |
1003 | / fn emit_scan_error_envelope(
1004 | |     config: &Config,
1005 | |     options: SyncOptions,
1006 | |     mode: &'static str,
...    |
1011 | |     write_receipt: bool,
1012 | | ) -> i32 {
     | |________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: usage of `contains_key` followed by `insert` on a `BTreeMap`
  --> src/native/highlights_ref/scan_plan.rs:79:5
   |
79 | /     if !file_states.contains_key(&path) {
80 | |         let state = fingerprint_file(&path)?;
81 | |         file_states.insert(path, state);
82 | |     }
   | |_____^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_entry
help: try
   |
79 ~     if let std::collections::btree_map::Entry::Vacant(e) = file_states.entry(path) {
80 +         let state = fingerprint_file(&path)?;
81 +         e.insert(state);
82 +     }
   |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/highlights_ref/scan_plan.rs:1990:6
     |
1990 |   ) -> Result<(
     |  ______^
1991 | |     Vec<PathBuf>,
1992 | |     Vec<PathBuf>,
1993 | |     Vec<PathBuf>,
1994 | |     BTreeSet<PathBuf>,
1995 | |     BTreeSet<PathBuf>,
1996 | | )> {
     | |__^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/sidecar.rs:318:1
    |
318 | / pub(super) fn flush_sidecar_chunk(
319 | |     annotations: &mut Vec<SidecarAnnotation>,
320 | |     chunk: &mut Vec<String>,
321 | |     page_label: Option<&str>,
...   |
326 | |     page_ordinals: &mut BTreeMap<String, usize>,
327 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/highlights_ref/sidecar_render.rs:308:29
    |
308 | ...                   &[member_text_key.clone()],
    |                       ^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&member_text_key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this function has too many arguments (9/7)
    --> src/native/highlights_ref/sidecar_render.rs:1274:1
     |
1274 | / fn append_resolved_image_notes(
1275 | |     config: &Config,
1276 | |     ref_note_path: &Path,
1277 | |     annotation_order: usize,
...    |
1283 | |     image_asset_writes_by_dest: &mut BTreeMap<PathBuf, ImageAssetWrite>,
1284 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/sidecar_render.rs:2489:1
     |
2489 | / pub(super) fn render_annotation_block(
2490 | |     config: &Config,
2491 | |     ref_note_path: &Path,
2492 | |     annotation: &SidecarAnnotation,
...    |
2497 | |     strip_return_links: bool,
2498 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/stamp.rs:1078:1
     |
1078 | / pub(super) fn stamp_and_install_with_carry(
1079 | |     session: &MarkerWriteSession,
1080 | |     rendered_pdf: &Path,
1081 | |     target: &Path,
...    |
1086 | |     vault_root: Option<&Path>,
1087 | | ) -> Result<usize> {
     | |__________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/stamp.rs:1139:1
     |
1139 | / pub(super) fn stamp_and_install_with_listen(
1140 | |     session: &MarkerWriteSession,
1141 | |     rendered_pdf: &Path,
1142 | |     target: &Path,
...    |
1147 | |     carry: Option<(&super::local_links::carry::CarryPlan, &Path)>,
1148 | | ) -> Result<usize> {
     | |__________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (11/7)
   --> src/native/highlights_ref/sync.rs:799:1
    |
799 | / fn plan_pdf_sync_v2(
800 | |     config: &Config,
801 | |     pdf: &Path,
802 | |     options: SyncOptions,
...   |
810 | |     candidates: Vec<ref_tasks_mod::LocatedRefTask>,
811 | | ) -> Result<PdfSyncPlan> {
    | |________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
  --> src/native/highlights_ref/youtube/dossier.rs:86:1
   |
86 | / pub(crate) fn prepare(
87 | |     video_id: &str,
88 | |     input_form: super::InputForm,
89 | |     shared_at_seconds: Option<u32>,
...  |
94 | |     progress: Option<&dyn Fn(&str)>,
95 | | ) -> Result<Dossier, DossierError> {
   | |__________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/highlights_ref/youtube/metadata.rs:290:5
    |
290 |     page.publish_date = find_publish_date(&value);
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::highlights_ref::youtube::metadata::WatchPage { publish_date: find_publish_date(&value), ..Default::default() }` and removing relevant reassignments
   --> src/native/highlights_ref/youtube/metadata.rs:289:5
    |
289 |     let mut page = WatchPage::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: all variants have the same postfix: `Host`
  --> src/native/highlights_ref/underline.rs:20:1
   |
20 | / pub(super) enum StandaloneUnderlineReason {
21 | |     NoHost,
22 | |     AmbiguousHost { hosts: usize },
23 | |     RepeatedInHost,
24 | | }
   | |_^
   |
   = help: remove the postfixes and use full paths to the variants instead of glob imports
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#enum_variant_names

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/web_source.rs:308:1
    |
308 | / pub(super) fn persist_prepared_store(
309 | |     config: &Config,
310 | |     plan: &TargetPlan,
311 | |     installed_pdf: &Path,
...   |
316 | |     stripped: &[super::link_gate::GateFinding],
317 | | ) -> Option<String> {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/web_source.rs:377:1
    |
377 | / pub(super) fn persist_collection_store(
378 | |     config: &Config,
379 | |     plan: &TargetPlan,
380 | |     rendered_pdf: &Path,
...   |
385 | |     stripped: &[super::link_gate::GateFinding],
386 | | ) -> Option<String> {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/web_source.rs:417:1
    |
417 | / pub(super) fn persist_article_store(
418 | |     config: &Config,
419 | |     plan: &TargetPlan,
420 | |     rendered_pdf: &Path,
...   |
425 | |     stripped: &[super::link_gate::GateFinding],
426 | | ) -> Option<String> {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/web_source.rs:456:1
    |
456 | / pub(super) fn persist_audiobook_store(
457 | |     config: &Config,
458 | |     plan: &TargetPlan,
459 | |     rendered_pdf: &Path,
...   |
465 | |     stripped: &[super::link_gate::GateFinding],
466 | | ) -> Option<String> {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/web_source.rs:560:1
    |
560 | / pub(super) fn persist_video_store(
561 | |     config: &Config,
562 | |     plan: &TargetPlan,
563 | |     rendered_pdf: &Path,
...   |
569 | |     stripped: &[super::link_gate::GateFinding],
570 | | ) -> Option<String> {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:170:52
    |
170 |     pub(crate) fn validate(&self, vault: &Path) -> Result<(), CaptureError> {
    |                                                    ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/host_catalog/txn.rs:268:26
    |
268 |                       .map(|entry| {
    |  __________________________^
269 | |                         entry.map_err(|error| {
270 | |                             read_failed(format!(
271 | |                                 "read directory {}: {error}",
...   |
274 | |                         })
275 | |                     })
    | |_____________________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:327:6
    |
327 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:366:6
    |
366 | ) -> Result<Option<Vec<PathBuf>>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/host_catalog/txn.rs:1064:55
     |
1064 |       if let Err(error) = deps.validate(vault).and_then(|()| {
     |  _______________________________________________________^
1065 | |         validate_removals(&removals).map_err(changed_after_planning)
1066 | |     }) {
     | |_____^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/host_catalog/txn.rs:1081:48
     |
1081 |             write_staged_files_guarded(&files, || deps.validate(vault))
     |                                                ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this boolean expression can be simplified
   --> src/native/log_history/cli.rs:181:13
    |
181 | /             pair[0] == "--format" && pair[1] == "json"
182 | |                 || pair[0] == "-f" && pair[1] == "json"
    | |_______________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
181 -             pair[0] == "--format" && pair[1] == "json"
182 -                 || pair[0] == "-f" && pair[1] == "json"
181 +             !(pair[1] != "json" || pair[0] != "--format" && pair[0] != "-f")
    |
181 -             pair[0] == "--format" && pair[1] == "json"
182 -                 || pair[0] == "-f" && pair[1] == "json"
181 +             (pair[0] == "-f" || pair[0] == "--format") && pair[1] == "json"
    |

warning: methods called `as_*` usually take `self` by reference or `self` by mutable reference
  --> src/native/log_history/parse.rs:34:25
   |
34 |     pub(crate) fn as_of(mut self, today: NaiveDate) -> Self {
   |                         ^^^^^^^^
   |
   = help: consider choosing a less ambiguous name
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#wrong_self_convention

warning: stripping a prefix manually
   --> src/native/meetings/dossier.rs:266:24
    |
266 |             let item = line[2..].to_string();
    |                        ^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/meetings/dossier.rs:265:9
    |
265 |         if line.starts_with("- ") {
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_prefix` method
    |
265 ~         if let Some(<stripped>) = line.strip_prefix("- ") {
266 ~             let item = <stripped>.to_string();
    |

warning: this boolean expression can be simplified
   --> src/native/note_catalog/tiers.rs:102:8
    |
102 |       if !relative
    |  ________^
103 | |         .extension()
104 | |         .is_some_and(|extension| extension == "md")
    | |___________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
102 ~     if relative
103 +         .extension().is_none_or(|extension| extension != "md")
    |

warning: this boolean expression can be simplified
  --> src/native/notebooks/rules.rs:96:9
   |
96 |         !frontmatter_end.is_some_and(|end| index <= end)
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `frontmatter_end.is_none_or(|end| index > end)`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/notebooks/scan.rs:907:6
    |
907 |   ) -> (
    |  ______^
908 | |     usize,
909 | |     Vec<(String, usize)>,
910 | |     Option<usize>,
911 | |     Option<usize>,
912 | |     Vec<usize>,
913 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this boolean expression can be simplified
   --> src/native/notebooks/snapshot.rs:413:18
    |
413 |       let retain = is_vault_root
    |  __________________^
414 | |         || (!has_album && has_area)
415 | |         || (!has_album && has_project)
416 | |         || has_album
417 | |         || (!has_album && has_notebook);
    | |_______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
413 -     let retain = is_vault_root
414 -         || (!has_album && has_area)
415 -         || (!has_album && has_project)
416 -         || has_album
417 -         || (!has_album && has_notebook);
413 +     let retain = !(!is_vault_root && !has_album && !has_area && !has_project && !has_notebook);
    |
413 -     let retain = is_vault_root
414 -         || (!has_album && has_area)
415 -         || (!has_album && has_project)
416 -         || has_album
417 -         || (!has_album && has_notebook);
413 +     let retain = is_vault_root || has_album || has_area || has_project || has_notebook;
    |

warning: this boolean expression can be simplified
   --> src/native/notebooks/snapshot.rs:413:18
    |
413 |       let retain = is_vault_root
    |  __________________^
414 | |         || (!has_album && has_area)
415 | |         || (!has_album && has_project)
416 | |         || has_album
    | |____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
413 -     let retain = is_vault_root
414 -         || (!has_album && has_area)
415 -         || (!has_album && has_project)
416 -         || has_album
413 +     let retain = !(!is_vault_root && !has_album && !has_area && !has_project)
    |
413 -     let retain = is_vault_root
414 -         || (!has_album && has_area)
415 -         || (!has_album && has_project)
416 -         || has_album
413 +     let retain = is_vault_root || has_album || has_area || has_project
    |

warning: manual `RangeInclusive::contains` implementation
   --> src/native/notify.rs:255:12
    |
255 |           && seconds >= 0.0
    |  ____________^
256 | |         && seconds <= MAX_SLEEP_SECONDS
    | |_______________________________________^ help: use: `(0.0..=MAX_SLEEP_SECONDS).contains(&seconds)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_range_contains

warning: unnecessary use of `get(&path).is_none()`
   --> src/native/periods/brief.rs:281:28
    |
281 |                 if buffers.get(&path).is_none() {
    |                    --------^^^^^^^^^^^^^^^^^^^^
    |                    |
    |                    help: replace it with: `!buffers.contains_key(&path)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check
    = note: `#[warn(clippy::unnecessary_get_then_check)]` on by default

warning: consider using `sort_by_key`
    --> src/native/periods/brief.rs:1171:5
     |
1171 |     scored_roots.sort_by(|left, right| right.0.cmp(&left.0));
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
     |
1171 -     scored_roots.sort_by(|left, right| right.0.cmp(&left.0));
1171 +     scored_roots.sort_by_key(|right| std::cmp::Reverse(right.0));
     |

warning: this `if` has identical blocks
   --> src/native/periods/draft.rs:571:54
    |
571 |       } else if matches!(subject, NoteSubject::Day(_)) {
    |  ______________________________________________________^
572 | |         "drafted".to_string()
573 | |     } else if draft.review.trim().is_empty() && !has_review_body {
    | |_____^
    |
note: same as this
   --> src/native/periods/draft.rs:573:66
    |
573 |       } else if draft.review.trim().is_empty() && !has_review_body {
    |  __________________________________________________________________^
574 | |         "drafted".to_string()
575 | |     } else if draft.review.trim().is_empty() {
    | |_____^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: the loop variable `index` is used to index `lines`
   --> src/native/periods/draft.rs:968:18
    |
968 |     for index in heading + 1..limit {
    |                  ^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
968 -     for index in heading + 1..limit {
968 +     for (index, <item>) in lines.iter().enumerate().take(limit).skip(heading + 1) {
    |

warning: consider using `sort_by_key`
   --> src/native/periods/list.rs:126:5
    |
126 |     rows.sort_by(|a, b| sort_key(b).cmp(&sort_key(a)));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
126 -     rows.sort_by(|a, b| sort_key(b).cmp(&sort_key(a)));
126 +     rows.sort_by_key(|b| std::cmp::Reverse(sort_key(b)));
    |

warning: the loop variable `j` is used to index `lines`
   --> src/native/periods/migrate_intentions.rs:916:26
    |
916 |                 for j in index + 1..lines.len() {
    |                          ^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
916 -                 for j in index + 1..lines.len() {
916 +                 for (j, <item>) in lines.iter().enumerate().skip(index + 1) {
    |

warning: the loop variable `k` is only used to index `skip`
   --> src/native/periods/migrate_intentions.rs:925:26
    |
925 |                 for k in index..limit {
    |                          ^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
925 -                 for k in index..limit {
925 +                 for <item> in skip.iter_mut().take(limit).skip(index) {
    |

warning: the loop variable `i` is used to index `lines`
   --> src/native/periods/migrate_intentions.rs:962:14
    |
962 |     for i in heading + 1..limit {
    |              ^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
962 -     for i in heading + 1..limit {
962 +     for (i, <item>) in lines.iter().enumerate().take(limit).skip(heading + 1) {
    |

warning: this `if` has identical blocks
   --> src/native/periods/migrate_intentions.rs:985:62
    |
985 |           if out.trim_end_matches('\n').ends_with("## Review") {
    |  ______________________________________________________________^
986 | |             out.push('\n');
987 | |         } else if !out.is_empty() {
    | |_________^
    |
note: same as this
   --> src/native/periods/migrate_intentions.rs:987:35
    |
987 |           } else if !out.is_empty() {
    |  ___________________________________^
988 | |             out.push('\n');
989 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this `if` has identical blocks
   --> src/native/periods/note.rs:420:57
    |
420 |               if !name.is_empty() && !name.contains("  ") {
    |  _________________________________________________________^
421 | |                 current = Some(name);
422 | |             } else if !name.is_empty() {
    | |_____________^
    |
note: same as this
   --> src/native/periods/note.rs:422:40
    |
422 |               } else if !name.is_empty() {
    |  ________________________________________^
423 | |                 current = Some(name);
424 | |             }
    | |_____________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/periods/report.rs:1366:6
     |
1366 | ) -> Result<(Vec<Value>, Vec<Value>, Vec<Value>), ShowError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/periods/report.rs:1357:1
     |
1357 | / fn build_parts(
1358 | |     vault: &Path,
1359 | |     id: PeriodId,
1360 | |     span: Span,
...    |
1365 | |     period_charts: &charts::Charts,
1366 | | ) -> Result<(Vec<Value>, Vec<Value>, Vec<Value>), ShowError> {
     | |____________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/plugins/sync.rs:187:1
    |
187 | / fn sync_one_plugin(
188 | |     options: &SyncOptions,
189 | |     id: &str,
190 | |     repo_plugin_dir: &Path,
...   |
196 | |     issues: &mut Vec<String>,
197 | | ) -> PluginSync {
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (17/7)
   --> src/native/plugins/sync.rs:291:1
    |
291 | / fn apply_plugin(
292 | |     options: &SyncOptions,
293 | |     id: &str,
294 | |     captured: &CapturedPlugin,
...   |
308 | |     issues: &mut Vec<String>,
309 | | ) -> PluginSync {
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: consider using `sort_by_key`
  --> src/native/pomodoro_homes/label.rs:21:5
   |
21 |     ranked.sort_by(|left, right| right.share.cmp(&left.share));
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
   |
21 -     ranked.sort_by(|left, right| right.share.cmp(&left.share));
21 +     ranked.sort_by_key(|right| std::cmp::Reverse(right.share));
   |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/pomodoro_homes/resolve.rs:587:25
    |
587 | /                         chain[nearest_home..end]
588 | |                             .iter()
589 | |                             .filter(|(_, facts)| {
590 | |                                 facts.kind == NoteKind::Project
591 | |                             })
592 | |                             .last()
    | |___________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
592 -                             .last()
592 +                             .next_back()
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/pomodoro_themes/cache.rs:292:6
    |
292 |   ) -> Option<(
    |  ______^
293 | |     BTreeMap<String, ThemeRecord>,
294 | |     BTreeMap<NaiveDate, BTreeSet<String>>,
295 | |     Vec<String>,
296 | | )> {
    | |__^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
   --> src/native/pomodoro_themes/hints.rs:250:1
    |
250 | / fn suggested_hue(
251 | |     moved: &ThemeRecord,
252 | |     current: Hue,
253 | |     window_days: &[(&NaiveDate, &BTreeSet<String>)],
...   |
258 | |     themes: Option<&crate::native::config::ThemesConfig>,
259 | | ) -> Option<Hue> {
    | |________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: manual implementation of `Option::map`
   --> src/native/pomodoro_themes/relocation_apply.rs:147:13
    |
147 | /             match rename_entry(day_contents, entry.line, &new_name) {
148 | |                 Some(updated) => Some((
149 | |                     updated,
150 | |                     TypeRelocation {
...   |
160 | |                 None => None,
161 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
help: try
    |
147 ~             rename_entry(day_contents, entry.line, &new_name).map(|updated| (
148 +                     updated,
149 +                     TypeRelocation {
150 +                         outcome: "rename_entry",
151 +                         from,
152 +                         to: new_name,
153 +                         source_before: line,
154 +                         dest_before: Some(line),
155 +                         dest_after: line,
156 +                         dest_created: false,
157 +                     },
158 +                 ))
    |

warning: manual implementation of `Option::map`
   --> src/native/pomodoro_themes/relocation_apply.rs:167:13
    |
167 | /             match rename_entry(day_contents, entry.line, &new_name) {
168 | |                 Some(updated) => Some((
169 | |                     updated,
170 | |                     TypeRelocation {
...   |
180 | |                 None => None,
181 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
help: try
    |
167 ~             rename_entry(day_contents, entry.line, &new_name).map(|updated| (
168 +                     updated,
169 +                     TypeRelocation {
170 +                         outcome: "rename_placeholder",
171 +                         from,
172 +                         to: new_name,
173 +                         source_before: line,
174 +                         dest_before: Some(line),
175 +                         dest_after: line,
176 +                         dest_created: false,
177 +                     },
178 +                 ))
    |

warning: manual implementation of `Option::map`
   --> src/native/pomodoro_themes/relocation_apply.rs:187:13
    |
187 | /             match rename_entry(day_contents, entry.line, &new_name) {
188 | |                 Some(updated) => Some((
189 | |                     updated,
190 | |                     TypeRelocation {
...   |
200 | |                 None => None,
201 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
help: try
    |
187 ~             rename_entry(day_contents, entry.line, &new_name).map(|updated| (
188 +                     updated,
189 +                     TypeRelocation {
190 +                         outcome: "append_component",
191 +                         from,
192 +                         to: new_name,
193 +                         source_before: line,
194 +                         dest_before: Some(line),
195 +                         dest_after: line,
196 +                         dest_created: false,
197 +                     },
198 +                 ))
    |

warning: manual implementation of `Option::map`
   --> src/native/pomodoro_themes/relocation_apply.rs:252:13
    |
252 | /             match create_below_and_move(
253 | |                 day_contents,
254 | |                 source_entry.line,
255 | |                 link.line_index,
...   |
271 | |                 None => None,
272 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
help: try
    |
252 ~             create_below_and_move(
253 +                 day_contents,
254 +                 source_entry.line,
255 +                 link.line_index,
256 +                 link.subtree_end,
257 +                 &name,
258 +             ).map(|updated| (
259 +                     updated,
260 +                     TypeRelocation {
261 +                         outcome: "create_below",
262 +                         from: from_name,
263 +                         to: name,
264 +                         source_before: source_index,
265 +                         dest_before: None,
266 +                         dest_after,
267 +                         dest_created: true,
268 +                     },
269 +                 ))
    |

warning: this boolean expression can be simplified
    --> src/native/pomodoro_themes/rename.rs:1161:12
     |
1161 |           && !type_accelerators
     |  ____________^
1162 | |             .accelerators
1163 | |             .get(new_key)
1164 | |             .is_some_and(|accelerator| accelerator.letter.is_some())
     | |____________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1161 ~         && type_accelerators
1162 +             .accelerators
1163 +             .get(new_key).is_none_or(|accelerator| accelerator.letter.is_none())
     |

warning: the `Err`-variant returned from this function is very large
   --> src/native/projects/gesture.rs:278:6
    |
278 | ) -> ResolveResult {
    |      ^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `(native::projects::gesture::Resolved, native::projects::gesture::Refusal)`, for example by boxing large elements or replacing it with `Box<(native::projects::gesture::Resolved, native::projects::gesture::Refusal)>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/projects/gesture.rs:517:35
    |
517 |     match plan_membership(&files, &[resolved.path.clone()], index) {
    |                                   ^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&resolved.path)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this boolean expression can be simplified
  --> src/native/projects/facts.rs:64:24
   |
64 |                       && !candidate
   |  ________________________^
65 | |                         .max_schedule_date
66 | |                         .is_some_and(|date| date > today)
   | |_________________________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
   |
64 ~                     && candidate
65 +                         .max_schedule_date.is_none_or(|date| date <= today)
   |

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/cli.rs:354:6
    |
354 | ) -> Result<(PathBuf, String), CliError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::props::cli::CliError`, for example by boxing large elements or replacing it with `Box<native::props::cli::CliError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/cli.rs:916:40
    |
916 | fn read_input(matches: &ArgMatches) -> Result<String, CliError> {
    |                                        ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::props::cli::CliError`, for example by boxing large elements or replacing it with `Box<native::props::cli::CliError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/expand.rs:19:6
   |
19 | ) -> Result<Vec<Op>, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/expand.rs:131:6
    |
131 | ) -> Result<Vec<Op>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/parent.rs:22:6
   |
22 | ) -> Result<&Context, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/parent.rs:43:6
   |
43 | ) -> Result<PathBuf, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/parent.rs:83:6
   |
83 | ) -> Result<String, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/parent.rs:218:6
    |
218 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/validate.rs:50:6
   |
50 | ) -> Result<(Value, Vec<PropsError>), PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/validate.rs:256:6
    |
256 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/validate.rs:294:6
    |
294 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/validate.rs:317:6
    |
317 | ) -> Result<Vec<PropsError>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is used to index `lines`
   --> src/native/props/document.rs:341:18
    |
341 |     for index in inner_start..inner_end.min(lines.len()) {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
341 -     for index in inner_start..inner_end.min(lines.len()) {
341 +     for (index, <item>) in lines.iter().enumerate().take(inner_end.min(lines.len())).skip(inner_start) {
    |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/props/document.rs:386:30
    |
386 |           let end_line_index = value_lines
    |  ______________________________^
387 | |             .iter()
388 | |             .enumerate()
389 | |             .filter(|(_, line)| !root_trivia(&line.text))
390 | |             .map(|(offset, _)| root.index + offset)
391 | |             .last()
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
391 -             .last()
391 +             .next_back()
    |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/props/document.rs:413:31
    |
413 |           let last_value_line = value_lines
    |  _______________________________^
414 | |             .iter()
415 | |             .enumerate()
416 | |             .filter(|(_, line)| !root_trivia(&line.text))
417 | |             .map(|(offset, _)| root.index + offset)
418 | |             .last()
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
418 -             .last()
418 +             .next_back()
    |

warning: this function has too many arguments (14/7)
   --> src/native/props/document.rs:791:1
    |
791 | / fn build_entry(
792 | |     key: String,
793 | |     semantic_key: YamlValue,
794 | |     line: usize,
...   |
805 | |     inline_comment_range: Option<Range<usize>>,
806 | | ) -> PropertyEntry {
    | |__________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/emit.rs:65:6
   |
65 | ) -> Result<TypedValue, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/emit.rs:107:6
    |
107 | ) -> Result<YamlValue, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/emit.rs:181:6
    |
181 | ) -> Result<YamlValue, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/emit.rs:680:6
    |
680 | ) -> Result<YamlValue, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/emit.rs:707:6
    |
707 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/plan.rs:48:6
   |
48 | ) -> Result<PlanOutcome, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:170:6
    |
170 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:251:6
    |
251 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/props/plan.rs:242:1
    |
242 | / fn apply_set(
243 | |     contents: &str,
244 | |     document: &PropsDocument,
245 | |     context: &InspectContext,
...   |
250 | |     index: usize,
251 | | ) -> Result<(String, Vec<Op>), PropsError> {
    | |__________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:321:6
    |
321 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:464:6
    |
464 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/props/plan.rs:455:1
    |
455 | / fn apply_set_yaml(
456 | |     contents: &str,
457 | |     document: &PropsDocument,
458 | |     context: &InspectContext,
...   |
463 | |     canonical_block: bool,
464 | | ) -> Result<(String, Vec<Op>), PropsError> {
    | |__________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:518:6
    |
518 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:537:6
    |
537 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:589:6
    |
589 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:616:6
    |
616 | ) -> Result<(String, Vec<Op>), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/props/plan.rs:606:1
    |
606 | / fn apply_restore(
607 | |     contents: &str,
608 | |     document: &PropsDocument,
609 | |     context: &InspectContext,
...   |
615 | |     index: usize,
616 | | ) -> Result<(String, Vec<Op>), PropsError> {
    | |__________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:860:6
    |
860 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:883:6
    |
883 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/plan.rs:901:6
    |
901 | ) -> Result<usize, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1133:56
     |
1133 | fn validate_raw(raw: &str, key: &str, index: usize) -> Result<(), PropsError> {
     |                                                        ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1186:57
     |
1186 | fn validate_framing(framing: &Framing, index: usize) -> Result<(), PropsError> {
     |                                                         ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1224:6
     |
1224 | ) -> Result<String, PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1292:6
     |
1292 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1324:6
     |
1324 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1392:6
     |
1392 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1523:6
     |
1523 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1568:6
     |
1568 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1584:6
     |
1584 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1755:6
     |
1755 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1780:6
     |
1780 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1833:6
     |
1833 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1855:6
     |
1855 | ) -> Result<(), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1875:45
     |
1875 | fn validate_key(key: &str, index: usize) -> Result<(), PropsError> {
     |                                             ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1904:6
     |
1904 | ) -> Result<(usize, &'a PropertyEntry), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:1924:6
     |
1924 | ) -> Result<(usize, &'a PropertyEntry), PropsError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:238:45
    |
238 | pub(crate) fn parse_envelope(text: &str) -> Result<Envelope, PropsError> {
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:321:47
    |
321 | fn parse_op(raw: &JsonValue, index: usize) -> Result<Op, PropsError> {
    |                                               ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:361:6
    |
361 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:392:6
    |
392 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:415:6
    |
415 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:425:6
    |
425 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:435:6
    |
435 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:445:6
    |
445 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:464:6
    |
464 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:504:6
    |
504 | ) -> Result<Option<BodyRestore>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:552:6
    |
552 | ) -> Result<Option<Framing>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:596:6
    |
596 | ) -> Result<Option<PropertyKind>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:617:6
    |
617 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:625:6
    |
625 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:653:6
    |
653 | ) -> Result<Option<Position>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:673:6
    |
673 | ) -> Result<Position, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:687:6
    |
687 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:709:6
    |
709 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/records/area.rs:66:10
   |
66 |     ) -> Result<(), RecordDiagnostic> {
   |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
   |
   = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/area.rs:121:6
    |
121 | ) -> Result<(), RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/area.rs:207:6
    |
207 | ) -> Result<(), RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this loop could be written as a `while let` loop
   --> src/native/records/choice_outline.rs:147:17
    |
147 | /                 loop {
148 | |                     let Some(node) = by_key.get(cursor) else {
149 | |                         break;
150 | |                     };
...   |
201 | |                 }
    | |_________________^ help: try: `while let Some(node) = by_key.get(cursor) { .. }`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#while_let_loop

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/cli.rs:811:45
    |
811 |         write_staged_files_guarded(&staged, || deps.validate(&vault))
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/cli.rs:1115:45
     |
1115 |         write_staged_files_guarded(&staged, || deps.validate(&vault))
     |                                             ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/cli.rs:1540:45
     |
1540 |         write_staged_files_guarded(&staged, || deps.validate(vault))
     |                                             ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/cli.rs:1648:6
     |
1648 | ) -> Result<String, EnvelopeError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::records::cli::EnvelopeError`, for example by boxing large elements or replacing it with `Box<native::records::cli::EnvelopeError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/cli.rs:1819:6
     |
1819 | ) -> Result<String, EnvelopeError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::records::cli::EnvelopeError`, for example by boxing large elements or replacing it with `Box<native::records::cli::EnvelopeError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (10/7)
    --> src/native/records/cli.rs:2497:1
     |
2497 | / fn print_update_dry_run(
2498 | |     _config: &RecordsConfig,
2499 | |     plan: &super::plan::RecordUpdatePlan,
2500 | |     markdown: &str,
...    |
2507 | |     signed: bool,
2508 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/records/cli.rs:2577:1
     |
2577 | / pub(super) fn print_update_success(
2578 | |     config: &RecordsConfig,
2579 | |     plan: &super::plan::RecordUpdatePlan,
2580 | |     notes: &[RecordNoteInput],
...    |
2587 | |     signed: bool,
2588 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/records/cli.rs:3004:1
     |
3004 | / fn print_new_dry_run(
3005 | |     plan: &super::plan::RecordCreatePlan,
3006 | |     markdown: &str,
3007 | |     kind: Option<&ResolvedRecordKind>,
...    |
3012 | |     signed: bool,
3013 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `to_string` applied to a type that implements `Display` in `print!` args
    --> src/native/records/cli.rs:3148:64
     |
3148 |               .header(&format!("a/{path}"), &format!("b/{path}"))
     |  ________________________________________________________________^
3149 | |             .to_string()
     | |________________________^ help: remove this
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: this function has too many arguments (8/7)
    --> src/native/records/cli.rs:3153:1
     |
3153 | / fn print_new_success(
3154 | |     payload: &Value,
3155 | |     plan: &super::plan::RecordCreatePlan,
3156 | |     kind: &ResolvedRecordKind,
...    |
3161 | |     signed: bool,
3162 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: large size difference between variants
    --> src/native/records/cli.rs:3619:1
     |
3619 | / enum Collection {
3620 | |     Usable(ResolvedRecordKind),
     | |     -------------------------- the second-largest variant contains at least 344 bytes
3621 | |     InvalidAlbum(AlbumEntry),
     | |     ------------------------ the largest variant contains at least 1456 bytes
3622 | | }
     | |_^ the entire enum is at least 1456 bytes
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
     |
3621 -     InvalidAlbum(AlbumEntry),
3621 +     InvalidAlbum(Box<AlbumEntry>),
     |

warning: large size difference between variants
   --> src/native/records/context.rs:121:1
    |
121 | /   pub(crate) enum RecordKindResolution {
122 | | /     Valid {
123 | | |         kind: ResolvedRecordKind,
124 | | |         warnings: Vec<AlbumFinding>,
125 | | |         health: DiscoveryHealth,
126 | | |     },
    | | |_____- the largest variant contains at least 392 bytes
127 | | /     Invalid {
128 | | |         paths: Vec<String>,
129 | | |         findings: Vec<AlbumFinding>,
130 | | |         health: DiscoveryHealth,
131 | | |     },
    | | |_____- the second-largest variant contains at least 72 bytes
...   |
137 | |       },
138 | |   }
    | |___^ the entire enum is at least 392 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
123 -         kind: ResolvedRecordKind,
123 +         kind: Box<ResolvedRecordKind>,
    |

warning: stripping a suffix manually
  --> src/native/records/notes_section.rs:25:18
   |
25 |                 (raw[..raw.len() - 2].to_owned(), "\r\n".to_owned())
   |                  ^^^^^^^^^^^^^^^^^^^^
   |
note: the suffix was tested here
  --> src/native/records/notes_section.rs:24:37
   |
24 |             let (content, ending) = if raw.ends_with("\r\n") {
   |                                     ^^^^^^^^^^^^^^^^^^^^^^^^^
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_suffix` method
   |
24 ~             let (content, ending) = if let Some(<stripped>) = raw.strip_suffix("\r\n") {
25 ~                 (<stripped>.to_owned(), "\r\n".to_owned())
   |

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/plan.rs:557:6
    |
557 | ) -> Result<FieldInputState, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: stripping a suffix manually
   --> src/native/records/render.rs:409:18
    |
409 |                 (raw[..raw.len() - 2].to_owned(), "\r\n".to_owned())
    |                  ^^^^^^^^^^^^^^^^^^^^
    |
note: the suffix was tested here
   --> src/native/records/render.rs:408:37
    |
408 |             let (content, ending) = if raw.ends_with("\r\n") {
    |                                     ^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_suffix` method
    |
408 ~             let (content, ending) = if let Some(<stripped>) = raw.strip_suffix("\r\n") {
409 ~                 (<stripped>.to_owned(), "\r\n".to_owned())
    |

warning: the variable `offset` is used as a loop counter
    --> src/native/records/render.rs:1566:9
     |
1566 |         for line in block {
     |         ^^^^^^^^^^^^^^^^^ help: consider using: `for (offset, line) in block.into_iter().enumerate()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#explicit_counter_loop

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1020:6
     |
1020 | ) -> Result<ValidatedFieldInput, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1042:6
     |
1042 | ) -> Result<RecordValue, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1063:14
     |
1063 |         .map(|member| validate_scalar(field, member, today))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1072:6
     |
1072 | ) -> Result<RecordValue, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1112:14
     |
1112 |         .map(|member| validate_scalar(field, member, today))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1400:18
     |
1400 |       let result = (|| {
     |  __________________^
1401 | |         reject_unknown_keys(mapping, ALBUM_RECORD_KEYS, &source, "record")?;
1402 | |
1403 | |         let noun = mapping_get(mapping, "noun")
...    |
1495 | |         ))
1496 | |     })();
     | |______^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1522:6
     |
1522 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1605:6
     |
1605 | ) -> Result<ParsedField, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1697:6
     |
1697 | ) -> Result<(FieldKind, Vec<RawChoiceRules>), RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1856:6
     |
1856 | ) -> Result<Vec<RecordDiagnostic>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2228:6
     |
2228 | ) -> Result<usize, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2251:6
     |
2251 | ) -> Result<RecordValue, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:2283:18
     |
2283 |             .map(|item| parse_rule_set_scalar(item, target, source))
     |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2303:6
     |
2303 | ) -> Result<RecordScalar, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: redundant guard
    --> src/native/records/schema.rs:2381:45
     |
2381 |             RecordScalar::Number(number) if number == 0.0 => {
     |                                             ^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_guards
help: try
     |
2381 -             RecordScalar::Number(number) if number == 0.0 => {
2381 +             RecordScalar::Number(0.0) => {
     |

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2393:6
     |
2393 | ) -> Result<(), RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2426:10
     |
2426 |     ) -> Result<(), RecordDiagnostic> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2471:6
     |
2471 | ) -> Result<RecordValue, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:2484:18
     |
2484 |             .map(|item| default_scalar(item, field, source))
     |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2501:6
     |
2501 | ) -> Result<RecordScalar, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2555:6
     |
2555 | ) -> Result<RecordScalar, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2692:6
     |
2692 | ) -> Result<f64, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2842:6
     |
2842 | ) -> Result<Vec<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:2857:14
     |
2857 |           .map(|pattern| {
     |  ______________^
2858 | |             pattern
2859 | |                 .as_str()
2860 | |                 .filter(|pattern| !pattern.is_empty())
...    |
2867 | |                 })
2868 | |         })
     | |_________^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2879:6
     |
2879 | ) -> Result<&'a Mapping, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2900:6
     |
2900 | ) -> Result<String, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2940:6
     |
2940 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2975:6
     |
2975 | ) -> Result<bool, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2995:6
     |
2995 | ) -> Result<(), RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:3037:6
     |
3037 | ) -> Result<bool, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:3048:6
     |
3048 | ) -> Result<Option<bool>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:3064:6
     |
3064 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:3090:6
     |
3090 | ) -> Result<Option<f64>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: consider using `sort`
    --> src/native/records/schema.rs:3117:5
     |
3117 |     candidates.sort_by(|left, right| left.cmp(right));
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
     |
3117 -     candidates.sort_by(|left, right| left.cmp(right));
3117 +     candidates.sort();
     |

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:220:52
    |
220 |     fn run(&mut self, envelope: &BatchEnvelope) -> Result<(), Refusal> {
    |                                                    ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:239:56
    |
239 |     fn resolve(&mut self, envelope: &BatchEnvelope) -> Result<(), Refusal> {
    |                                                        ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:318:10
    |
318 |     ) -> Result<usize, Refusal> {
    |          ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:331:10
    |
331 |     ) -> Result<usize, Refusal> {
    |          ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:344:41
    |
344 |     fn target(&mut self, stem: &str) -> Result<ResolvedUpdateTarget, Refusal> {
    |                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:372:53
    |
372 |     fn read(&self, target: ResolvedUpdateTarget) -> Result<Note, Refusal> {
    |                                                     ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:407:35
    |
407 |     fn refuse_stale(&mut self) -> Result<(), Refusal> {
    |                                   ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:462:46
    |
462 |     fn plan_note(&mut self, index: usize) -> Result<(), Refusal> {
    |                                              ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:512:10
    |
512 |     ) -> Result<(), Refusal> {
    |          ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:601:40
    |
601 |     fn refuse_stranded_beats(&self) -> Result<(), Refusal> {
    |                                        ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:695:33
    |
695 |     fn plan_album(&mut self) -> Result<(), Refusal> {
    |                                 ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/update_batch.rs:733:25
    |
733 |     fn commit(&self) -> Result<(), Refusal> {
    |                         ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::records::update_batch::Refusal`, for example by boxing large elements or replacing it with `Box<native::records::update_batch::Refusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/update_batch.rs:759:45
    |
759 |         write_staged_files_guarded(&staged, || deps.validate(self.vault))
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/ref_jobs/worker.rs:456:5
    |
456 | /     fn record_done(
457 | |         &self,
458 | |         job: &JobFile,
459 | |         outcome: DoneOutcome,
...   |
464 | |         fallback_target: Option<String>,
465 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/ref_library/code.rs:236:1
    |
236 | / fn render_human(
237 | |     title: &str,
238 | |     path: &str,
239 | |     total_bytes: usize,
...   |
244 | |     hint_number: Option<u32>,
245 | | ) -> String {
    | |___________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `unwrap` on `page` after checking its variant with `is_some`
   --> src/native/ref_library/code.rs:587:47
    |
586 |     if blocks.is_empty() && page.is_some() {
    |                             -------------- the check is happening here
587 |         println!("no code blocks on page {}", page.unwrap());
    |                                               ^^^^^^^^^^^^^
    |
    = help: try using `if let` or `match`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_unwrap

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/ref_library/facts.rs:77:6
   |
77 |   ) -> Result<
   |  ______^
78 | |     (BTreeMap<String, RefNoteFact>, Vec<(PathBuf, io::Error)>),
79 | |     LibraryError,
80 | | > {
   | |_^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/ref_library/today.rs:352:6
    |
352 | ) -> Result<ResolvedReadingTask, TaskRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 184 bytes
    |
    = help: try reducing the size of `native::ref_library::today::TaskRefusal`, for example by boxing large elements or replacing it with `Box<native::ref_library::today::TaskRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/ref_library/today.rs:937:1
    |
937 | / fn fail(
938 | |     format: Format,
939 | |     dry_run: bool,
940 | |     code: &str,
...   |
945 | |     listing: &TodayListing,
946 | | ) -> i32 {
    | |________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `format!` in `format!` args
    --> src/native/ref_library/migrate_tasks/plan.rs:1000:20
     |
1000 |               return format!(
     |  ____________________^
1001 | |                 "{}{}",
1002 | |                 &line[..caret + 1],
1003 | |                 format!("{new_id}{}", &line[trimmed_end..])
1004 | |             );
     | |_____________^
     |
     = help: combine the `format!(..)` arguments with the outer `format!(..)` call
     = help: or consider changing `format!` to `format_args!`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: doc list item without indentation
    --> src/native/ref_library/mod.rs:1202:5
     |
1202 | /// Notes without a recorded id stay id-less and earn no diagnostic.
     |     ^
     |
     = help: if this is supposed to be its own paragraph, add a blank line
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#doc_lazy_continuation
     = note: `#[warn(clippy::doc_lazy_continuation)]` on by default
help: indent this line
     |
1202 | ///   Notes without a recorded id stay id-less and earn no diagnostic.
     |     ++

warning: this method chain can be written more clearly with `if .. else ..`
   --> src/native/ref_residence.rs:334:19
    |
334 |           let bom = ref_note_contents
    |  ___________________^
335 | |             .starts_with('\u{feff}')
336 | |             .then_some("\u{feff}")
337 | |             .unwrap_or_default();
    | |________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#obfuscated_if_else
    = note: `#[warn(clippy::obfuscated_if_else)]` on by default
help: try
    |
334 ~         let bom = if ref_note_contents
335 ~             .starts_with('\u{feff}') { "\u{feff}" } else { Default::default() };
    |

warning: this method chain can be written more clearly with `if .. else ..`
   --> src/native/ref_residence.rs:404:19
    |
404 |           let bom = contents
    |  ___________________^
405 | |             .starts_with('\u{feff}')
406 | |             .then_some("\u{feff}")
407 | |             .unwrap_or_default();
    | |________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#obfuscated_if_else
help: try
    |
404 ~         let bom = if contents
405 ~             .starts_with('\u{feff}') { "\u{feff}" } else { Default::default() };
    |

warning: the loop variable `index` is used to index `lines`
  --> src/native/ref_tasks/embed.rs:76:22
   |
76 |         for index in start..end.min(lines.len()) {
   |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
   |
76 -         for index in start..end.min(lines.len()) {
76 +         for (index, <item>) in lines.iter().enumerate().take(end.min(lines.len())).skip(start) {
   |

warning: the loop variable `index` is used to index `lines`
   --> src/native/ref_tasks/embed.rs:118:18
    |
118 |     for index in start..end.min(lines.len()) {
    |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
118 -     for index in start..end.min(lines.len()) {
118 +     for (index, <item>) in lines.iter().enumerate().take(end.min(lines.len())).skip(start) {
    |

warning: the variable `count` is used as a loop counter
   --> src/native/ref_tasks/line.rs:130:5
    |
130 |     for (byte, ch) in collapsed.char_indices() {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using: `for (count, (byte, ch)) in collapsed.char_indices().enumerate()`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#explicit_counter_loop

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/ref_tasks/walk.rs:330:6
    |
330 |   ) -> (
    |  ______^
331 | |     BTreeMap<String, Vec<LocatedRefTask>>,
332 | |     BTreeMap<String, Vec<RefFollowUp>>,
333 | |     Vec<OrphanRefTask>,
334 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: doc list item without indentation
   --> src/native/relation_labels/scan.rs:370:5
    |
370 | /// Every I/O failure is ignored: the sweep never fails a scan.
    |     ^
    |
    = help: if this is supposed to be its own paragraph, add a blank line
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#doc_lazy_continuation
help: indent this line
    |
370 | ///   Every I/O failure is ignored: the sweep never fails a scan.
    |     ++

warning: `format!` in `format!` args
   --> src/native/relation_labels/cli.rs:623:22
    |
623 |       let mut counts = format!(
    |  ______________________^
624 | |         "{} {} {} {} {} {}",
625 | |         report.counts.labels,
626 | |         label_word(report.counts.labels),
...   |
630 | |         format!("{} hidden", report.counts.hidden,),
631 | |     );
    | |_____^
    |
    = help: combine the `format!(..)` arguments with the outer `format!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: consider using `sort_by_key`
   --> src/native/relation_labels/rename.rs:864:5
    |
864 |     ordered.sort_by(|left, right| right.0.start.cmp(&left.0.start));
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
864 -     ordered.sort_by(|left, right| right.0.start.cmp(&left.0.start));
864 +     ordered.sort_by_key(|right| std::cmp::Reverse(right.0.start));
    |

warning: this boolean expression can be simplified
    --> src/native/snooze/cli.rs:1056:8
     |
1056 |     Ok(!writer.as_ref().is_some_and(|writer| writer != &host))
     |        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `writer.as_ref().is_none_or(|writer| writer == &host)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (9/7)
    --> src/native/snooze/cli.rs:1222:1
     |
1222 | / fn task_fact(
1223 | |     root: &Path,
1224 | |     contents: &str,
1225 | |     path: &Path,
...    |
1231 | |     config: &PlanConfig,
1232 | | ) -> ResolvedTask {
     | |_________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/snooze/cli.rs:1417:1
     |
1417 | / fn wake_report(
1418 | |     status: &str,
1419 | |     day: &Day,
1420 | |     now: &ClockNow,
...    |
1425 | |     off_clock: &BTreeMap<TaskIdentity, bool>,
1426 | | ) -> Value {
     | |__________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `filter(..).next_back()` on an `DoubleEndedIterator`. This is more succinctly expressed by calling `.rfind(..)` instead
    --> src/native/snooze/plan.rs:1036:25
     |
1036 |       if let Some(last) = section
     |  _________________________^
1037 | |         .rows
1038 | |         .iter()
1039 | |         .filter(|row| row.kind == SnoozeRowKind::Active)
1040 | |         .next_back()
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#filter_next
     = note: `#[warn(clippy::filter_next)]` on by default
help: try
     |
1036 ~     if let Some(last) = section
1037 +         .rows
1038 +         .iter().rfind(|row| row.kind == SnoozeRowKind::Active)
     |

warning: the loop variable `index` is used to index `line_text`
   --> src/native/snooze/read.rs:273:22
    |
273 |         for index in range.start.saturating_add(1)..range.end {
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
273 -         for index in range.start.saturating_add(1)..range.end {
273 +         for (index, <item>) in line_text.iter().enumerate().take(range.end).skip(range.start.saturating_add(1)) {
    |

warning: the `Err`-variant returned from this closure is very large
   --> src/native/snooze/shell.rs:133:56
    |
133 |       match capture::write_staged_files_guarded(&staged, || {
    |  ________________________________________________________^
134 | |         run_validation_hook();
135 | |         let current = InputSnapshot::read(root).map_err(|error| {
136 | |             capture::read_failed(format!(
...   |
145 | |         Ok(())
146 | |     }) {
    | |_____^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: methods called `as_*` usually take `self` by reference or `self` by mutable reference
  --> src/native/snooze/when.rs:65:26
   |
65 |     pub(crate) fn as_str(self) -> &'static str {
   |                          ^^^^
   |
   = help: consider choosing a less ambiguous name
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#wrong_self_convention

warning: this function has too many arguments (8/7)
   --> src/native/stats/homes.rs:111:5
    |
111 | /     pub(crate) fn finish(
112 | |         &self,
113 | |         index: &StatsIndex,
114 | |         start: NaiveDate,
...   |
124 | |         Vec<SessionFact>,
125 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/stats/span.rs:389:1
    |
389 | / fn daily(
390 | |     date: NaiveDate,
391 | |     value: Option<i64>,
392 | |     num: Option<i64>,
...   |
397 | |     parts: BTreeMap<String, BTreeMap<String, i64>>,
398 | | ) -> DailyValue {
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/stats/typical.rs:191:1
    |
191 | / pub(crate) fn period_typical_detail(
192 | |     kind: &str,
193 | |     display: Option<&str>,
194 | |     window: &str,
...   |
200 | |     in_progress: bool,
201 | | ) -> String {
    | |___________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: match expression looks like `matches!` macro
  --> src/native/style.rs:20:5
   |
20 | /     match bob_env::var_os("CLICOLOR_FORCE") {
21 | |         Some(value) if !value.is_empty() && value != "0" => true,
22 | |         _ => false,
23 | |     }
   | |_____^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_like_matches_macro
help: use `matches!` directly
   |
20 -     match bob_env::var_os("CLICOLOR_FORCE") {
21 -         Some(value) if !value.is_empty() && value != "0" => true,
22 -         _ => false,
23 -     }
20 +     matches!(bob_env::var_os("CLICOLOR_FORCE"), Some(value) if !value.is_empty() && value != "0")
   |

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/tick/catalog.rs:39:15
   |
39 |     pub gate: fn(&StepContext<'_>) -> Option<(GateInfo, Option<GateResult>)>,
   |               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/tick/catalog.rs:113:11
    |
113 |     gate: fn(&StepContext<'_>) -> Option<(GateInfo, Option<GateResult>)>,
    |           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
   --> src/native/tick/catalog.rs:106:1
    |
106 | / const fn step_with(
107 | |     name: &'static str,
108 | |     intake: bool,
109 | |     follows_intake: bool,
...   |
114 | |     adapter: fn(&RawRunOutput, &str) -> Adapted,
115 | | ) -> StepSpec {
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/tick/run.rs:633:25
    |
633 |           if !consecutive {
    |  _________________________^
634 | |             entry.waiting_since = row.started_at.or(Some(finished));
635 | |         } else if entry.waiting_since.is_none() {
    | |_________^
    |
note: same as this
   --> src/native/tick/run.rs:635:49
    |
635 |           } else if entry.waiting_since.is_none() {
    |  _________________________________________________^
636 | |             entry.waiting_since = row.started_at.or(Some(finished));
637 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (8/7)
  --> src/native/tick/schedule.rs:20:1
   |
20 | / pub(super) fn decide(
21 | |     cadence: Cadence,
22 | |     state: &StepState,
23 | |     now: DateTime<Utc>,
...  |
28 | |     boundary_due: bool,
29 | | ) -> Selection {
   | |______________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: consider using `sort_by_key`
   --> src/native/task_cancel/prune.rs:247:9
    |
247 |         edits.sort_by(|left, right| right.0.cmp(&left.0));
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
247 -         edits.sort_by(|left, right| right.0.cmp(&left.0));
247 +         edits.sort_by_key(|right| std::cmp::Reverse(right.0));
    |

warning: this lifetime isn't used in the function definition
   --> src/native/task_cancel/prune.rs:331:22
    |
331 | fn is_dedicated_line<'a>(
    |                      ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#extra_unused_lifetimes
    = note: `#[warn(clippy::extra_unused_lifetimes)]` on by default

warning: this boolean expression can be simplified
   --> src/native/task_complete/keep_moving.rs:604:9
    |
604 |         !task.scheduled.is_some_and(|date| date > today)
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `task.scheduled.is_none_or(|date| date <= today)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this boolean expression can be simplified
   --> src/native/task_complete/offer_close.rs:565:8
    |
565 |     if !ordinal.is_some_and(|ordinal| ordinal > 0)
    |        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `ordinal.is_none_or(|ordinal| ordinal <= 0)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (9/7)
   --> src/native/task_complete/project_pull_in.rs:934:1
    |
934 | / fn emit_keep_moving_recover(
935 | |     plan: &mut SuccessorPlan,
936 | |     completed: &[CompletedTask],
937 | |     day_task_lines: &BTreeMap<String, usize>,
...   |
943 | |     reason: &'static str,
944 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/task_complete/relation_successors/classify.rs:529:1
    |
529 | / fn resolve_edge<R: TargetNoteReader>(
530 | |     source_path: &Path,
531 | |     source: &TaskLine,
532 | |     entry: &RelationEntry,
...   |
537 | |     reader: &mut R,
538 | | ) -> Option<ResolvedEdge> {
    | |_________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/task_complete/relation_successors/classify.rs:623:1
    |
623 | / fn classify_source<R: TargetNoteReader>(
624 | |     input: &RelationClassifyInput<'_>,
625 | |     source: &SourceHit,
626 | |     triggering: &[TriggeringEvent],
...   |
631 | |     baseline: Option<&DayView>,
632 | | ) -> SourceClass {
    | |________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/task_complete/successors.rs:922:1
    |
922 | / fn effective_relation_state_map(
923 | |     verdicts: &[DependentVerdict],
924 | |     files: &[FileScan],
925 | |     states: &BTreeMap<
...   |
934 | |     source_paths: &BTreeSet<&Path>,
935 | | ) -> BTreeMap<String, SourceRecovery> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/task_complete/successors.rs:1192:1
     |
1192 | / fn relation_offer_placement(
1193 | |     group: &RelationOfferGroup,
1194 | |     completed: &[CompletedTask],
1195 | |     baseline_day: &DayView,
...    |
1200 | |     implicit: Option<&ImplicitDest>,
1201 | | ) -> Option<RelationOfferPlacement> {
     | |___________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/task_complete/successors.rs:2538:1
     |
2538 | / fn attach_offer(
2539 | |     verdict: &mut DependentVerdict,
2540 | |     files: &[FileScan],
2541 | |     day: &DayView,
...    |
2546 | |     project: Option<PathBuf>,
2547 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (12/7)
    --> src/native/task_complete/successors.rs:2639:1
     |
2639 | / fn apply_project_member_classes(
2640 | |     verdicts: &mut Vec<DependentVerdict>,
2641 | |     folds: &mut Vec<ProjectFold>,
2642 | |     members: Vec<super::project_close::ProjectResidentClass>,
...    |
2651 | |     _note_settings: &NoteTaskSettings,
2652 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (14/7)
    --> src/native/task_complete/successors.rs:3351:1
     |
3351 | / fn apply_verdicts(
3352 | |     input: SuccessorInput,
3353 | |     reservations: &mut BlockIdReservations<'_>,
3354 | |     files: Vec<FileScan>,
...    |
3365 | |     relation_target_reads: usize,
3366 | | ) -> Result<SuccessorPlan, String> {
     | |__________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_merge/payload.rs:756:6
    |
756 | ) -> Result<(Vec<LineRange>, Vec<(String, String)>, usize), MergeError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: writing `&PathBuf` instead of `&Path` involves a new object where a slice will do
   --> src/native/task_merge/types.rs:188:41
    |
188 | pub(crate) fn format_merge_origin(path: &PathBuf, block_id: &str) -> String {
    |                                         ^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
188 - pub(crate) fn format_merge_origin(path: &PathBuf, block_id: &str) -> String {
188 + pub(crate) fn format_merge_origin(path: &Path, block_id: &str) -> String {
    |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/task_move/command.rs:1172:6
     |
1172 | ) -> Result<(Option<(PathBuf, String)>, Vec<RelocatedInfo>), String> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/task_move/plan.rs:371:22
    |
371 |           let parent = tasks
    |  ______________________^
372 | |             .iter()
373 | |             .filter(|candidate| {
374 | |                 candidate.line_index < task.line_index
...   |
377 | |             })
378 | |             .last();
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
378 -             .last();
378 +             .next_back();
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_move/transplant.rs:126:6
    |
126 |   ) -> Result<
    |  ______^
127 | |     (Vec<String>, Vec<RenameRecord>, BTreeMap<String, String>),
128 | |     RenameError,
129 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the following explicit lifetimes could be elided: 'a
    --> src/native/task_recur/spawn.rs:1540:14
     |
1540 | fn raw_lines<'a>(
     |              ^^
1541 |     contents: &'a str,
     |                ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
     |
1540 ~ fn raw_lines(
1541 ~     contents: &str,
     |

warning: this `if` has identical blocks
    --> src/native/task_recur/spawn.rs:1569:35
     |
1569 |       } else if raw.ends_with('\n') {
     |  ___________________________________^
1570 | |         "\n"
1571 | |     } else {
     | |_____^
     |
note: same as this
    --> src/native/task_recur/spawn.rs:1571:12
     |
1571 |       } else {
     |  ____________^
1572 | |         "\n"
1573 | |     }
     | |_____^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_relate.rs:165:6
    |
165 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
   ::: src/native/capture/relation_gesture.rs:75:5
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this boolean expression can be simplified
   --> src/native/task_settle.rs:218:12
    |
218 |           if !metadata
    |  ____________^
219 | |             .scheduled
220 | |             .is_some_and(|scheduled| scheduled > today)
    | |_______________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
218 ~         if metadata
219 +             .scheduled.is_none_or(|scheduled| scheduled <= today)
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_split/plan.rs:327:28
    |
327 |     let mut planned_moves: Vec<Option<(usize, Vec<(usize, usize)>)>> =
    |                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the loop variable `row` is only used to index `transformed_source`
   --> src/native/task_split/plan.rs:372:20
    |
372 |         for row in candidate.line + 1..=candidate.end {
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
372 -         for row in candidate.line + 1..=candidate.end {
372 +         for <item> in transformed_source.iter_mut().take(candidate.end + 1).skip(candidate.line + 1) {
    |

warning: this `if` has identical blocks
    --> src/native/task_split/plan.rs:1423:55
     |
1423 |               if snapshot.notes.contains_key(&with_ext) {
     |  _______________________________________________________^
1424 | |                 Ok(with_ext)
1425 | |             } else {
     | |_____________^
     |
note: same as this
    --> src/native/task_split/plan.rs:1425:20
     |
1425 |               } else {
     |  ____________________^
1426 | |                 Ok(with_ext)
1427 | |             }
     | |_____________^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (8/7)
   --> src/native/task_status_groups/emit.rs:105:1
    |
105 | / pub(super) fn emit_grouped_body(
106 | |     node: &HeadingNode,
107 | |     contents: &str,
108 | |     classified: &ClassifiedChildren<'_>,
...   |
113 | |     heading_has_line_ending: bool,
114 | | ) -> String {
    | |___________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/blocks.rs:52:6
   |
52 | ) -> Result<BlocksOutcome, SyncError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/blocks.rs:91:26
   |
91 |     fn run(&mut self) -> Result<(), SyncError> {
   |                          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/blocks.rs:197:10
    |
197 |     ) -> Result<(), SyncError> {
    |          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/blocks.rs:236:10
    |
236 |     ) -> Result<(), SyncError> {
    |          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/compose.rs:306:6
    |
306 | ) -> Result<(WritePlan, ApplySession), SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/compose.rs:441:6
    |
441 | ) -> Result<InputSnapshot, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/reconcile.rs:63:6
   |
63 | ) -> Result<ReconcileOutcome, SyncError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/references.rs:10:6
   |
10 | ) -> Result<ArchiveReferenceCatalog, SyncError>
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/relations.rs:70:6
   |
70 | ) -> Result<Vec<FileScan>, SyncError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:110:6
    |
110 | ) -> Result<Option<FileScan>, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:196:6
    |
196 | ) -> Result<RelationsOutcome, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:305:26
    |
305 |     fn run(&mut self) -> Result<(), SyncError> {
    |                          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:805:10
    |
805 |     ) -> Result<(), SyncError> {
    |          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:826:10
    |
826 |     ) -> Result<(), SyncError> {
    |          ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/retry.rs:285:6
    |
285 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/retry.rs:586:6
    |
586 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/task_status_hooks/retry.rs:592:9
    |
592 |         || plan_pending(request),
    |         ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/task_status_hooks/retry.rs:593:9
    |
593 | /         |pending, budget, timings| {
594 | |             apply_pending_live(request, pending, env, budget, timings)
595 | |         },
    | |_________^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/settings.rs:167:6
    |
167 | ) -> Result<(), SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/task_status_hooks/snapshot_inputs.rs:87:35
   |
87 | pub(crate) fn capture_config() -> Result<CapturedConfig, super::SyncError> {
   |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/snapshot_inputs.rs:188:6
    |
188 | ) -> Result<CapturedJournals, super::SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/snapshot_inputs.rs:363:10
    |
363 |     ) -> Result<Self, super::SyncError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/task_status_hooks/structure.rs:212:1
    |
212 | / pub(crate) fn plan_structural_changes_with_override(
213 | |     lines: &[&str],
214 | |     model: &PomodoroModel,
215 | |     resolved: &BTreeMap<RawReference, ResolvedReference>,
...   |
221 | |     took_override: Option<&TookRetirementOverride>,
222 | | ) -> StructuralPlan {
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/task_status_hooks/structure.rs:252:38
    |
252 |                   if !bullet.dedicated {
    |  ______________________________________^
253 | |                     valid = Some("non_dedicated_source".to_string());
254 | |                 } else if bullet.links.len() != 1 {
    | |_________________^
    |
note: same as this
   --> src/native/task_status_hooks/structure.rs:254:51
    |
254 |                   } else if bullet.links.len() != 1 {
    |  ___________________________________________________^
255 | |                     valid = Some("non_dedicated_source".to_string());
256 | |                 } else {
    | |_________________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:293:6
    |
293 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:301:6
    |
301 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:353:6
    |
353 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:518:6
    |
518 | ) -> Result<PendingPlan, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: redundant redefinition of a binding `files`
   --> src/native/task_status_hooks/sync.rs:913:5
    |
913 |     let mut files = files;
    |     ^^^^^^^^^^^^^^^^^^^^^^
    |
help: `files` is initially defined here
   --> src/native/task_status_hooks/sync.rs:645:9
    |
645 |     let mut files = Vec::with_capacity(captured_strings.len());
    |         ^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals

warning: this function has too many arguments (14/7)
    --> src/native/task_status_hooks/sync.rs:2120:1
     |
2120 | / fn consume_blocked_links_after_compose(
2121 | |     compose: &mut ComposeResult,
2122 | |     files: &[FileScan],
2123 | |     daily_path: &Path,
...    |
2134 | |     project_tasks: &BTreeSet<(PathBuf, String)>,
2135 | | ) -> (Vec<ConsumedBlockedReference>, Vec<RemovedEmptyPomodoro>) {
     | |_______________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:159:6
    |
159 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:188:6
    |
188 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:216:6
    |
216 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
   --> src/native/vault_cache.rs:405:1
    |
405 | / fn load_namespace_captured_at<T, Admission>(
406 | |     vault: &Path,
407 | |     captured: &[(PathBuf, String, Vec<u8>)],
408 | |     namespace: &str,
...   |
415 | | where
416 | |     T: Serialize + DeserializeOwned + Clone,
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/vault_cache.rs:548:1
    |
548 | / fn load_namespace_at<T, Admission>(
549 | |     vault: &Path,
550 | |     paths: &[PathBuf],
551 | |     namespace: &str,
...   |
558 | | where
559 | |     T: Serialize + DeserializeOwned + Clone,
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/vault_cache.rs:859:1
    |
859 | / fn persist_session<T, Admission>(
860 | |     session: EnvelopeSession<T>,
861 | |     namespace: &str,
862 | |     namespace_schema: u32,
...   |
869 | | ) where
870 | |     T: Serialize,
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `format!` in `format!` args
   --> src/native/vault_rewrite/recovery.rs:265:21
    |
265 | /                     format!(
266 | |                         "{} {}{}",
267 | |                         stem,
268 | |                         attempt + 1,
269 | |                         format!(".{extension}")
270 | |                     )
    | |_____________________^
    |
    = help: combine the `format!(..)` arguments with the outer `format!(..)` call
    = help: or consider changing `format!` to `format_args!`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: redundant redefinition of a binding `current_signatures`
   --> src/native/vault_task_loss.rs:258:5
    |
258 |     let mut current_signatures = current_signatures;
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
help: `current_signatures` is initially defined here
   --> src/native/vault_task_loss.rs:187:9
    |
187 |     let mut current_signatures = BTreeSet::new();
    |         ^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals

warning: useless use of `vec!`
   --> src/native/albums/tracks.rs:327:40
    |
327 |         validate_literal_values(field, &vec![text.clone()], today).ok()?;
    |                                        ^^^^^^^^^^^^^^^^^^^ help: you can use a slice directly: `&[text.clone()]`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
    = note: `#[warn(clippy::useless_vec)]` on by default

warning: useless use of `vec!`
   --> src/native/periods/scaffold.rs:158:17
    |
158 |       let parts = vec![
    |  _________________^
159 | |         frontmatter_week(id),
160 | |         format!("# {title}"),
161 | |         week_nav(id),
...   |
166 | |         instructions::render(id),
167 | |     ];
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
help: you can use an array directly
    |
158 ~     let parts = [frontmatter_week(id),
159 +         format!("# {title}"),
160 +         week_nav(id),
161 +         week_day_links(id),
162 +         "```bob-stats-strip\n\n```".to_string(),
163 +         format!("## Days\n\n```bob-period-parts\n\n```"),
164 +         "## Review".to_string(),
165 ~         instructions::render(id)];
    |

warning: useless use of `vec!`
   --> src/native/periods/scaffold.rs:173:17
    |
173 |       let parts = vec![
    |  _________________^
174 | |         frontmatter_quarter(id),
175 | |         format!("# {title}"),
176 | |         quarter_nav(id),
...   |
181 | |         instructions::render(id),
182 | |     ];
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
help: you can use an array directly
    |
173 ~     let parts = [frontmatter_quarter(id),
174 +         format!("# {title}"),
175 +         quarter_nav(id),
176 +         quarter_child_links(id),
177 +         "```bob-stats-strip\n\n```".to_string(),
178 +         format!("## Weeks\n\n```bob-period-parts\n\n```"),
179 +         "## Review".to_string(),
180 ~         instructions::render(id)];
    |

warning: useless use of `vec!`
   --> src/native/periods/scaffold.rs:188:17
    |
188 |       let parts = vec![
    |  _________________^
189 | |         frontmatter_year(id),
190 | |         format!("# {title}"),
191 | |         year_nav(id),
...   |
196 | |         instructions::render(id),
197 | |     ];
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
help: you can use an array directly
    |
188 ~     let parts = [frontmatter_year(id),
189 +         format!("# {title}"),
190 +         year_nav(id),
191 +         year_child_links(id),
192 +         "```bob-stats-strip\n\n```".to_string(),
193 +         format!("## Quarters\n\n```bob-period-parts\n\n```"),
194 +         "## Review".to_string(),
195 ~         instructions::render(id)];
    |

warning: useless use of `vec!`
   --> src/native/periods/scaffold.rs:202:17
    |
202 |       let parts = vec![
    |  _________________^
203 | |         frontmatter_all_time(),
204 | |         "# All time".to_string(),
205 | |         "[[root|↑ root]]".to_string(),
...   |
209 | |         instructions::render(PeriodId::AllTime),
210 | |     ];
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
help: you can use an array directly
    |
202 ~     let parts = [frontmatter_all_time(),
203 +         "# All time".to_string(),
204 ~         "[[root|↑ root]]".to_string(),
205 +         "```bob-stats-strip\n\n```".to_string(),
206 +         "## Years\n\n```bob-period-parts\n\n```".to_string(),
207 +         "## Notes".to_string(),
208 ~         instructions::render(PeriodId::AllTime)];
    |

warning: `bob-obsidian` (lib) generated 1180 warnings (run `cargo clippy --fix --lib -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 83 suggestions)
warning: file is loaded as a module multiple times: `tests/exec_stub/mod.rs`
  |
  = help: replace all but one `mod` item with `use` items
  = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#duplicate_mod
  = note: `#[warn(clippy::duplicate_mod)]` on by default

warning: the following explicit lifetimes could be elided: 'a
 --> tests/gmail_transport.rs:8:17
  |
8 | fn write_prefix<'a>(command: &'a str) -> Vec<&'a str> {
  |                 ^^            ^^              ^^
  |
  = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
  = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
  |
8 - fn write_prefix<'a>(command: &'a str) -> Vec<&'a str> {
8 + fn write_prefix(command: &str) -> Vec<&str> {
  |

warning: `bob-obsidian` (test "gkeep_pull_recovery") generated 1 warning
warning: `bob-obsidian` (test "gmail_transport") generated 1 warning (run `cargo clippy --fix --test "gmail_transport" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 1 suggestion)
warning: `bob-obsidian` (test "gkeep_auth") generated 1 warning (1 duplicate)
warning: `bob-obsidian` (test "gkeep_status") generated 1 warning (1 duplicate)
warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
  --> tests/gcal_lifecycle.rs:62:5
   |
62 | /     journal
63 | |         .iter()
64 | |         .filter(|line| {
65 | |             line["kind"] == "gcal.row" && line["key"]["event_id"] == event_id
66 | |         })
67 | |         .last()
   | |_______________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
   = note: `#[warn(clippy::double_ended_iterator_last)]` on by default
help: try
   |
67 -         .last()
67 +         .next_back()
   |

warning: `bob-obsidian` (test "gkeep_list") generated 1 warning (1 duplicate)
warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> tests/gcal_lifecycle.rs:713:19
    |
713 |       let learned = journal
    |  ___________________^
714 | |         .iter()
715 | |         .filter(|line| line["kind"] == "gcal.series_root")
716 | |         .last()
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
716 -         .last()
716 +         .next_back()
    |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> tests/gcal_lifecycle.rs:749:21
    |
749 |       let relearned = journal
    |  _____________________^
750 | |         .iter()
751 | |         .filter(|line| line["kind"] == "gcal.series_root")
752 | |         .last()
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
752 -         .last()
752 +         .next_back()
    |

warning: `bob-obsidian` (test "gcal_ack") generated 1 warning (1 duplicate)
warning: `bob-obsidian` (test "gmail_shell") generated 1 warning (1 duplicate)
warning: useless use of `vec!`
    --> tests/gcal_lifecycle.rs:1446:19
     |
1446 |       let journal = vec![
     |  ___________________^
1447 | |         journal_entry(
1448 | |             "migrate",
1449 | |             "migrate",
...    |
1470 | |         ),
1471 | |     ];
     | |_____^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#useless_vec
     = note: `#[warn(clippy::useless_vec)]` on by default
help: you can use an array directly
     |
1446 ~     let journal = [journal_entry(
1447 +             "migrate",
1448 +             "migrate",
1449 +             migrate_html,
1450 +             "1830-1900",
1451 +             "Migrate",
1452 +             &migrate_legacy,
1453 +         ),
1454 +         journal_entry(
1455 +             "hand",
1456 +             "hand",
1457 +             hand_html,
1458 +             "1900-1930",
1459 +             "Hand",
1460 +             &hand_legacy,
1461 +         ),
1462 +         journal_entry(
1463 +             "done",
1464 +             "done",
1465 +             done_html,
1466 +             "2000-2030",
1467 +             "Done",
1468 +             &done_legacy,
1469 ~         )];
     |

warning: `bob-obsidian` (test "gcal_lifecycle") generated 4 warnings (run `cargo clippy --fix --test "gcal_lifecycle" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 4 suggestions)
warning: the following explicit lifetimes could be elided: 'a
  --> tests/reconcile_cache.rs:56:19
   |
56 | fn reconcile_args<'a>(vault: &'a str) -> [&'a str; 7] {
   |                   ^^          ^^           ^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
   = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
   |
56 - fn reconcile_args<'a>(vault: &'a str) -> [&'a str; 7] {
56 + fn reconcile_args(vault: &str) -> [&str; 7] {
   |

warning: the following explicit lifetimes could be elided: 'a
  --> tests/projects_cache.rs:38:14
   |
38 | fn list_args<'a>(vault: &'a str) -> [&'a str; 6] {
   |              ^^          ^^           ^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
   = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
   |
38 - fn list_args<'a>(vault: &'a str) -> [&'a str; 6] {
38 + fn list_args(vault: &str) -> [&str; 6] {
   |

warning: `bob-obsidian` (test "gkeep_pull_images") generated 1 warning (1 duplicate)
warning: `bob-obsidian` (test "reconcile_cache") generated 1 warning (run `cargo clippy --fix --test "reconcile_cache" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 1 suggestion)
warning: `bob-obsidian` (test "projects_cache") generated 1 warning (run `cargo clippy --fix --test "projects_cache" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 1 suggestion)
warning: use of a disallowed method `std::env::remove_var`
   --> tests/gcal_ack_tty.rs:319:13
    |
319 |             std::env::remove_var("NO_COLOR");
    |             ^^^^^^^^^^^^^^^^^^^^
    |
    = note: use crate::native::env::TestEnvGuard thread-local overrides in tests; never mutate process environment
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#disallowed_methods
    = note: `#[warn(clippy::disallowed_methods)]` on by default

warning: use of a disallowed method `std::env::set_var`
   --> tests/gcal_ack_tty.rs:326:13
    |
326 |             std::env::set_var(key, value);
    |             ^^^^^^^^^^^^^^^^^
    |
    = note: use crate::native::env::TestEnvGuard thread-local overrides in tests; never mutate process environment
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#disallowed_methods

warning: use of a disallowed method `std::env::set_var`
   --> tests/gcal_ack_tty.rs:375:32
    |
375 |                 Some(value) => std::env::set_var(&key, &value),
    |                                ^^^^^^^^^^^^^^^^^
    |
    = note: use crate::native::env::TestEnvGuard thread-local overrides in tests; never mutate process environment
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#disallowed_methods

warning: use of a disallowed method `std::env::remove_var`
   --> tests/gcal_ack_tty.rs:376:25
    |
376 |                 None => std::env::remove_var(&key),
    |                         ^^^^^^^^^^^^^^^^^^^^
    |
    = note: use crate::native::env::TestEnvGuard thread-local overrides in tests; never mutate process environment
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#disallowed_methods

warning: the following explicit lifetimes could be elided: 'a
    --> tests/gkeep_pull.rs:2145:12
     |
2145 |     fn env<'a>(&'a self) -> Vec<(&'a str, &'a str)> {
     |            ^^   ^^                ^^       ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
     = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
     |
2145 -     fn env<'a>(&'a self) -> Vec<(&'a str, &'a str)> {
2145 +     fn env(&self) -> Vec<(&str, &str)> {
     |

warning: `bob-obsidian` (test "gcal_ack_tty") generated 4 warnings
warning: called `map(..).flatten()` on `Option`
  --> tests/gmail_sync.rs:82:18
   |
82 |                   .map(|pair| {
   |  __________________^
83 | |                     let params: Value = serde_json::from_str(&pair[1])
84 | |                         .expect("threads.list --params is JSON");
85 | |                     if params["q"]
...  |
97 | |                 })
98 | |                 .flatten()
   | |__________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_flatten
   = note: `#[warn(clippy::map_flatten)]` on by default
help: try replacing `map` with `and_then` and remove the `.flatten()`
   |
82 ~                 .and_then(|pair| {
83 +                     let params: Value = serde_json::from_str(&pair[1])
84 +                         .expect("threads.list --params is JSON");
85 +                     if params["q"]
86 +                         .as_str()
87 +                         .is_some_and(|query| query.starts_with("after:"))
88 +                     {
89 +                         return None;
90 +                     }
91 +                     Some(
92 +                         params
93 +                             .get("pageToken")
94 +                             .and_then(Value::as_str)
95 +                             .map(str::to_string),
96 +                     )
97 +                 })
   |

warning: `bob-obsidian` (test "gkeep_pull") generated 2 warnings (1 duplicate) (run `cargo clippy --fix --test "gkeep_pull" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 1 suggestion)
warning: `bob-obsidian` (test "gcal_note_cli") generated 1 warning (1 duplicate)
warning: `bob-obsidian` (test "gmail_sync") generated 2 warnings (1 duplicate) (run `cargo clippy --fix --test "gmail_sync" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 1 suggestion)
warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:1423:5
     |
1423 |     permissions.set_readonly(false);
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false
     = note: `#[warn(clippy::permissions_set_readonly_false)]` on by default

warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:1937:5
     |
1937 |     permissions.set_readonly(false);
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false

warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:1974:5
     |
1974 |     permissions.set_readonly(false);
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false

warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:2258:9
     |
2258 |         permissions.set_readonly(false);
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false

warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:3538:5
     |
3538 |     permissions.set_readonly(false);
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false

warning: call to `set_readonly` with argument `false`
    --> tests/gmail_archive_apply.rs:4149:5
     |
4149 |     permissions.set_readonly(false);
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = note: on Unix platforms this results in the file being world writable
     = help: you can set the desired permissions using `PermissionsExt`. For more information, see
             https://doc.rust-lang.org/std/os/unix/fs/trait.PermissionsExt.html
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#permissions_set_readonly_false

warning: `bob-obsidian` (test "gmail_archive_apply") generated 6 warnings
warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
    --> tests/gcal_sync.rs:2806:5
     |
2806 | /     journal
2807 | |         .iter()
2808 | |         .filter(|line| {
2809 | |             line["kind"] == "gcal.row" && line["key"]["event_id"] == event_id
2810 | |         })
2811 | |         .last()
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
     = note: `#[warn(clippy::double_ended_iterator_last)]` on by default
help: try
     |
2811 -         .last()
2811 +         .next_back()
     |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
    --> tests/gcal_sync.rs:3549:18
     |
3549 |       let latest = journal
     |  __________________^
3550 | |         .iter()
3551 | |         .filter(|line| {
3552 | |             line["kind"] == "gcal.row" && line["key"]["event_id"] == "talk"
3553 | |         })
3554 | |         .last()
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
     |
3554 -         .last()
3554 +         .next_back()
     |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
    --> tests/gcal_sync.rs:3661:18
     |
3661 |       let latest = journal
     |  __________________^
3662 | |         .iter()
3663 | |         .filter(|line| {
3664 | |             line["kind"] == "gcal.row" && line["key"]["event_id"] == "dentist"
3665 | |         })
3666 | |         .last()
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
     |
3666 -         .last()
3666 +         .next_back()
     |

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
    --> tests/gcal_sync.rs:3715:5
     |
3715 | /     journal
3716 | |         .iter()
3717 | |         .filter(|line| {
3718 | |             line["kind"] == "gcal.row" && line["key"]["event_id"] == event_id
3719 | |         })
3720 | |         .last()
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
     |
3720 -         .last()
3720 +         .next_back()
     |

warning: `bob-obsidian` (test "gcal_sync") generated 4 warnings (run `cargo clippy --fix --test "gcal_sync" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 4 suggestions)
For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 4 warnings (4 duplicates)
error: could not compile `bob-obsidian` (lib test) due to 1 previous error; 4 warnings emitted
warning: build failed, waiting for other jobs to finish...
warning: very complex type used. Consider factoring parts into `type` definitions
   --> tests/cli/capture/parse.rs:940:16
    |
940 |     let cases: &[(&str, &[&str], &[(u64, u64, &str, &str)])] = &[
    |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity
    = note: `#[warn(clippy::type_complexity)]` on by default

warning: called `filter(..).next_back()` on an `DoubleEndedIterator`. This is more succinctly expressed by calling `.rfind(..)` instead
  --> tests/cli/capture/parse_pomodoro.rs:75:29
   |
75 |           let last_operator = text
   |  _____________________________^
76 | |             .split_whitespace()
77 | |             .filter(|token| token.starts_with('+') || token.starts_with('-'))
78 | |             .next_back()
   | |________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#filter_next
   = note: `#[warn(clippy::filter_next)]` on by default
help: try
   |
75 ~         let last_operator = text
76 +             .split_whitespace().rfind(|token| token.starts_with('+') || token.starts_with('-'))
   |

warning: this function has too many arguments (10/7)
   --> tests/cli/capture/pomodoro_clock.rs:364:1
    |
364 | / fn assert_landing_retype(
365 | |     vault: &Path,
366 | |     day_file: &Path,
367 | |     config: &Path,
...   |
374 | |     started: bool,
375 | | ) -> Value {
    | |__________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments
    = note: `#[warn(clippy::too_many_arguments)]` on by default

warning: single argument that looks like it should be multiple arguments
   --> tests/cli/capture/pomodoro_close_log.rs:485:14
    |
485 |         .arg("-2 x\n- 1 wired the lexer")
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#suspicious_command_arg_space
    = note: `#[warn(clippy::suspicious_command_arg_space)]` on by default
help: consider splitting the argument
    |
485 -         .arg("-2 x\n- 1 wired the lexer")
485 +         .args(["-2", "x\n- 1 wired the lexer"])
    |

warning: single argument that looks like it should be multiple arguments
   --> tests/cli/capture/pomodoro_close_size.rs:714:14
    |
714 |         .arg("-3 x!2")
    |              ^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#suspicious_command_arg_space
help: consider splitting the argument
    |
714 -         .arg("-3 x!2")
714 +         .args(["-3", "x!2"])
    |

warning: single argument that looks like it should be multiple arguments
   --> tests/cli/capture/pomodoro_close_size.rs:733:14
    |
733 |         .arg("-3 2x!2")
    |              ^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#suspicious_command_arg_space
help: consider splitting the argument
    |
733 -         .arg("-3 2x!2")
733 +         .args(["-3", "2x!2"])
    |

warning: this boolean expression can be simplified
    --> tests/cli/capture/record.rs:3105:9
     |
3105 |         !vault.join("eat/ninja_sushi.md").metadata().is_ok()
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `vault.join("eat/ninja_sushi.md").metadata().is_err()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
     = note: `#[warn(clippy::nonminimal_bool)]` on by default

warning: the following explicit lifetimes could be elided: 'a
   --> tests/cli/capture/relation_presentation.rs:108:19
    |
108 | fn relation_group<'a>(json: &'a serde_json::Value) -> &'a serde_json::Value {
    |                   ^^         ^^                        ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
    = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
    |
108 - fn relation_group<'a>(json: &'a serde_json::Value) -> &'a serde_json::Value {
108 + fn relation_group(json: &serde_json::Value) -> &serde_json::Value {
    |

warning: called `skip_while(<p>).next()` on an `Iterator`
    --> tests/cli/capture/relations_dependents.rs:1497:20
     |
1497 |       let resident = project
     |  ____________________^
1498 | |         .lines()
1499 | |         .skip_while(|line| !line.contains("#task Resident"))
1500 | |         .next()
     | |_______________^
     |
     = help: this is more succinctly expressed by calling `.find(!<p>)` instead
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#skip_while_next
     = note: `#[warn(clippy::skip_while_next)]` on by default

warning: the following explicit lifetimes could be elided: 'a
   --> tests/cli/capture/req_close.rs:183:15
    |
183 | fn req_groups<'a>(json: &'a serde_json::Value) -> Vec<&'a serde_json::Value> {
    |               ^^         ^^                            ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
    |
183 - fn req_groups<'a>(json: &'a serde_json::Value) -> Vec<&'a serde_json::Value> {
183 + fn req_groups(json: &serde_json::Value) -> Vec<&serde_json::Value> {
    |

warning: the following explicit lifetimes could be elided: 'a
   --> tests/cli/capture/req_close.rs:192:13
    |
192 | fn req_rows<'a>(json: &'a serde_json::Value) -> Vec<&'a serde_json::Value> {
    |             ^^         ^^                            ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
    |
192 - fn req_rows<'a>(json: &'a serde_json::Value) -> Vec<&'a serde_json::Value> {
192 + fn req_rows(json: &serde_json::Value) -> Vec<&serde_json::Value> {
    |

warning: this function has too many arguments (8/7)
  --> tests/cli/highlights/overwrite_recovery.rs:59:1
   |
59 | / pub(crate) fn write_intent_v2(
60 | |     state: &Path,
61 | |     vault: &Path,
62 | |     base: &str,
...  |
67 | |     writes: serde_json::Value,
68 | | ) {
   | |_^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: file opened with `create`, but `truncate` behavior not defined
   --> tests/cli/highlights/scan_pdf.rs:332:10
    |
332 |         .create(true)
    |          ^^^^^^^^^^^^- help: add: `.truncate(true)`
    |
    = help: if you intend to overwrite an existing file entirely, call `.truncate(true)`
    = help: if you instead know that you may want to keep some parts of the old file, call `.truncate(false)`
    = help: alternatively, use `.append(true)` to append to the file instead of overwriting it
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#suspicious_open_options
    = note: `#[warn(clippy::suspicious_open_options)]` on by default

warning: file opened with `create`, but `truncate` behavior not defined
   --> tests/cli/periods_update.rs:337:10
    |
337 |         .create(true)
    |          ^^^^^^^^^^^^- help: add: `.truncate(true)`
    |
    = help: if you intend to overwrite an existing file entirely, call `.truncate(true)`
    = help: if you instead know that you may want to keep some parts of the old file, call `.truncate(false)`
    = help: alternatively, use `.append(true)` to append to the file instead of overwriting it
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#suspicious_open_options

warning: writing `&PathBuf` instead of `&Path` involves a new object where a slice will do
    --> tests/cli/records.rs:3956:35
     |
3956 | fn add_tidy_restamp_record(vault: &PathBuf) {
     |                                   ^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
     = note: `#[warn(clippy::ptr_arg)]` on by default
help: change this to
     |
3956 - fn add_tidy_restamp_record(vault: &PathBuf) {
3956 + fn add_tidy_restamp_record(vault: &Path) {
     |

warning: this function has too many arguments (9/7)
  --> tests/cli/ref_library/code.rs:62:1
   |
62 | / fn block_json(
63 | |     n: u32,
64 | |     kind: &str,
65 | |     lang: Option<&str>,
...  |
71 | |     attrs: &str,
72 | | ) -> String {
   | |___________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
  --> tests/cli/ref_library/links.rs:60:1
   |
60 | / fn link_json(
61 | |     n: u32,
62 | |     url: &str,
63 | |     text: &str,
...  |
69 | |     page: Option<u32>,
70 | | ) -> String {
   | |___________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `bob-obsidian` (test "cli") generated 17 warnings (run `cargo clippy --fix --test "cli" -p bob-obsidian -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 5 suggestions)
error: recipe `check` failed on line 83 with exit code 101
failed  exit=101  duration=211304ms
verdict: undetermined; exit 101

