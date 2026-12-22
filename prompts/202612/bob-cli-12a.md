- **AGENTS:**
  - [bbugyi200.athena.bob-cli-12a](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12a.md)
- **ARTIFACTS:**
  - [mac_ci_install.md](https://github.com/bobs-org/bob-cli--plans/blob/0a9ee7eb45f917506685365e82e55d26b6264d6f/202612/mac_ci_install.md)

%model:@medium #gh:gh_bobs-org__bob-cli [@plan:202612/mac_ci_install.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- failed_download = stop (planner default: stop). Implement the "failed_download = stop"
  branch; ignore "failed_download = compile". Context: "If the CI lookup, download, or
  verification fails, what should just install do?".
- train_record = yes 🧠. Memory edits are authorized for
  decisions:bob-cli-releases-ride-a-daily-train, decisions:mac-bob-comes-from-ci-builds
  only. Context: "Should the decision records say that per-commit Mac builds are not
  versions?". No other memory note may be edited. Implement only the branches selected
  above. %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/0a9ee7eb45f917506685365e82e55d26b6264d6f/202612/mac_ci_install.md
