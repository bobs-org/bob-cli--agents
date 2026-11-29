- **AGENTS:**
  - [bbugyi200.apollo.gh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.gh.md)
- **ARTIFACTS:**
  - [tick_runs_task_tidy.md](https://github.com/bobs-org/bob-cli--plans/blob/2e88c95400438aff3bce02f511544e1cdabcf962/202611/tick_runs_task_tidy.md)

%model:@medium #gh:gh_bobs-org__bob-cli [@plan:202611/tick_runs_task_tidy.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- cadence = quarter_hour (planner default: quarter_hour). Implement the "cadence =
  quarter_hour" branch; ignore "cadence = every_tick", "cadence = hourly". Context: "How
  often should tick's tidy step run by default?".
- settle = yes (planner default: yes). Implement the "settle = yes" branch; ignore
  "settle = no". Context: "Should tidy leave notes edited in the last 10 minutes for a
  later run (new `--settle` flag)?".
- decision_record = no. Do not edit decisions, decisions:tick-tidies-quiet-task-blocks.
  Context: "Should the work add a decisions record that makes automatic task tidy
  policy?". No other memory note may be edited. Implement only the branches selected
  above. %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/2e88c95400438aff3bce02f511544e1cdabcf962/202611/tick_runs_task_tidy.md
