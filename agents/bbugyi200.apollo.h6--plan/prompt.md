#gh:gh_bobs-org__bob-cli The `just install` command is failing. See the partial command output below for context. Can you help me diagnose the root cause of this issue and fix it? #plan %m:@xlarge 
```
  $ just --justfile ~/projects/github/bobs-org/bob-cli/justfile install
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
error: failed to compile `bob-obsidian v0.6.0 (/Users/bbugyi/projects/github/bobs-org/bob-cli)`, intermediate artifacts can be found at `/Users/bbugyi/projects/github/bobs-org/bob-cli/target`.
To reuse those artifacts with a future compilation, set the environment variable `CARGO_BUILD_BUILD_DIR` to that path.
  ✗ build failed after 0:23 · exit 101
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
      error: failed to compile `bob-obsidian v0.6.0 (/Users/bbugyi/projects/github/bobs-org/bob-cli)`, intermediate artifacts can be found at `/Users/bbugyi/projects/github/bobs-org/bob-cli/target`.
      To reuse those artifacts with a future compilation, set the environment variable `CARGO_BUILD_BUILD_DIR` to that path.
      full log  ~/.local/state/bob-cli/install-all/logs/20261202-094805-6485-bob-cli.log
      rerun with  just install-all -v  to stream build output
error: recipe `install` failed with exit code 101
  ✗ 2 new commits · 54a01d9b → 5b575c3d · install failed (exit 101)
```