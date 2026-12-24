- **AGENTS:**
  - [bbugyi200.apollo.research.bob-cli-15x.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15x.plan.md)
- **ARTIFACTS:**
  - [keep_double_hash_trigger.md](https://github.com/bobs-org/bob-cli--plans/blob/b005d198488e74ffdd43e6bb6a64c3f5b87f9b2a/202612/keep_double_hash_trigger.md)

%model:@medium #gh:gh_bobs-org__bob-cli [@plan:202612/keep_double_hash_trigger.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via mobile):

- label_macros = yes (planner default: yes). Implement the "label_macros = yes" branch;
  ignore "label_macros = no". Context: "Should a macro that is only a Keep label run, as
  if you had typed it?".
- ask_unclear = yes (planner default: yes). Implement the "ask_unclear = yes" branch;
  ignore "ask_unclear = no". Context: "Should Bob ask on the note's title when it is
  unclear whether a typed `##` is a tag?".
- ask_double_hash = yes (planner default: yes). Implement the "ask_double_hash = yes"
  branch; ignore "ask_double_hash = no". Context: "Should Bob ask on the title when a
  recipe has a word like `##grill`?".
- drop_sase = yes (planner default: yes). Implement the "drop_sase = yes" branch; ignore
  "drop_sase = no". Context: "Should `#sase` stop starting agents as soon as this
  ships?".
- record_rules = yes 🧠. Memory edits are authorized for decisions only. Context:
  "Record the `##` rules as a decision and mark the old Keep record partly superseded?".
  No other memory note may be edited. Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/b005d198488e74ffdd43e6bb6a64c3f5b87f9b2a/202612/keep_double_hash_trigger.md
