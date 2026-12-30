- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-1ag](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ag.md)
- **ARTIFACTS:**
  - [keep_macros_without_double_hash.md](https://github.com/bobs-org/bob-cli--plans/blob/92c7cf9de72283d07307c13b942fa422afe52690/202612/keep_macros_without_double_hash.md)

%model:@medium #gh:gh_bobs-org__bob-cli
[@plan:202612/keep_macros_without_double_hash.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- label_only = no (planner default: no). Implement the "label_only = no" branch; ignore
  "label_only = yes". Context: "Without `##`, should macros that are only Keep labels
  make a SASE block too?".
- name_machine = all (planner default: all). Implement the "name_machine = all" branch;
  ignore "name_machine = without_hash". Context: "Which blocks from Keep should spell
  out the default machine?".
- record_rule = yes 🧠. Memory edits are authorized for
  decisions:keep-notes-launch-one-agent, decisions:macros-make-a-keep-recipe only.
  Context: "Record the new rule in the decision records, and mark the one it changes?".
  No other memory note may be edited. Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/92c7cf9de72283d07307c13b942fa422afe52690/202612/keep_macros_without_double_hash.md
