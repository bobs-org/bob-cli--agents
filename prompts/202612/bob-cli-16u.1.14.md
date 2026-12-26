- **AGENTS:**
  - [bbugyi200.athena.bob-cli-16u.1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-16u.1.14.md)

#fork:bob-cli-16u.1.14 %model:opus %effort:xhigh

%macros_enabled:false

# Gate answered

**Decision:** Update SASE on athena and apollo for live task updates

|                  |                                                    |
| ---------------- | -------------------------------------------------- |
| **Outcome**      | ANSWERED — Update athena, Update apollo            |
| **Answered via** | telegram                                           |
| **Opened**       | 2026-12-26T01:35:12Z                               |
| **Answered**     | 2026-12-26T08:25:53Z                               |
| **Commands**     | 2 of 2 completed                                   |
| **Gate**         | custom/custom-899ed015-4a62-4de8-b5db-55c1a10ad184 |

## Results

### athena — `commands/athena`

```json
{
  "ledger_backup": "/home/bryan/.sase/bob_sase/dispatch.sqlite.before-live-updates-20261226T032514",
  "machine": "athena",
  "packages": {
    "sase": "0.19.0+943.g033ee5e01",
    "sase-bob": "0.1.0+untagged.g1fd077aae",
    "sase-core-rs": "0.47.1+1.g094cbc3d5"
  },
  "status": "updated"
}
```

### apollo — `commands/apollo`

```json
{
  "ledger_backup": "/home/bryan/.sase/bob_sase/dispatch.sqlite.before-live-updates-20261226T082535",
  "machine": "apollo",
  "packages": {
    "sase": "0.19.0+943.g033ee5e01",
    "sase-bob": "0.1.0+untagged.g1fd077aae",
    "sase-core-rs": "0.47.1+1.g094cbc3d5"
  },
  "status": "updated"
}
```

## Your next action

Continue phase bead bob-cli-16u.1.14 with the rollout; the results say which machines
were updated. First check each updated machine: `sase version`, `sase bob doctor`
without errors, `sase axe job list` with approved_launch_admission and dispatch_lane,
ledger schema 18, and dispatch ticks that end with outcome=ok. Then turn the switches on
in chezmoi, in this order and checking each step before the next: athena
`bob_sase.live_updates.enabled: true`, athena
`axe.routines.bob_dispatch_lane.jobs.dispatch_lane.enabled: true`, then the same two on
apollo. They live in home/dot_config/sase/sase_athena.yml and sase_apollo.yml. Submit
/sase_final with a commit decision for chezmoi for each step, and use /sase_monitor to
wait until that commit is on its remote and to run `chezmoi update -a --force` on that
machine, with a next action that checks the step and goes on. A machine that was not
updated keeps both switches off, because its scheduler would reject the lane. If a check
fails, turn that switch off again and report it. Do not set bead.changes.enforcement.
Never edit the vault and never run an install by hand. Then finish the phase: read real
tag-to-admission times from `sase bob dispatch status -f json` and report them against
the target (half within 90 s, nine in ten within 2 min), saying so if there are fewer
than 10 starts; run `sase bead epic-symbols bob-cli-16u.1.14`; close only
bob-cli-16u.1.14 with a note that gives the real state of each machine and names
everything left off and why; never close the epic or an ancestor. End through
/sase_final. %macros_enabled:true
