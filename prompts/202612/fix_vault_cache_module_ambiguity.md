- **PLAN:**
  [202612/fix_vault_cache_module_ambiguity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/fix_vault_cache_module_ambiguity.md)
- **AGENTS:**
  - [bbugyi200.athena.1jb--plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jb.md)

The `just install` command is failing. See the partial command output below for context.
Can you help me diagnose the root cause of this issue and fix it? Think this through
thoroughly and create a plan using your `/sase_plan` skill. Choose and author the
appropriate tier, validate and revalidate until it passes, then submit it with
`sase plan propose` (as the skill instructs) before making any file changes.

```
  $ just --justfile ~/projects/github/bobs-org/bob-cli/justfile install
warning: package `pin-project-lite v0.2.17` in Cargo.lock is yanked in registry `crates-io`, consider running without --locked
error[E0761]: file for module `vault_cache` found at both "src/native/vault_cache.rs" and "src/native/vault_cache/mod.rs"
   --> src/native.rs:177:1
    |
177 | pub(crate) mod vault_cache;
    | ^^^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = help: delete or rename one of them to remove the ambiguity
For more information about this error, try `rustc --explain E0761`.
error: could not compile `bob-obsidian` (lib) due to 1 previous error
error: failed to compile `bob-obsidian v0.6.0 (/Users/bbugyi/projects/github/bobs-org/bob-cli)`, intermediate artifacts can be found at `/Users/bbugyi/projects/github/bobs-org/bob-cli/target`.
To reuse those artifacts with a future compilation, set the environment variable `CARGO_BUILD_BUILD_DIR` to that path.
  ✗ build failed after 1:47 · exit 101
      error[E0761]: file for module `vault_cache` found at both "src/native/vault_cache.rs" and "src/native/vault_cache/mod.rs"
         --> src/native.rs:177:1
          |
      177 | pub(crate) mod vault_cache;
          | ^^^^^^^^^^^^^^^^^^^^^^^^^^^
          |
          = help: delete or rename one of them to remove the ambiguity

      For more information about this error, try `rustc --explain E0761`.
      error: could not compile `bob-obsidian` (lib) due to 1 previous error
      error: failed to compile `bob-obsidian v0.6.0 (/Users/bbugyi/projects/github/bobs-org/bob-cli)`, intermediate artifacts can be found at `/Users/bbugyi/projects/github/bobs-org/bob-cli/target`.
      To reuse those artifacts with a future compilation, set the environment variable `CARGO_BUILD_BUILD_DIR` to that path.
      full log  ~/.local/state/bob-cli/install-all/logs/20261202-180846-38678-bob-cli.log
      rerun with  just install-all -v  to stream build output
error: recipe `install` failed with exit code 101
  ✗ up to date · f68df800 · install failed (exit 101)
```
