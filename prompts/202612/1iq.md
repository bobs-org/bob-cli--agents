- **AGENTS:**
  - [bbugyi200.athena.1iq](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1iq.md)
- **ARTIFACTS:**
  - [gcal_force_removes_departed_events.md](https://github.com/bobs-org/bob-cli--plans/blob/fa897c0895e1b5cc9a0a96dca89d9187d95fbc9e/202612/gcal_force_removes_departed_events.md)

%model:@medium #gh:gh_bobs-org__bob-cli
[@plan:202612/gcal_force_removes_departed_events.md][1]

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false Reviewer decisions for this plan (final · reviewer via ACE):

- bob_cancelled = remove (planner default: remove). Implement the "bob_cancelled =
  remove" branch; ignore "bob_cancelled = keep". Context: "Should `-F` also remove a row
  an earlier ordinary sync already cancelled because its event left the day?".
- decision_record = no. Do not edit decisions. Context: "Should the coder add a
  decisions record saying `-F` removes Bob-shaped rows whose events left the day?". No
  other memory note may be edited. Implement only the branches selected above.
  %macros_enabled:true

[1]:
  https://github.com/bobs-org/bob-cli--plans/blob/fa897c0895e1b5cc9a0a96dca89d9187d95fbc9e/202612/gcal_force_removes_departed_events.md
