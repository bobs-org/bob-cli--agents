- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-19n.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.6.md)

#fork:bob-cli-19n.1.6 %model:gemini-4-neon-xhigh

%macros_enabled:false

# Gate answered

**Decision:** Reclaim 7.1 GiB dead managed_tmp on apollo

|                  |                                                    |
| ---------------- | -------------------------------------------------- |
| **Outcome**      | ANSWERED — Reclaim 7.1 GiB dead-launch tmp dirs    |
| **Answered via** | tui                                                |
| **Opened**       | 2026-12-29T13:32:08Z                               |
| **Answered**     | 2026-12-29T13:39:56Z                               |
| **Commands**     | 1 of 1 completed                                   |
| **Gate**         | custom/custom-18be5d92-a73e-4fda-9b91-17b84dee7bf4 |

## Results

### reclaim_dead_tmp — `commands/reclaim_dead_tmp`

```json
{
  "avail_bytes_after": 27375120384,
  "avail_bytes_before": 19840688128,
  "removed_count": 4,
  "skipped": [],
  "status": "reclaimed"
}
```

## Your next action

Continue completing rollout phase bead bob-cli-19n.1.6 (Steps 4-6; Steps 1-3 and
baseline scheduler RSS at 2026-12-29T13:27:31Z are already verified and noted on the
bead). Remember: NEVER write Bryan's email address or login into any bead note, log,
test, fixture, or doc.

1. Verify apollo `/` has >= 20 GiB free (`df -B1 /`).
2. Open `chezmoi` in this workspace using
   `sase repo open chezmoi -r "Add mobile_gateway.capacity_logins to shared SASE config"`
   and read its `AGENTS.md`.
3. Verify the owner email in chezmoi (sha256 prefix f4551a88d12d) and add
   `mobile_gateway:\n  capacity_logins:\n    - "<owner address>"` to
   `home/dot_config/sase/sase.yml`. Run chezmoi's checks (`just check` or whatever its
   Justfile defines).
4. Commit `chezmoi` through `/sase_final` with `bead_action: "keep"` while staging a
   follow-up (via `/sase_handoff` or a zero-weight `/sase_monitor` running `true`) so
   that AFTER the host commits & pushes `chezmoi` to `origin/master`, the next turn
   applies `chezmoi update -a --force` on apollo, athena, and mac.
5. After `chezmoi update -a --force` on all three hosts: restart ONLY the `gateway`
   service proc (`sase service proc restart gateway`) on apollo, athena, and mac (keep
   the schedulers running!). Confirm each `sase_gateway` process has `--capacity-login`
   in its argv (without printing the email in bead notes/logs).
6. Step 5: Record `wc -l ~/.sase/mobile_gateway/audit.jsonl` before and after on all
   three hosts. From the Mac, curl
   `https://{athena,apollo,kellys-macbook-pro}.tail297af1.ts.net/api/v1/capacity` and
   compare each reading against `sase agent load -j` on that machine within the same
   minute. Confirm HTTP 200, matching counts/state, and 0 new audit lines on all three
   hosts.
7. Step 6: Check scheduler RSS on apollo (pid 237061), athena (pid 344550), and mac (pid
   31404). If 1 hour has not yet elapsed since the baseline at 2026-12-29T13:27:31Z
   (before 2026-12-29T14:27:31Z), stage a zero-weight `/sase_monitor`
   (`-w 0 --start-status 'SLEEPING 1H CHECK' --stop-status 'SLEPT 1H CHECK' -- sleep <remaining_secs>`)
   to capture the 1-hour scheduler RSS after 14:27:31Z.
8. Record per-machine versions, readings, `sase agent load -j` counts, audit-line delta
   (0), and scheduler RSS before and after an hour on `bob-cli-19n.1.6`. Run
   `sase bead epic-symbols bob-cli-19n.1.6`, close ONLY `bob-cli-19n.1.6`, and finish
   through `/sase_final`. %macros_enabled:true
