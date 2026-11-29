# Chat History - ace-run (1hv.3--code)

- **TIMESTAMP:** 2026-11-29 11:12:03 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** 1hv.3--code

## Prompt

%model:@small
#gh:gh_bobs-org__bob-cli @plan:202611/fix_alt_p_inbox_route.md

The above plan has been reviewed and approved. Implement it now.


## Response

Implemented the approved `fix_alt_p_inbox_route` plan.

**Root cause:** every routed inbox answer runs "act, then move." After the action's in-place write, `commitInboxRoute` re-discovered the routed tasks positionally from the pre-write start line. A write that changes the task's status (e.g. a P-level roll scheduling ahead) makes task settle regroup the row under a new `### Blocked` or `### Next & In Progress` heading, so the start line no longer held the task and the move refused with `Routed tasks changed`.

**Fix (bob-plugins, `bob-navigation-hotkeys` 2.107.18 → 2.107.19):**
- New pure helper `relocateInboxRouteTargets` in [255-inbox-route.js](sase/repos/linked/bob-plugins/plugins/bob-navigation-hotkeys/src/255-inbox-route.js), exported from `700-exports.js`. It re-finds routed tasks by identity — block ID first (authoritative, no text fallback, like `resolveNavTaskIdentity`), else the unique open movable task text — returning `missing`/`ambiguous` instead of guessing. Closed rows and `^prj` lines never match.
- `commitInboxRoute` in [655-plugin-inbox-route.js](sase/repos/linked/bob-plugins/plugins/bob-navigation-hotkeys/src/655-plugin-inbox-route.js) now uses it instead of positional rediscovery plus `verifyInboxRouteTargets`, with an `ambiguous` notice variant. This fixes `Alt+P`/quick-roll, the Task Card priority strip, `Alt+N`, and `Ctrl+Shift+Enter` with no caller changes.

**Tests:** new pure cases (gkeep repro lines regrouped under `### Blocked`, ID resolution, dropped ID → `missing`, duplicate text → `ambiguous`, closed-row exclusion, counted run, `^prj` exclusion) plus `commitInboxRoute` integration for ID-less and `^abc` tasks, and an `Alt+N` test regrouping under `### Next & In Progress`. Verified the two integration tests fail with the fix reverted and pass with it.

**Gates:** focused suites 20/20 and 18/18, full unit suite 10531 pass / 0 fail, perf 28/28, `build --check`, docs inventory, and plugin `docs-check` all green. Deployed 2.107.19 to the vault via `bob plugins sync`. bob-cli docs updated ([projects.md](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/docs/projects.md), [task-dependencies.md](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/docs/task-dependencies.md)) and `just docs-check` passes. No `Cargo.toml`/`CHANGELOG.md` edits.
