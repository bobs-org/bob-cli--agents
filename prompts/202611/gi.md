- **AGENTS:**
  - [bbugyi200.apollo.gi](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.gi.md)
- **ARTIFACTS:**
  - [capture_offclock_directive.md](https://github.com/bobs-org/bob-cli--plans/blob/30b12bdc4f1dbc6850b21475ec4c6317762e7867/202611/capture_offclock_directive.md)

%model:@medium #gh:gh_bobs-org__bob-cli [@plan:202611/capture_offclock_directive.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- project_capture = refuse (planner default: refuse). Implement the "project_capture =
  refuse" branch; ignore "project_capture = lines". Context: "Should `%o` on a
  new-project capture (`@route^id@`, `@route:id@`) tag tasks with `#off` instead of
  refusing?".
- memory_decision_records = yes 🧠. Memory edits are authorized for decisions,
  decisions:capture-reserves-clock-tags only. Context: "Record a `%o` decision and mark
  `decisions:capture-reserves-clock-tags` superseded in part?". No other memory note may
  be edited. Implement only the branches selected above. %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/30b12bdc4f1dbc6850b21475ec4c6317762e7867/202611/capture_offclock_directive.md
