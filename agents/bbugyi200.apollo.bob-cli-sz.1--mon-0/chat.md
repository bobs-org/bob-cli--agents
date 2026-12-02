# Chat History - ace-run (bob-cli-sz.1--mon-0)

- **TIMESTAMP:** 2026-12-02 10:13:10 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-sz.1--mon-0

## Prompt

sase monitor start --command 'bash -c \'set +e\njust docs-gen\ndocs_gen_rc=$?\ncargo test --lib native::capture_language::tests::goto\nnative_goto_rc=$?\ncargo test --lib native::capture_language::tests::note_goto\nnative_note_goto_rc=$?\ncargo test --lib rewrite_draft_expands_item_start_slash_hash_alias\nrewrite_slash_rc=$?\ncargo test --lib rewrite_draft_never_uses_backslash_as_the_item_start_hash_alias\nrewrite_item_start_rc=$?\ncargo test --lib rewrite_draft_leaves_backslash_goto_drafts_literal\nrewrite_goto_rc=$?\ncargo test --lib rewrite_draft_leaves_backslash_directive_alias_literal\nrewrite_directive_rc=$?\ncargo test --lib sigil_alias_tip_stays_silent_for_the_negative_corpus\nalias_tip_rc=$?\ncargo test --lib parent_task_plus_preserves_operator_and_protected_text_boundaries\nplus_completion_rc=$?\ncargo test --lib query_and_caret_completion_survive_a_neighboring_marker\nmarker_completion_rc=$?\ncargo test --test cli task_goto\ncli_task_goto_rc=$?\ncargo test --test cli note_goto\ncli_note_goto_rc=$?\njust lint\nlint_rc=$?\njust test\ntest_rc=$?\njust docs-check\ndocs_check_rc=$?\necho RESULTS docs_gen=$docs_gen_rc native_goto=$native_goto_rc native_note_goto=$native_note_goto_rc rewrite_slash=$rewrite_slash_rc rewrite_item_start=$rewrite_item_start_rc rewrite_goto=$rewrite_goto_rc rewrite_directive=$rewrite_directive_rc alias_tip=$alias_tip_rc plus_completion=$plus_completion_rc marker_completion=$marker_completion_rc cli_task_goto=$cli_task_goto_rc cli_note_goto=$cli_note_goto_rc lint=$lint_rc test=$test_rc docs_check=$docs_check_rc\nif [ "$docs_gen_rc" -ne 0 ] || [ "$native_goto_rc" -ne 0 ] || [ "$native_note_goto_rc" -ne 0 ] || [ "$rewrite_slash_rc" -ne 0 ] || [ "$rewrite_item_start_rc" -ne 0 ] || [ "$rewrite_goto_rc" -ne 0 ] || [ "$rewrite_directive_rc" -ne 0 ] || [ "$alias_tip_rc" -ne 0 ] || [ "$plus_completion_rc" -ne 0 ] || [ "$marker_completion_rc" -ne 0 ] || [ "$cli_task_goto_rc" -ne 0 ] || [ "$cli_note_goto_rc" -ne 0 ] || [ "$lint_rc" -ne 0 ] || [ "$test_rc" -ne 0 ] || [ "$docs_check_rc" -ne 0 ]; then exit 1; fi\nexit 0\'' --reason 'Regenerate capture references and verify bob-cli-sz.1'

## Response

sase tool run 92a169ff51de37c41551326677f28f2a

⚙️  DOCS GENERATE
────────────────────────────────────────────────
BOB_UPDATE_GOLDENS=1 cargo test --test cli docs_reference
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

For more information about this error, try `rustc --explain E0425`.
error: could not compile `bob-obsidian` (lib) due to 2 previous errors
error: Recipe `docs-gen` failed on line 286 with exit code 101
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

For more information about this error, try `rustc --explain E0425`.
error: could not compile `bob-obsidian` (lib) due to 2 previous errors
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

For more information about this error, try `rustc --explain E0425`.
error: could not compile `bob-obsidian` (lib) due to 2 previous errors

🔍  LINT
────────────────────────────────────────────────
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
    Checking equivalent v1.0.2
    Checking foldhash v0.2.0
    Checking libc v0.2.186
    Checking rand_core v0.10.1
    Checking zerofrom v0.1.8
    Checking scopeguard v1.2.0
    Checking new_debug_unreachable v1.0.6
    Checking writeable v0.6.4
    Checking litemap v0.8.3
    Checking serde_core v1.0.228
   Compiling cc v1.2.63
    Checking yoke v0.8.3
    Checking lock_api v0.4.14
    Checking precomputed-hash v0.1.1
   Compiling phf_shared v0.14.0
    Checking simd-adler32 v0.3.9
    Checking utf8_iter v1.0.4
    Checking itoa v1.0.18
    Checking num-traits v0.2.19
    Checking cpufeatures v0.3.0
    Checking adler2 v2.0.1
    Checking log v0.4.30
    Checking utf8parse v0.2.2
    Checking zerovec v0.11.8
    Checking zerotrie v0.2.5
    Checking icu_normalizer_data v2.3.0
    Checking miniz_oxide v0.8.9
    Checking crc32fast v1.5.0
    Checking anstyle-parse v1.0.0
    Checking icu_properties_data v2.3.0
   Compiling phf_generator v0.14.0
    Checking colorchoice v1.0.5
    Checking linux-raw-sys v0.12.1
    Checking tinyvec_macros v0.1.1
    Checking dtoa v1.0.11
    Checking is_terminal_polyfill v1.70.2
   Compiling string_cache_codegen v0.11.2
   Compiling phf_codegen v0.14.0
    Checking anstyle-query v1.1.5
    Checking anstyle v1.0.14
    Checking dtoa-short v0.3.5
    Checking hashbrown v0.17.1
    Checking tinyvec v1.11.0
   Compiling phf_macros v0.14.0
    Checking chacha20 v0.10.2
    Checking tendril v0.5.1
    Checking anstream v1.0.0
    Checking once_cell v1.21.4
    Checking flate2 v1.1.9
    Checking strsim v0.11.1
    Checking weezl v0.1.12
    Checking regex-syntax v0.8.10
    Checking tinystr v0.8.4
    Checking potential_utf v0.1.6
    Checking rustix v1.1.5
    Checking icu_collections v2.3.0
    Checking cpufeatures v0.2.17
    Checking fastrand v2.5.0
    Checking unicode-width v0.2.3
    Checking generic-array v0.14.7
    Checking hybrid-array v0.4.12
   Compiling web_atoms v0.3.0
    Checking clap_lex v1.1.0
    Checking icu_locale_core v2.3.0
    Checking unicode-normalization v0.1.25
    Checking clap_builder v4.6.7
    Checking derive_more v2.1.1
    Checking getopts v0.2.24
    Checking nom v8.0.0
    Checking indexmap v2.14.0
    Checking parking_lot_core v0.9.12
    Checking getrandom v0.4.2
    Checking aho-corasick v1.1.4
    Checking parking_lot v0.12.5
    Checking rand v0.10.1
    Checking phf v0.14.0
    Checking crypto-common v0.1.7
    Checking block-padding v0.3.3
    Checking block-buffer v0.10.4
    Checking string_cache v0.11.0
   Compiling rquickjs-sys v0.12.1
    Checking cssparser v0.38.0
    Checking digest v0.10.7
    Checking inout v0.1.4
    Checking fdeflate v0.3.7
    Checking icu_provider v2.3.1
    Checking cipher v0.4.4
    Checking crypto-common v0.2.2
    Checking block-buffer v0.12.0
    Checking phf_shared v0.12.1
    Checking servo_arc v0.5.0
    Checking quick-error v2.0.1
    Checking percent-encoding v2.3.2
    Checking unicode-bidi v0.3.18
    Checking unicode-properties v0.1.4
    Checking zune-core v0.5.3
    Checking rustc-hash v2.1.3
    Checking icu_properties v2.3.0
    Checking icu_normalizer v2.3.0
    Checking serde v1.0.228
    Checking bytecount v0.6.9
    Checking byteorder-lite v0.1.0
    Checking iana-time-zone v0.1.65
    Checking pxfm v0.1.30
    Checking color_quant v1.1.0
    Checking const-oid v0.10.2
    Checking tempfile v3.27.0
    Checking zune-jpeg v0.5.15
    Checking gif v0.14.2
    Checking regex-automata v0.4.14
    Checking stringprep v0.1.5
    Checking selectors v0.41.0
    Checking image-webp v0.2.4
    Checking digest v0.11.3
    Checking form_urlencoded v1.2.2
    Checking phf v0.12.1
    Checking png v0.18.1
    Checking thiserror v2.0.18
    Checking chrono v0.4.44
    Checking ecb v0.1.2
    Checking cbc v0.1.2
    Checking aes v0.8.4
    Checking sha2 v0.10.9
    Checking md-5 v0.10.6
    Checking zmij v1.0.21
    Checking clap v4.6.7
    Checking encoding_rs v0.8.35
    Checking is_executable v1.0.6
    Checking bytemuck v1.25.2
    Checking base64 v0.22.1
    Checking unsafe-libyaml v0.2.11
    Checking ego-tree v0.11.1
    Checking unicase v2.10.0
    Checking idna_adapter v1.2.2
    Checking pulldown-cmark-escape v0.11.0
    Checking rangemap v1.7.1
    Checking idna v1.1.0
    Checking ryu v1.0.23
    Checking ttf-parser v0.25.1
    Checking pulldown-cmark v0.13.6
    Checking clap_complete v4.6.11
    Checking serde_json v1.0.150
    Checking markup5ever v0.40.0
    Checking sha2 v0.11.0
    Checking fs2 v0.4.3
    Checking url v2.5.8
    Checking roxmltree v0.21.2
    Checking html5ever v0.40.1
    Checking bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/crates/bob-obsidian-assets)
    Checking chrono-tz v0.10.4
    Checking similar v2.7.0
    Checking nom_locate v5.0.0
    Checking serde_yaml v0.9.34+deprecated
    Checking glob v0.3.4
    Checking hex v0.4.3
   Compiling libsqlite3-sys v0.38.1
    Checking wait-timeout v0.2.1
    Checking time-core v0.1.9
    Checking deranged v0.5.8
    Checking bit-vec v0.10.2
    Checking quick-error v1.2.3
    Checking num-conv v0.2.2
    Checking powerfmt v0.2.0
    Checking fnv v1.0.7
    Checking scraper v0.29.0
    Checking bit-set v0.11.1
    Checking rusty-fork v0.3.1
    Checking hashlink v0.12.1
    Checking quick-xml v0.41.0
    Checking rand_xorshift v0.5.0
    Checking fallible-streaming-iterator v0.1.9
    Checking unarray v0.1.4
    Checking fallible-iterator v0.3.0
    Checking core_detect v1.0.0
    Checking regex v1.12.3
    Checking proptest v1.12.0
    Checking moxcms v0.8.1
    Checking lopdf v0.40.0
    Checking time v0.3.53
    Checking plist v1.10.0
    Checking image v0.25.10
    Checking rusqlite v0.40.1
    Checking rquickjs-core v0.12.1
    Checking rquickjs v0.12.1
    Checking bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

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

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
warning: `bob-obsidian` (lib) generated 4 warnings
error: could not compile `bob-obsidian` (lib) due to 2 previous errors; 4 warnings emitted
warning: build failed, waiting for other jobs to finish...
warning: `bob-obsidian` (lib test) generated 5 warnings (4 duplicates)
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 5 warnings emitted
error: Recipe `lint` failed on line 74 with exit code 101

🧪  TEST
────────────────────────────────────────────────
RUST_TEST_THREADS=16 cargo test --workspace --no-fail-fast
   Compiling bob-obsidian-assets v0.1.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/crates/bob-obsidian-assets)
   Compiling bob-obsidian v0.6.0 (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15)
error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1685:26
     |
1685 |     if let Some(token) = note_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1688:26
     |
1688 |     if let Some(token) = task_goto_query_token(item) {
     |                          ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

error[E0425]: cannot find function `note_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1097:30
     |
1097 |         if let Some(token) = note_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::note_goto_query_token;
     |

error[E0425]: cannot find function `task_goto_query_token` in this scope
    --> src/native/capture_language/draft.rs:1100:30
     |
1100 |         if let Some(token) = task_goto_query_token(item) {
     |                              ^^^^^^^^^^^^^^^^^^^^^ not found in this scope
     |
help: consider importing this function
     |
   3 + use crate::native::capture_language::tokens::task_goto_query_token;
     |

warning: duplicated attribute
    --> src/native/capture_project_note.rs:1116:5
     |
1116 |     #[test]
     |     ^^^^^^^
     |
     = note: `#[warn(duplicate_macro_attributes)]` on by default

For more information about this error, try `rustc --explain E0425`.
error: could not compile `bob-obsidian` (lib) due to 2 previous errors
warning: build failed, waiting for other jobs to finish...
warning: `bob-obsidian` (lib test) generated 1 warning
error: could not compile `bob-obsidian` (lib test) due to 4 previous errors; 1 warning emitted
error: Recipe `test` failed on line 77 with exit code 101

✅  DOCS CHECK
────────────────────────────────────────────────
uv run --project tools/docs bob-docs check
docs-check: assemble and validate source context

docs-check: lint
warning: docs/develop/plugins/validation.md:1: budget: over budget at 9268 words (cap 8000 for develop/)
docs/reference/capture-syntax.md:1: budget: over budget at 6056 words (cap 6000 for reference/)
bob-docs lint: 1 error(s)
docs-check: FAILED (lint, exit 1)
error: Recipe `docs-check` failed on line 291 with exit code 1
RESULTS docs_gen=101 native_goto=101 native_note_goto=101 rewrite_slash=101 rewrite_item_start=101 rewrite_goto=101 rewrite_directive=101 alias_tip=101 plus_completion=101 marker_completion=101 cli_task_goto=101 cli_note_goto=101 lint=101 test=101 docs_check=1
failed  exit=1  duration=2499578ms

