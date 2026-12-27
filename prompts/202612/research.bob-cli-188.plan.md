- **AGENTS:**
  - [bbugyi200.apollo.research.bob-cli-188.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-188.plan.md)
- **ARTIFACTS:**
  - [link_reports_to_agent_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/2eab628df8c362026eede05c68527068f9896eb0/202612/link_reports_to_agent_tasks.md)

%model:@medium #gh:gh_bobs-org__bob-cli [@plan:202612/link_reports_to_agent_tasks.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- single_agents = yes (planner default: yes). Implement the "single_agents = yes"
  branch; ignore "single_agents = no". Context: "Should reports from single agents be
  linked too, not only research swarms?".
- option_name = relate_to (planner default: relate_to). Implement the "option_name =
  relate_to" branch; ignore "option_name = link_to". Context: "What should the new
  `bob ref create` option be called?".
- backfill = no (planner default: no). Implement the "backfill = no" branch; ignore
  "backfill = yes". Context: "Should the coder also list link commands for older reports
  that have no link?".
- late_notes = no (planner default: no). Implement the "late_notes = no" branch; ignore
  "late_notes = yes". Context: "Should sase-bob leave reading tasks out of its \"Linked
  since dispatch\" bead notes?".
- record_decision = no. Do not edit decisions. Context: "Should a decision record say
  that reading tasks get this link once, at birth?". No other memory note may be edited.
  Implement only the branches selected above. %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/2eab628df8c362026eede05c68527068f9896eb0/202612/link_reports_to_agent_tasks.md
