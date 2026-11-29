%model:@small
#gh:gh_bobs-org__bob-cli @plan:202611/fix_o_keymap_cursor_jump.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- esc_cursor_target = origin (planner default: origin). Implement the "esc_cursor_target = origin" branch; ignore "esc_cursor_target = neighbor". Context: "When Esc removes an untouched `o`/`O` scaffold, should the cursor go back to where the key was pressed?".
Implement only the branches selected above.
%macros_enabled:true
