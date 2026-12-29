# Chat History - ace-run (bob-cli-19n.1.5--mon-0)

- **TIMESTAMP:** 2026-12-28 19:40:47 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** bob-cli-19n.1.5--mon-0

## Prompt

sase monitor start --command 'just check' --reason 'Retry just check for bob agents capacity after earlyoom SIGTERM on bob_cli lib test compile'

## Response

sase tool run 26654d4563a067d2e8e092b2766eb05c

✅  CHECK
────────────────────────────────────────────────
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator
   Compiling proc-macro2 v1.0.106
   Compiling unicode-ident v1.0.24
   Compiling quote v1.0.45
    Checking cfg-if v1.0.4
    Checking typenum v1.20.1
   Compiling libc v0.2.186
    Checking stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling siphasher v1.0.4
    Checking smallvec v1.15.2
    Checking memchr v2.8.1
   Compiling fastrand v2.5.0
    Checking bitflags v2.12.1
   Compiling shlex v2.0.1
   Compiling find-msvc-tools v0.1.9
    Checking equivalent v1.0.2
    Checking allocator-api2 v0.2.21
    Checking foldhash v0.2.0
   Compiling phf_shared v0.14.0
   Compiling cc v1.2.63
   Compiling parking_lot_core v0.9.12
   Compiling autocfg v1.5.1
   Compiling serde_core v1.0.228
    Checking rand_core v0.10.1
   Compiling getrandom v0.4.2
    Checking new_debug_unreachable v1.0.6
   Compiling generic-array v0.14.7
    Checking scopeguard v1.2.0
    Checking writeable v0.6.4
   Compiling phf_generator v0.14.0
    Checking litemap v0.8.3
    Checking lock_api v0.4.14
   Compiling icu_properties_data v2.3.0
   Compiling icu_normalizer_data v2.3.0
    Checking itoa v1.0.18
    Checking hashbrown v0.17.1
    Checking simd-adler32 v0.3.9
   Compiling phf_codegen v0.14.0
    Checking utf8_iter v1.0.4
    Checking precomputed-hash v0.1.1
   Compiling crc32fast v1.5.0
   Compiling serde v1.0.228
   Compiling num-traits v0.2.19
   Compiling rustix v1.1.5
    Checking adler2 v2.0.1
    Checking log v0.4.30
    Checking cpufeatures v0.3.0
    Checking utf8parse v0.2.2
    Checking miniz_oxide v0.8.9
    Checking anstyle-query v1.1.5
    Checking is_terminal_polyfill v1.70.2
    Checking anstyle-parse v1.0.0
    Checking anstyle v1.0.14
    Checking colorchoice v1.0.5
    Checking linux-raw-sys v0.12.1
    Checking tinyvec_macros v0.1.1
    Checking dtoa v1.0.11
    Checking chacha20 v0.10.2
    Checking indexmap v2.14.0
    Checking tendril v0.5.1
    Checking tinyvec v1.11.0
    Checking once_cell v1.21.4
    Checking hybrid-array v0.4.12
    Checking flate2 v1.1.9
    Checking dtoa-short v0.3.5
    Checking anstream v1.0.0
    Checking unicode-width v0.2.3
   Compiling zmij v1.0.21
   Compiling thiserror v2.0.18
    Checking clap_lex v1.1.0
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
    Checking cpufeatures v0.2.17
    Checking regex-syntax v0.8.10
    Checking strsim v0.11.1
    Checking weezl v0.1.12
    Checking crypto-common v0.1.7
    Checking block-padding v0.3.3
    Checking parking_lot v0.12.5
    Checking block-buffer v0.10.4
    Checking clap_builder v4.6.7
    Checking inout v0.1.4
   Compiling rquickjs-sys v0.12.1
    Checking rand v0.10.1
    Checking getopts v0.2.24
    Checking unicode-normalization v0.1.25
    Checking digest v0.10.7
    Checking block-buffer v0.12.0
    Checking cipher v0.4.4
    Checking crypto-common v0.2.2
    Checking string_cache v0.11.0
    Checking aho-corasick v1.1.4
    Checking nom v8.0.0
   Compiling web_atoms v0.3.0
    Checking fdeflate v0.3.7
    Checking phf_shared v0.12.1
    Checking servo_arc v0.5.0
    Checking pxfm v0.1.30
    Checking zune-core v0.5.3
   Compiling serde_json v1.0.150
    Checking unicode-properties v0.1.4
    Checking quick-error v2.0.1
    Checking unicode-bidi v0.3.18
    Checking byteorder-lite v0.1.0
    Checking iana-time-zone v0.1.65
    Checking bytecount v0.6.9
    Checking color_quant v1.1.0
   Compiling chrono-tz v0.10.4
    Checking percent-encoding v2.3.2
   Compiling pulldown-cmark v0.13.6
    Checking const-oid v0.10.2
    Checking rustc-hash v2.1.3
    Checking image-webp v0.2.4
    Checking gif v0.14.2
    Checking form_urlencoded v1.2.2
    Checking digest v0.11.3
    Checking zune-jpeg v0.5.15
    Checking png v0.18.1
    Checking stringprep v0.1.5
    Checking phf v0.12.1
    Checking tempfile v3.27.0
    Checking cbc v0.1.2
    Checking ecb v0.1.2
    Checking aes v0.8.4
    Checking md-5 v0.10.6
    Checking sha2 v0.10.9
    Checking regex-automata v0.4.14
    Checking encoding_rs v0.8.35
    Checking ttf-parser v0.25.1
    Checking unicase v2.10.0
    Checking rangemap v1.7.1
    Checking clap v4.6.7
    Checking ego-tree v0.11.1
    Checking is_executable v1.0.6
    Checking bytemuck v1.25.2
    Checking ryu v1.0.23
    Checking pulldown-cmark-escape v0.11.0
    Checking unsafe-libyaml v0.2.11
    Checking base64 v0.22.1
    Checking sha2 v0.11.0
    Checking fs2 v0.4.3
    Checking clap_complete v4.6.11
    Checking roxmltree v0.21.2
    Checking hex v0.4.3
    Checking bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/crates/bob-obsidian-assets)
    Checking similar v2.7.0
    Checking glob v0.3.4
    Checking nom_locate v5.0.0
   Compiling pkg-config v0.3.33
   Compiling vcpkg v0.2.15
    Checking wait-timeout v0.2.1
    Checking time-core v0.1.9
    Checking fnv v1.0.7
    Checking quick-error v1.2.3
    Checking moxcms v0.8.1
    Checking num-conv v0.2.2
    Checking deranged v0.5.8
    Checking bit-vec v0.10.2
    Checking powerfmt v0.2.0
    Checking rusty-fork v0.3.1
    Checking hashlink v0.12.1
    Checking quick-xml v0.41.0
    Checking rand_xorshift v0.5.0
    Checking core_detect v1.0.0
    Checking fallible-streaming-iterator v0.1.9
    Checking unarray v0.1.4
    Checking fallible-iterator v0.3.0
    Checking bit-set v0.11.1
    Checking regex v1.12.3
    Checking proptest v1.12.0
   Compiling libsqlite3-sys v0.38.1
   Compiling synstructure v0.14.0
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling derive_more-impl v2.1.1
   Compiling thiserror-impl v2.0.18
    Checking time v0.3.53
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling cssparser-macros v0.7.1
    Checking phf v0.14.0
    Checking derive_more v2.1.1
    Checking cssparser v0.38.0
    Checking lopdf v0.40.0
    Checking selectors v0.41.0
    Checking zerofrom v0.1.8
    Checking markup5ever v0.40.0
    Checking yoke v0.8.3
    Checking html5ever v0.40.1
    Checking zerovec v0.11.8
    Checking zerotrie v0.2.5
    Checking image v0.25.10
    Checking tinystr v0.8.4
    Checking potential_utf v0.1.6
    Checking icu_collections v2.3.0
    Checking icu_locale_core v2.3.0
    Checking scraper v0.29.0
    Checking chrono v0.4.44
    Checking serde_yaml v0.9.34+deprecated
    Checking plist v1.10.0
    Checking icu_provider v2.3.1
    Checking icu_properties v2.3.0
    Checking icu_normalizer v2.3.0
    Checking idna_adapter v1.2.2
    Checking idna v1.1.0
    Checking url v2.5.8
    Checking rusqlite v0.40.1
    Checking rquickjs-core v0.12.1
    Checking rquickjs v0.12.1
    Checking bob-obsidian v0.10.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=0s prio=normal reason=slot
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=0s prio=normal reason=earlier
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=60s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=60s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=120s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=120s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=180s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=180s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=240s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=240s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=300s prio=normal reason=memory (6GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=300s prio=normal reason=memory (6GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=360s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=360s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=420s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=420s prio=normal reason=memory (5GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=480s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=480s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=540s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=540s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=600s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=600s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=660s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=660s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=720s prio=normal reason=memory (3GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=720s prio=normal reason=memory (3GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=780s prio=normal reason=slot
warning: redundant field names in struct initialization
    --> src/native/bank/config_update/ops.rs:2350:13
     |
2350 |             op_index: op_index,
     |             ^^^^^^^^^^^^^^^^^^ help: replace it with: `op_index`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#redundant_field_names
     = note: `#[warn(clippy::redundant_field_names)]` on by default

warning: `staged_note_index` is ambiguous
   --> src/native/capture/note_graph_facts.rs:195:25
    |
195 |             let index = staged_note_index(ctx, planner, vault);
    |                         ^^^^^^^^^^^^^^^^^ ambiguous name
    |
    = warning: this was previously accepted by the compiler but is being phased out; it will become a hard error in a future release!
    = note: for more information, see issue #114095 <https://github.com/rust-lang/rust/issues/114095>
    = note: ambiguous because of multiple glob imports of a name in the same module
note: `staged_note_index` could refer to the function imported here
   --> src/native/capture/mod.rs:178:5
    |
178 | use dependencies::*;
    |     ^^^^^^^^^^^^^^^
    = help: consider adding an explicit import of `staged_note_index` to disambiguate
note: `staged_note_index` could also refer to the function imported here
   --> src/native/capture/mod.rs:216:5
    |
216 | use task_complete::*;
    |     ^^^^^^^^^^^^^^^^
    = help: consider adding an explicit import of `staged_note_index` to disambiguate
    = note: `#[warn(ambiguous_glob_imports)]` (part of `#[warn(future_incompatible)]`) on by default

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

warning: using tabs in doc comments is not recommended
 --> src/native/task_answer.rs:8:5
  |
8 | //!     - Pairing is per device.
  |     ^^^^ help: consider using four spaces per tab
  |
  = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.95.0/index.html#tabs_in_doc_comments
  = note: `#[warn(clippy::tabs_in_doc_comments)]` on by default

apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=840s prio=normal reason=slot
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=900s prio=normal reason=memory (4GiB available)
warning: `bob-obsidian` (lib test) generated 6 warnings (run `cargo clippy --fix --lib -p bob-obsidian --tests -- -D unused -A unused_extern_crates -A unused_macro_rules -D private_interfaces -D clippy::bind_instead_of_map -D clippy::bool_assert_comparison -D clippy::bool_comparison -D clippy::chars_next_cmp -D clippy::clone_on_copy -D clippy::cmp_owned -D clippy::collapsible_else_if -D clippy::collapsible_if -D clippy::collapsible_match -D clippy::collapsible_str_replace -D clippy::comparison_to_empty -D clippy::derivable_impls -D clippy::double_comparisons -D clippy::explicit_auto_deref -D clippy::extend_with_drain -D clippy::filter_map_bool_then -D clippy::for_kv_map -D clippy::items_after_test_module -D clippy::iter_cloned_collect -D clippy::len_zero -D clippy::let_and_return -D clippy::manual_contains -D clippy::manual_ignore_case_cmp -D clippy::manual_is_multiple_of -D clippy::manual_pattern_char_comparison -D clippy::manual_range_patterns -D clippy::manual_rem_euclid -D clippy::manual_unwrap_or -D clippy::map_identity -D clippy::needless_as_bytes -D clippy::needless_borrow -D clippy::needless_borrows_for_generic_args -D clippy::needless_option_as_deref -D clippy::needless_return -D clippy::op_ref -D clippy::print_literal -D clippy::question_mark -D clippy::redundant_closure -D clippy::single_char_add_str -D clippy::single_element_loop -D clippy::single_match -D clippy::unnecessary_lazy_evaluations -D clippy::unnecessary_map_or -D clippy::unnecessary_to_owned -D clippy::useless_concat -D clippy::useless_conversion -D clippy::useless_format -D clippy::while_let_on_iterator` to apply 4 suggestions)
error: could not compile `bob-obsidian` (lib test); 6 warnings emitted

Caused by:
  process didn't exit successfully: `/home/bryan/bin/apollo-rustc-wrapper /home/bryan/.rustup/toolchains/1.95.0-x86_64-unknown-linux-gnu/bin/clippy-driver /home/bryan/.rustup/toolchains/1.95.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name bob_cli --edition=2024 src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,future-incompat --emit=dep-info,metadata -C embed-bitcode=no -C debuginfo=line-tables-only --test --check-cfg 'cfg(docsrs,test)' --check-cfg 'cfg(feature, values())' -C metadata=774488837c13ed02 -C extra-filename=-6c84b951352b3f52 --out-dir /home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps -L dependency=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps --extern base64=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libbase64-15993057dadfeb3d.rmeta --extern bob_obsidian_assets=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libbob_obsidian_assets-0174afffa98c3d54.rmeta --extern chrono=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libchrono-f57b45dae99949b1.rmeta --extern chrono_tz=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libchrono_tz-b0e7cf58d7541012.rmeta --extern clap=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libclap-0bd03ce3e48bb9cf.rmeta --extern clap_complete=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libclap_complete-430385c19ddb320d.rmeta --extern encoding_rs=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libencoding_rs-37fc075231f72329.rmeta --extern fs2=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libfs2-cbef189219562fd2.rmeta --extern glob=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libglob-c0d6c012ae973e41.rmeta --extern hex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libhex-b023095801538d68.rmeta --extern image=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libimage-1aee7fef16e909ab.rmeta --extern libc=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liblibc-c9823d0e8248272d.rmeta --extern lopdf=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liblopdf-6f1317810ce73033.rmeta --extern memchr=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libmemchr-e95b930020db7c4f.rmeta --extern plist=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libplist-92943f63e64fb4af.rmeta --extern proptest=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libproptest-dc60b386468256fc.rmeta --extern pulldown_cmark=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libpulldown_cmark-fba8c3a5a818f3e5.rmeta --extern regex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libregex-67a904c9daaf20b2.rmeta --extern roxmltree=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libroxmltree-f034575bc179e669.rmeta --extern rquickjs=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/librquickjs-8b406dbd4db3805a.rmeta --extern rusqlite=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/librusqlite-4b4c7010465778eb.rmeta --extern scraper=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libscraper-d4ec62ca96a680b4.rmeta --extern serde=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde-7ff9458ca0be66de.rmeta --extern serde_json=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde_json-bc4b7207de6373a8.rmeta --extern serde_yaml=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde_yaml-982067adccf922be.rmeta --extern sha2=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libsha2-6bb08f924de54ee5.rmeta --extern shlex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libshlex-c4ee7cb3191f3006.rmeta --extern similar=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libsimilar-a8a6b3d14392c620.rmeta --extern tempfile=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libtempfile-ef69c6724dfda41b.rmeta --extern ttf_parser=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libttf_parser-8f6dfca4e9ea84dc.rmeta --extern unicode_normalization=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libunicode_normalization-6912394cd7ad1315.rmeta --extern unicode_width=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libunicode_width-7ee09a66d7e17c4d.rmeta --extern url=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liburl-b03346ceb0f4d854.rmeta -L native=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/build/rquickjs-sys-e62530e5e72f4ecd/out -L native=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/build/libsqlite3-sys-445e23753d2e683b/out` (signal: 15, SIGTERM: termination signal)
warning: build failed, waiting for other jobs to finish...
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=960s prio=normal reason=memory (4GiB available)
apollo-rustc-wrapper: waiting for compile slot crate=bob_cli elapsed=1020s prio=normal reason=memory (3GiB available)
warning: `bob-obsidian` (lib) generated 5 warnings (5 duplicates)
error: could not compile `bob-obsidian` (lib); 5 warnings emitted

Caused by:
  process didn't exit successfully: `/home/bryan/bin/apollo-rustc-wrapper /home/bryan/.rustup/toolchains/1.95.0-x86_64-unknown-linux-gnu/bin/clippy-driver /home/bryan/.rustup/toolchains/1.95.0-x86_64-unknown-linux-gnu/bin/rustc --crate-name bob_cli --edition=2024 src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,future-incompat --crate-type lib --emit=dep-info,metadata -C embed-bitcode=no -C debuginfo=line-tables-only --check-cfg 'cfg(docsrs,test)' --check-cfg 'cfg(feature, values())' -C metadata=27120e7f561862ec -C extra-filename=-d32f7a92d01673f8 --out-dir /home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps -L dependency=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps --extern base64=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libbase64-15993057dadfeb3d.rmeta --extern bob_obsidian_assets=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libbob_obsidian_assets-0174afffa98c3d54.rmeta --extern chrono=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libchrono-f57b45dae99949b1.rmeta --extern chrono_tz=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libchrono_tz-b0e7cf58d7541012.rmeta --extern clap=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libclap-0bd03ce3e48bb9cf.rmeta --extern clap_complete=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libclap_complete-430385c19ddb320d.rmeta --extern encoding_rs=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libencoding_rs-37fc075231f72329.rmeta --extern fs2=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libfs2-cbef189219562fd2.rmeta --extern glob=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libglob-c0d6c012ae973e41.rmeta --extern hex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libhex-b023095801538d68.rmeta --extern image=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libimage-1aee7fef16e909ab.rmeta --extern libc=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liblibc-c9823d0e8248272d.rmeta --extern lopdf=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liblopdf-6f1317810ce73033.rmeta --extern memchr=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libmemchr-e95b930020db7c4f.rmeta --extern pulldown_cmark=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libpulldown_cmark-fba8c3a5a818f3e5.rmeta --extern regex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libregex-67a904c9daaf20b2.rmeta --extern roxmltree=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libroxmltree-f034575bc179e669.rmeta --extern rquickjs=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/librquickjs-8b406dbd4db3805a.rmeta --extern scraper=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libscraper-d4ec62ca96a680b4.rmeta --extern serde=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde-7ff9458ca0be66de.rmeta --extern serde_json=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde_json-bc4b7207de6373a8.rmeta --extern serde_yaml=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libserde_yaml-982067adccf922be.rmeta --extern sha2=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libsha2-6bb08f924de54ee5.rmeta --extern shlex=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libshlex-c4ee7cb3191f3006.rmeta --extern similar=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libsimilar-a8a6b3d14392c620.rmeta --extern tempfile=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libtempfile-ef69c6724dfda41b.rmeta --extern ttf_parser=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libttf_parser-8f6dfca4e9ea84dc.rmeta --extern unicode_normalization=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libunicode_normalization-6912394cd7ad1315.rmeta --extern unicode_width=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/libunicode_width-7ee09a66d7e17c4d.rmeta --extern url=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/deps/liburl-b03346ceb0f4d854.rmeta -L native=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws17-261228_190934/build/debug/build/rquickjs-sys-e62530e5e72f4ecd/out` (signal: 15, SIGTERM: termination signal)
error: Recipe `check` failed on line 84 with exit code 101
failed  exit=101  duration=1311589ms
verdict: undetermined; exit 101

