# Chat History - ace-run (bob-cli-ts.1--mon)

- **TIMESTAMP:** 2026-12-03 11:46:56 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-ts.1--mon

## Prompt

sase monitor start --command '/tmp/bob-cli-ts-verify.sh' --reason 'Verify bob-cli-ts.1 live renders and just check'

## Response

sase tool run 7ea0d092efc79d545a4bae65e9c5d326
ok created Highlights-ready PDF
source: /home/bryan/bob/sase_blog_zettel.md
pdf: /tmp/bob-cli-ts-sase-blog-zettel.pdf
audio: none
title: SASE Blog Zettel · 2026-12-04
captured: 2026-12-04T12:00-0500
status: ready
parent: sase_blog
pages: 4
source_markdown: none (output outside the library)
links: none
scan: recursive scan will not discover this PDF because it is outside the configured library and intake directories
next: bob ref sync /tmp/bob-cli-ts-sase-blog-zettel.pdf
ok created note snapshot
source: /home/bryan/bob/bob.md (project · sha256 6b145c68)
pdf: /tmp/bob-cli-ts-long-area.pdf
audio: none
title: bob (Bugyi's obsidian) · 2026-12-04
captured: 2026-12-04T12:00-0500
status: ready
parent: bob
pages: 9
source_markdown: none (output outside the library)
shown: 98 shown (14 open · 2 next · 5 in progress · 21 blocked · 56 scheduled)
omitted: 22 closed · 0 self-snapshot · 0 sections
warning: no file or vault note named 'bob_zettel'
hint: did you mean 'slow_zettel'?
warning: no file or vault note named '_templates/week.md'
hint: did you mean 'ieee'?
warning: uncovered glyphs: U+21C4 ⇄
warning: missing glyph: Missing character: There is no ⇄ (U+21C4) in font [fonts/SourceSerif4SmText-Reg
links: 12 paired (11 targets)
scan: recursive scan will not discover this PDF because it is outside the configured library and intake directories
next: bob ref sync /tmp/bob-cli-ts-long-area.pdf
Title:           SASE Blog Zettel · 2026-12-04
Creator:         LaTeX via pandoc
Producer:        xdvipdfmx (20240305)
CreationDate:    Thu Dec  3 11:42:24 2026 EST
Custom Metadata: no
Metadata Stream: no
Tagged:          no
UserProperties:  no
Suspects:        no
Form:            none
JavaScript:      no
Pages:           4
Encrypted:       no
Page size:       612 x 792 pts (letter)
Page rot:        0
File size:       59398 bytes
Optimized:       no
PDF version:     1.5
Title:           bob (Bugyi's obsidian) · 2026-12-04
Subject:         Snapshot of bob.md
Keywords:        bob,snapshot,project
Creator:         LaTeX via pandoc
Producer:        xdvipdfmx (20240305)
CreationDate:    Thu Dec  3 11:43:12 2026 EST
Custom Metadata: no
Metadata Stream: no
Tagged:          no
UserProperties:  no
Suspects:        no
Form:            none
JavaScript:      no
Pages:           9
Encrypted:       no
Page size:       612 x 792 pts (letter)
Page rot:        0
File size:       1017937 bytes
Optimized:       no
PDF version:     1.5

✅  CHECK
────────────────────────────────────────────────
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator
    Checking cfg-if v1.0.4
    Checking typenum v1.20.1
    Checking stable_deref_trait v1.2.1
   Compiling siphasher v1.0.4
    Checking smallvec v1.15.2
    Checking memchr v2.8.1
    Checking bitflags v2.12.1
   Compiling shlex v2.0.1
    Checking allocator-api2 v0.2.21
    Checking foldhash v0.2.0
    Checking equivalent v1.0.2
    Checking libc v0.2.186
    Checking rand_core v0.10.1
    Checking zerofrom v0.1.8
    Checking new_debug_unreachable v1.0.6
    Checking writeable v0.6.4
    Checking litemap v0.8.3
    Checking scopeguard v1.2.0
    Checking serde_core v1.0.228
    Checking phf_shared v0.14.0
   Compiling cc v1.2.63
    Checking yoke v0.8.3
    Checking itoa v1.0.18
    Checking simd-adler32 v0.3.9
    Checking precomputed-hash v0.1.1
    Checking utf8_iter v1.0.4
    Checking hashbrown v0.17.1
    Checking num-traits v0.2.19
    Checking generic-array v0.14.7
    Checking parking_lot_core v0.9.12
    Checking getrandom v0.4.2
    Checking log v0.4.30
    Checking lock_api v0.4.14
    Checking zerovec v0.11.8
    Checking zerotrie v0.2.5
    Checking utf8parse v0.2.2
    Checking adler2 v2.0.1
    Checking cpufeatures v0.3.0
    Checking hybrid-array v0.4.12
   Compiling phf_generator v0.14.0
    Checking serde v1.0.228
    Checking icu_properties_data v2.3.0
    Checking crc32fast v1.5.0
    Checking crypto-common v0.1.7
    Checking block-padding v0.3.3
   Compiling rquickjs-sys v0.12.1
    Checking block-buffer v0.10.4
    Checking icu_normalizer_data v2.3.0
    Checking colorchoice v1.0.5
    Checking parking_lot v0.12.5
    Checking tinyvec_macros v0.1.1
    Checking dtoa v1.0.11
    Checking miniz_oxide v0.8.9
    Checking anstyle-query v1.1.5
    Checking tinystr v0.8.4
    Checking potential_utf v0.1.6
    Checking inout v0.1.4
    Checking anstyle-parse v1.0.0
   Compiling phf_macros v0.14.0
   Compiling phf_codegen v0.14.0
   Compiling string_cache_codegen v0.11.2
    Checking is_terminal_polyfill v1.70.2
    Checking phf v0.14.0
    Checking linux-raw-sys v0.12.1
    Checking anstyle v1.0.14
    Checking tinyvec v1.11.0
    Checking dtoa-short v0.3.5
    Checking string_cache v0.11.0
    Checking digest v0.10.7
    Checking chacha20 v0.10.2
    Checking icu_collections v2.3.0
    Checking flate2 v1.1.9
    Checking cipher v0.4.4
    Checking icu_locale_core v2.3.0
    Checking indexmap v2.14.0
    Checking tendril v0.5.1
    Checking unicode-width v0.2.3
    Checking regex-syntax v0.8.10
   Compiling web_atoms v0.3.0
    Checking anstream v1.0.0
    Checking rustix v1.1.5
    Checking once_cell v1.21.4
    Checking clap_lex v1.1.0
    Checking fastrand v2.5.0
    Checking cpufeatures v0.2.17
    Checking strsim v0.11.1
    Checking weezl v0.1.12
    Checking rand v0.10.1
    Checking unicode-normalization v0.1.25
    Checking cssparser v0.38.0
    Checking derive_more v2.1.1
    Checking icu_provider v2.3.1
    Checking getopts v0.2.24
    Checking crypto-common v0.2.2
    Checking block-buffer v0.12.0
    Checking fdeflate v0.3.7
    Checking aho-corasick v1.1.4
    Checking clap_builder v4.6.7
    Checking nom v8.0.0
    Checking markup5ever v0.40.0
    Checking tempfile v3.27.0
    Checking phf_shared v0.12.1
    Checking servo_arc v0.5.0
    Checking bytecount v0.6.9
    Checking iana-time-zone v0.1.65
    Checking percent-encoding v2.3.2
    Checking byteorder-lite v0.1.0
    Checking icu_normalizer v2.3.0
    Checking icu_properties v2.3.0
    Checking unicode-properties v0.1.4
    Checking pxfm v0.1.30
    Checking const-oid v0.10.2
    Checking color_quant v1.1.0
    Checking zune-core v0.5.3
    Checking quick-error v2.0.1
    Checking rustc-hash v2.1.3
    Checking unicode-bidi v0.3.18
    Checking chrono v0.4.44
    Checking phf v0.12.1
    Checking form_urlencoded v1.2.2
    Checking clap v4.6.7
    Checking regex-automata v0.4.14
    Checking html5ever v0.40.1
    Checking nom_locate v5.0.0
    Checking digest v0.11.3
    Checking image-webp v0.2.4
    Checking selectors v0.41.0
    Checking zune-jpeg v0.5.15
    Checking png v0.18.1
    Checking idna_adapter v1.2.2
    Checking gif v0.14.2
    Checking stringprep v0.1.5
    Checking thiserror v2.0.18
    Checking aes v0.8.4
    Checking sha2 v0.10.9
    Checking zmij v1.0.21
    Checking ecb v0.1.2
    Checking cbc v0.1.2
    Checking idna v1.1.0
    Checking md-5 v0.10.6
    Checking moxcms v0.8.1
    Checking encoding_rs v0.8.35
    Checking rangemap v1.7.1
    Checking is_executable v1.0.6
    Checking ego-tree v0.11.1
    Checking base64 v0.22.1
    Checking unsafe-libyaml v0.2.11
    Checking ttf-parser v0.25.1
    Checking bytemuck v1.25.2
    Checking pulldown-cmark-escape v0.11.0
    Checking unicase v2.10.0
    Checking ryu v1.0.23
    Checking rquickjs-core v0.12.1
    Checking serde_json v1.0.150
    Checking url v2.5.8
    Checking regex v1.12.3
    Checking sha2 v0.11.0
    Checking chrono-tz v0.10.4
    Checking scraper v0.29.0
    Checking fs2 v0.4.3
    Checking roxmltree v0.21.2
    Checking clap_complete v4.6.11
    Checking pulldown-cmark v0.13.6
    Checking hex v0.4.3
    Checking similar v2.7.0
    Checking serde_yaml v0.9.34+deprecated
    Checking image v0.25.10
    Checking glob v0.3.4
    Checking bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/crates/bob-obsidian-assets)
    Checking lopdf v0.40.0
   Compiling libsqlite3-sys v0.38.1
    Checking wait-timeout v0.2.1
    Checking deranged v0.5.8
    Checking quick-error v1.2.3
    Checking num-conv v0.2.2
    Checking rquickjs v0.12.1
    Checking time-core v0.1.9
    Checking fnv v1.0.7
    Checking bit-vec v0.10.2
    Checking powerfmt v0.2.0
    Checking hashlink v0.12.1
    Checking quick-xml v0.41.0
    Checking rand_xorshift v0.5.0
    Checking unarray v0.1.4
    Checking fallible-streaming-iterator v0.1.9
    Checking core_detect v1.0.0
    Checking fallible-iterator v0.3.0
    Checking bit-set v0.11.1
    Checking rusty-fork v0.3.1
    Checking time v0.3.53
    Checking proptest v1.12.0
    Checking bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
    Checking plist v1.10.0
    Checking rusqlite v0.40.1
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
   --> src/native/task_cancel/prune.rs:119:15
    |
119 |               } else {
    |  _______________^
120 | |             }
    | |_____________^ help: you can remove it
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_else
    = note: `#[warn(clippy::needless_else)]` on by default

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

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
   --> src/native/albums/sync.rs:378:21
    |
378 | /                     !(is_record_path(&existing.path)
379 | |                         && !is_record_path(&edit.path)
380 | |                         || !is_record_path(&existing.path)
381 | |                             && is_record_path(&edit.path)),
    | |__________________________________________________________^ help: try: `(!is_record_path(&edit.path) || is_record_path(&existing.path)) && (is_record_path(&edit.path) || !is_record_path(&existing.path))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
    = note: `#[warn(clippy::nonminimal_bool)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:179:6
    |
179 | ) -> Result<OpOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err
    = note: `#[warn(clippy::result_large_err)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:260:6
    |
260 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:343:6
    |
343 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:535:6
    |
535 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:589:6
    |
589 | ) -> Result<(), OpError> {
    |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:632:6
    |
632 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:932:6
    |
932 | ) -> Result<OpResult, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1237:6
     |
1237 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1327:6
     |
1327 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1533:6
     |
1533 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/albums/update/ops.rs:1524:1
     |
1524 | / fn apply_choice_add(
1525 | |     field: &str,
1526 | |     label: &str,
1527 | |     emoji: Option<&str>,
...    |
1532 | |     inputs: &ApplyInputs<'_>,
1533 | | ) -> Result<OpResult, OpError> {
     | |______________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1645:6
     |
1645 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1787:6
     |
1787 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1872:6
     |
1872 | ) -> Result<OpResult, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:1972:6
     |
1972 | ) -> Result<(RecordType, Option<String>), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2016:6
     |
2016 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2466:6
     |
2466 | ) -> Result<(), OpError> {
     |      ^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2554:6
     |
2554 | ) -> Result<String, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2576:6
     |
2576 | ) -> Result<bool, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/albums/update/ops.rs:2598:6
     |
2598 | ) -> Result<f64, OpError> {
     |      ^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
     |
     = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:242:6
    |
242 | ) -> Result<String, UpdateFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:259:20
    |
259 | fn read_stdin() -> Result<String, UpdateFailure> {
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:273:6
    |
273 | ) -> Result<(VaultSnapshot, AlbumRegistry), UpdateFailure> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::albums::update::run::UpdateFailure`, for example by boxing large elements or replacing it with `Box<native::albums::update::run::UpdateFailure>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/run.rs:771:10
    |
771 |     ) -> Result<UpdatePlan, UpdatePlanError> {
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
    --> src/native/bank/cli.rs:1225:13
     |
1225 |             || Ok(()),
     |             ^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/bank/cli.rs:1443:13
     |
1443 |             || Ok(()),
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
    = note: `#[warn(clippy::type_complexity)]` on by default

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
    = note: `#[warn(clippy::while_let_loop)]` on by default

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

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch.rs:37:54
   |
37 |     pub(super) fn validate(&self, bob_dir: &Path) -> Result<(), CaptureError> {
   |                                                      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/batch.rs:95:10
   |
95 |     ) -> Result<(), CaptureError> {
   |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:161:10
    |
161 |     ) -> Result<bool, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:169:10
    |
169 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:183:10
    |
183 |     ) -> Result<Option<String>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:198:10
    |
198 |     ) -> Result<Option<String>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:238:10
    |
238 |     ) -> Result<VaultSnapshot, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:285:10
    |
285 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:304:10
    |
304 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:460:10
    |
460 |     ) -> Result<usize, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:485:10
    |
485 |     ) -> Result<Vec<StagedTextFile>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:522:6
    |
522 | ) -> Result<Vec<usize>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/batch.rs:574:6
    |
574 | ) -> Result<CaptureWritePlan, CaptureError> {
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
   --> src/native/capture/blocks_mirror.rs:293:6
    |
293 | ) -> Result<String, CaptureError> {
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
    --> src/native/capture/cli.rs:1046:10
     |
1046 |     ) -> Result<Self, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1088:22
     |
1088 |                   .map(|values| {
     |  ______________________^
1089 | |                     values.map(|raw| parse_inbox_route_pick(raw)).collect()
1090 | |                 })
     | |_________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1089:32
     |
1089 |                     values.map(|raw| parse_inbox_route_pick(raw)).collect()
     |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1096:26
     |
1096 |                       .map(|vals| {
     |  __________________________^
1097 | |                         vals.map(|raw| {
1098 | |                             super::move_choice::parse_move_in_picks(raw)
1099 | |                         })
1100 | |                         .collect::<Result<Vec<_>, _>>()
1101 | |                     })
     | |_____________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1097:34
     |
1097 |                           vals.map(|raw| {
     |  __________________________________^
1098 | |                             super::move_choice::parse_move_in_picks(raw)
1099 | |                         })
     | |_________________________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1111:22
     |
1111 |                 .map(|raw| parse_pull_in_picks(raw))
     |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1147:6
     |
1147 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1161:6
     |
1161 | ) -> Result<PullInPicks, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1197:6
     |
1197 | ) -> Result<InboxRoutePick, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1226:6
     |
1226 | ) -> Result<Option<SubBulletTarget>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/cli.rs:1237:14
     |
1237 |         .map(|task_ref| parse_task_ref(task_ref).map(Some))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1244:6
     |
1244 | ) -> Result<SubBulletTarget, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1257:6
     |
1257 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1306:6
     |
1306 | ) -> Result<Option<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/cli.rs:1337:6
     |
1337 | ) -> Result<String, CaptureError> {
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

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/capture/dependencies.rs:71:19
   |
71 |       close_policy: OnceLock<(
   |  ___________________^
72 | |         Vec<config::relations::CancelLabel>,
73 | |         Vec<config::relations::CompleteLabel>,
74 | |         Vec<config::relations::CancelLabel>,
75 | |         Vec<config::relations::CancelLabel>,
76 | |         Option<String>,
77 | |     )>,
   | |______^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture/dependencies.rs:326:10
    |
326 |       ) -> &(
    |  __________^
327 | |         Vec<config::relations::CancelLabel>,
328 | |         Vec<config::relations::CompleteLabel>,
329 | |         Vec<config::relations::CancelLabel>,
330 | |         Vec<config::relations::CancelLabel>,
331 | |         Option<String>,
332 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1047:6
     |
1047 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1228:6
     |
1228 | ) -> Result<(Vec<AbsorbedPlainLinkJson>, Vec<BlocksLineUpdateJson>), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1386:6
     |
1386 | ) -> Result<PathBuf, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1503:6
     |
1503 | ) -> Result<&'a note_tasks::NoteTask, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1555:6
     |
1555 | ) -> Result<(String, Option<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1666:6
     |
1666 | ) -> Result<(Vec<ResolvedPrerequisite>, usize, Vec<TargetTouch>), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/capture/dependencies.rs:1657:1
     |
1657 | / fn resolve_prerequisites(
1658 | |     ctx: &DependencyContext,
1659 | |     planner: &mut CaptureBatchPlanner,
1660 | |     bob_dir: &Path,
...    |
1665 | |     dependent_desc: &str,
1666 | | ) -> Result<(Vec<ResolvedPrerequisite>, usize, Vec<TargetTouch>), CaptureError>
     | |_______________________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:1756:10
     |
1756 |     ) -> Result<Self, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture/dependencies.rs:2001:24
     |
2001 |         let mut stack: Vec<((String, String), Vec<(String, String)>)> =
     |                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2090:6
     |
2090 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2233:6
     |
2233 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2254:6
     |
2254 | ) -> Result<Vec<TaskBlockRef>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2267:6
     |
2267 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2306:6
     |
2306 | ) -> Result<Vec<TargetTouch>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2406:6
     |
2406 | ) -> Result<Option<(PathBuf, String)>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2586:6
     |
2586 | ) -> Result<(Vec<MergedMember>, BTreeSet<(String, String)>, bool), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture/dependencies.rs:2586:6
     |
2586 | ) -> Result<(Vec<MergedMember>, BTreeSet<(String, String)>, bool), CaptureError>
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:2795:6
     |
2795 | ) -> Result<PlannedDependencyUpdate, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3320:6
     |
3320 | ) -> Result<(AugmentedNewTask, PlannedDependencyUpdateParts), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3578:6
     |
3578 | ) -> Result<TaskBlockRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/dependencies.rs:3636:6
     |
3636 | ) -> Result<PlannedCaptureItem, CaptureError> {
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
305 | / pub(super) fn default_fit_start_with<V: CloseVault + ?Sized>(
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
  --> src/native/capture/gap_note.rs:61:6
   |
61 | ) -> Result<Option<GapNoteWrittenJson>, CaptureError> {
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
   --> src/native/capture/meet_event_run.rs:637:6
    |
637 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/meet_event_run.rs:628:1
    |
628 | / pub(super) fn restamp_session_clock(
629 | |     planner: &mut CaptureBatchPlanner,
630 | |     bob_dir: &Path,
631 | |     day_file: &Path,
...   |
636 | |     warnings: &mut Vec<CaptureWarning>,
637 | | ) -> Result<(), CaptureError> {
    | |_____________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:660:6
    |
660 | ) -> Result<Option<MeetFinish>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:707:6
    |
707 | ) -> Result<(String, Option<MeetFinish>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:726:6
    |
726 | ) -> Result<Option<MeetFinish>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/meet_event_run.rs:936:6
    |
936 | ) -> Result<Option<MeetFinish>, CaptureError> {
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
   --> src/native/capture/move_choice.rs:951:6
    |
951 | ) -> Result<Vec<Option<char>>, super::output::CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1162:6
     |
1162 | ) -> Result<MoveChoiceReport, super::output::CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1378:6
     |
1378 | ) -> Result<MoveChoiceReport, super::output::CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/move_choice.rs:1560:6
     |
1560 | ) -> Result<(), super::output::CaptureError> {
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
   --> src/native/capture/notebook_create.rs:239:6
    |
239 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_create.rs:315:6
    |
315 | ) -> Result<Vec<BlockRow>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/notebook_create.rs:397:6
    |
397 | ) -> Result<&'a [String], CaptureError> {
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
  --> src/native/capture/offer_verdicts.rs:40:6
   |
40 | ) -> Result<Vec<String>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/offer_verdicts.rs:60:6
   |
60 | ) -> Result<Vec<(String, String)>, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:123:6
    |
123 | ) -> Result<Vec<OfferVerdictRequest>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:301:6
    |
301 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:313:6
    |
313 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:321:17
    |
321 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs
    = note: `#[warn(clippy::cloned_ref_to_slice_refs)]` on by default

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:362:21
    |
362 |                     &[verdict.key.clone()],
    |                     ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:377:6
    |
377 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/offer_verdicts.rs:461:6
    |
461 | ) -> Result<Vec<super::output::OfferCloseJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:502:17
    |
502 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:512:17
    |
512 |                 &[verdict.key.clone()],
    |                 ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:569:29
    |
569 | ...                   &[verdict.key.clone()],
    |                       ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&verdict.key)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: the loop variable `position` is used to index `attributed`
   --> src/native/capture/offer_verdicts.rs:695:25
    |
695 |         for position in 0..verdicts.len() {
    |                         ^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
695 -         for position in 0..verdicts.len() {
695 +         for (position, <item>) in attributed.iter_mut().enumerate().take(verdicts.len()) {
    |

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/capture/offer_verdicts.rs:756:17
    |
756 |                 &[verdict.key.clone()],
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
   --> src/native/capture/output.rs:619:5
    |
619 | /     pub(super) fn from_items(
620 | |         items: Vec<CaptureItemResult>,
621 | |         global_destination: Option<GlobalDestinationSummary>,
622 | |         template: Option<capture_language::template::TemplateSummary>,
...   |
638 | |         walk_files: Vec<WalkFileJson>,
639 | |     ) -> Self {
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `to_string` applied to a type that implements `Display` in `print!` args
   --> src/native/capture/output.rs:717:22
    |
717 |                       )
    |  ______________________^
718 | |                     .to_string()
    | |________________________________^ help: remove this
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args
    = note: `#[warn(clippy::to_string_in_format_args)]` on by default

warning: `to_string` applied to a type that implements `Display` in `print!` args
   --> src/native/capture/output.rs:745:22
    |
745 |                       )
    |  ______________________^
746 | |                     .to_string()
    | |________________________________^ help: remove this
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: this function has too many arguments (8/7)
    --> src/native/capture/output.rs:8522:5
     |
8522 | /     pub(super) fn pull_in_choice_required(
8523 | |         extra: serde_json::Map<String, serde_json::Value>,
8524 | |         human_unblocked: Vec<TaskCompleteUnblockedJson>,
8525 | |         human_keep_moving_folds: Vec<
...    |
8534 | |         human_note_pull_groups: Vec<PullInGroupJson>,
8535 | |     ) -> Self {
     | |_____________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:258:6
    |
258 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:267:6
    |
267 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:275:6
    |
275 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/plan.rs:284:6
    |
284 | ) -> Result<PlannedCaptureBatch, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:1544:6
     |
1544 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture/plan.rs:1534:1
     |
1534 | / fn settle_capture_notes(
1535 | |     planner: &mut CaptureBatchPlanner,
1536 | |     bob_dir: &Path,
1537 | |     task_tracker: &mut TaskBlockTracker,
...    |
1543 | |     move_choice: &mut super::move_choice::MoveChoiceReport,
1544 | | ) -> Result<(), CaptureError> {
     | |_____________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2380:6
     |
2380 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2474:6
     |
2474 | ) -> Result<FanoutClipboardRead, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2567:6
     |
2567 | ) -> Result<(PlannedCaptureItem, Option<ref_jobs::NewJob>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2799:6
     |
2799 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:2909:6
     |
2909 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (16/7)
    --> src/native/capture/plan.rs:2892:1
     |
2892 | / pub(super) fn plan_capture_item(
2893 | |     request: &CaptureRequest,
2894 | |     mut parsed_item: ParsedCaptureItem,
2895 | |     now: chrono::NaiveDateTime,
...    |
2908 | |     project_moves: &[ProjectMoveLanding],
2909 | | ) -> Result<PlannedCaptureItem, CaptureError> {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:2913:14
     |
2913 |         .map(|_| super::snooze::clock(now))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:3023:6
     |
3023 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (16/7)
    --> src/native/capture/plan.rs:3006:1
     |
3006 | / fn plan_capture_item_inner(
3007 | |     request: &CaptureRequest,
3008 | |     mut parsed_item: ParsedCaptureItem,
3009 | |     now: chrono::NaiveDateTime,
...    |
3022 | |     project_moves: &[ProjectMoveLanding],
3023 | | ) -> Result<PlannedCaptureItem, CaptureError> {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:3963:14
     |
3963 |         .map(|offset| scheduled_date_string(today, offset))
     |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:4203:11
     |
4203 |     .then(|| child_indent_unit(planner, &target))
     |           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6073:6
     |
6073 | ) -> Result<Vec<AuthoredSubBullet>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6178:6
     |
6178 | ) -> Result<Vec<Vec<BlockRow>>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6231:6
     |
6231 | ) -> Result<Vec<String>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6257:6
     |
6257 | ) -> Result<Option<MultiNoteBlock>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6411:6
     |
6411 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6471:6
     |
6471 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6500:6
     |
6500 | ) -> Result<ResolvedPriority, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6582:6
     |
6582 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6638:6
     |
6638 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6706:6
     |
6706 | ) -> Result<DependentRef, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6925:6
     |
6925 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/plan.rs:6968:6
     |
6968 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/plan.rs:7066:9
     |
7066 |      -> Result<(), CaptureError> {
     |         ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: usage of `&String::new()` for a function expecting a `&str` argument
    --> src/native/capture/plan.rs:7382:13
     |
7382 |             &String::new(),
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
   --> src/native/capture/pomodoro_adjust.rs:528:6
    |
528 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

error: this `if` statement can be collapsed
   --> src/native/capture/pomodoro_close.rs:368:21
    |
368 | /                     if let Some(text) = entry.details.get(detail.index) {
369 | |                         if text == typed_detail
370 | |                             || typed_detail.contains(text.as_str())
...   |
375 | |                     }
    | |_____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#collapsible_if
    = note: requested on the command line with `-D clippy::collapsible-if`
help: collapse nested if block
    |
368 ~                     if let Some(text) = entry.details.get(detail.index)
369 ~                         && (text == typed_detail
370 ~                             || typed_detail.contains(text.as_str()))
371 |                         {
372 |                             found = detail.clip_lines.clone();
373 |                             break;
374 ~                         }
    |

error: this `if` statement can be collapsed
   --> src/native/capture/pomodoro_close.rs:385:29
    |
385 | / ...                   if let Some(text) = other.details.get(detail.index)
386 | | ...                   {
387 | | ...                       if text == typed_detail {
388 | | ...                           found = detail.clip_lines.clone();
...   |
391 | | ...                   }
    | |_______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#collapsible_if
help: collapse nested if block
    |
385 ~                             if let Some(text) = other.details.get(detail.index)
386 ~                                 && text == typed_detail {
387 |                                     found = detail.clip_lines.clone();
388 |                                     break;
389 ~                                 }
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:736:6
    |
736 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:776:6
    |
776 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_close.rs:969:6
    |
969 | ) -> Result<CloseSuccessorOutcome, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1509:6
     |
1509 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1545:6
     |
1545 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1717:6
     |
1717 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:1902:6
     |
1902 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2223:6
     |
2223 | ) -> Result<Option<SizedCloseStaging>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2374:6
     |
2374 | ) -> Result<CloseLogClipOutcome, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture/pomodoro_close.rs:2364:1
     |
2364 | / pub(super) fn plan_and_expand_close_log_clips(
2365 | |     log: &mut Vec<capture_language::CloseLogEntry>,
2366 | |     body: &str,
2367 | |     _kind: &CaptureKind,
...    |
2373 | |     warnings: &mut Vec<CaptureWarning>,
2374 | | ) -> Result<CloseLogClipOutcome, CaptureError> {
     | |______________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:2547:6
     |
2547 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3084:6
     |
3084 | ) -> Result<(String, Placement), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3160:6
     |
3160 | ) -> Result<RunningLinkOutcome, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3273:6
     |
3273 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_close.rs:3895:6
     |
3895 | ) -> Result<PlannedCaptureItem, CaptureError> {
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
    --> src/native/capture/pomodoro_link.rs:1029:6
     |
1029 | ) -> Result<(String, Option<MeetFinish>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_link.rs:1074:6
     |
1074 | ) -> Result<CaptureWritePlan, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_link.rs:1881:6
     |
1881 | ) -> Result<&str, CaptureError> {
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
   --> src/native/capture/pomodoro_past.rs:121:6
    |
121 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: manual `!RangeInclusive::contains` implementation
   --> src/native/capture/pomodoro_past.rs:205:24
    |
205 |         if t > 1440 || end > 1440 || end < 0 {
    |                        ^^^^^^^^^^^^^^^^^^^^^ help: use: `!(0..=1440).contains(&end)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_range_contains
    = note: `#[warn(clippy::manual_range_contains)]` on by default

warning: this function has too many arguments (11/7)
   --> src/native/capture/pomodoro_past.rs:231:1
    |
231 | / fn make_member_window(
232 | |     idx: usize,
233 | |     spec: &PomodoroPastSpec,
234 | |     blocks: u32,
...   |
242 | |     now_min: i64,
243 | | ) -> MemberWindow {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_past.rs:575:6
    |
575 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_past.rs:683:6
    |
683 | ) -> Result<PastPreflight, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/pomodoro_past.rs:674:1
    |
674 | / fn compute_clock_preflight(
675 | |     specs: &[PomodoroPastSpec],
676 | |     truncated: NaiveDateTime,
677 | |     today: NaiveDate,
...   |
682 | |     segment: &crate::native::capture_language::PastSegment,
683 | | ) -> Result<PastPreflight, CaptureError> {
    | |________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1032:6
     |
1032 | ) -> Result<Vec<TrimPlan>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1320:6
     |
1320 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1353:6
     |
1353 | ) -> Result<(usize, String, PastTargetSource, Option<String>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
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
    --> src/native/capture/pomodoro_past.rs:1420:6
     |
1420 | ) -> Result<(usize, String, PastTargetSource, Option<String>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1559:6
     |
1559 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1603:6
     |
1603 | ) -> Result<(String, usize, usize, Option<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the variable `idx` is used as a loop counter
    --> src/native/capture/pomodoro_past.rs:1651:5
     |
1651 |     for line in &block_lines {
     |     ^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using: `for (idx, line) in (insert_at..).zip(block_lines.iter())`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#explicit_counter_loop
     = note: `#[warn(clippy::explicit_counter_loop)]` on by default

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_past.rs:1705:6
     |
1705 | ) -> Result<super::plan::PlannedCaptureItem, CaptureError> {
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
   --> src/native/capture/pomodoro_start.rs:922:6
    |
922 | ) -> Result<(String, Placement, usize), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:967:6
    |
967 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/pomodoro_start.rs:993:6
    |
993 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:1331:6
     |
1331 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:1605:6
     |
1605 | ) -> Result<PlannedCaptureItem, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2268:6
     |
2268 | ) -> Result<(), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2371:6
     |
2371 | ) -> Result<String, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2436:6
     |
2436 | ) -> Result<(String, usize, Vec<usize>), CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/pomodoro_start.rs:2612:6
     |
2612 | ) -> Result<PlannedCaptureItem, CaptureError> {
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
   --> src/native/capture/project_note.rs:165:6
    |
165 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/project_note.rs:397:14
    |
397 |         .map(|offset| scheduled_date_string(today, offset))
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:2461:6
     |
2461 | ) -> Result<Vec<ResolvedProjectMove>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:2626:6
     |
2626 | ) -> Result<ProjectMoveExecution, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/capture/project_note.rs:2638:14
     |
2638 |           .map(|movement| {
     |  ______________^
2639 | |             slot_by_source.get(&movement.source_index).copied().ok_or_else(
2640 | |                 || {
2641 | |                     CaptureError::io(
...    |
2646 | |         })
     | |_________^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:3247:6
     |
3247 | ) -> Result<(String, Vec<PlacedProjectLink>), CaptureError> {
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
  --> src/native/capture/record_note.rs:30:6
   |
30 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
  --> src/native/capture/record_note.rs:20:1
   |
20 | / pub(super) fn plan_record_note_item(
21 | |     request: &CaptureRequest,
22 | |     parsed_item: ParsedCaptureItem,
23 | |     now: chrono::NaiveDateTime,
...  |
29 | |     warnings: &mut Vec<CaptureWarning>,
30 | | ) -> Result<PlannedCaptureItem, CaptureError> {
   | |_____________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/record_note.rs:86:6
   |
86 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
  --> src/native/capture/record_note.rs:76:1
   |
76 | / fn plan_record_create_item(
77 | |     request: &CaptureRequest,
78 | |     intent: RecordNoteIntent,
79 | |     clip_sites: Vec<PlannedClipSite>,
...  |
85 | |     warnings: &mut Vec<CaptureWarning>,
86 | | ) -> Result<PlannedCaptureItem, CaptureError> {
   | |_____________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: unneeded late initialization
   --> src/native/capture/record_note.rs:104:5
    |
104 |       let synthetic;
    |       ^^^^^^^^^^^^^^ created here
105 | /     synthetic = records::RecordsConfig {
106 | |         types: vec![record_type.clone()],
107 | |     };
    | |_____^ initialised here
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_late_init
    = note: `#[warn(clippy::needless_late_init)]` on by default
help: move the declaration `synthetic` here
    |
104 ~     
105 ~     let synthetic = records::RecordsConfig {
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:230:6
    |
230 | ) -> Result<Vec<super::output::WalkFileJson>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:397:6
    |
397 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/record_note.rs:388:1
    |
388 | / fn plan_record_update_item(
389 | |     request: &CaptureRequest,
390 | |     intent: RecordNoteIntent,
391 | |     clip_sites: Vec<PlannedClipSite>,
...   |
396 | |     warnings: &mut Vec<CaptureWarning>,
397 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:570:6
    |
570 | ) -> Result<(Vec<PlannedClipSite>, HashMap<usize, Vec<String>>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture/record_note.rs:570:6
    |
570 | ) -> Result<(Vec<PlannedClipSite>, HashMap<usize, Vec<String>>), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/record_note.rs:839:6
    |
839 | ) -> Result<(), CaptureError> {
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
   --> src/native/capture/relation_gesture.rs:354:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
354 | ) -> Result<Option<String>, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:370:32
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
370 | fn note_index(vault: &Path) -> Result<NoteIndex, RelationGestureError> {
    |                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:386:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
386 | ) -> Result<String, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:409:43
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
409 | fn reject_unsupported_note(note: &str) -> Result<(), RelationGestureError> {
    |                                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:468:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
468 | ) -> Result<Option<String>, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:497:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
497 | ) -> Result<CaptureRequest, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:541:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
541 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:721:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
721 | ) -> Result<WritePlan, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relation_gesture.rs:779:6
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
...
779 | ) -> Result<InputSnapshot, RelationGestureError> {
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
   --> src/native/capture/relations_cancel.rs:386:6
    |
386 | ) -> Result<Vec<String>, CaptureError> {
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
   --> src/native/capture/relations_merge.rs:254:6
    |
254 | ) -> Result<TaskLocator, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_merge.rs:294:6
    |
294 | ) -> Result<VaultSnapshot, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/relations_merge.rs:545:6
    |
545 | ) -> Result<(), CaptureError> {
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
   --> src/native/capture/req_choice.rs:128:6
    |
128 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:173:6
    |
173 | ) -> Result<CardPick, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:211:6
    |
211 | ) -> Result<SplitCard, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/req_choice.rs:202:1
    |
202 | / pub(super) fn split_card_selection(
203 | |     owners: &[ReqCloseOwner],
204 | |     offer_keys: &[String],
205 | |     carry: &[String],
...   |
210 | |     req_aware: bool,
211 | | ) -> Result<SplitCard, CaptureError> {
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/req_choice.rs:442:6
    |
442 |   ) -> Result<
    |  ______^
443 | |     (Vec<ReqCloseOwner>, ReqWritePlan, Option<ReqCardTarget>),
444 | |     CaptureError,
445 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/req_close.rs:50:6
   |
50 | ) -> Result<ReqWritePlan, CaptureError> {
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
  --> src/native/capture/snooze.rs:42:6
   |
42 | ) -> Result<(), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:61:6
   |
61 | ) -> Result<SnoozeClock, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:75:6
   |
75 | ) -> Result<ResolvedTime, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/snooze.rs:86:6
   |
86 | ) -> Result<(PathBuf, String), CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:108:6
    |
108 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:132:6
    |
132 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:177:6
    |
177 | ) -> Result<PathBuf, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:196:6
    |
196 | ) -> Result<TaskFact, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/snooze.rs:187:1
    |
187 | / fn task_fact(
188 | |     request: &CaptureRequest,
189 | |     relative: &Path,
190 | |     block_id: &str,
...   |
195 | |     warnings: &mut Vec<CaptureWarning>,
196 | | ) -> Result<TaskFact, CaptureError> {
    | |___________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:275:6
    |
275 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/snooze.rs:266:1
    |
266 | / pub(super) fn add_to_item(
267 | |     request: &CaptureRequest,
268 | |     item: &mut PlannedCaptureItem,
269 | |     clock: SnoozeClock,
...   |
274 | |     warnings: &mut Vec<CaptureWarning>,
275 | | ) -> Result<(), CaptureError> {
    | |_____________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:356:6
    |
356 | ) -> Result<PlannedCaptureItem, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/snooze.rs:346:1
    |
346 | / pub(super) fn plan_existing(
347 | |     request: &CaptureRequest,
348 | |     parsed: &ParsedCaptureText,
349 | |     block_id: &str,
...   |
355 | |     warnings: &mut Vec<CaptureWarning>,
356 | | ) -> Result<PlannedCaptureItem, CaptureError> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:447:6
    |
447 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/snooze.rs:523:6
    |
523 | ) -> Result<(), CaptureError> {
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
  --> src/native/capture/sub_bullet.rs:51:6
   |
51 | ) -> Result<CaptureWritePlan, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
  --> src/native/capture/sub_bullet.rs:42:1
   |
42 | / pub(super) fn plan_sub_bullet_capture(
43 | |     planner: &mut CaptureBatchPlanner,
44 | |     bob_dir: &Path,
45 | |     target: &Path,
...  |
50 | |     warnings: &mut Vec<CaptureWarning>,
51 | | ) -> Result<CaptureWritePlan, CaptureError> {
   | |___________________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:230:6
    |
230 | ) -> Result<(CaptureWritePlan, RequirementWriteJson), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/sub_bullet.rs:221:1
    |
221 | / pub(super) fn plan_insert_reqs_capture(
222 | |     planner: &mut CaptureBatchPlanner,
223 | |     bob_dir: &Path,
224 | |     target: &Path,
...   |
229 | |     dry_run: bool,
230 | | ) -> Result<(CaptureWritePlan, RequirementWriteJson), CaptureError> {
    | |___________________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:308:6
    |
308 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:319:6
    |
319 | ) -> Result<&'a note_tasks::NoteTask, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:391:6
    |
391 | ) -> Result<CaptureWritePlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:435:6
    |
435 | ) -> Result<CaptureWritePlan, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
   --> src/native/capture/sub_bullet.rs:425:1
    |
425 | / fn plan_prj_section_capture(
426 | |     planner: &mut CaptureBatchPlanner,
427 | |     bob_dir: &Path,
428 | |     target: &Path,
...   |
434 | |     warnings: &mut Vec<CaptureWarning>,
435 | | ) -> Result<CaptureWritePlan, CaptureError> {
    | |___________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/sub_bullet.rs:721:6
    |
721 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/task_complete.rs:52:6
   |
52 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_complete.rs:186:6
    |
186 | ) -> Result<CompleteExistingTaskOutcome, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_complete.rs:985:6
    |
985 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_complete.rs:1252:6
     |
1252 | ) -> Result<Vec<(PathBuf, String)>, CaptureError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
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
   --> src/native/capture/task_theme.rs:311:10
    |
311 |     ) -> Result<(), CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:328:10
    |
328 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:361:10
    |
361 |     ) -> Result<ExistingTypeMarkerApplication, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:502:10
    |
502 |     ) -> Result<ExistingTypeMarkerApplication, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:626:10
    |
626 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:671:10
    |
671 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:818:10
    |
818 |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture/task_theme.rs:809:5
    |
809 | /     fn apply_theme_change(
810 | |         &self,
811 | |         planner: &mut CaptureBatchPlanner,
812 | |         target: &Path,
...   |
817 | |         started: bool,
818 | |     ) -> Result<Option<AppliedLanding>, CaptureError> {
    | |_____________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:865:10
    |
865 |     ) -> Result<Option<super::meet_event_run::MeetFinish>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/capture/task_theme.rs:880:27
    |
880 |           let Some(entry) = scan
    |  ___________________________^
881 | |             .entries
882 | |             .iter()
883 | |             .filter(|entry| entry.line <= link_one_based)
884 | |             .last()
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
    = note: `#[warn(clippy::double_ended_iterator_last)]` on by default
help: try
    |
884 -             .last()
884 +             .next_back()
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:917:10
    |
917 |     ) -> Result<Option<usize>, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/task_theme.rs:974:10
    |
974 |     ) -> Result<String, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_theme.rs:1224:10
     |
1224 |     ) -> Result<Option<AppliedMerge>, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/task_theme.rs:1289:10
     |
1289 |     ) -> Result<Option<AppliedRelocation>, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture/task_theme.rs:1279:5
     |
1279 | /     pub(super) fn relocate_for_retype(
1280 | |         &mut self,
1281 | |         planner: &mut CaptureBatchPlanner,
1282 | |         task_path: &Path,
...    |
1288 | |         warnings: &mut Vec<CaptureWarning>,
1289 | |     ) -> Result<Option<AppliedRelocation>, CaptureError> {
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

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/transfer.rs:69:6
   |
69 | ) -> Result<PlannedCaptureItem, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:660:6
    |
660 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:686:6
    |
686 | ) -> Result<(), CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/transfer.rs:751:6
    |
751 |   ) -> Result<
    |  ______^
752 | |     (
753 | |         RelationMergeOutput,
754 | |         Vec<crate::native::task_move::transplant::RepairedFile>,
755 | |     ),
756 | |     CaptureError,
757 | | > {
    | |_^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mod.rs:240:6
    |
240 | ) -> Result<String, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/mod.rs:443:6
    |
443 | ) -> Result<CaptureResult, CaptureError> {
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
   --> src/native/capture_caret_goto.rs:392:10
    |
392 |           .filter_map(|hit| {
    |  __________^
393 | |             let line = lines.get(hit.line_index).copied().unwrap_or("");
394 | |             Some(row_from_hit(
395 | |                 note_path,
...   |
405 | |             ))
406 | |         })
    | |__________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_filter_map
    = note: `#[warn(clippy::unnecessary_filter_map)]` on by default

warning: this function has too many arguments (10/7)
   --> src/native/capture_caret_goto.rs:410:1
    |
410 | / fn row_from_hit(
411 | |     note_path: &str,
412 | |     abs: &Path,
413 | |     contents: &str,
...   |
420 | |     archived: bool,
421 | | ) -> GotoRow {
    | |____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/capture_caret_goto.rs:531:1
    |
531 | / fn suggestions_for(
532 | |     bob_dir: &Path,
533 | |     route: &str,
534 | |     note_path: &str,
...   |
540 | |     settings: &note_tasks::NoteTaskSettings,
541 | | ) -> Vec<GotoSuggestion> {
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
  --> src/native/capture_complete/auto_apply.rs:54:13
   |
54 | /             !row.requires_name
55 | |                 && !(row.state == PomodoroState::Open
56 | |                     && row.time_range.is_some())
   | |________________________________________________^ help: try: `!(row.requires_name || row.state == PomodoroState::Open && row.time_range.is_some())`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (9/7)
  --> src/native/capture_complete/auto_apply.rs:72:1
   |
72 | / pub(super) fn decorate(
73 | |     candidates: &mut Candidates,
74 | |     configured: Option<&[ConfiguredType]>,
75 | |     today: &[TodayName],
...  |
81 | |     editor_options: &EditorParseOptions<'_>,
82 | | ) -> Option<AutoApply> {
   | |______________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/capture_complete/auto_apply.rs:448:17
    |
448 | /                 !row.requires_name
449 | |                     && !row.hidden
450 | |                     && !(row.state == PomodoroState::Open
451 | |                         && row.time_range.is_some())
452 | |                     && row.name.as_deref().is_some_and(|name| {
453 | |                         normalize_component(name) == target.key
454 | |                     })
    | |______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
448 ~                 !(row.requires_name || row.hidden || !row.name.as_deref().is_some_and(|name| {
449 +                         normalize_component(name) == target.key
450 +                     }) || row.state == PomodoroState::Open && row.time_range.is_some())
    |

warning: this boolean expression can be simplified
   --> src/native/capture_complete/auto_apply.rs:448:17
    |
448 | /                 !row.requires_name
449 | |                     && !row.hidden
450 | |                     && !(row.state == PomodoroState::Open
451 | |                         && row.time_range.is_some())
    | |____________________________________________________^ help: try: `!(row.requires_name || row.hidden || row.state == PomodoroState::Open && row.time_range.is_some())`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this function has too many arguments (8/7)
   --> src/native/capture_complete/auto_apply.rs:488:1
    |
488 | / fn reparse_matches(
489 | |     before_text: &str,
490 | |     after_text: &str,
491 | |     field: &CompletionField,
...   |
496 | |     options: &EditorParseOptions<'_>,
497 | | ) -> bool {
    | |_________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/capture_complete/candidates.rs:2063:1
     |
2063 | / fn relationship_disabled_reason(
2064 | |     bob_dir: &Path,
2065 | |     discovered: &capture_dependency_tasks::DependencyTaskResult,
2066 | |     graph: &HashMap<
...    |
2075 | |     blocked_tasks: &[ResolvedRelationshipEntry],
2076 | | ) -> Option<String> {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/capture_complete/candidates.rs:2560:1
     |
2560 | / pub(super) fn relation_candidates(
2561 | |     bob_dir: &Path,
2562 | |     query: &str,
2563 | |     direction: RelationDirection,
...    |
2570 | |     closed_tasks: bool,
2571 | | ) -> (Candidates, Vec<String>, Option<usize>) {
     | |_____________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_complete/candidates.rs:2807:6
     |
2807 |   ) -> (
     |  ______^
2808 | |     HashMap<capture_dependency_tasks::TaskIdentity, TaskLinks>,
2809 | |     Vec<String>,
2810 | |     Vec<(String, usize)>,
2811 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (10/7)
   --> src/native/capture_complete/directives.rs:528:1
    |
528 | / fn candidate(
529 | |     token: &str,
530 | |     name: String,
531 | |     summary: String,
...   |
538 | |     cursor_after: usize,
539 | | ) -> DirectiveCandidate {
    | |_______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `map(..).flatten()` on `Option`
    --> src/native/capture_complete/directives.rs:1400:10
     |
1400 |           .map(|line| {
     |  __________^
1401 | |             crate::native::freshness::placement::read_freshness(
1402 | |                 line.text,
1403 | |                 request.today,
...    |
1406 | |         })
1407 | |         .flatten();
     | |__________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_flatten
     = note: `#[warn(clippy::map_flatten)]` on by default
help: try replacing `map` with `and_then` and remove the `.flatten()`
     |
1400 ~         .and_then(|line| {
1401 +             crate::native::freshness::placement::read_freshness(
1402 +                 line.text,
1403 +                 request.today,
1404 +             )
1405 +             .refresh
1406 ~         });
     |

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/capture_complete/records.rs:1210:9
     |
1210 |         &[spelling.clone()],
     |         ^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&spelling)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this function has too many arguments (8/7)
   --> src/native/capture_complete/theme_menu.rs:206:1
    |
206 | / pub(super) fn compose_task_aware(
207 | |     scan: &PomodoroScan,
208 | |     query: &str,
209 | |     catalog: Option<&Catalog>,
...   |
214 | |     next_up_line: Option<usize>,
215 | | ) -> Vec<PomodoroNameCandidate> {
    | |_______________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/capture_complete/theme_menu.rs:281:16
    |
281 |               || !row
    |  ________________^
282 | |                 .name
283 | |                 .as_deref()
284 | |                 .is_some_and(|name| normalize_component(name) == key)
    | |_____________________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
281 ~             || row
282 +                 .name
283 +                 .as_deref().is_none_or(|name| normalize_component(name) != key)
    |

warning: the loop variable `idx` is used to index `lines`
   --> src/native/capture_drawers.rs:974:16
    |
974 |     for idx in start_idx..end_idx.min(lines.len()) {
    |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
974 -     for idx in start_idx..end_idx.min(lines.len()) {
974 +     for (idx, <item>) in lines.iter().enumerate().take(end_idx.min(lines.len())).skip(start_idx) {
    |

warning: the following explicit lifetimes could be elided: 'a
    --> src/native/capture_drawers.rs:1211:35
     |
1211 | pub(crate) fn rank_drawer_catalog<'a>(
     |                                   ^^
1212 |     records: &'a BTreeMap<String, DrawerCatalogRecord>,
     |               ^^
1213 | ) -> Vec<&'a DrawerCatalogRecord> {
     |           ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
     = note: `#[warn(clippy::needless_lifetimes)]` on by default
help: elide the lifetimes
     |
1211 ~ pub(crate) fn rank_drawer_catalog(
1212 ~     records: &BTreeMap<String, DrawerCatalogRecord>,
1213 ~ ) -> Vec<&DrawerCatalogRecord> {
     |

warning: called `filter(..).next_back()` on an `DoubleEndedIterator`. This is more succinctly expressed by calling `.rfind(..)` instead
    --> src/native/capture_drawers.rs:1668:5
     |
1668 | /     direct_child_list_indexes(&lines, drawer.line_index(), drawer.block_end)
1669 | |         .into_iter()
1670 | |         .filter(|&index| line_start(&lines, index) < insertion.offset)
1671 | |         .filter(|&index| {
1672 | |             parse_managed_task_log_marker(lines[index].text).is_none()
1673 | |         })
1674 | |         .next_back()
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#filter_next
     = note: `#[warn(clippy::filter_next)]` on by default

error: this `if` statement can be collapsed
   --> src/native/capture_language/clip_placement.rs:489:5
    |
489 | /     if is_note_section {
490 | |         if let Some(parts) =
491 | |             super::drawer_bullet::bold_container_parts(&bullet.body, 0)
...   |
495 | |     }
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#collapsible_if
help: collapse nested if block
    |
489 ~     if is_note_section
490 ~         && let Some(parts) =
491 |             super::drawer_bullet::bold_container_parts(&bullet.body, 0)
492 |         {
493 |             return format!("## {}", short_body(&parts.title));
494 ~         }
    |

warning: found call to `str::trim` before `str::split_whitespace`
    --> src/native/capture_language/clip_placement.rs:1343:22
     |
1343 |                       .trim()
     |  ______________________^
1344 | |                     .split_whitespace()
     | |_____________________^ help: remove `trim()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace
     = note: `#[warn(clippy::trim_split_whitespace)]` on by default

warning: found call to `str::trim` before `str::split_whitespace`
    --> src/native/capture_language/clip_placement.rs:1439:26
     |
1439 |                           .trim()
     |  __________________________^
1440 | |                         .split_whitespace()
     | |_________________________^ help: remove `trim()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/clip_placement.rs:1528:1
     |
1528 | / pub(crate) fn finish_line_owned_clips(
1529 | |     parsed: &mut ParsedCaptureText,
1530 | |     parent_line: usize,
1531 | |     parent_start: usize,
...    |
1536 | |     is_template: bool,
1537 | | ) -> Result<Vec<ClipSitePlacement>, ClipRefusal> {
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
    --> src/native/capture_language/completion.rs:1408:19
     |
1408 |     let mut rel = (base_end - token_start) as usize;
     |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `(base_end - token_start)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_cast

warning: the following explicit lifetimes could be elided: 'i
    --> src/native/capture_language/completion.rs:1780:29
     |
1780 | fn merge_in_completion_slot<'i, 's>(
     |                             ^^
1781 |     item: &'i CaptureItem<'s>,
     |            ^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
     |
1780 ~ fn merge_in_completion_slot<'s>(
1781 ~     item: &CaptureItem<'s>,
     |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_language/draft.rs:2254:22
     |
2254 |       let mut targets: Vec<(
     |  ______________________^
2255 | |         String,
2256 | |         String,
2257 | |         &'static str,
2258 | |         Option<(usize, usize)>,
2259 | |     )> = Vec::new();
     | |______^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/capture_language/draft.rs:2529:6
     |
2529 |   ) -> Result<
     |  ______^
2530 | |     Vec<(
2531 | |         ParsedCaptureText,
2532 | |         Option<RefParentSource>,
...    |
2535 | |     TemplateCodedError,
2536 | | > {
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
   --> src/native/capture_language/editor_model.rs:903:1
    |
903 | / pub(super) enum TokenParse {
904 | |     Marker(MarkerParse),
    | |     ------------------- the largest variant contains at least 520 bytes
905 | |     Invalid(Diagnostic),
    | |     ------------------- the second-largest variant contains at least 136 bytes
906 | | }
    | |_^ the entire enum is at least 520 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
    = note: `#[warn(clippy::large_enum_variant)]` on by default
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
904 -     Marker(MarkerParse),
904 +     Marker(Box<MarkerParse>),
    |

warning: this function has too many arguments (8/7)
   --> src/native/capture_language/editor_parse.rs:165:1
    |
165 | / pub(super) fn parse_editor_line_with<'a>(
166 | |     mut tokens: Vec<Token<'a>>,
167 | |     line_text: &str,
168 | |     line_base: usize,
...   |
173 | |     priority_level_count: Option<u32>,
174 | | ) -> LineEditorParse<'a> {
    | |________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/editor_parse.rs:3383:1
     |
3383 | / fn empty_editor_item(
3384 | |     item: &CaptureItem<'_>,
3385 | |     mode: EditorMode,
3386 | |     route: Option<String>,
...    |
3391 | |     diagnostics: Vec<Diagnostic>,
3392 | | ) -> EditorItemParse {
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/capture_language/editor_parse.rs:4282:1
     |
4282 | / fn attach_drawer_bullet_metadata(
4283 | |     item: &CaptureItem<'_>,
4284 | |     mode: &mut EditorMode,
4285 | |     parent_body: &str,
...    |
4292 | |     directive_occurrences: &[super::directive::DirectiveOccurrence],
4293 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: found call to `str::trim_start` before `str::split_whitespace`
    --> src/native/capture_language/editor_parse.rs:5047:35
     |
5047 |         let mut words = body_text.trim_start().split_whitespace();
     |                                   ^^^^^^^^^^^^^ help: remove `trim_start()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/editor_parse.rs:6070:5
     |
6070 |     seen.clip = has_clip;
     |     ^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::editor_parse::SeenMarkers { clip: has_clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/editor_parse.rs:6069:5
     |
6069 |     let mut seen = SeenMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default
     = note: `#[warn(clippy::field_reassign_with_default)]` on by default

warning: this function has too many arguments (9/7)
   --> src/native/capture_language/editor_pomodoro.rs:305:1
    |
305 | / pub(super) fn parse_editor_named_start_item<'a>(
306 | |     item: &CaptureItem<'a>,
307 | |     parent_trimmed: &str,
308 | |     suffix: String,
...   |
314 | |     spelling: NameSpelling,
315 | | ) -> Option<EditorItemOutcome<'a>> {
    | |__________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/editor_pomodoro.rs:3432:1
     |
3432 | / fn editor_past_outcome<'a>(
3433 | |     item: &CaptureItem<'a>,
3434 | |     parent_trimmed: &str,
3435 | |     mode: EditorMode,
...    |
3440 | |     diagnostics: Vec<Diagnostic>,
3441 | | ) -> EditorItemOutcome<'a> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture_language/item.rs:224:6
    |
224 |   ) -> Option<
    |  ______^
225 | |     Result<
226 | |         (
227 | |             LineOutcome<'a>,
...   |
232 | |     >,
233 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture_language/item.rs:326:6
    |
326 |   ) -> Option<
    |  ______^
327 | |     Result<
328 | |         (
329 | |             LineOutcome<'a>,
...   |
334 | |     >,
335 | | > {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/item.rs:1438:1
     |
1438 | / fn parse_list_bullet_item<'a>(
1439 | |     item: &CaptureItem<'a>,
1440 | |     clip: Option<ClipRequest>,
1441 | |     note: bool,
...    |
1446 | |     allow_empty_clip_slot: bool,
1447 | | ) -> Result<ParsedCaptureItemOutcome<'a>, CaptureItemParseError> {
     | |________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/item.rs:1682:5
     |
1682 |     aggregate.clip = clip;
     |     ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::line::AggregateMarkers { clip: clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/item.rs:1681:5
     |
1681 |     let mut aggregate = AggregateMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: found call to `str::trim_start` before `str::split_whitespace`
    --> src/native/capture_language/item.rs:1548:35
     |
1548 |         let mut words = body_text.trim_start().split_whitespace();
     |                                   ^^^^^^^^^^^^^ help: remove `trim_start()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#trim_split_whitespace

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/item.rs:2679:1
     |
2679 | / fn parse_capture_item_masked<'a>(
2680 | |     item: &CaptureItem<'a>,
2681 | |     forced_route: Option<&str>,
2682 | |     forced_section: Option<&str>,
...    |
2688 | |     directive_occurrences: &[super::directive::DirectiveOccurrence],
2689 | | ) -> Result<ParsedCaptureItemOutcome<'a>, String> {
     | |_________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/item.rs:3218:5
     |
3218 |     aggregate.clip = clip;
     |     ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::line::AggregateMarkers { clip: clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/item.rs:3217:5
     |
3217 |     let mut aggregate = AggregateMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/item.rs:4253:1
     |
4253 | / pub(super) fn resolve_sub_bullet_kind(
4254 | |     kind: CaptureKind,
4255 | |     parent_body_is_empty: bool,
4256 | |     sub_bullets_is_empty: bool,
...    |
4262 | |     route: Option<&str>,
4263 | | ) -> Result<CaptureKind, String> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/item.rs:5972:1
     |
5972 | / pub(super) fn named_shape_error_with_drop(
5973 | |     token: &str,
5974 | |     suffix: &str,
5975 | |     name: &str,
...    |
5980 | |     is_literal: bool,
5981 | | ) -> String {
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
   --> src/native/capture_language/record.rs:95:1
    |
 95 | /   pub(crate) enum PerRouteDecision {
 96 | | /     AlbumValid {
 97 | | |         record_type: RecordType,
 98 | | |         album: AlbumRouteMeta,
 99 | | |     },
    | | |_____- the largest variant contains at least 272 bytes
100 | | /     AlbumInvalid {
101 | | |         paths: Vec<String>,
102 | | |         findings: Vec<AlbumFinding>,
103 | | |     },
    | | |_____- the second-largest variant contains at least 48 bytes
...   |
107 | |       },
108 | |   }
    | |___^ the entire enum is at least 272 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
 97 -         record_type: RecordType,
 97 +         record_type: Box<RecordType>,
    |

warning: large size difference between variants
   --> src/native/capture_language/record.rs:365:1
    |
365 | /  pub(crate) enum RecordClaim {
366 | |      Note(RecordNoteIntent),
    | |      ---------------------- the largest variant contains at least 288 bytes
367 | |/     Refused {
368 | ||         code: &'static str,
369 | ||         message: String,
370 | ||         span: Option<(usize, usize)>,
371 | ||     },
    | ||_____- the second-largest variant contains at least 64 bytes
372 | |  }
    | |__^ the entire enum is at least 288 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
366 -     Note(RecordNoteIntent),
366 +     Note(Box<RecordNoteIntent>),
    |

warning: large size difference between variants
   --> src/native/capture_language/record.rs:687:1
    |
687 | / enum RouteResolution {
688 | |     /// A configured folder: claim creation.
689 | |     Configured,
    | |     ---------- the second-largest variant carries no data at all
690 | |     /// A teaching refusal (type id or existing
691 | |     /// non-record folder).
692 | |     Refused(RecordClaim),
    | |     -------------------- the largest variant contains at least 288 bytes
693 | |     /// An unknown folder: stay literal task text.
694 | |     Literal,
695 | | }
    | |_^ the entire enum is at least 288 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
692 -     Refused(RecordClaim),
692 +     Refused(Box<RecordClaim>),
    |

warning: this function has too many arguments (8/7)
    --> src/native/capture_language/record.rs:1229:1
     |
1229 | / fn note_line(
1230 | |     body: &str,
1231 | |     body_start: usize,
1232 | |     line_start: usize,
...    |
1237 | |     clip_range: Option<(usize, usize)>,
1238 | | ) -> RecordNoteLine {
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
    --> src/native/capture_language/rewrite.rs:2733:8
     |
2733 |       if !raw_text[..run_start]
     |  ________^
2734 | |         .chars()
2735 | |         .next_back()
2736 | |         .is_some_and(|before| !before.is_whitespace())
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
2733 ~     if raw_text[..run_start]
2734 +         .chars()
2735 +         .next_back().is_none_or(|before| before.is_whitespace())
     |

warning: this function has too many arguments (9/7)
    --> src/native/capture_language/rewrite.rs:2948:1
     |
2948 | / fn candidate_selects_plain_marker(
2949 | |     candidate: &str,
2950 | |     start: usize,
2951 | |     end: usize,
...    |
2957 | |     id_part: &str,
2958 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/capture_language/target_runs.rs:482:12
    |
482 |           }) {
    |  ____________^
483 | |             break;
484 | |         } else {
    | |_________^
    |
note: same as this
   --> src/native/capture_language/target_runs.rs:484:16
    |
484 |           } else {
    |  ________________^
485 | |             break;
486 | |         }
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
    = note: `#[warn(clippy::redundant_pattern_matching)]` on by default

warning: this `if` has identical blocks
   --> src/native/capture_language/type_marker.rs:461:45
    |
461 |           } else if lex.decoded.contains('+') {
    |  _____________________________________________^
462 | |             (
463 | |                 TypeMarkerOccurrence::Invalid {
464 | |                     span: start..raw_end,
...   |
469 | |         } else if marker_end != raw_end {
    | |_________^
    |
note: same as this
   --> src/native/capture_language/type_marker.rs:469:41
    |
469 |           } else if marker_end != raw_end {
    |  _________________________________________^
470 | |             (
471 | |                 TypeMarkerOccurrence::Invalid {
472 | |                     span: start..raw_end,
...   |
477 | |         } else {
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: this function has too many arguments (8/7)
    --> src/native/capture_parse.rs:3111:1
     |
3111 | / fn refusal_diagnostic(
3112 | |     spans: &[Span],
3113 | |     mode: EditorMode,
3114 | |     pomodoro_start: &Option<PomodoroStartSpec>,
...    |
3119 | |     source: &str,
3120 | | ) -> Option<Diagnostic> {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/capture_pomodoro_close/ledger.rs:806:24
    |
806 |       let Some(anchor) = scan
    |  ________________________^
807 | |         .entries
808 | |         .iter()
809 | |         .filter(|entry| {
...   |
812 | |         })
813 | |         .last()
    | |_______________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
813 -         .last()
813 +         .next_back()
    |

warning: large size difference between variants
   --> src/native/capture_pomodoro_close/linked_tasks.rs:158:1
    |
158 | / pub(crate) enum PomodoroCloseOutcome {
159 | |     Close(PomodoroClosePlan),
    | |     ------------------------ the largest variant contains at least 712 bytes
160 | |     Reset(super::reset::ResetPlan),
    | |     ------------------------------ the second-largest variant contains at least 144 bytes
161 | | }
    | |_^ the entire enum is at least 712 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
159 -     Close(PomodoroClosePlan),
159 +     Close(Box<PomodoroClosePlan>),
    |

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:325:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
325 |     ) -> Result<Option<String>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:372:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
372 |     ) -> Result<Option<TaskKey>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:560:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
560 |     ) -> Result<Option<NoteTask>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:577:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
577 |     ) -> Result<bool, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:597:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
597 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:620:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
620 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:683:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
683 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:757:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
757 |     ) -> Result<BTreeSet<usize>, PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:911:10
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
911 |     ) -> Result<(), PomodoroClosePlanError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture_pomodoro_close/linked_tasks.rs:989:6
    |
153 |     Selection(CloseSelectionError),
    |     ------------------------------ the largest variant contains at least 128 bytes
...
989 | ) -> Result<PomodoroCloseOutcome, PomodoroClosePlanError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1014:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1014 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1043:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1043 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1034:1
     |
1034 | / pub(crate) fn plan_pomodoro_close_for_entry<V: CloseVault>(
1035 | |     day_path: &Path,
1036 | |     day_contents: &str,
1037 | |     entry: &RunningPomodoro,
...    |
1042 | |     policy: LedgerClosePolicy,
1043 | | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1070:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1070 | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (9/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1060:1
     |
1060 | / pub(crate) fn plan_pomodoro_close_for_entry_at<V: CloseVault>(
1061 | |     day_path: &Path,
1062 | |     day_contents: &str,
1063 | |     entry: &RunningPomodoro,
...    |
1069 | |     policy: LedgerClosePolicy,
1070 | | ) -> Result<PomodoroClosePlan, PomodoroClosePlanError> {
     | |______________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1365:1
     |
1365 | / fn resolve_close_clock_fact<V: CloseVault, S: HomeSource>(
1366 | |     vault: &V,
1367 | |     resolver: &mut HomeResolver<S>,
1368 | |     events: &[EventNoteRow],
...    |
1374 | |     all_settings: &NoteTaskSettings,
1375 | | ) -> CloseClockFact {
     | |___________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture_pomodoro_close/linked_tasks.rs:1780:6
     |
 153 |     Selection(CloseSelectionError),
     |     ------------------------------ the largest variant contains at least 128 bytes
...
1780 | ) -> Result<(), PomodoroClosePlanError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: try reducing the size of `native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError`, for example by boxing large elements or replacing it with `Box<native::capture_pomodoro_close::linked_tasks::PomodoroClosePlanError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/capture_pomodoro_start.rs:409:1
    |
409 | / fn resolve_clock_fact<V: CloseVault + ?Sized, S: HomeSource>(
410 | |     vault: Option<&V>,
411 | |     resolver: Option<&mut HomeResolver<S>>,
412 | |     events: &[EventNoteRow],
...   |
417 | |     all_settings: &note_tasks::NoteTaskSettings,
418 | | ) -> CountedLinkFact {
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
   --> src/native/capture_record.rs:405:9
    |
405 |           let synthetic;
    |           ^^^^^^^^^^^^^^ created here
406 | /         synthetic = records::RecordsConfig {
407 | |             types: vec![record_type.clone()],
408 | |         };
    | |_________^ initialised here
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_late_init
help: move the declaration `synthetic` here
    |
405 ~         
406 ~         let synthetic = records::RecordsConfig {
    |

warning: this function has too many arguments (13/7)
   --> src/native/capture_related/corpus.rs:229:1
    |
229 | / fn collect_from_note(
230 | |     _bob_dir: &Path,
231 | |     relative: &str,
232 | |     absolute: &Path,
...   |
242 | |     _warnings: &mut Vec<String>,
243 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/corpus.rs:322:1
    |
322 | / fn collect_from_archives(
323 | |     bob_dir: &Path,
324 | |     settings: &note_tasks::NoteTaskSettings,
325 | |     today: NaiveDate,
...   |
330 | |     warnings: &mut Vec<String>,
331 | | ) {
    | |_^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/draft.rs:500:1
    |
500 | / fn draft_match(
501 | |     ranked: bands::RankedMatch<'_>,
502 | |     item: &EditorItemParse,
503 | |     draft: &str,
...   |
508 | |     index: &NoteIndex,
509 | | ) -> RelatedMatch {
    | |_________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/capture_related/draft.rs:637:1
    |
637 | / fn verify_link_action(
638 | |     action: &str,
639 | |     item: &EditorItemParse,
640 | |     draft: &str,
...   |
645 | |     options: &EditorParseOptions<'_>,
646 | | ) -> bool {
    | |_________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/capture_related/tokenize.rs:260:54
    |
260 |           if prev.is_lowercase() && cur.is_uppercase() {
    |  ______________________________________________________^
261 | |             starts.push(chars[i].0);
262 | |         } else if prev.is_uppercase()
    | |_________^
    |
note: same as this
   --> src/native/capture_related/tokenize.rs:265:9
    |
265 | /         {
266 | |             starts.push(chars[i].0);
267 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: stripping a prefix manually
   --> src/native/capture_related/tokenize.rs:382:21
    |
382 |         let close = rest[2..].find("]]")?;
    |                     ^^^^^^^^^
    |
note: the prefix was tested here
   --> src/native/capture_related/tokenize.rs:381:5
    |
381 |     if rest.starts_with("[[") {
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_prefix` method
    |
381 ~     if let Some(<stripped>) = rest.strip_prefix("[[") {
382 ~         let close = <stripped>.find("]]")?;
    |

warning: manual implementation of `Option::map`
   --> src/native/capture_rewrite.rs:511:13
    |
511 | /             match album_alias {
512 | |                 Some(route) => {
513 | |                     Some(super::capture_record::record_policy_for_draft(
514 | |                         &bob_env::bob_dir(),
...   |
518 | |                 None => None,
519 | |             }
    | |_____________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_map
    = note: `#[warn(clippy::manual_map)]` on by default
help: try
    |
511 ~             album_alias.map(|route| super::capture_record::record_policy_for_draft(
512 +                         &bob_env::bob_dir(),
513 +                         &format!("@{route}/"),
514 +                     ))
    |

warning: struct pattern is not needed for a unit variant
  --> src/native/capture_shape.rs:56:36
   |
56 |         | CaptureKind::PomodoroNote { .. } => CaptureShape::Note,
   |                                    ^^^^^^^ help: remove the struct pattern
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unneeded_struct_pattern
   = note: `#[warn(clippy::unneeded_struct_pattern)]` on by default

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
   --> src/native/collect_done/pair.rs:598:10
    |
598 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/pair.rs:617:10
    |
617 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/collect_done/pair.rs:636:10
    |
636 |     ) -> io::Result<(Option<Self>, Vec<(PathBuf, String)>)>
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1195:21
     |
1195 |                     &[archive.clone()],
     |                     ^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(archive)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1223:21
     |
1223 |                     &[source.clone()],
     |                     ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(source)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1245:21
     |
1245 |                     &[archive.clone()],
     |                     ^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(archive)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/collect_done/pair.rs:1261:21
     |
1261 |                     &[source.clone()],
     |                     ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(source)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/day_span/start_now.rs:54:21
   |
54 |     let mut groups: Vec<(i64, i64, Option<(i64, i64)>)> = Vec::new();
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
    = note: `#[warn(clippy::unnecessary_sort_by)]` on by default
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
    --> src/native/dependent_moves/policy.rs:1591:1
     |
1591 | / fn push_stay(
1592 | |     stayed: &mut Vec<StayedRow>,
1593 | |     stay_meta: &mut Vec<((PathBuf, String), FrozenOccurrence)>,
1594 | |     stay_warnings: &mut Vec<StayWarning>,
...    |
1600 | |     message: &str,
1601 | | ) {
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
   --> src/native/prose/section_model.rs:493:6
    |
493 | ) -> Result<usize, SectionRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/gcal/ack.rs:1076:1
     |
1076 | / fn select_candidate(
1077 | |     args: &AckArgs,
1078 | |     config: &GcalConfig,
1079 | |     vault: &Path,
...    |
1084 | |     warnings: &mut Vec<String>,
1085 | | ) -> Result<NoteCandidate, GcalError> {
     | |_____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/ack.rs:1381:1
     |
1381 | / fn print_selected_result(
1382 | |     args: &AckArgs,
1383 | |     config: &GcalConfig,
1384 | |     candidate: &NoteCandidate,
...    |
1389 | |     warnings: &[String],
1390 | | ) -> Result<(), GcalError> {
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

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:93:1
    |
 93 | / pub(super) fn write_one<S: HomeSource>(
 94 | |     args: &NoteArgs,
 95 | |     config: &GcalConfig,
 96 | |     vault: &std::path::Path,
...   |
101 | |     related_days: Vec<NaiveDate>,
102 | | ) -> Result<WriteOutcome, GcalError> {
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:361:1
    |
361 | / pub(crate) fn save_session_note<S: HomeSource>(
362 | |     candidate: &NoteCandidate,
363 | |     vault: &std::path::Path,
364 | |     config: &GcalConfig,
...   |
369 | |     related_days: &[chrono::NaiveDate],
370 | | ) -> Result<SessionNoteSave, GcalError> {
    | |_______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note/write.rs:656:1
    |
656 | / pub(crate) fn rebuild_candidate<S: HomeSource>(
657 | |     original: &NoteCandidate,
658 | |     config: &GcalConfig,
659 | |     vault: &std::path::Path,
...   |
664 | |     replacement: Option<&str>,
665 | | ) -> Result<NoteCandidate, GcalError> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the loop variable `index` is used to index `tokens`
    --> src/native/gcal/note/write.rs:1253:22
     |
1253 |         for index in cursor..tokens.len() {
     |                      ^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
     |
1253 -         for index in cursor..tokens.len() {
1253 +         for (index, <item>) in tokens.iter().enumerate().skip(cursor) {
     |

warning: `format!` in `format!` args
    --> src/native/gcal/note/write.rs:1353:17
     |
1353 | /                 format!(
1354 | |                     "{} and {} set different {} buffer values",
1355 | |                     format!("{}{}", side.sign(), previous.minutes),
1356 | |                     format!("{}{}", side.sign(), minutes),
1357 | |                     side.name()
1358 | |                 ),
     | |_________________^
     |
     = help: combine the `format!(..)` arguments with the outer `format!(..)` call
     = help: or consider changing `format!` to `format_args!`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: this function has too many arguments (13/7)
    --> src/native/gcal/note/write.rs:1652:1
     |
1652 | / fn print_result(
1653 | |     args: &NoteArgs,
1654 | |     candidate: &NoteCandidate,
1655 | |     scope: NoteScope,
...    |
1665 | |     newly_acked: bool,
1666 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/gcal/note.rs:589:1
    |
589 | / pub(crate) fn fetch_candidates<S: HomeSource>(
590 | |     config: &GcalConfig,
591 | |     vault: &std::path::Path,
592 | |     resolver: &mut HomeResolver<S>,
...   |
598 | |     day_filter: Option<NaiveDate>,
599 | | ) -> Result<(Vec<NoteCandidate>, Vec<String>), GcalError> {
    | |_________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/gcal/note.rs:804:1
    |
804 | / pub(crate) fn lookup_exact<S: HomeSource>(
805 | |     config: &GcalConfig,
806 | |     vault: &std::path::Path,
807 | |     resolver: &mut HomeResolver<S>,
...   |
812 | |     pinned: Option<&str>,
813 | | ) -> Result<(Option<NoteCandidate>, Vec<String>), GcalError> {
    | |____________________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this expression can be written more simply using `.retain()`
    --> src/native/gcal/note.rs:1077:9
     |
1077 | /         listed = listed
1078 | |             .into_iter()
1079 | |             .filter(|candidate| {
1080 | |                 matches_query(&candidate.event.title, &args.query)
1081 | |             })
1082 | |             .collect();
     | |______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_retain
     = note: `#[warn(clippy::manual_retain)]` on by default
help: consider calling `.retain()` instead
     |
1077 ~         listed.retain(|candidate| {
1078 +                 matches_query(&candidate.event.title, &args.query)
1079 ~             });
     |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/gcal/note.rs:1117:6
     |
1117 | ) -> Result<(Vec<NoteCandidate>, Vec<Orphan>, Vec<String>), GcalError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:1108:1
     |
1108 | / fn lookup_orphans<S: HomeSource>(
1109 | |     _config: &GcalConfig,
1110 | |     vault: &std::path::Path,
1111 | |     _resolver: &mut HomeResolver<S>,
...    |
1116 | |     _day_filter: Option<NaiveDate>,
1117 | | ) -> Result<(Vec<NoteCandidate>, Vec<Orphan>, Vec<String>), GcalError> {
     | |______________________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:1400:1
     |
1400 | / fn run_show<S: HomeSource>(
1401 | |     args: &NoteArgs,
1402 | |     config: &GcalConfig,
1403 | |     vault: &std::path::Path,
...    |
1408 | |     url_event: Option<String>,
1409 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/gcal/note.rs:1525:1
     |
1525 | / fn clear_live_series_by_master<S: HomeSource>(
1526 | |     args: &NoteArgs,
1527 | |     config: &GcalConfig,
1528 | |     vault: &std::path::Path,
...    |
1535 | |     day_filter: Option<NaiveDate>,
1536 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:1870:1
     |
1870 | / fn show_from_query<S: HomeSource>(
1871 | |     args: &NoteArgs,
1872 | |     config: &GcalConfig,
1873 | |     vault: &std::path::Path,
...    |
1878 | |     day_filter: Option<NaiveDate>,
1879 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:2231:1
     |
2231 | / fn present_candidate<S: HomeSource>(
2232 | |     args: &NoteArgs,
2233 | |     config: &GcalConfig,
2234 | |     vault: &std::path::Path,
...    |
2239 | |     related_days: Vec<NaiveDate>,
2240 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/gcal/note.rs:2749:1
     |
2749 | / fn print_list_json(
2750 | |     all: bool,
2751 | |     window_from: &NaiveDate,
2752 | |     window_to: &NaiveDate,
...    |
2757 | |     warnings: &[String],
2758 | | ) -> Result<(), GcalError> {
     | |__________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
    --> src/native/gcal/note.rs:2825:15
     |
2825 |     warnings: &mut Vec<String>,
     |               ^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
2825 -     warnings: &mut Vec<String>,
2825 +     warnings: &mut [String],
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
   --> src/native/gcal/journal.rs:637:6
    |
637 |   ) -> std::io::Result<(
    |  ______^
638 | |     BTreeMap<(String, String), OccurrenceState>,
639 | |     Vec<String>,
640 | |     Option<(DateTime<FixedOffset>, String)>,
641 | | )> {
    | |__^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: large size difference between variants
   --> src/native/gcal/journal.rs:703:1
    |
703 | / enum Update {
704 | |     Row(RowRecord),
    | |     -------------- the largest variant contains at least 320 bytes
705 | |     Link,
706 | |     Gone(Option<String>),
    | |     -------------------- the second-largest variant contains at least 24 bytes
707 | |     Flag(String),
708 | | }
    | |_^ the entire enum is at least 320 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
704 -     Row(RowRecord),
704 +     Row(Box<RowRecord>),
    |

warning: enclosing `Some` and `?` operator are unneeded
   --> src/native/gcal/lifecycle.rs:334:5
    |
334 |     Some(text.get(..open)?)
    |     ^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_question_mark
    = note: `#[warn(clippy::needless_question_mark)]` on by default
help: remove the enclosing `Some` and `?` operator
    |
334 -     Some(text.get(..open)?)
334 +     text.get(..open)
    |

warning: this function has too many arguments (8/7)
   --> src/native/gcal/refile.rs:230:1
    |
230 | / fn classify_filing<C: ClockLookup + ?Sized>(
231 | |     input: &SyncPlanInput<'_>,
232 | |     contents: &str,
233 | |     events: &[EventNoteRow],
...   |
238 | |     clock: &mut Option<&mut C>,
239 | | ) -> Filing {
    | |___________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: called `.as_mut().map(|clock| &mut **clock)` on an `Option` value
   --> src/native/gcal/refile.rs:338:9
    |
338 |         clock.as_mut().map(|clock| &mut **clock),
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using as_deref_mut: `clock.as_deref_mut()`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#option_as_ref_deref
    = note: `#[warn(clippy::option_as_ref_deref)]` on by default

warning: this function has too many arguments (8/7)
    --> src/native/gcal/refile.rs:1081:1
     |
1081 | / fn wanted_for_event<C: ClockLookup + ?Sized>(
1082 | |     input: &SyncPlanInput<'_>,
1083 | |     contents: &str,
1084 | |     event: &EventNoteRow,
...    |
1089 | |     clock: &mut Option<&mut C>,
1090 | | ) -> Option<WantedLink> {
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

warning: this function has too many arguments (9/7)
   --> src/native/gcal/sync.rs:986:1
    |
986 | / pub(super) fn build_occurrences<S: HomeSource>(
987 | |     snapshot: &snapshot::DaySnapshot,
988 | |     config: &GcalConfig,
989 | |     vault: &std::path::Path,
...   |
995 | |     resolver: &mut HomeResolver<S>,
996 | | ) -> Vec<(PlannedOccurrence, Option<String>)> {
    | |_____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: writing `&PathBuf` instead of `&Path` involves a new object where a slice will do
    --> src/native/gcal/sync.rs:2430:47
     |
2430 | fn display_rel(vault: &std::path::Path, path: &PathBuf) -> String {
     |                                               ^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
     |
2430 - fn display_rel(vault: &std::path::Path, path: &PathBuf) -> String {
2430 + fn display_rel(vault: &std::path::Path, path: &Path) -> String {
     |

warning: the following explicit lifetimes could be elided: 'a
   --> src/native/gkeep/imports.rs:422:26
    |
422 | pub(super) fn unfinished<'a>(
    |                          ^^
423 |     files: &'a [(PathBuf, TransactionFile)],
    |             ^^
424 | ) -> Vec<&'a (PathBuf, TransactionFile)> {
    |           ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
    |
422 ~ pub(super) fn unfinished(
423 ~     files: &[(PathBuf, TransactionFile)],
424 ~ ) -> Vec<&(PathBuf, TransactionFile)> {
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
   --> src/native/gmail/list.rs:239:6
    |
239 | ) -> Result<(MailIndex, BTreeMap<String, usize>, Option<String>), GmailError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/gmail/list.rs:481:5
    |
481 |     index.skipped_malformed = skipped_malformed;
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::gmail::note::index::MailIndex { skipped_malformed: skipped_malformed, ..Default::default() }` and removing relevant reassignments
   --> src/native/gmail/list.rs:480:5
    |
480 |     let mut index = MailIndex::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: the loop variable `index` is only used to index `masked`
   --> src/native/gmail/list.rs:890:22
    |
890 |         for index in cursor..end {
    |                      ^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
890 -         for index in cursor..end {
890 +         for <item> in masked.iter_mut().take(end).skip(cursor) {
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
   --> src/native/gmail/sync/health.rs:567:1
    |
567 | / pub(crate) fn plan(
568 | |     vault: &Path,
569 | |     inbox: &str,
570 | |     enrollment: &super::enroll::EnrollmentFold,
...   |
575 | |     already_conflicted: &BTreeSet<ThreadKey>,
576 | | ) -> Vec<HealthIntent> {
    | |______________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this `if` has identical blocks
   --> src/native/gmail/sync/health.rs:828:40
    |
828 |       } else if physical.ends_with('\n') {
    |  ________________________________________^
829 | |         "\n"
830 | |     } else {
    | |_____^
    |
note: same as this
   --> src/native/gmail/sync/health.rs:830:12
    |
830 |       } else {
    |  ____________^
831 | |         "\n"
832 | |     }
    | |_____^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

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

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:2032:1
     |
2032 | / pub(super) fn stamp_overwrite_source(
2033 | |     config: &Config,
2034 | |     plan: &OverwritePreflight,
2035 | |     options: &CreateOptions,
...    |
2040 | |     info: &PdfInfo,
2041 | | ) -> Result<PathBuf> {
     | |____________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:2074:1
     |
2074 | / pub(super) fn stage_overwrite_audio(
2075 | |     options: &CreateOptions,
2076 | |     plan: &OverwritePreflight,
2077 | |     request: &OverwriteRequest,
...    |
2082 | |     title: &str,
2083 | | ) -> Result<Option<StagedAudio>> {
     | |________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:2794:1
     |
2794 | / fn plan_target_for(
2795 | |     config: &Config,
2796 | |     stem: &str,
2797 | |     ref_type: &str,
...    |
2802 | |     source_display: &str,
2803 | | ) -> Result<TargetPlan> {
     | |_______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/create.rs:3826:1
     |
3826 | / fn stage_overwrite_source_store(
3827 | |     _config: &Config,
3828 | |     plan: &OverwritePreflight,
3829 | |     scratch: &Path,
...    |
3836 | |     catalog: &super::code_catalog::CatalogOutcome,
3837 | | ) -> Result<super::source_store::StagedStoreFiles> {
     | |__________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:4522:1
     |
4522 | / fn overwrite_pdf_url(
4523 | |     config: &Config,
4524 | |     url: super::clip_url::WebUrl,
4525 | |     downloaded: PathBuf,
...    |
4530 | |     selection: &OverwriteSelection,
4531 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/create.rs:4604:1
     |
4604 | / fn create_pdf_url_route(
4605 | |     config: &Config,
4606 | |     url: super::clip_url::WebUrl,
4607 | |     downloaded: PathBuf,
...    |
4612 | |     listen: Option<&super::listen::ListenCommand>,
4613 | | ) -> Result<()> {
     | |_______________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (11/7)
    --> src/native/highlights_ref/create.rs:5341:1
     |
5341 | / fn print_pdf_dry_run(
5342 | |     config: &Config,
5343 | |     styler: &Styler,
5344 | |     source_display: &str,
...    |
5352 | |     legacy: &[sources_mod::RecordedSource],
5353 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/highlights_ref/create.rs:5582:1
     |
5582 | / fn compose_markdown_marker(
5583 | |     status: &str,
5584 | |     parent: &str,
5585 | |     title: &str,
...    |
5591 | |     return_links: bool,
5592 | | ) -> Result<String> {
     | |___________________^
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

warning: the `Err`-variant returned from this function is very large
  --> src/native/highlights_ref/meet/prepare.rs:85:6
   |
85 | ) -> Result<PreparedFiling, PrepareError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
   |
   = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:374:6
    |
374 | ) -> Result<PreparedFiling, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:384:6
    |
384 | ) -> Result<MeetingListReport, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:433:6
    |
433 | ) -> Result<crate::native::config::MeetingsConfig, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:443:6
    |
443 | ) -> Result<u32, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:456:38
    |
456 | fn normalize_status(status: &str) -> Result<String, PrepareError> {
    |                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:488:6
    |
488 | ) -> Result<(MeetingRow, MatchEvidence), PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:565:6
    |
565 | ) -> Result<(MeetingRow, MatchEvidence), PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:644:6
    |
644 | ) -> Result<PreparedParent, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:861:6
    |
861 | ) -> Result<String, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:931:6
    |
931 | ) -> Result<Option<String>, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:938:6
    |
938 | ) -> Result<Option<String>, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/meet/prepare.rs:956:6
    |
956 | ) -> Result<GuardedRootEdit, PrepareError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 224 bytes
    |
    = help: try reducing the size of `native::highlights_ref::meet::model::PrepareError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::meet::model::PrepareError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: large size difference between variants
   --> src/native/highlights_ref/model.rs:783:1
    |
783 | / pub(super) enum PdfSyncOutcome {
784 | |     Written(SyncWriteReport),
    | |     ------------------------ the largest variant contains at least 376 bytes
785 | |     Held(ScanHold),
    | |     -------------- the second-largest variant contains at least 104 bytes
786 | | }
    | |_^ the entire enum is at least 376 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
784 -     Written(SyncWriteReport),
784 +     Written(Box<SyncWriteReport>),
    |

warning: large size difference between variants
   --> src/native/highlights_ref/model.rs:857:1
    |
857 | / pub(super) enum ScanWriteOutcome {
858 | |     Written(SyncWriteReport),
    | |     ------------------------ the largest variant contains at least 376 bytes
859 | |     Held(ScanHold),
860 | |     Failed(ScanFailure),
    | |     ------------------- the second-largest variant contains at least 168 bytes
861 | | }
    | |_^ the entire enum is at least 376 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
858 -     Written(SyncWriteReport),
858 +     Written(Box<SyncWriteReport>),
    |

warning: this function has too many arguments (9/7)
  --> src/native/highlights_ref/note_snapshot/plan.rs:62:1
   |
62 | / pub(crate) fn plan_snapshot<L: SourceLoader>(
63 | |     store: &mut SourceStore<L>,
64 | |     note: ClassifiedNote,
65 | |     settings: &SnapshotSettings,
...  |
71 | |     parent_default_reason: Option<String>,
72 | | ) -> Result<SnapshotPlan, String> {
   | |_________________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/note_snapshot/bob.rs:1258:1
     |
1258 | / fn push_schedule_group(
1259 | |     blocks: &mut Vec<Block>,
1260 | |     source: &SourceIdentity,
1261 | |     level: HeadingLevel,
...    |
1266 | |     used_ids: &mut BTreeSet<String>,
1267 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: methods called `as_*` usually take `self` by reference or `self` by mutable reference
  --> src/native/highlights_ref/note_snapshot/classify.rs:54:32
   |
54 |     pub(crate) const fn as_str(self) -> &'static str {
   |                                ^^^^
   |
   = help: consider choosing a less ambiguous name
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#wrong_self_convention

warning: large size difference between variants
   --> src/native/highlights_ref/note_snapshot/serialize.rs:121:1
    |
121 | / enum InlineFlowPart {
122 | |     Inlines(Vec<Inline>),
    | |     -------------------- the second-largest variant contains at least 24 bytes
123 | |     Block(Block),
    | |     ------------ the largest variant contains at least 336 bytes
124 | | }
    | |_^ the entire enum is at least 336 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
123 -     Block(Block),
123 +     Block(Box<Block>),
    |

warning: writing `&mut Vec` instead of `&mut [_]` involves a new object where a slice will do
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:415:17
    |
415 |         blocks: &mut Vec<Block>,
    |                 ^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
415 -         blocks: &mut Vec<Block>,
415 +         blocks: &mut [Block],
    |

warning: creating a new box
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:606:21
    |
606 |                     *block = Box::new(expanded);
    |                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: replace existing content with inner value instead: `**block = expanded`
    |
    = note: this creates a needless allocation
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#replace_box
    = note: `#[warn(clippy::replace_box)]` on by default

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/highlights_ref/note_snapshot/transclusion.rs:871:10
    |
871 |       ) -> (
    |  __________^
872 | |         BTreeMap<(AnchorIdentity, String), SnapshotAnchor>,
873 | |         BTreeMap<AnchorIdentity, String>,
874 | |         Vec<SnapshotAnchor>,
875 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/note_snapshot/transclusion.rs:1194:1
     |
1194 | / fn compose_bob_masthead<L: SourceLoader>(
1195 | |     masthead: &mut SnapshotMasthead,
1196 | |     source: &SourceIdentity,
1197 | |     kind: &NoteKind,
...    |
1204 | |     settings: &SnapshotSettings,
1205 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: creating a new box
   --> src/native/highlights_ref/note_snapshot/visibility.rs:201:21
    |
201 | /                     *inner = Box::new(
202 | |                         nested.into_iter().next().expect("embedded block"),
203 | |                     );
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
   --> src/native/highlights_ref/recapture.rs:791:1
    |
791 | / pub(super) fn preflight_for_url(
792 | |     config: &Config,
793 | |     rows: &[RefRow],
794 | |     recorded: &[RecordedSource],
...   |
799 | |     title_fallback: &str,
800 | | ) -> Result<Option<RereadPreflight>, CommandError> {
    | |__________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/recapture.rs:838:1
    |
838 | / pub(super) fn preflight_for_url_outcome(
839 | |     config: &Config,
840 | |     rows: &[RefRow],
841 | |     recorded: &[RecordedSource],
...   |
846 | |     title_fallback: &str,
847 | | ) -> Result<CaptureOutcome, CommandError> {
    | |_________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
   --> src/native/highlights_ref/recapture.rs:915:9
    |
915 | /         hit.dedupe_key == final_dedupe
916 | |             && ((hit.is_ref_note && hit.source_pdf.is_some())
917 | |                 || !hit.is_ref_note)
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
915 -         hit.dedupe_key == final_dedupe
916 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
917 -                 || !hit.is_ref_note)
915 +         !(hit.dedupe_key != final_dedupe || hit.is_ref_note && hit.source_pdf.is_none())
    |
915 -         hit.dedupe_key == final_dedupe
916 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
917 -                 || !hit.is_ref_note)
915 +         (hit.source_pdf.is_some() || !hit.is_ref_note) && hit.dedupe_key == final_dedupe
    |

warning: this boolean expression can be simplified
   --> src/native/highlights_ref/recapture.rs:916:16
    |
916 |               && ((hit.is_ref_note && hit.source_pdf.is_some())
    |  ________________^
917 | |                 || !hit.is_ref_note)
    | |____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
916 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
917 -                 || !hit.is_ref_note)
916 +             && !(hit.is_ref_note && hit.source_pdf.is_none())
    |
916 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
917 -                 || !hit.is_ref_note)
916 +             && !hit.is_ref_note || hit.source_pdf.is_some()
    |

warning: this function has too many arguments (8/7)
   --> src/native/highlights_ref/recapture.rs:946:1
    |
946 | / pub(super) fn preflight_for_stem(
947 | |     config: &Config,
948 | |     rows: &[RefRow],
949 | |     stem: &str,
...   |
954 | |     identity: StemIdentity<'_>,
955 | | ) -> Result<CaptureOutcome, CommandError> {
    | |_________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/recapture.rs:1014:1
     |
1014 | / fn url_selection_from_selection(
1015 | |     config: &Config,
1016 | |     family: SelectedFamily,
1017 | |     name: Option<&str>,
...    |
1024 | |     overwrite_enabled: bool,
1025 | | ) -> Result<CaptureOutcome, CommandError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
    --> src/native/highlights_ref/recapture.rs:1040:1
     |
1040 | / fn url_reread_from_selection(
1041 | |     config: &Config,
1042 | |     family: SelectedFamily,
1043 | |     name: Option<&str>,
...    |
1049 | |     attach_available: bool,
1050 | | ) -> Result<Option<RereadPreflight>, CommandError> {
     | |__________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (10/7)
    --> src/native/highlights_ref/recapture.rs:1076:1
     |
1076 | / fn finish_selection(
1077 | |     config: &Config,
1078 | |     family: SelectedFamily,
1079 | |     name: Option<&str>,
...    |
1086 | |     overwrite_enabled: bool,
1087 | | ) -> Result<CaptureOutcome, CommandError> {
     | |_________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this boolean expression can be simplified
    --> src/native/highlights_ref/recapture.rs:1400:9
     |
1400 | /         hit.dedupe_key == final_dedupe
1401 | |             && ((hit.is_ref_note && hit.source_pdf.is_some())
1402 | |                 || !hit.is_ref_note)
     | |____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1400 -         hit.dedupe_key == final_dedupe
1401 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1402 -                 || !hit.is_ref_note)
1400 +         !(hit.dedupe_key != final_dedupe || hit.is_ref_note && hit.source_pdf.is_none())
     |
1400 -         hit.dedupe_key == final_dedupe
1401 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1402 -                 || !hit.is_ref_note)
1400 +         (hit.source_pdf.is_some() || !hit.is_ref_note) && hit.dedupe_key == final_dedupe
     |

warning: this boolean expression can be simplified
    --> src/native/highlights_ref/recapture.rs:1401:16
     |
1401 |               && ((hit.is_ref_note && hit.source_pdf.is_some())
     |  ________________^
1402 | |                 || !hit.is_ref_note)
     | |____________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
     |
1401 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1402 -                 || !hit.is_ref_note)
1401 +             && !(hit.is_ref_note && hit.source_pdf.is_none())
     |
1401 -             && ((hit.is_ref_note && hit.source_pdf.is_some())
1402 -                 || !hit.is_ref_note)
1401 +             && !hit.is_ref_note || hit.source_pdf.is_some()
     |

warning: this function has too many arguments (9/7)
   --> src/native/highlights_ref/overwrite/execute.rs:338:1
    |
338 | / fn overwrite_inside_accessor(
339 | |     config: &Config,
340 | |     locked: &OverwritePreflight,
341 | |     request: &OverwriteRequest,
...   |
347 | |     mut pdf_move: Option<&mut MoveContext<'_>>,
348 | | ) -> Result<OverwriteResult, CommandError> {
    | |__________________________________________^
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
    --> src/native/highlights_ref/overwrite.rs:1234:1
     |
1234 | / pub(super) fn render_fresh_skeleton(
1235 | |     config: &Config,
1236 | |     note_rel: &str,
1237 | |     pdf: &Path,
...    |
1242 | |     audio_path: Option<&Path>,
1243 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/overwrite.rs:1426:1
     |
1426 | / fn render_frozen_note(
1427 | |     old_contents: &str,
1428 | |     live_note: &str,
1429 | |     date: &str,
...    |
1434 | |     annotated: Option<FrozenAnnotated<'_>>,
1435 | | ) -> Result<String, String> {
     | |___________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/highlights_ref/overwrite.rs:1530:1
     |
1530 | / fn frozen_body(
1531 | |     body: &str,
1532 | |     live_note: &str,
1533 | |     title: &str,
...    |
1538 | |     annotated_pdf: Option<&str>,
1539 | | ) -> String {
     | |___________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (14/7)
    --> src/native/highlights_ref/overwrite.rs:1623:1
     |
1623 | / fn plan_annotated_archive(
1624 | |     config: &Config,
1625 | |     live_note: &str,
1626 | |     ref_type: &str,
...    |
1637 | |     assets_relative: Option<&Path>,
1638 | | ) -> Result<AnnotatedArchivePlan, OverwriteRefusal> {
     | |___________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
  --> src/native/highlights_ref/scan_apply.rs:95:6
   |
95 | ) -> std::result::Result<AppliedFullScan, ApplyError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
   |
   = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/scan_apply.rs:163:6
    |
163 | ) -> std::result::Result<(), ApplyError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/highlights_ref/scan_apply.rs:209:5
    |
209 |     counts.unchanged = pdfs.len();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
note: consider initializing the variable with `native::highlights_ref::report::ScanCounts { unchanged: pdfs.len(), ..Default::default() }` and removing relevant reassignments
   --> src/native/highlights_ref/scan_apply.rs:208:5
    |
208 |     let mut counts = ScanCounts::default();
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: the `Err`-variant returned from this function is very large
   --> src/native/highlights_ref/scan_apply.rs:246:6
    |
246 | ) -> std::result::Result<AppliedFullScan, ApplyError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 176 bytes
    |
    = help: try reducing the size of `native::highlights_ref::scan_apply::ApplyError`, for example by boxing large elements or replacing it with `Box<native::highlights_ref::scan_apply::ApplyError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: usage of `contains_key` followed by `insert` on a `BTreeMap`
  --> src/native/highlights_ref/scan_plan.rs:78:5
   |
78 | /     if !file_states.contains_key(&path) {
79 | |         let state = fingerprint_file(&path)?;
80 | |         file_states.insert(path, state);
81 | |     }
   | |_____^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#map_entry
   = note: `#[warn(clippy::map_entry)]` on by default
help: try
   |
78 ~     if let std::collections::btree_map::Entry::Vacant(e) = file_states.entry(path) {
79 +         let state = fingerprint_file(&path)?;
80 +         e.insert(state);
81 +     }
   |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/highlights_ref/scan_plan.rs:1717:6
     |
1717 |   ) -> Result<(
     |  ______^
1718 | |     Vec<PathBuf>,
1719 | |     Vec<PathBuf>,
1720 | |     Vec<PathBuf>,
1721 | |     BTreeSet<PathBuf>,
1722 | |     BTreeSet<PathBuf>,
1723 | | )> {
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
   = note: `#[warn(clippy::enum_variant_names)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:131:52
    |
131 |     pub(crate) fn validate(&self, vault: &Path) -> Result<(), CaptureError> {
    |                                                    ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/host_catalog/txn.rs:225:26
    |
225 |                       .map(|entry| {
    |  __________________________^
226 | |                         entry.map_err(|error| {
227 | |                             read_failed(format!(
228 | |                                 "read directory {}: {error}",
...   |
231 | |                         })
232 | |                     })
    | |_____________________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:269:6
    |
269 | ) -> Result<Vec<String>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/host_catalog/txn.rs:308:6
    |
308 | ) -> Result<Option<Vec<PathBuf>>, CaptureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/host_catalog/txn.rs:800:48
    |
800 |             write_staged_files_guarded(&files, || deps.validate(vault))
    |                                                ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this boolean expression can be simplified
   --> src/native/log_history/cli.rs:180:13
    |
180 | /             pair[0] == "--format" && pair[1] == "json"
181 | |                 || pair[0] == "-f" && pair[1] == "json"
    | |_______________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
180 -             pair[0] == "--format" && pair[1] == "json"
181 -                 || pair[0] == "-f" && pair[1] == "json"
180 +             !(pair[1] != "json" || pair[0] != "--format" && pair[0] != "-f")
    |
180 -             pair[0] == "--format" && pair[1] == "json"
181 -                 || pair[0] == "-f" && pair[1] == "json"
180 +             (pair[0] == "-f" || pair[0] == "--format") && pair[1] == "json"
    |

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
   --> src/native/notebooks/snapshot.rs:412:18
    |
412 |       let retain = is_vault_root
    |  __________________^
413 | |         || (!has_album && has_area)
414 | |         || (!has_album && has_project)
415 | |         || has_album
416 | |         || (!has_album && has_notebook);
    | |_______________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
412 -     let retain = is_vault_root
413 -         || (!has_album && has_area)
414 -         || (!has_album && has_project)
415 -         || has_album
416 -         || (!has_album && has_notebook);
412 +     let retain = !(!is_vault_root && !has_album && !has_area && !has_project && !has_notebook);
    |
412 -     let retain = is_vault_root
413 -         || (!has_album && has_area)
414 -         || (!has_album && has_project)
415 -         || has_album
416 -         || (!has_album && has_notebook);
412 +     let retain = is_vault_root || has_album || has_area || has_project || has_notebook;
    |

warning: this boolean expression can be simplified
   --> src/native/notebooks/snapshot.rs:412:18
    |
412 |       let retain = is_vault_root
    |  __________________^
413 | |         || (!has_album && has_area)
414 | |         || (!has_album && has_project)
415 | |         || has_album
    | |____________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
412 -     let retain = is_vault_root
413 -         || (!has_album && has_area)
414 -         || (!has_album && has_project)
415 -         || has_album
412 +     let retain = !(!is_vault_root && !has_album && !has_area && !has_project)
    |
412 -     let retain = is_vault_root
413 -         || (!has_album && has_area)
414 -         || (!has_album && has_project)
415 -         || has_album
412 +     let retain = is_vault_root || has_album || has_area || has_project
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
   --> src/native/periods/brief.rs:278:28
    |
278 |                 if buffers.get(&path).is_none() {
    |                    --------^^^^^^^^^^^^^^^^^^^^
    |                    |
    |                    help: replace it with: `!buffers.contains_key(&path)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check
    = note: `#[warn(clippy::unnecessary_get_then_check)]` on by default

warning: consider using `sort_by_key`
    --> src/native/periods/brief.rs:1168:5
     |
1168 |     scored_roots.sort_by(|left, right| right.0.cmp(&left.0));
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
     |
1168 -     scored_roots.sort_by(|left, right| right.0.cmp(&left.0));
1168 +     scored_roots.sort_by_key(|right| std::cmp::Reverse(right.0));
     |

warning: this `if` has identical blocks
   --> src/native/periods/draft.rs:549:54
    |
549 |       } else if matches!(subject, NoteSubject::Day(_)) {
    |  ______________________________________________________^
550 | |         "drafted".to_string()
551 | |     } else if draft.review.trim().is_empty() && !has_review_body {
    | |_____^
    |
note: same as this
   --> src/native/periods/draft.rs:551:66
    |
551 |       } else if draft.review.trim().is_empty() && !has_review_body {
    |  __________________________________________________________________^
552 | |         "drafted".to_string()
553 | |     } else if draft.review.trim().is_empty() {
    | |_____^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: the loop variable `index` is used to index `lines`
   --> src/native/periods/draft.rs:946:18
    |
946 |     for index in heading + 1..limit {
    |                  ^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
946 -     for index in heading + 1..limit {
946 +     for (index, <item>) in lines.iter().enumerate().take(limit).skip(heading + 1) {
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
   --> src/native/pomodoro_homes/resolve.rs:555:25
    |
555 | /                         chain[nearest_home..end]
556 | |                             .iter()
557 | |                             .filter(|(_, facts)| {
558 | |                                 facts.kind == NoteKind::Project
559 | |                             })
560 | |                             .last()
    | |___________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
560 -                             .last()
560 +                             .next_back()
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
   --> src/native/props/contract/expand.rs:129:6
    |
129 | ) -> Result<Vec<Op>, PropsError> {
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
   --> src/native/props/contract/parent.rs:202:6
    |
202 | ) -> Result<(), PropsError> {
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
   --> src/native/props/contract/validate.rs:246:6
    |
246 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/validate.rs:284:6
    |
284 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/contract/validate.rs:307:6
    |
307 | ) -> Result<Vec<PropsError>, PropsError> {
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
   --> src/native/props/protocol.rs:227:45
    |
227 | pub(crate) fn parse_envelope(text: &str) -> Result<Envelope, PropsError> {
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:310:47
    |
310 | fn parse_op(raw: &JsonValue, index: usize) -> Result<Op, PropsError> {
    |                                               ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:345:6
    |
345 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:376:6
    |
376 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:399:6
    |
399 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:409:6
    |
409 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:419:6
    |
419 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:429:6
    |
429 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:448:6
    |
448 | ) -> Result<Op, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:488:6
    |
488 | ) -> Result<Option<BodyRestore>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:536:6
    |
536 | ) -> Result<Option<Framing>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:580:6
    |
580 | ) -> Result<Option<PropertyKind>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:601:6
    |
601 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:609:6
    |
609 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:637:6
    |
637 | ) -> Result<Option<Position>, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:657:6
    |
657 | ) -> Result<Position, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:671:6
    |
671 | ) -> Result<String, PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/props/protocol.rs:693:6
    |
693 | ) -> Result<(), PropsError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
    |
    = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/cli.rs:736:45
    |
736 |         write_staged_files_guarded(&staged, || deps.validate(&vault))
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/cli.rs:980:45
    |
980 |         write_staged_files_guarded(&staged, || deps.validate(&vault))
    |                                             ^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/cli.rs:1402:45
     |
1402 |         write_staged_files_guarded(&staged, || deps.validate(vault))
     |                                             ^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: `to_string` applied to a type that implements `Display` in `print!` args
    --> src/native/records/cli.rs:2556:64
     |
2556 |               .header(&format!("a/{path}"), &format!("b/{path}"))
     |  ________________________________________________________________^
2557 | |             .to_string()
     | |________________________^ help: remove this
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: large size difference between variants
    --> src/native/records/cli.rs:2954:1
     |
2954 | / enum Collection {
2955 | |     Usable(ResolvedRecordKind),
     | |     -------------------------- the second-largest variant contains at least 344 bytes
2956 | |     InvalidAlbum(AlbumEntry),
     | |     ------------------------ the largest variant contains at least 1232 bytes
2957 | | }
     | |_^ the entire enum is at least 1232 bytes
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
     |
2956 -     InvalidAlbum(AlbumEntry),
2956 +     InvalidAlbum(Box<AlbumEntry>),
     |

warning: large size difference between variants
   --> src/native/records/context.rs:104:1
    |
104 | /   pub(crate) enum RecordKindResolution {
105 | | /     Valid {
106 | | |         kind: ResolvedRecordKind,
107 | | |         warnings: Vec<AlbumFinding>,
108 | | |         health: DiscoveryHealth,
109 | | |     },
    | | |_____- the largest variant contains at least 392 bytes
110 | | /     Invalid {
111 | | |         paths: Vec<String>,
112 | | |         findings: Vec<AlbumFinding>,
113 | | |         health: DiscoveryHealth,
114 | | |     },
    | | |_____- the second-largest variant contains at least 72 bytes
...   |
120 | |       },
121 | |   }
    | |___^ the entire enum is at least 392 bytes
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#large_enum_variant
help: consider boxing the large fields or introducing indirection in some other way to reduce the total size of the enum
    |
106 -         kind: ResolvedRecordKind,
106 +         kind: Box<ResolvedRecordKind>,
    |

warning: stripping a suffix manually
  --> src/native/records/notes_section.rs:23:18
   |
23 |                 (raw[..raw.len() - 2].to_owned(), "\r\n".to_owned())
   |                  ^^^^^^^^^^^^^^^^^^^^
   |
note: the suffix was tested here
  --> src/native/records/notes_section.rs:22:37
   |
22 |             let (content, ending) = if raw.ends_with("\r\n") {
   |                                     ^^^^^^^^^^^^^^^^^^^^^^^^^
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_suffix` method
   |
22 ~             let (content, ending) = if let Some(<stripped>) = raw.strip_suffix("\r\n") {
23 ~                 (<stripped>.to_owned(), "\r\n".to_owned())
   |

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/plan.rs:398:6
    |
398 | ) -> Result<FieldInputState, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: manual `Range::contains` implementation
   --> src/native/records/render.rs:381:25
    |
381 |         if index < 4 || (index >= 5 && index < 7) || (index >= 8 && index < 10)
    |                         ^^^^^^^^^^^^^^^^^^^^^^^^^ help: use: `(5..7).contains(&index)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_range_contains

warning: manual `Range::contains` implementation
   --> src/native/records/render.rs:381:54
    |
381 |         if index < 4 || (index >= 5 && index < 7) || (index >= 8 && index < 10)
    |                                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^ help: use: `(8..10).contains(&index)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_range_contains

warning: stripping a suffix manually
   --> src/native/records/render.rs:422:18
    |
422 |                 (raw[..raw.len() - 2].to_owned(), "\r\n".to_owned())
    |                  ^^^^^^^^^^^^^^^^^^^^
    |
note: the suffix was tested here
   --> src/native/records/render.rs:421:37
    |
421 |             let (content, ending) = if raw.ends_with("\r\n") {
    |                                     ^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#manual_strip
help: try using the `strip_suffix` method
    |
421 ~             let (content, ending) = if let Some(<stripped>) = raw.strip_suffix("\r\n") {
422 ~                 (<stripped>.to_owned(), "\r\n".to_owned())
    |

warning: the variable `offset` is used as a loop counter
    --> src/native/records/render.rs:1549:9
     |
1549 |         for line in block {
     |         ^^^^^^^^^^^^^^^^^ help: consider using: `for (offset, line) in block.into_iter().enumerate()`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#explicit_counter_loop

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/schema.rs:674:6
    |
674 | ) -> Result<ValidatedFieldInput, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/schema.rs:696:6
    |
696 | ) -> Result<RecordValue, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/schema.rs:717:14
    |
717 |         .map(|member| validate_scalar(field, member, today))
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/schema.rs:726:6
    |
726 | ) -> Result<RecordValue, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/records/schema.rs:766:14
    |
766 |         .map(|member| validate_scalar(field, member, today))
    |              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1049:18
     |
1049 |       let result = (|| {
     |  __________________^
1050 | |         reject_unknown_keys(mapping, ALBUM_RECORD_KEYS, &source, "record")?;
1051 | |
1052 | |         let noun = mapping_get(mapping, "noun")
...    |
1135 | |         })
1136 | |     })();
     | |______^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1160:6
     |
1160 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1231:6
     |
1231 | ) -> Result<RecordField, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1299:6
     |
1299 | ) -> Result<FieldKind, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1369:6
     |
1369 | ) -> Result<RecordValue, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1382:18
     |
1382 |             .map(|item| default_scalar(item, field, source))
     |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1399:6
     |
1399 | ) -> Result<RecordScalar, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1453:6
     |
1453 | ) -> Result<RecordScalar, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1592:6
     |
1592 | ) -> Result<f64, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1742:6
     |
1742 | ) -> Result<Vec<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/records/schema.rs:1757:14
     |
1757 |           .map(|pattern| {
     |  ______________^
1758 | |             pattern
1759 | |                 .as_str()
1760 | |                 .filter(|pattern| !pattern.is_empty())
...    |
1767 | |                 })
1768 | |         })
     | |_________^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1779:6
     |
1779 | ) -> Result<&'a Mapping, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1800:6
     |
1800 | ) -> Result<String, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1840:6
     |
1840 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1875:6
     |
1875 | ) -> Result<bool, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1895:6
     |
1895 | ) -> Result<(), RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1937:6
     |
1937 | ) -> Result<bool, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1953:6
     |
1953 | ) -> Result<Option<String>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:1979:6
     |
1979 | ) -> Result<Option<f64>, RecordDiagnostic> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: consider using `sort`
    --> src/native/records/schema.rs:2006:5
     |
2006 |     candidates.sort_by(|left, right| left.cmp(right));
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
     |
2006 -     candidates.sort_by(|left, right| left.cmp(right));
2006 +     candidates.sort();
     |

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
   --> src/native/ref_library/today.rs:351:6
    |
351 | ) -> Result<ResolvedReadingTask, TaskRefusal> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 184 bytes
    |
    = help: try reducing the size of `native::ref_library::today::TaskRefusal`, for example by boxing large elements or replacing it with `Box<native::ref_library::today::TaskRefusal>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
   --> src/native/ref_library/today.rs:827:1
    |
827 | / fn fail(
828 | |     format: Format,
829 | |     dry_run: bool,
830 | |     code: &str,
...   |
835 | |     listing: &TodayListing,
836 | | ) -> i32 {
    | |________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: `format!` in `format!` args
    --> src/native/ref_library/migrate_tasks/plan.rs:1042:20
     |
1042 |               return format!(
     |  ____________________^
1043 | |                 "{}{}",
1044 | |                 &line[..caret + 1],
1045 | |                 format!("{new_id}{}", &line[trimmed_end..])
1046 | |             );
     | |_____________^
     |
     = help: combine the `format!(..)` arguments with the outer `format!(..)` call
     = help: or consider changing `format!` to `format_args!`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#format_in_format_args

warning: doc list item without indentation
   --> src/native/ref_library/mod.rs:987:5
    |
987 | /// Notes without a recorded id stay id-less and earn no diagnostic.
    |     ^
    |
    = help: if this is supposed to be its own paragraph, add a blank line
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#doc_lazy_continuation
    = note: `#[warn(clippy::doc_lazy_continuation)]` on by default
help: indent this line
    |
987 | ///   Notes without a recorded id stay id-less and earn no diagnostic.
    |     ++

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
   --> src/native/ref_tasks/line.rs:126:5
    |
126 |     for (byte, ch) in collapsed.char_indices() {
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
   --> src/native/tick/run.rs:629:25
    |
629 |           if !consecutive {
    |  _________________________^
630 | |             entry.waiting_since = row.started_at.or(Some(finished));
631 | |         } else if entry.waiting_since.is_none() {
    | |_________^
    |
note: same as this
   --> src/native/tick/run.rs:631:49
    |
631 |           } else if entry.waiting_since.is_none() {
    |  _________________________________________________^
632 | |             entry.waiting_since = row.started_at.or(Some(finished));
633 | |         }
    | |_________^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: consider using `sort_by_key`
   --> src/native/task_cancel/prune.rs:192:9
    |
192 |         edits.sort_by(|left, right| right.0.cmp(&left.0));
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
192 -         edits.sort_by(|left, right| right.0.cmp(&left.0));
192 +         edits.sort_by_key(|right| std::cmp::Reverse(right.0));
    |

warning: this lifetime isn't used in the function definition
   --> src/native/task_cancel/prune.rs:271:22
    |
271 | fn is_dedicated_line<'a>(
    |                      ^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#extra_unused_lifetimes
    = note: `#[warn(clippy::extra_unused_lifetimes)]` on by default

warning: the loop variable `index` is used to index `lines`
   --> src/native/task_block_layout/writers.rs:624:18
    |
624 |     for index in start + 1..lines.len() {
    |                  ^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
    |
624 -     for index in start + 1..lines.len() {
624 +     for (index, <item>) in lines.iter().enumerate().skip(start + 1) {
    |

warning: this boolean expression can be simplified
   --> src/native/task_complete/keep_moving.rs:604:9
    |
604 |         !task.scheduled.is_some_and(|date| date > today)
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `task.scheduled.is_none_or(|date| date <= today)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool

warning: this boolean expression can be simplified
   --> src/native/task_complete/offer_close.rs:522:8
    |
522 |     if !ordinal.is_some_and(|ordinal| ordinal > 0)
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
   --> src/native/task_complete/successors.rs:924:1
    |
924 | / fn effective_relation_state_map(
925 | |     verdicts: &[DependentVerdict],
926 | |     files: &[FileScan],
927 | |     states: &BTreeMap<
...   |
936 | |     source_paths: &BTreeSet<&Path>,
937 | | ) -> BTreeMap<String, SourceRecovery> {
    | |_____________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/task_complete/successors.rs:1194:1
     |
1194 | / fn relation_offer_placement(
1195 | |     group: &RelationOfferGroup,
1196 | |     completed: &[CompletedTask],
1197 | |     baseline_day: &DayView,
...    |
1202 | |     implicit: Option<&ImplicitDest>,
1203 | | ) -> Option<RelationOfferPlacement> {
     | |___________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
    --> src/native/task_complete/successors.rs:2606:1
     |
2606 | / fn attach_offer(
2607 | |     verdict: &mut DependentVerdict,
2608 | |     files: &[FileScan],
2609 | |     day: &DayView,
...    |
2614 | |     project: Option<PathBuf>,
2615 | | ) -> bool {
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (12/7)
    --> src/native/task_complete/successors.rs:2707:1
     |
2707 | / fn apply_project_member_classes(
2708 | |     verdicts: &mut Vec<DependentVerdict>,
2709 | |     folds: &mut Vec<ProjectFold>,
2710 | |     members: Vec<super::project_close::ProjectResidentClass>,
...    |
2719 | |     _note_settings: &NoteTaskSettings,
2720 | | ) {
     | |_^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (13/7)
    --> src/native/task_complete/successors.rs:3419:1
     |
3419 | / fn apply_verdicts(
3420 | |     input: SuccessorInput,
3421 | |     files: Vec<FileScan>,
3422 | |     verdicts: Vec<DependentVerdict>,
...    |
3432 | |     relation_target_reads: usize,
3433 | | ) -> SuccessorPlan {
     | |__________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_merge/payload.rs:531:6
    |
531 | ) -> Result<(Vec<LineRange>, Vec<(String, String)>, usize), MergeError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: writing `&PathBuf` instead of `&Path` involves a new object where a slice will do
   --> src/native/task_merge/types.rs:179:41
    |
179 | pub(crate) fn format_merge_origin(path: &PathBuf, block_id: &str) -> String {
    |                                         ^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#ptr_arg
help: change this to
    |
179 - pub(crate) fn format_merge_origin(path: &PathBuf, block_id: &str) -> String {
179 + pub(crate) fn format_merge_origin(path: &Path, block_id: &str) -> String {
    |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/task_move/command.rs:1105:6
     |
1105 | ) -> Result<(Option<(PathBuf, String)>, Vec<RelocatedInfo>), String> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: called `Iterator::last` on a `DoubleEndedIterator`; this will needlessly iterate the entire iterator
   --> src/native/task_move/plan.rs:363:22
    |
363 |           let parent = tasks
    |  ______________________^
364 | |             .iter()
365 | |             .filter(|candidate| {
366 | |                 candidate.line_index < task.line_index
...   |
369 | |             })
370 | |             .last();
    | |___________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#double_ended_iterator_last
help: try
    |
370 -             .last();
370 +             .next_back();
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

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_relate.rs:150:6
    |
150 | ) -> Result<PreparedRelationGesture, RelationGestureError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
   ::: src/native/capture/relation_gesture.rs:75:5
    |
 75 |     Capture(CaptureError),
    |     --------------------- the largest variant contains at least 248 bytes
    |
    = help: try reducing the size of `native::capture::relation_gesture::RelationGestureError`, for example by boxing large elements or replacing it with `Box<native::capture::relation_gesture::RelationGestureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the loop variable `index` is only used to index `nodes`
   --> src/native/task_reqs.rs:595:18
    |
595 |     for index in 0..nodes.len() {
    |                  ^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
595 -     for index in 0..nodes.len() {
595 +     for <item> in &mut nodes {
    |

warning: this boolean expression can be simplified
   --> src/native/task_settle.rs:205:12
    |
205 |           if !metadata
    |  ____________^
206 | |             .scheduled
207 | |             .is_some_and(|scheduled| scheduled > today)
    | |_______________________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#nonminimal_bool
help: try
    |
205 ~         if metadata
206 +             .scheduled.is_none_or(|scheduled| scheduled <= today)
    |

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_split/plan.rs:293:28
    |
293 |     let mut planned_moves: Vec<Option<(usize, Vec<(usize, usize)>)>> =
    |                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the loop variable `row` is only used to index `transformed_source`
   --> src/native/task_split/plan.rs:328:20
    |
328 |         for row in candidate.line + 1..=candidate.end {
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator
    |
328 -         for row in candidate.line + 1..=candidate.end {
328 +         for <item> in transformed_source.iter_mut().take(candidate.end + 1).skip(candidate.line + 1) {
    |

warning: this `if` has identical blocks
    --> src/native/task_split/plan.rs:1329:55
     |
1329 |               if snapshot.notes.contains_key(&with_ext) {
     |  _______________________________________________________^
1330 | |                 Ok(with_ext)
1331 | |             } else {
     | |_____________^
     |
note: same as this
    --> src/native/task_split/plan.rs:1331:20
     |
1331 |               } else {
     |  ____________________^
1332 | |                 Ok(with_ext)
1333 | |             }
     | |_____________^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#if_same_then_else

warning: the loop variable `index` is used to index `lines`
    --> src/native/task_split/plan.rs:1518:18
     |
1518 |     for index in start + 1..=limit.min(lines.len().saturating_sub(1)) {
     |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_range_loop
help: consider using an iterator and enumerate()
     |
1518 -     for index in start + 1..=limit.min(lines.len().saturating_sub(1)) {
1518 +     for (index, <item>) in lines.iter().enumerate().take(limit.min(lines.len().saturating_sub(1)) + 1).skip(start + 1) {
     |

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
  --> src/native/task_status_hooks/relations.rs:68:6
   |
68 | ) -> Result<Vec<FileScan>, SyncError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
   |
   = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/relations.rs:108:6
    |
108 | ) -> Result<Option<FileScan>, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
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

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:283:6
    |
283 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:291:6
    |
291 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:343:6
    |
343 | ) -> Result<SyncResult, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/sync.rs:508:6
    |
508 | ) -> Result<PendingPlan, SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: redundant redefinition of a binding `files`
   --> src/native/task_status_hooks/sync.rs:864:5
    |
864 |     let mut files = files;
    |     ^^^^^^^^^^^^^^^^^^^^^^
    |
help: `files` is initially defined here
   --> src/native/task_status_hooks/sync.rs:635:9
    |
635 |     let mut files = Vec::with_capacity(captured_strings.len());
    |         ^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals
    = note: `#[warn(clippy::redundant_locals)]` on by default

warning: this function has too many arguments (14/7)
    --> src/native/task_status_hooks/sync.rs:1763:1
     |
1763 | / fn consume_blocked_links_after_compose(
1764 | |     compose: &mut ComposeResult,
1765 | |     files: &[FileScan],
1766 | |     daily_path: &Path,
...    |
1777 | |     project_tasks: &BTreeSet<(PathBuf, String)>,
1778 | | ) -> (Vec<ConsumedBlockedReference>, Vec<RemovedEmptyPomodoro>) {
     | |_______________________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:154:6
    |
154 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:183:6
    |
183 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/vault_cache.rs:211:6
    |
211 | ) -> Result<(BTreeMap<String, Vec<T>>, Vec<CacheError>), CacheError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (8/7)
   --> src/native/vault_cache.rs:401:1
    |
401 | / fn load_namespace_captured_at<T, Admission>(
402 | |     vault: &Path,
403 | |     captured: &[(PathBuf, String, Vec<u8>)],
404 | |     namespace: &str,
...   |
411 | | where
412 | |     T: Serialize + DeserializeOwned + Clone,
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (8/7)
   --> src/native/vault_cache.rs:544:1
    |
544 | / fn load_namespace_at<T, Admission>(
545 | |     vault: &Path,
546 | |     paths: &[PathBuf],
547 | |     namespace: &str,
...   |
554 | | where
555 | |     T: Serialize + DeserializeOwned + Clone,
    | |____________________________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/vault_cache.rs:856:1
    |
856 | / fn persist_session<T, Admission>(
857 | |     session: EnvelopeSession<T>,
858 | |     namespace: &str,
859 | |     namespace_schema: u32,
...   |
866 | | ) where
867 | |     T: Serialize,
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
    = note: `#[warn(clippy::useless_vec)]` on by default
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

warning: `bob-obsidian` (lib) generated 1038 warnings
error: could not compile `bob-obsidian` (lib) due to 3 previous errors; 1038 warnings emitted
warning: build failed, waiting for other jobs to finish...
warning: the `Err`-variant returned from this closure is very large
   --> src/native/albums/sync.rs:988:13
    |
988 |             || txn.deps.validate(&vault),
    |             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err
    = note: `#[warn(clippy::result_large_err)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/albums/update/ops.rs:179:6
    |
179 | ) -> Result<OpOutcome, OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 168 bytes
    |
    = help: try reducing the size of `native::albums::update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::albums::update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/albums/write.rs:357:57
    |
357 |         let error = write_staged_files_guarded(&staged, || deps.validate(root))
    |                                                         ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/albums/write.rs:443:57
    |
443 |         let error = write_staged_files_guarded(&staged, || deps.validate(root))
    |                                                         ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/albums/write.rs:539:53
    |
539 |         let error = write_staged_files_guarded(&[], || deps.validate(root))
    |                                                     ^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
  --> src/native/attachments/tests.rs:38:1
   |
38 | / fn record(
39 | |     vault: &std::path::Path,
40 | |     host: &str,
41 | |     ts: &str,
...  |
46 | |     via: &str,
47 | | ) {
   | |_^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this method chain can be written more clearly with `if .. else ..`
   --> src/native/attachments/tests.rs:205:19
    |
205 |         let via = with_via.then_some(",\"via\":\"cli\"").unwrap_or("");
    |                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `if with_via { ",\"via\":\"cli\"" } else { "" }`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#obfuscated_if_else
    = note: `#[warn(clippy::obfuscated_if_else)]` on by default

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/tests.rs:258:6
    |
258 | ) -> Result<(String, Vec<ops::OpResult>, Vec<InverseOp>), ops::OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/bank/config_update/tests.rs:266:6
    |
266 | ) -> Result<(String, Vec<ops::OpResult>, Vec<InverseOp>), ops::OpError> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 136 bytes
    |
    = help: try reducing the size of `native::bank::config_update::ops::OpError`, for example by boxing large elements or replacing it with `Box<native::bank::config_update::ops::OpError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/bank/status.rs:623:9
    |
623 | /         journal.imports =
624 | |             vec![import(1, 5, 5, 10_000, 6), import(8, 12, 12, 10_000, 12)];
    | |____________________________________________________________________________^
    |
note: consider initializing the variable with `native::bank::journal::JournalSnapshot { imports: vec![import(1, 5, 5, 10_000, 6), import(8, 12, 12, 10_000, 12)], ..Default::default() }` and removing relevant reassignments
   --> src/native/bank/status.rs:622:9
    |
622 |         let mut journal = JournalSnapshot::default();
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default
    = note: `#[warn(clippy::field_reassign_with_default)]` on by default

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/bank/status.rs:650:9
    |
650 | /         journal.imports =
651 | |             vec![import(1, 5, 5, 10_000, 5), import(1, 5, 5, 10_250, 5)];
    | |_________________________________________________________________________^
    |
note: consider initializing the variable with `native::bank::journal::JournalSnapshot { imports: vec![import(1, 5, 5, 10_000, 5), import(1, 5, 5, 10_250, 5)], ..Default::default() }` and removing relevant reassignments
   --> src/native/bank/status.rs:649:9
    |
649 |         let mut journal = JournalSnapshot::default();
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: field assignment outside of initializer for an instance created with Default::default()
   --> src/native/bank/subscriptions/coverage.rs:152:9
    |
152 | /         journal.imports = vec![
153 | |             import("checking", date(2026, 1, 1), date(2026, 1, 31)),
154 | |             import("savings", date(2026, 2, 1), date(2026, 2, 28)),
155 | |         ];
    | |__________^
    |
note: consider initializing the variable with `native::bank::journal::JournalSnapshot { imports: vec![
                  import("checking", date(2026, 1, 1), date(2026, 1, 31)),
                  import("savings", date(2026, 2, 1), date(2026, 2, 28)),
              ], ..Default::default() }` and removing relevant reassignments
   --> src/native/bank/subscriptions/coverage.rs:151:9
    |
151 |         let mut journal = JournalSnapshot::default();
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this function has too many arguments (8/7)
   --> src/native/bank/subscriptions/ledger.rs:566:5
    |
566 | /     fn row(
567 | |         account: &str,
568 | |         day: NaiveDate,
569 | |         cents: i64,
...   |
574 | |         line: usize,
575 | |     ) -> BankRow {
    | |________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this closure is very large
    --> src/native/bank/tests.rs:1522:9
     |
1522 |         || Ok(()),
     |         ^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocked_tasks.rs:370:10
    |
370 |     ) -> Result<PlannedDependencyUpdate, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/blocked_tasks.rs:634:10
    |
634 |     ) -> Result<DependentRef, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/note_pull.rs:1676:39
     |
1676 |     fn plan(harness: &mut Harness) -> Result<PlannedCaptureItem, CaptureError> {
     |                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/capture/project_note.rs:3496:10
     |
3496 |     ) -> Result<PlannedCaptureItem, CaptureError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
     |
     = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/sections.rs:14:6
   |
14 | ) -> Result<ParsedCaptureText, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/sections.rs:31:6
   |
31 | ) -> Result<ParsedCaptureText, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/capture/snooze.rs:735:67
    |
735 |                       write_staged_files_guarded(&batch.text_files, || {
    |  ___________________________________________________________________^
736 | |                         batch.read_guards.validate(dir.path())
737 | |                     });
    | |_____________________^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
  --> src/native/capture/tests/mod.rs:20:6
   |
20 | ) -> Result<ParsedCaptureText, CaptureError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
   |
   = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/capture/tests/clip_sites.rs:157:10
    |
157 |     ) -> Result<PlannedCaptureBatch, CaptureError> {
    |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 248 bytes
    |
    = help: try reducing the size of `native::capture::output::CaptureError`, for example by boxing large elements or replacing it with `Box<native::capture::output::CaptureError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this match could be written as a `let` statement
    --> src/native/capture_language/close_log.rs:1988:9
     |
1988 | /         match lex_bullets(close, draft).expect("valid bullets") {
1989 | |             CloseLogLexed { entries, dangling } => {
1990 | |                 assert!(dangling.is_empty(), "unexpected dangling");
1991 | |                 entries
...    |
1996 | |         }
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_single_binding
     = note: `#[warn(clippy::match_single_binding)]` on by default
help: consider using a `let` statement
     |
1988 ~         let CloseLogLexed { entries, dangling } = lex_bullets(close, draft).expect("valid bullets");
1989 +         {
1990 +             assert!(dangling.is_empty(), "unexpected dangling");
1991 +             entries
1992 +                 .into_iter()
1993 +                 .map(|entry| (entry.index, entry.text, entry.details))
1994 +                 .collect()
1995 +         }
     |

warning: this match could be written as a `let` statement
    --> src/native/capture_language/close_log.rs:2094:9
     |
2094 | /         match lex_bullets("x", "x\n- 1").expect("dangling") {
2095 | |             CloseLogLexed { entries, dangling } => {
2096 | |                 assert!(entries.is_empty());
2097 | |                 assert_eq!(dangling.len(), 1);
...    |
2100 | |         }
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_single_binding
help: consider using a `let` statement
     |
2094 ~         let CloseLogLexed { entries, dangling } = lex_bullets("x", "x\n- 1").expect("dangling");
2095 +         {
2096 +             assert!(entries.is_empty());
2097 +             assert_eq!(dangling.len(), 1);
2098 +             assert_eq!(dangling[0].index, Some(1));
2099 +         }
     |

warning: this match could be written as a `let` statement
    --> src/native/capture_language/close_log.rs:2169:9
     |
2169 | /         match lex_bullets("x1~2", "x1~2\n- 1 ok\n- wired").expect_err("missing")
2170 | |         {
2171 | |             error => assert!(
2172 | |                 error.message.contains("- 1 wired"),
...    |
2175 | |             ),
2176 | |         }
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_single_binding
help: consider using a `let` statement
     |
2169 ~         let error = lex_bullets("x1~2", "x1~2\n- 1 ok\n- wired").expect_err("missing");
2170 +         assert!(
2171 +             error.message.contains("- 1 wired"),
2172 +             "{}",
2173 +             error.message
2174 +         )
     |

warning: this match could be written as a `let` statement
    --> src/native/capture_language/close_log.rs:2666:9
     |
2666 | /         match lex_bullets("x", "x\n- *").expect("dangling star") {
2667 | |             CloseLogLexed { entries, dangling } => {
2668 | |                 assert!(entries.is_empty());
2669 | |                 assert_eq!(dangling.len(), 1);
...    |
2672 | |         }
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_single_binding
help: consider using a `let` statement
     |
2666 ~         let CloseLogLexed { entries, dangling } = lex_bullets("x", "x\n- *").expect("dangling star");
2667 +         {
2668 +             assert!(entries.is_empty());
2669 +             assert_eq!(dangling.len(), 1);
2670 +             assert_eq!(dangling[0].index, None);
2671 +         }
     |

warning: this match could be written as a `let` statement
    --> src/native/capture_language/close_log.rs:2673:9
     |
2673 | /         match lex_bullets("x", "x\n- *\n  - dropped").expect("dangling details")
2674 | |         {
2675 | |             CloseLogLexed { entries, dangling } => {
2676 | |                 assert!(entries.is_empty());
...    |
2680 | |         }
     | |_________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#match_single_binding
help: consider using a `let` statement
     |
2673 ~         let CloseLogLexed { entries, dangling } = lex_bullets("x", "x\n- *\n  - dropped").expect("dangling details");
2674 +         {
2675 +             assert!(entries.is_empty());
2676 +             assert_eq!(dangling.len(), 1);
2677 +             assert_eq!(dangling[0].index, None);
2678 +         }
     |

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/capture_language/editor_parse.rs:6070:5
     |
6070 |     seen.clip = has_clip;
     |     ^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::capture_language::editor_parse::SeenMarkers { clip: has_clip, ..Default::default() }` and removing relevant reassignments
    --> src/native/capture_language/editor_parse.rs:6069:5
     |
6069 |     let mut seen = SeenMarkers::default();
     |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/capture_language/tests/editor_spans.rs:97:16
    |
 97 |       let cases: &[(
    |  ________________^
 98 | |         &str,
 99 | |         &[(usize, usize, SpanKind, Option<ProjectNoteForm>)],
100 | |         &[Need],
101 | |     )] = &[
    | |______^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: function call inside of `expect`
  --> src/native/capture_language/tests/goto.rs:55:42
   |
55 |         let completion = field(raw, end).expect(&format!("{raw:?} completes"));
   |                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|| panic!("{raw:?} completes"))`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call
   = note: `#[warn(clippy::expect_fun_call)]` on by default

warning: function call inside of `expect`
   --> src/native/capture_language/tests/goto.rs:104:22
    |
104 |         execute(raw).expect(&format!("{raw} stays prose"));
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} stays prose"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
   --> src/native/capture_language/tests/goto.rs:121:35
    |
121 |         let parsed = execute(raw).expect(&format!("{raw} stays prose"));
    |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} stays prose"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: called `filter(..).next_back()` on an `DoubleEndedIterator`. This is more succinctly expressed by calling `.rfind(..)` instead
    --> src/native/capture_language/tests/grammar.rs:1377:29
     |
1377 |           let last_operator = raw
     |  _____________________________^
1378 | |             .split_whitespace()
1379 | |             .filter(|token| token.starts_with('+') || token.starts_with('-'))
1380 | |             .next_back()
     | |________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#filter_next
help: try
     |
1377 ~         let last_operator = raw
1378 +             .split_whitespace().rfind(|token| token.starts_with('+') || token.starts_with('-'))
     |

warning: function call inside of `expect`
    --> src/native/capture_language/tests/grammar.rs:2708:35
     |
2708 |         let parsed = execute(raw).expect(&format!("{raw} stays prose"));
     |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} stays prose"))`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
    --> src/native/capture_language/tests/grammar.rs:2745:48
     |
2745 |         let completion = field(raw, raw.len()).expect(&format!("{raw} completes"));
     |                                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|| panic!("{raw} completes"))`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
    --> src/native/capture_language/tests/grammar.rs:2754:22
     |
2754 |         execute(raw).expect(&format!("{raw} executes as prose"));
     |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} executes as prose"))`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
  --> src/native/capture_language/tests/note_goto.rs:55:42
   |
55 |         let completion = field(raw, end).expect(&format!("{raw:?} completes"));
   |                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|| panic!("{raw:?} completes"))`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
   --> src/native/capture_language/tests/note_goto.rs:128:22
    |
128 |         execute(raw).expect(&format!("{raw} stays prose"));
    |                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} stays prose"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: function call inside of `expect`
   --> src/native/capture_language/tests/note_goto.rs:144:35
    |
144 |         let parsed = execute(raw).expect(&format!("{raw} stays prose"));
    |                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: try: `unwrap_or_else(|_| panic!("{raw} stays prose"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#expect_fun_call

warning: `to_string` applied to a type that implements `Display` in `format!` args
    --> src/native/capture_parse.rs:5207:13
     |
5207 |             "Blaze @eat"[..start].to_string(),
     |             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: use this: `&"Blaze @eat"[..start]`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: `to_string` applied to a type that implements `Display` in `format!` args
    --> src/native/capture_parse.rs:5209:13
     |
5209 |             "Blaze @eat"[end..].to_string(),
     |             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: use this: `&"Blaze @eat"[end..]`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#to_string_in_format_args

warning: unnecessary use of `get(Path::new("b.md")).is_none()`
   --> src/native/capture_pomodoro_close/linked_task_tests.rs:223:28
    |
223 |         plan.changed_files.get(Path::new("b.md")).is_none(),
    |         -------------------^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |         |
    |         help: replace it with: `!plan.changed_files.contains_key(Path::new("b.md"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check
    = note: `#[warn(clippy::unnecessary_get_then_check)]` on by default

warning: struct pattern is not needed for a unit variant
    --> src/native/capture_record.rs:1486:61
     |
1486 | ...                   Some(PerRouteDecision::Unclaimed { .. })
     |                                                       ^^^^^^^ help: remove the struct pattern
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unneeded_struct_pattern
     = note: `#[warn(clippy::unneeded_struct_pattern)]` on by default

warning: struct pattern is not needed for a unit variant
    --> src/native/capture_record.rs:1507:45
     |
1507 |             Some(PerRouteDecision::Unclaimed { .. }) | None
     |                                             ^^^^^^^ help: remove the struct pattern
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unneeded_struct_pattern

warning: struct pattern is not needed for a unit variant
  --> src/native/capture_shape.rs:56:36
   |
56 |         | CaptureKind::PomodoroNote { .. } => CaptureShape::Note,
   |                                    ^^^^^^^ help: remove the struct pattern
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unneeded_struct_pattern

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/day_span/vector_tests.rs:422:30
    |
422 |           let mut actual_gaps: Vec<(
    |  ______________________________^
423 | |             i64,
424 | |             i64,
425 | |             i64,
...   |
428 | |             Option<String>,
429 | |         )> = Vec::new();
    | |__________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/day_span/vector_tests.rs:443:32
    |
443 |           let mut expected_gaps: Vec<(
    |  ________________________________^
444 | |             i64,
445 | |             i64,
446 | |             i64,
...   |
449 | |             Option<String>,
450 | |         )> = case
    | |__________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: redundant redefinition of a binding `plans`
   --> src/native/prose/inbound.rs:478:9
    |
478 |         let mut plans = plans;
    |         ^^^^^^^^^^^^^^^^^^^^^^
    |
help: `plans` is initially defined here
   --> src/native/prose/inbound.rs:472:13
    |
472 |         let mut plans =
    |             ^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals
    = note: `#[warn(clippy::redundant_locals)]` on by default

warning: the `Err`-variant returned from this function is very large
  --> src/native/prose/tests/section_model.rs:12:6
   |
12 | ) -> Result<super::ProseSection<'a>, super::SectionRefusal> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::prose::section_model::SectionRefusal`, for example by boxing large elements or replacing it with `Box<native::prose::section_model::SectionRefusal>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the following explicit lifetimes could be elided: 'a
  --> src/native/prose/tests/section_model.rs:25:12
   |
25 | fn refusal<'a>(
   |            ^^
26 |     path: &Path,
27 |     text: &'a str,
   |            ^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#needless_lifetimes
help: elide the lifetimes
   |
25 ~ fn refusal(
26 |     path: &Path,
27 ~     text: &str,
   |

warning: this assertion has a constant value
   --> src/native/file_coordination.rs:225:9
    |
225 |         assert!(!IS_COORDINATED);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: consider moving this into a const block: `const { assert!(..) }`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#assertions_on_constants
    = note: `#[warn(clippy::assertions_on_constants)]` on by default

warning: unnecessary use of `get(&(
                         occurrence_key("primary", "deerwood"),
                         "2026-10-30".to_string()
                     ))
                     .is_none()`
    --> src/native/gcal/journal.rs:2121:14
     |
2121 |               .get(&(
     |  ______________^
2122 | |                 occurrence_key("primary", "deerwood"),
2123 | |                 "2026-10-30".to_string()
2124 | |             ))
2125 | |             .is_none());
     | |______________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check
help: replace it with
     |
2120 ~         assert!(!state.contains_key(&(
2121 +                 occurrence_key("primary", "deerwood"),
2122 +                 "2026-10-30".to_string()
2123 ~             )));
     |

warning: very complex type used. Consider factoring parts into `type` definitions
    --> src/native/gmail/compose/draft.rs:1732:24
     |
1732 |         let mutations: Vec<(&str, fn(&mut Preview))> = vec![
     |                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: called `.err().expect()` on a `Result` value
    --> src/native/gmail/gog.rs:1378:10
     |
1378 |           .err()
     |  __________^
1379 | |         .expect("size mismatch must fail");
     | |_______________^ help: try: `expect_err`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#err_expect
     = note: `#[warn(clippy::err_expect)]` on by default

warning: called `.err().expect()` on a `Result` value
    --> src/native/gmail/gog.rs:1387:60
     |
1387 |             let error = parse_attachment_response(&stdout).err().expect("fail");
     |                                                            ^^^^^^^^^^^^ help: try: `expect_err`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#err_expect

warning: called `.err().expect()` on a `Result` value
    --> src/native/gmail/gog.rs:1553:56
     |
1553 |             let error = normalize_threads_list(stdout).err().expect("fail");
     |                                                        ^^^^^^^^^^^^ help: try: `expect_err`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#err_expect

warning: called `.err().expect()` on a `Result` value
    --> src/native/gmail/gog.rs:1640:50
     |
1640 |             let error = parse_sent_receipt(&bad).err().expect("fail");
     |                                                  ^^^^^^^^^^^^ help: try: `expect_err`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#err_expect

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/archive_preview.rs:2141:30
     |
2141 |         let forward = digest(&[duplicates.clone()]);
     |                              ^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&duplicates)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: unnecessary use of `get(&("other@example.com".to_string(), THREAD.to_string()))
                         .is_none()`
    --> src/native/gmail/sync/archive_state.rs:2952:18
     |
2951 | /              listed
2952 | |                  .get(&("other@example.com".to_string(), THREAD.to_string()))
     | | __________________^
2953 | ||                 .is_none(),
     | ||__________________________^ help: replace it with: `!listed.contains_key(&("other@example.com".to_string(), THREAD.to_string()))`
     |  |__________________________|
     |
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check

warning: this assertion has a constant value
   --> src/native/gmail/sync/discover.rs:885:9
    |
885 |         assert!(DEFAULT_LIMIT <= MAX_LIMIT);
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: consider moving this into a const block: `const { assert!(..) }`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#assertions_on_constants

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/report.rs:1572:46
     |
1572 |         let first = ArchiveRow::from_reviews(&[review.clone()], &empty);
     |                                              ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&review)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/gmail/sync/report.rs:2124:9
     |
2124 |         outcome.failed = true;
     |         ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::gmail::sync::file::FilingOutcome { failed: true, ..Default::default() }` and removing relevant reassignments
    --> src/native/gmail/sync/report.rs:2123:9
     |
2123 |         let mut outcome = FilingOutcome::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/gmail/sync/report.rs:2146:9
     |
2146 |         outcome.applied = true;
     |         ^^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::gmail::sync::file::FilingOutcome { applied: true, watch_snapshot: WatchScan::default(), ..Default::default() }` and removing relevant reassignments
    --> src/native/gmail/sync/report.rs:2145:9
     |
2145 |         let mut outcome = FilingOutcome::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/gmail/sync/report.rs:2227:9
     |
2227 |         outcome.failed = true;
     |         ^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::gmail::sync::file::FilingOutcome { failed: true, ..Default::default() }` and removing relevant reassignments
    --> src/native/gmail/sync/report.rs:2226:9
     |
2226 |         let mut outcome = FilingOutcome::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/gmail/sync/report.rs:2312:9
     |
2312 |         live.applied = true;
     |         ^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::gmail::sync::file::FilingOutcome { applied: true, ..Default::default() }` and removing relevant reassignments
    --> src/native/gmail/sync/report.rs:2311:9
     |
2311 |         let mut live = FilingOutcome::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/gmail/sync/report.rs:2315:9
     |
2315 |         dry.applied = true;
     |         ^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::gmail::sync::file::FilingOutcome { applied: true, ..Default::default() }` and removing relevant reassignments
    --> src/native/gmail/sync/report.rs:2314:9
     |
2314 |         let mut dry = FilingOutcome::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1313:13
     |
1313 |             &[thread.clone()],
     |             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1352:58
     |
1352 |         let mut watching = task(dir.path(), "job.md", 1, &[thread.clone()]);
     |                                                          ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1396:13
     |
1396 |             &[thread.clone()],
     |             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1430:13
     |
1430 |             &[thread.clone()],
     |             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1469:43
     |
1469 |             task(dir.path(), "job.md", 1, &[held_thread.clone()]),
     |                                           ^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&held_thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1470:44
     |
1470 |             task(dir.path(), "body.md", 1, &[fresh_thread.clone()]),
     |                                            ^^^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&fresh_thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1580:45
     |
1580 |             ..task(dir.path(), "job.md", 1, &[thread.clone()])
     |                                             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1588:45
     |
1588 |             ..task(dir.path(), "job.md", 2, &[thread.clone()])
     |                                             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1641:13
     |
1641 |             &[old_thread.clone()],
     |             ^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&old_thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1706:13
     |
1706 |             &[thread.clone()],
     |             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1756:13
     |
1756 |             &[thread.clone()],
     |             ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1816:17
     |
1816 |                 &[thread.clone()],
     |                 ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/gmail/sync/watch_apply.rs:1877:58
     |
1877 |         let mut watching = task(dir.path(), "job.md", 1, &[thread.clone()]);
     |                                                          ^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&thread)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/gmail/worker.rs:275:17
    |
275 |                 assert_eq!(job.notes, [canonical_note.clone()]);
    |                 ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: initializer for `thread_local` value can be made `const`
  --> src/native/highlights_ref/overwrite/execute.rs:62:58
   |
62 |     static FAILPOINT: Cell<Option<OverwriteFailpoint>> = Cell::new(None);
   |                                                          ^^^^^^^^^^^^^^^ help: replace with: `const { Cell::new(None) }`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#missing_const_for_thread_local
   = note: `#[warn(clippy::missing_const_for_thread_local)]` on by default

warning: field assignment outside of initializer for an instance created with Default::default()
    --> src/native/highlights_ref/overwrite/execute.rs:3108:9
     |
3108 |         request.explicit_title = Some("A Better Report".to_string());
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     |
note: consider initializing the variable with `native::highlights_ref::overwrite::OverwriteRequest { explicit_title: Some("A Better Report".to_string()), explicit_status: Some("next".to_string()), replacement_audio_path: Some("lib/papers/report.m4a".to_string()), ..Default::default() }` and removing relevant reassignments
    --> src/native/highlights_ref/overwrite/execute.rs:3107:9
     |
3107 |         let mut request = super::super::OverwriteRequest::default();
     |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#field_reassign_with_default

warning: this call to `clone` can be replaced with `std::slice::from_ref`
   --> src/native/highlights_ref/tests/continuations.rs:249:42
    |
249 |     let plan = super::plan_continuations(&[first.clone()]);
    |                                          ^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&first)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: redundant redefinition of a binding `first`
   --> src/native/highlights_ref/tests/sections.rs:555:9
    |
555 |         let first = first;
    |         ^^^^^^^^^^^^^^^^^^
    |
help: `first` is initially defined here
   --> src/native/highlights_ref/tests/sections.rs:519:14
    |
519 |         let (first, second) = if first_sticky {
    |              ^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals

warning: replacing text with itself
    --> src/native/highlights_ref/tests/sections_render.rs:1103:22
     |
1103 |       let at_sidecar = sidecar
     |  ______________________^
1104 | |         .replace("#what-is-it", "@what-is-it")
1105 | |         .replace("# what is it", "# what is it");
     | |________________________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#no_effect_replace
     = note: `#[warn(clippy::no_effect_replace)]` on by default

warning: an array of `Range` that is only one element
   --> src/native/highlights_ref/tests/underlines.rs:290:41
    |
290 |         apply_emphasis(already_strong, &[strong_start..strong_end]),
    |                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
    |
290 -         apply_emphasis(already_strong, &[strong_start..strong_end]),
290 +         apply_emphasis(already_strong, &(strong_start..strong_end).collect::<std::vec::Vec<usize>>()),
    |

warning: unnecessary use of `get(Path::new("orphan.md"))
                 .is_none()`
   --> src/native/notebooks/tests.rs:311:10
    |
311 |           .get(Path::new("orphan.md"))
    |  __________^
312 | |         .is_none());
    | |__________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check
help: replace it with
    |
308 ~     assert!(!analysis
309 +         .graph
310 ~         .notebooks.contains_key(Path::new("orphan.md")));
    |

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/ob.rs:1127:58
     |
1127 |             commit_paths(&vault, &env, "bracket change", &[bracketed.clone()])
     |                                                          ^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&bracketed)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: unnecessary use of `get(&path).is_none()`
   --> src/native/periods/brief.rs:278:28
    |
278 |                 if buffers.get(&path).is_none() {
    |                    --------^^^^^^^^^^^^^^^^^^^^
    |                    |
    |                    help: replace it with: `!buffers.contains_key(&path)`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check

warning: consider using `sort_by_key`
   --> src/native/periods/list.rs:383:9
    |
383 |         sorted.sort_by(|a, b| sort_key(b).cmp(&sort_key(a)));
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_sort_by
help: try
    |
383 -         sorted.sort_by(|a, b| sort_key(b).cmp(&sort_key(a)));
383 +         sorted.sort_by_key(|b| std::cmp::Reverse(sort_key(b)));
    |

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/pomodoro.rs:1074:51
     |
1074 |             render_tmux_theme_name(status, "BOB", &[theme.clone()], true),
     |                                                   ^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&theme)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: the `Err`-variant returned from this function is very large
  --> src/native/props/contract/tests.rs:91:6
   |
91 | ) -> Result<PlanOutcome, PropsError> {
   |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
   |
   = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/props/plan.rs:2027:10
     |
2027 |     ) -> Result<PlanOutcome, PropsError> {
     |          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 128 bytes
     |
     = help: try reducing the size of `native::props::PropsError`, for example by boxing large elements or replacing it with `Box<native::props::PropsError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: a `Vec` of `Range` that is only one element
    --> src/native/records/plan.rs:1756:51
     |
1756 |         assert_eq!(companions.source_ranges, Some(vec![20..35]));
     |                                                   ^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
     |
1756 -         assert_eq!(companions.source_ranges, Some(vec![20..35]));
1756 +         assert_eq!(companions.source_ranges, Some((20..35).collect::<std::vec::Vec<usize>>()));
     |
help: if you wanted a `Vec` of len 35, try
     |
1756 -         assert_eq!(companions.source_ranges, Some(vec![20..35]));
1756 +         assert_eq!(companions.source_ranges, Some(vec![20; 35]));
     |

warning: a `Vec` of `Range` that is only one element
    --> src/native/records/plan.rs:1794:61
     |
1794 |         assert_eq!(result.properties[3].source_ranges, Some(vec![40..43]));
     |                                                             ^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
     |
1794 -         assert_eq!(result.properties[3].source_ranges, Some(vec![40..43]));
1794 +         assert_eq!(result.properties[3].source_ranges, Some((40..43).collect::<std::vec::Vec<usize>>()));
     |
help: if you wanted a `Vec` of len 43, try
     |
1794 -         assert_eq!(result.properties[3].source_ranges, Some(vec![40..43]));
1794 +         assert_eq!(result.properties[3].source_ranges, Some(vec![40; 43]));
     |

warning: a `Vec` of `Range` that is only one element
    --> src/native/records/plan.rs:1855:58
     |
1855 |         assert_eq!(result.invalid[0].source_ranges, Some(vec![12..20]));
     |                                                          ^^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
     |
1855 -         assert_eq!(result.invalid[0].source_ranges, Some(vec![12..20]));
1855 +         assert_eq!(result.invalid[0].source_ranges, Some((12..20).collect::<std::vec::Vec<usize>>()));
     |
help: if you wanted a `Vec` of len 20, try
     |
1855 -         assert_eq!(result.invalid[0].source_ranges, Some(vec![12..20]));
1855 +         assert_eq!(result.invalid[0].source_ranges, Some(vec![12; 20]));
     |

warning: a `Vec` of `Range` that is only one element
    --> src/native/records/plan.rs:1856:61
     |
1856 |         assert_eq!(result.properties[2].source_ranges, Some(vec![3..11]));
     |                                                             ^^^^^^^^^^^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#single_range_in_vec_init
help: if you wanted a `Vec` that contains the entire range, try
     |
1856 -         assert_eq!(result.properties[2].source_ranges, Some(vec![3..11]));
1856 +         assert_eq!(result.properties[2].source_ranges, Some((3..11).collect::<std::vec::Vec<usize>>()));
     |
help: if you wanted a `Vec` of len 11, try
     |
1856 -         assert_eq!(result.properties[2].source_ranges, Some(vec![3..11]));
1856 +         assert_eq!(result.properties[2].source_ranges, Some(vec![3; 11]));
     |

warning: the `Err`-variant returned from this function is very large
   --> src/native/records/schema.rs:777:6
    |
777 | ) -> Result<RecordsConfig, RecordDiagnostic> {
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
    |
    = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
    --> src/native/records/schema.rs:2127:29
     |
2127 |     fn parse(text: &str) -> Result<RecordsConfig, super::RecordDiagnostic> {
     |                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 240 bytes
     |
     = help: try reducing the size of `native::records::schema::RecordDiagnostic`, for example by boxing large elements or replacing it with `Box<native::records::schema::RecordDiagnostic>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this call to `clone` can be replaced with `std::slice::from_ref`
    --> src/native/ref_library/attach.rs:2353:17
     |
2353 |                 &[later_page.clone()],
     |                 ^^^^^^^^^^^^^^^^^^^^^ help: try: `std::slice::from_ref(&later_page)`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#cloned_ref_to_slice_refs

warning: initializer for `thread_local` value can be made `const`
  --> src/native/snooze/cli.rs:56:9
   |
56 |         RefCell::new(VecDeque::new());
   |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: replace with: `const { RefCell::new(VecDeque::new()) }`
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#missing_const_for_thread_local

warning: very complex type used. Consider factoring parts into `type` definitions
  --> src/native/snooze/notify.rs:18:28
   |
18 |     static TEST_PID_ALIVE: std::cell::RefCell<Option<fn(i32) -> bool>> =
   |                            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: this function has too many arguments (9/7)
  --> src/native/task_complete/tests/offer_close_tests.rs:21:1
   |
21 | / fn input<'a>(
22 | |     key: &'a str,
23 | |     path: &'a Path,
24 | |     line_index: usize,
...  |
30 | |     index: &'a crate::native::vault_links::NoteIndex,
31 | | ) -> OfferCloseInput<'a> {
   | |________________________^
   |
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: this function has too many arguments (9/7)
   --> src/native/task_complete/tests/offer_close_tests.rs:399:1
    |
399 | / fn fixture_input<'a>(
400 | |     key: &'a str,
401 | |     path: &'a Path,
402 | |     line_index: usize,
...   |
408 | |     index: &'a crate::native::vault_links::NoteIndex,
409 | | ) -> OfferCloseInput<'a> {
    | |________________________^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/compose.rs:457:6
    |
457 | ) -> Result<(), SyncError> {
    |      ^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this function is very large
   --> src/native/task_status_hooks/retry.rs:168:6
    |
168 | ) -> Result<SyncResult, SyncError>
    |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
   --> src/native/task_status_hooks/retry.rs:737:23
    |
737 |           let attempt = move |_attempt_number: u32| {
    |  _______________________^
738 | |             *calls.borrow_mut() += 1;
739 | |             results
740 | |                 .next()
741 | |                 .expect("retry_loop requested more attempts than were scripted")
742 | |         };
    | |_________^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: very complex type used. Consider factoring parts into `type` definitions
   --> src/native/task_status_hooks/retry.rs:962:10
    |
962 |       ) -> (
    |  __________^
963 | |         Rc<RefCell<u32>>,
964 | |         Rc<RefCell<Vec<Duration>>>,
965 | |         impl FnMut() -> Result<(), SyncError>,
...   |
970 | |         ) -> Result<SyncResult, SyncError>,
971 | |     ) {
    | |_____^
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#type_complexity

warning: the `Err`-variant returned from this closure is very large
   --> src/native/task_status_hooks/retry.rs:978:20
    |
978 |           let plan = move || {
    |  ____________________^
979 | |             *plan_calls.borrow_mut() += 1;
980 | |             plans.next().expect(
981 | |                 "retry_live_loop requested more plans than were scripted",
982 | |             )
983 | |         };
    | |_________^ the `Err`-variant is at least 144 bytes
    |
    = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: the `Err`-variant returned from this closure is very large
    --> src/native/task_status_hooks/retry.rs:984:21
     |
 984 |           let apply = move |_pending: &(),
     |  _____________________^
 985 | |                           budget: LockPollBudget,
 986 | |                           timings: &mut LockTimings| {
 987 | |             apply_timeouts.borrow_mut().push(budget.window);
...    |
1007 | |             })
1008 | |         };
     | |_________^ the `Err`-variant is at least 144 bytes
     |
     = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: redundant redefinition of a binding `files`
   --> src/native/task_status_hooks/sync.rs:864:5
    |
864 |     let mut files = files;
    |     ^^^^^^^^^^^^^^^^^^^^^^
    |
help: `files` is initially defined here
   --> src/native/task_status_hooks/sync.rs:635:9
    |
635 |     let mut files = Vec::with_capacity(captured_strings.len());
    |         ^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_locals

warning: unnecessary use of `get(&edge("a.md", "dep")).is_none()`
   --> src/native/task_status_hooks/tests/sync.rs:699:27
    |
699 |     assert!(scanned.edges.get(&edge("a.md", "dep")).is_none());
    |             --------------^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |             |
    |             help: replace it with: `!scanned.edges.contains_key(&edge("a.md", "dep"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check

warning: unnecessary use of `get(&edge("a.md", "dep")).is_none()`
   --> src/native/task_status_hooks/tests/sync.rs:710:27
    |
710 |     assert!(scanned.edges.get(&edge("a.md", "dep")).is_none());
    |             --------------^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |             |
    |             help: replace it with: `!scanned.edges.contains_key(&edge("a.md", "dep"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check

warning: unnecessary use of `get(&edge("a.md", "dep")).is_none()`
   --> src/native/task_status_hooks/tests/sync.rs:721:27
    |
721 |     assert!(scanned.edges.get(&edge("a.md", "dep")).is_none());
    |             --------------^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |             |
    |             help: replace it with: `!scanned.edges.contains_key(&edge("a.md", "dep"))`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#unnecessary_get_then_check

warning: the `Err`-variant returned from this function is very large
    --> src/native/task_status_hooks/tests/sync.rs:1320:6
     |
1320 | ) -> Result<SyncResult, SyncError> {
     |      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ the `Err`-variant is at least 144 bytes
     |
     = help: try reducing the size of `native::task_status_hooks::output::SyncError`, for example by boxing large elements or replacing it with `Box<native::task_status_hooks::output::SyncError>`
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#result_large_err

warning: this function has too many arguments (8/7)
    --> src/native/vault_cache.rs:1218:5
     |
1218 | /     fn load_strings_using_admission<Admission>(
1219 | |         vault: &Path,
1220 | |         paths: &[PathBuf],
1221 | |         parser_calls: Arc<AtomicUsize>,
...    |
1226 | |         admit_cache_write: impl FnMut() -> Option<Admission>,
1227 | |     ) -> BTreeMap<String, Vec<String>> {
     | |______________________________________^
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#too_many_arguments

warning: call to `.clone()` on a reference in this situation does nothing
    --> src/native/records/render.rs:3451:26
     |
3451 |         let empty = front.clone();
     |                          ^^^^^^^^ help: remove this redundant call
     |
     = note: the type `str` does not implement `Clone`, so calling `clone` on `&str` copies the reference, which does not do anything and can be removed
     = note: `#[warn(noop_method_call)]` on by default

warning: `bob-obsidian` (lib test) generated 1153 warnings (1034 duplicates)
error: could not compile `bob-obsidian` (lib test) due to 3 previous errors; 1153 warnings emitted
error: recipe `check` failed on line 83 with exit code 101
failed  exit=101  duration=270816ms

