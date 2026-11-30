# Chat History - ace-run (gk.2--code)

- **TIMESTAMP:** 2026-11-30 10:26:10 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** gk.2--code

## Prompt

%model:@medium
#gh:gh_bobs-org__bob-cli @plan:202611/show_all_directives.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- inapplicable_rows = hide (planner default: hide). Implement the "inapplicable_rows = hide" branch; ignore "inapplicable_rows = teach". Context: "Should the `%` menu also list directives that cannot apply to the current line, as disabled teaching rows?".
Implement only the branches selected above.
%macros_enabled:true


## Response

Implemented the approved `202611/show_all_directives.md` plan under the `inapplicable_rows = hide` branch.

**bob-cli** (`docs/capture.md` only, no Rust change):
- Rewrote the `directive`-context paragraph: Item group first (`%c %n %t`, `%l` only on bare-URL items), then the Task group (`%f %s %z %p %o`) with its three conditions (empty query, no template directive, task target), additive `group`/`kind` fields, and Stage-2 routing (`%f %s %p %o` open Stage-2 rows, `%z` uses `snooze`).
- Bare-`%` token-table row now lists all nine directives, matching `incomplete_directive_error()`.

**bob-mac-capture** (viewport-only; row content still Bob's):
- New `CaptureDirectiveMenuHeightPolicy`: measured content height (row-count estimate of ~60 pt/row before first measurement), screen-derived ceiling (`screen − margins − chrome − editor`, floor at legacy 252), viewport = `min(natural, ceiling)`.
- `completionViewportHeight` routes `directive` context to the policy; `task_type`, place menus, generic, and record-fallback paths unchanged.
- `CompletionList` renders an eager `VStack` for the nine-or-fewer directive rows, measures scroll content with pixel-rounded `onGeometryChange`, and clears the stored height when the menu closes or leaves `directive`; `scrollTo` behavior kept.
- `aliasTipFitsPanelBudget` uses the directive estimate for `directive` context (tips can show beside it).
- New `CaptureDirectiveMenuLayoutTests` (10 tests: estimate > 252, one-row stays small, cap/floor behavior, no-screen fallback, 8-row fixture and nine-row `%s` fit on tall screens, small-screen cap, alias-tip budget split).
- `docs/capture-panel.md` documents the growing menu.

**Verification observed**: `just docs-check` passed in both repos; athena `swift build --build-tests` exit 0 and full portable `swift test` 2938 passed / 0 failed; mac scratch copy `Scripts/bundle.sh` exit 0 and `just typecheck-tests` PASS on all targets including the new tests; format lint exit 0 on my files (remaining warnings are pre-existing). New-test *execution* and macOS CI still need a pushed run — I left both trees uncommitted for the host commit step, so CI is unverified.
