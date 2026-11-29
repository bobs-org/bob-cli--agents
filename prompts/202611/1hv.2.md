- **AGENTS:**
  - [bbugyi200.athena.1hv.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hv.2.md)
- **ARTIFACTS:**
  - [fix_o_keymap_cursor_jump.md](https://github.com/bobs-org/bob-cli--plans/blob/c6311dd3b94565c30e647844853ce302fd64c814/202611/fix_o_keymap_cursor_jump.md)

%model:@small #gh:gh_bobs-org__bob-cli [@plan:202611/fix_o_keymap_cursor_jump.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- esc_cursor_target = origin (planner default: origin). Implement the "esc_cursor_target
  = origin" branch; ignore "esc_cursor_target = neighbor". Context: "When Esc removes an
  untouched `o`/`O` scaffold, should the cursor go back to where the key was pressed?".
  Implement only the branches selected above. %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/c6311dd3b94565c30e647844853ce302fd64c814/202611/fix_o_keymap_cursor_jump.md
