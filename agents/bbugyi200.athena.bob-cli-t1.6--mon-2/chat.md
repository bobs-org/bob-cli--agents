# Chat History - ace-run (bob-cli-t1.6--mon-2)

- **TIMESTAMP:** 2026-12-02 12:35:33 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-t1.6--mon-2

## Prompt

sase monitor start --command 'cargo test --lib native::capture_dependency_tasks::tests && cargo build --release --bin bob && bob_cli_t16_release_bin="$CARGO_TARGET_DIR/release/bob"; if [ ! -x "$bob_cli_t16_release_bin" ]; then bob_cli_t16_release_bin="$(find "$CARGO_TARGET_DIR" -type f -path "*/release/bob" -executable -print -quit)"; fi; test -n "$bob_cli_t16_release_bin" && test -x "$bob_cli_t16_release_bin" && printf "Release binary: %s\\n" "$bob_cli_t16_release_bin" && BOB_DIR="$HOME/bob" scripts/dev/bench_capture --json -b "$(command -v bob)" -b "$bob_cli_t16_release_bin" -o complete-amp,complete-star,complete-bang,complete-tilde,complete-wikilink-task' --reason 'Run dependency-task focused tests and comparable t1.6 capture benchmark lanes'

## Response

sase tool run fa580377854af900db92184fe550d0c3
   Compiling proc-macro2 v1.0.106
   Compiling quote v1.0.45
   Compiling unicode-ident v1.0.24
   Compiling cfg-if v1.0.4
   Compiling siphasher v1.0.4
   Compiling typenum v1.20.1
   Compiling libc v0.2.186
   Compiling stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling smallvec v1.15.2
   Compiling memchr v2.8.1
   Compiling fastrand v2.5.0
   Compiling shlex v2.0.1
   Compiling bitflags v2.12.1
   Compiling find-msvc-tools v0.1.9
   Compiling foldhash v0.2.0
   Compiling equivalent v1.0.2
   Compiling allocator-api2 v0.2.21
   Compiling rand_core v0.10.1
   Compiling phf_shared v0.14.0
   Compiling serde_core v1.0.228
   Compiling autocfg v1.5.1
   Compiling parking_lot_core v0.9.12
   Compiling scopeguard v1.2.0
   Compiling getrandom v0.4.2
   Compiling cc v1.2.63
   Compiling new_debug_unreachable v1.0.6
   Compiling writeable v0.6.4
   Compiling litemap v0.8.3
   Compiling generic-array v0.14.7
   Compiling simd-adler32 v0.3.9
   Compiling precomputed-hash v0.1.1
   Compiling serde v1.0.228
   Compiling crc32fast v1.5.0
   Compiling hashbrown v0.17.1
   Compiling icu_properties_data v2.3.0
   Compiling lock_api v0.4.14
   Compiling num-traits v0.2.19
   Compiling itoa v1.0.18
   Compiling icu_normalizer_data v2.3.0
   Compiling utf8_iter v1.0.4
   Compiling phf_generator v0.14.0
   Compiling cpufeatures v0.3.0
   Compiling rustix v1.1.5
   Compiling utf8parse v0.2.2
   Compiling adler2 v2.0.1
   Compiling log v0.4.30
   Compiling rquickjs-sys v0.12.1
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling block-buffer v0.10.4
   Compiling parking_lot v0.12.5
   Compiling phf_codegen v0.14.0
   Compiling anstyle-parse v1.0.0
   Compiling hybrid-array v0.4.12
   Compiling anstyle-query v1.1.5
   Compiling anstyle v1.0.14
   Compiling miniz_oxide v0.8.9
   Compiling tinyvec_macros v0.1.1
   Compiling dtoa v1.0.11
   Compiling colorchoice v1.0.5
   Compiling inout v0.1.4
   Compiling pkg-config v0.3.33
   Compiling string_cache v0.11.0
   Compiling linux-raw-sys v0.12.1
   Compiling is_terminal_polyfill v1.70.2
   Compiling vcpkg v0.2.15
   Compiling digest v0.10.7
   Compiling chacha20 v0.10.2
   Compiling indexmap v2.14.0
   Compiling dtoa-short v0.3.5
   Compiling tinyvec v1.11.0
   Compiling flate2 v1.1.9
   Compiling tendril v0.5.1
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling cipher v0.4.4
   Compiling thiserror v2.0.18
   Compiling anstream v1.0.0
   Compiling strsim v0.11.1
   Compiling unicode-width v0.2.3
   Compiling libsqlite3-sys v0.38.1
   Compiling once_cell v1.21.4
   Compiling clap_lex v1.1.0
   Compiling cpufeatures v0.2.17
   Compiling zmij v1.0.21
   Compiling regex-syntax v0.8.10
   Compiling web_atoms v0.3.0
   Compiling weezl v0.1.12
   Compiling rand v0.10.1
   Compiling getopts v0.2.24
   Compiling unicode-normalization v0.1.25
   Compiling crypto-common v0.2.2
   Compiling clap_builder v4.6.7
   Compiling block-buffer v0.12.0
   Compiling fdeflate v0.3.7
   Compiling wait-timeout v0.2.1
   Compiling aho-corasick v1.1.4
   Compiling nom v8.0.0
   Compiling phf_shared v0.12.1
   Compiling servo_arc v0.5.0
   Compiling serde_json v1.0.150
   Compiling tempfile v3.27.0
   Compiling chrono-tz v0.10.4
   Compiling unicode-properties v0.1.4
   Compiling unicode-bidi v0.3.18
   Compiling bit-vec v0.10.2
   Compiling pxfm v0.1.30
   Compiling phf_macros v0.14.0
   Compiling serde_derive v1.0.228
   Compiling derive_more-impl v2.1.1
   Compiling phf v0.14.0
   Compiling thiserror-impl v2.0.18
   Compiling synstructure v0.14.0
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling cssparser-macros v0.7.1
   Compiling color_quant v1.1.0
   Compiling derive_more v2.1.1
   Compiling fnv v1.0.7
   Compiling const-oid v0.10.2
   Compiling deranged v0.5.8
   Compiling iana-time-zone v0.1.65
   Compiling zune-core v0.5.3
   Compiling time-core v0.1.9
   Compiling cssparser v0.38.0
   Compiling bytecount v0.6.9
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling quick-error v1.2.3
   Compiling pulldown-cmark v0.13.6
   Compiling powerfmt v0.2.0
   Compiling byteorder-lite v0.1.0
   Compiling num-conv v0.2.2
   Compiling zerofrom v0.1.8
   Compiling quick-error v2.0.1
   Compiling rustc-hash v2.1.3
   Compiling percent-encoding v2.3.2
   Compiling zune-jpeg v0.5.15
   Compiling nom_locate v5.0.0
   Compiling markup5ever v0.40.0
   Compiling rusty-fork v0.3.1
   Compiling chrono v0.4.44
   Compiling clap v4.6.7
   Compiling yoke v0.8.3
   Compiling time v0.3.53
   Compiling digest v0.11.3
   Compiling gif v0.14.2
   Compiling form_urlencoded v1.2.2
   Compiling image-webp v0.2.4
   Compiling selectors v0.41.0
   Compiling stringprep v0.1.5
   Compiling moxcms v0.8.1
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling html5ever v0.40.1
   Compiling bit-set v0.11.1
   Compiling regex-automata v0.4.14
   Compiling phf v0.12.1
   Compiling png v0.18.1
   Compiling sha2 v0.10.9
   Compiling aes v0.8.4
   Compiling ecb v0.1.2
   Compiling rquickjs-core v0.12.1
   Compiling cbc v0.1.2
   Compiling md-5 v0.10.6
   Compiling hashlink v0.12.1
   Compiling rand_xorshift v0.5.0
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling quick-xml v0.41.0
   Compiling encoding_rs v0.8.35
   Compiling bytemuck v1.25.2
   Compiling ryu v1.0.23
   Compiling rangemap v1.7.1
   Compiling fallible-streaming-iterator v0.1.9
   Compiling unsafe-libyaml v0.2.11
   Compiling ego-tree v0.11.1
   Compiling fallible-iterator v0.3.0
   Compiling pulldown-cmark-escape v0.11.0
   Compiling unarray v0.1.4
   Compiling icu_locale_core v2.3.0
   Compiling icu_collections v2.3.0
   Compiling base64 v0.22.1
   Compiling core_detect v1.0.0
   Compiling is_executable v1.0.6
   Compiling unicase v2.10.0
   Compiling ttf-parser v0.25.1
   Compiling rquickjs v0.12.1
   Compiling scraper v0.29.0
   Compiling regex v1.12.3
   Compiling serde_yaml v0.9.34+deprecated
   Compiling rusqlite v0.40.1
   Compiling image v0.25.10
   Compiling sha2 v0.11.0
   Compiling proptest v1.12.0
   Compiling clap_complete v4.6.11
   Compiling plist v1.10.0
   Compiling icu_provider v2.3.1
   Compiling fs2 v0.4.3
   Compiling roxmltree v0.21.2
   Compiling hex v0.4.3
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/crates/bob-obsidian-assets)
   Compiling similar v2.7.0
   Compiling glob v0.3.4
   Compiling icu_normalizer v2.3.0
   Compiling icu_properties v2.3.0
   Compiling lopdf v0.40.0
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling url v2.5.8
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11)
warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

warning: call to `.clone()` on a reference in this situation does nothing
    --> src/native/records/render.rs:3451:26
     |
3451 |         let empty = front.clone();
     |                          ^^^^^^^^ help: remove this redundant call
     |
     = note: the type `str` does not implement `Clone`, so calling `clone` on `&str` copies the reference, which does not do anything and can be removed
     = note: `#[warn(noop_method_call)]` on by default

warning: `bob-obsidian` (lib test) generated 2 warnings (run `cargo fix --lib -p bob-obsidian --tests` to apply 1 suggestion)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 3m 17s
     Running unittests src/lib.rs (/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/build/debug/deps/bob_cli-82c271221a2c466a)

running 13 tests
test native::capture_dependency_tasks::tests::hidden_tasks_detect_only_the_exact_tag ... ok
test native::capture_dependency_tasks::tests::quoted_locator_round_trips_through_replacement ... ok
test native::capture_dependency_tasks::tests::interleaved_names_walk_in_sorted_order ... ok
test native::capture_dependency_tasks::tests::closed_on_prefers_completion_for_done_and_cancelled_otherwise ... ok
test native::capture_dependency_tasks::tests::completed_history_ranks_by_score_and_trails_only_on_ties ... ok
test native::capture_dependency_tasks::tests::open_only_discovery_never_enters_done_archive ... ok
test native::capture_dependency_tasks::tests::unique_basename_resolves_before_ambiguous_paths ... ok
test native::capture_dependency_tasks::tests::groups_follow_the_picker_sections ... ok
test native::capture_dependency_tasks::tests::catalog_covers_every_task_bearing_note_kind ... ok
test native::capture_dependency_tasks::tests::empty_query_orders_same_note_lanes_history ... ok
test native::capture_dependency_tasks::tests::ranking_shares_the_tiered_matcher_vectors ... ok
test native::capture_dependency_tasks::tests::dependency_graph_scales_linearly_from_n_to_4n ... ok
test native::capture_dependency_tasks::tests::dependency_task_facts_are_warm_equivalent_and_binary_scoped ... ok

test result: ok. 13 passed; 0 failed; 0 ignored; 0 measured; 8740 filtered out; finished in 0.03s

   Compiling proc-macro2 v1.0.106
   Compiling quote v1.0.45
   Compiling unicode-ident v1.0.24
   Compiling cfg-if v1.0.4
   Compiling typenum v1.20.1
   Compiling stable_deref_trait v1.2.1
   Compiling version_check v0.9.5
   Compiling libc v0.2.186
   Compiling siphasher v1.0.4
   Compiling fastrand v2.5.0
   Compiling smallvec v1.15.2
   Compiling memchr v2.8.1
   Compiling parking_lot_core v0.9.12
   Compiling bitflags v2.12.1
   Compiling autocfg v1.5.1
   Compiling new_debug_unreachable v1.0.6
   Compiling litemap v0.8.3
   Compiling serde_core v1.0.228
   Compiling writeable v0.6.4
   Compiling scopeguard v1.2.0
   Compiling generic-array v0.14.7
   Compiling allocator-api2 v0.2.21
   Compiling icu_normalizer_data v2.3.0
   Compiling utf8_iter v1.0.4
   Compiling itoa v1.0.18
   Compiling crc32fast v1.5.0
   Compiling phf_shared v0.14.0
   Compiling foldhash v0.2.0
   Compiling precomputed-hash v0.1.1
   Compiling shlex v2.0.1
   Compiling num-traits v0.2.19
   Compiling simd-adler32 v0.3.9
   Compiling find-msvc-tools v0.1.9
   Compiling equivalent v1.0.2
   Compiling icu_properties_data v2.3.0
   Compiling lock_api v0.4.14
   Compiling log v0.4.30
   Compiling utf8parse v0.2.2
   Compiling serde v1.0.228
   Compiling getrandom v0.4.2
   Compiling rand_core v0.10.1
   Compiling adler2 v2.0.1
   Compiling phf_generator v0.14.0
   Compiling cc v1.2.63
   Compiling hashbrown v0.17.1
   Compiling crypto-common v0.1.7
   Compiling block-padding v0.3.3
   Compiling block-buffer v0.10.4
   Compiling miniz_oxide v0.8.9
   Compiling parking_lot v0.12.5
   Compiling anstyle-parse v1.0.0
   Compiling phf_codegen v0.14.0
   Compiling hybrid-array v0.4.12
   Compiling colorchoice v1.0.5
   Compiling cpufeatures v0.3.0
   Compiling rquickjs-sys v0.12.1
   Compiling anstyle-query v1.1.5
   Compiling anstyle v1.0.14
   Compiling is_terminal_polyfill v1.70.2
   Compiling inout v0.1.4
   Compiling string_cache v0.11.0
   Compiling dtoa v1.0.11
   Compiling tinyvec_macros v0.1.1
   Compiling digest v0.10.7
   Compiling tendril v0.5.1
   Compiling weezl v0.1.12
   Compiling rustix v1.1.5
   Compiling strsim v0.11.1
   Compiling flate2 v1.1.9
   Compiling zmij v1.0.21
   Compiling clap_lex v1.1.0
   Compiling thiserror v2.0.18
   Compiling cpufeatures v0.2.17
   Compiling cipher v0.4.4
   Compiling unicode-width v0.2.3
   Compiling dtoa-short v0.3.5
   Compiling anstream v1.0.0
   Compiling tinyvec v1.11.0
   Compiling crypto-common v0.2.2
   Compiling syn v3.0.6
   Compiling syn v2.0.117
   Compiling string_cache_codegen v0.11.2
   Compiling block-buffer v0.12.0
   Compiling chacha20 v0.10.2
   Compiling indexmap v2.14.0
   Compiling getopts v0.2.24
   Compiling fdeflate v0.3.7
   Compiling aho-corasick v1.1.4
   Compiling nom v8.0.0
   Compiling phf_shared v0.12.1
   Compiling servo_arc v0.5.0
   Compiling clap_builder v4.6.7
   Compiling unicode-normalization v0.1.25
   Compiling pxfm v0.1.30
   Compiling web_atoms v0.3.0
   Compiling quick-error v2.0.1
   Compiling pulldown-cmark v0.13.6
   Compiling const-oid v0.10.2
   Compiling byteorder-lite v0.1.0
   Compiling regex-syntax v0.8.10
   Compiling linux-raw-sys v0.12.1
   Compiling unicode-properties v0.1.4
   Compiling bytecount v0.6.9
   Compiling color_quant v1.1.0
   Compiling percent-encoding v2.3.2
   Compiling iana-time-zone v0.1.65
   Compiling unicode-bidi v0.3.18
   Compiling serde_json v1.0.150
   Compiling zune-core v0.5.3
   Compiling rustc-hash v2.1.3
   Compiling chrono-tz v0.10.4
   Compiling image-webp v0.2.4
   Compiling digest v0.11.3
   Compiling gif v0.14.2
   Compiling synstructure v0.14.0
   Compiling phf_macros v0.14.0
   Compiling zerovec-derive v0.11.6
   Compiling displaydoc v0.2.7
   Compiling phf v0.14.0
   Compiling serde_derive v1.0.228
   Compiling cssparser-macros v0.7.1
   Compiling derive_more-impl v2.1.1
   Compiling thiserror-impl v2.0.18
   Compiling zune-jpeg v0.5.15
   Compiling stringprep v0.1.5
   Compiling nom_locate v5.0.0
   Compiling clap v4.6.7
   Compiling form_urlencoded v1.2.2
   Compiling derive_more v2.1.1
   Compiling cssparser v0.38.0
   Compiling regex-automata v0.4.14
   Compiling rand v0.10.1
   Compiling zerofrom-derive v0.1.8
   Compiling yoke-derive v0.8.4
   Compiling phf v0.12.1
   Compiling png v0.18.1
   Compiling moxcms v0.8.1
   Compiling ecb v0.1.2
   Compiling zerofrom v0.1.8
   Compiling aes v0.8.4
   Compiling cbc v0.1.2
   Compiling sha2 v0.10.9
   Compiling md-5 v0.10.6
   Compiling encoding_rs v0.8.35
   Compiling markup5ever v0.40.0
   Compiling pulldown-cmark-escape v0.11.0
   Compiling is_executable v1.0.6
   Compiling yoke v0.8.3
   Compiling chrono v0.4.44
   Compiling selectors v0.41.0
   Compiling ryu v1.0.23
   Compiling ego-tree v0.11.1
   Compiling bytemuck v1.25.2
   Compiling ttf-parser v0.25.1
   Compiling rangemap v1.7.1
   Compiling once_cell v1.21.4
   Compiling zerovec v0.11.8
   Compiling zerotrie v0.2.5
   Compiling html5ever v0.40.1
   Compiling unsafe-libyaml v0.2.11
   Compiling unicase v2.10.0
   Compiling regex v1.12.3
   Compiling tempfile v3.27.0
   Compiling clap_complete v4.6.11
   Compiling sha2 v0.11.0
   Compiling fs2 v0.4.3
   Compiling roxmltree v0.21.2
   Compiling glob v0.3.4
   Compiling tinystr v0.8.4
   Compiling potential_utf v0.1.6
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/crates/bob-obsidian-assets)
   Compiling image v0.25.10
   Compiling similar v2.7.0
   Compiling serde_yaml v0.9.34+deprecated
   Compiling scraper v0.29.0
   Compiling lopdf v0.40.0
   Compiling base64 v0.22.1
   Compiling icu_locale_core v2.3.0
   Compiling icu_collections v2.3.0
   Compiling hex v0.4.3
   Compiling icu_provider v2.3.1
   Compiling icu_properties v2.3.0
   Compiling icu_normalizer v2.3.0
   Compiling idna_adapter v1.2.2
   Compiling idna v1.1.0
   Compiling url v2.5.8
   Compiling rquickjs-core v0.12.1
   Compiling rquickjs v0.12.1
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11)
    Finished `release` profile [optimized] target(s) in 3m 58s
Release binary: /home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob
{
  "bob_dir": "/home/bryan/bob",
  "cache": "private-per-binary",
  "cold": false,
  "date_env": null,
  "drafts": {
    "block_id": "",
    "goto": "/",
    "link": "buy milk",
    "plain": "buy milk",
    "pomodoro_name": "",
    "related": "buy milk",
    "rewrite": "/",
    "route": "",
    "routed": "buy milk",
    "star": "buy milk *",
    "start": "buy milk",
    "type_name": "",
    "typed": "buy milk"
  },
  "host": "athena",
  "lanes": {
    "complete-amp": {
      "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "&"
        ],
        "max_ms": 133.383,
        "median_ms": 124.337,
        "p50_ms": 124.337,
        "p95_ms": 133.383,
        "peak_rss_bytes": 48353280,
        "row_count": 5714,
        "samples_ms": [
          122.468,
          133.383,
          123.481,
          124.337,
          124.381
        ],
        "samples_peak_rss_bytes": [
          48353280,
          47276032,
          47820800,
          47419392,
          48209920
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2438142,
          2438142,
          2438142,
          2438142,
          2438142
        ],
        "stdout_bytes": 2438142
      },
      "/home/bryan/.cargo/bin/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "&"
        ],
        "max_ms": 238.045,
        "median_ms": 228.833,
        "p50_ms": 228.833,
        "p95_ms": 238.045,
        "peak_rss_bytes": 37785600,
        "row_count": 5714,
        "samples_ms": [
          238.045,
          228.833,
          228.266,
          228.523,
          230.938
        ],
        "samples_peak_rss_bytes": [
          36737024,
          37040128,
          37474304,
          36839424,
          37785600
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2438142,
          2438142,
          2438142,
          2438142,
          2438142
        ],
        "stdout_bytes": 2438142
      }
    },
    "complete-bang": {
      "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "!"
        ],
        "max_ms": 98.717,
        "median_ms": 94.974,
        "p50_ms": 94.974,
        "p95_ms": 98.717,
        "peak_rss_bytes": 40648704,
        "row_count": 616,
        "samples_ms": [
          95.122,
          94.974,
          86.543,
          98.717,
          89.081
        ],
        "samples_peak_rss_bytes": [
          40398848,
          39907328,
          39608320,
          40648704,
          40452096
        ],
        "samples_row_count": [
          616,
          616,
          616,
          616,
          616
        ],
        "samples_stdout_bytes": [
          277135,
          277135,
          277135,
          277135,
          277135
        ],
        "stdout_bytes": 277135
      },
      "/home/bryan/.cargo/bin/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "!"
        ],
        "max_ms": 213.039,
        "median_ms": 208.811,
        "p50_ms": 208.811,
        "p95_ms": 213.039,
        "peak_rss_bytes": 32186368,
        "row_count": 616,
        "samples_ms": [
          213.039,
          208.811,
          202.706,
          209.687,
          200.617
        ],
        "samples_peak_rss_bytes": [
          32186368,
          32022528,
          30998528,
          30945280,
          31481856
        ],
        "samples_row_count": [
          616,
          616,
          616,
          616,
          616
        ],
        "samples_stdout_bytes": [
          277135,
          277135,
          277135,
          277135,
          277135
        ],
        "stdout_bytes": 277135
      }
    },
    "complete-star": {
      "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "10",
          "--format",
          "json",
          "--",
          "buy milk *"
        ],
        "max_ms": 94.778,
        "median_ms": 93.838,
        "p50_ms": 93.838,
        "p95_ms": 94.778,
        "peak_rss_bytes": 43012096,
        "row_count": 615,
        "samples_ms": [
          93.838,
          94.206,
          93.403,
          90.909,
          94.778
        ],
        "samples_peak_rss_bytes": [
          42393600,
          42934272,
          42749952,
          43012096,
          41938944
        ],
        "samples_row_count": [
          615,
          615,
          615,
          615,
          615
        ],
        "samples_stdout_bytes": [
          261271,
          261271,
          261271,
          261271,
          261271
        ],
        "stdout_bytes": 261271
      },
      "/home/bryan/.cargo/bin/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "10",
          "--format",
          "json",
          "--",
          "buy milk *"
        ],
        "max_ms": 355.89,
        "median_ms": 354.148,
        "p50_ms": 354.148,
        "p95_ms": 355.89,
        "peak_rss_bytes": 33718272,
        "row_count": 615,
        "samples_ms": [
          354.148,
          351.007,
          350.587,
          355.653,
          355.89
        ],
        "samples_peak_rss_bytes": [
          33054720,
          32927744,
          33718272,
          33472512,
          30658560
        ],
        "samples_row_count": [
          615,
          615,
          615,
          615,
          615
        ],
        "samples_stdout_bytes": [
          261271,
          261271,
          261271,
          261271,
          261271
        ],
        "stdout_bytes": 261271
      }
    },
    "complete-tilde": {
      "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "~"
        ],
        "max_ms": 150.993,
        "median_ms": 132.331,
        "p50_ms": 132.331,
        "p95_ms": 150.993,
        "peak_rss_bytes": 49893376,
        "row_count": 5714,
        "samples_ms": [
          132.331,
          135.162,
          150.993,
          126.197,
          127.545
        ],
        "samples_peak_rss_bytes": [
          49475584,
          49893376,
          48021504,
          48517120,
          48504832
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2548706,
          2548706,
          2548706,
          2548706,
          2548706
        ],
        "stdout_bytes": 2548706
      },
      "/home/bryan/.cargo/bin/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "1",
          "--format",
          "json",
          "--",
          "~"
        ],
        "max_ms": 373.084,
        "median_ms": 369.904,
        "p50_ms": 369.904,
        "p95_ms": 373.084,
        "peak_rss_bytes": 38805504,
        "row_count": 5714,
        "samples_ms": [
          372.311,
          363.612,
          369.904,
          373.084,
          365.334
        ],
        "samples_peak_rss_bytes": [
          37322752,
          38805504,
          37883904,
          38686720,
          37703680
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2548706,
          2548706,
          2548706,
          2548706,
          2548706
        ],
        "stdout_bytes": 2548706
      }
    },
    "complete-wikilink-task": {
      "/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws11-261202_122402/release/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "2",
          "--format",
          "json",
          "--",
          "(("
        ],
        "max_ms": 141.376,
        "median_ms": 134.148,
        "p50_ms": 134.148,
        "p95_ms": 141.376,
        "peak_rss_bytes": 49348608,
        "row_count": 5714,
        "samples_ms": [
          134.148,
          135.717,
          123.618,
          128.125,
          141.376
        ],
        "samples_peak_rss_bytes": [
          49348608,
          45875200,
          48242688,
          48271360,
          48893952
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2819570,
          2819570,
          2819570,
          2819570,
          2819570
        ],
        "stdout_bytes": 2819570
      },
      "/home/bryan/.cargo/bin/bob": {
        "argv": [
          "capture-complete",
          "--all-tasks",
          "--cursor",
          "2",
          "--format",
          "json",
          "--",
          "(("
        ],
        "max_ms": 226.038,
        "median_ms": 223.327,
        "p50_ms": 223.327,
        "p95_ms": 226.038,
        "peak_rss_bytes": 36786176,
        "row_count": 5714,
        "samples_ms": [
          221.145,
          224.243,
          226.038,
          223.327,
          219.382
        ],
        "samples_peak_rss_bytes": [
          35983360,
          36106240,
          36786176,
          36364288,
          36626432
        ],
        "samples_row_count": [
          5714,
          5714,
          5714,
          5714,
          5714
        ],
        "samples_stdout_bytes": [
          2819570,
          2819570,
          2819570,
          2819570,
          2819570
        ],
        "stdout_bytes": 2819570
      }
    }
  },
  "measured_at": "2026-12-02T17:35:25.495418+00:00",
  "runs": 5,
  "schema_version": 1,
  "warmup": 1
}
succeeded  exit=0  duration=467800ms

