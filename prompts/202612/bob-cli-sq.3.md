- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-sq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sq.3.md)

%queue(weight=1) #fork:bob-cli-sq.3--plan %model:grok-4.6 %effort:high

%macros_enabled:false

# Monitored command finished

**Command:**

```text
just check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_12
```

|              |                                                                                                                                                                                                                  |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Outcome**  | COMPLETED — exit 0                                                                                                                                                                                               |
| **Started**  | 2026-12-01T18:34:43.205716+00:00                                                                                                                                                                                 |
| **Finished** | 2026-12-01T18:50:23.941926Z                                                                                                                                                                                      |
| **Elapsed**  | 13m 8s of a 1h 0m 0s budget                                                                                                                                                                                      |
| **Output**   | 1,907 KiB · evidence refs: `file:monitor-diagnostic-manifest:gzgg8tya1cbs`, `file:monitor-retained-log:gzgg8tya1cbs` · raw output omitted: `facts_only` · full log: `sase monitor show gzgg8tya1cbs --all-lines` |
| **Tool run** | sase tool show 1a798f23c03b328f0d6c59e2bf29e09d                                                                                                                                                                  |

**Why this was monitored:** Verify anatomy-contract with just check before host
completion

## Failure triage

verdict: pass

KNOWN 0; FLAKY 0

sase tool show 1a798f23c03b328f0d6c59e2bf29e09d -j

## Host completion

Verification COMPLETED — exit 0, but host completion did not land the change.

- `missing_required_stage:formatting` — the check produced no matching stage evidence
  for 'formatting' — re-running the same check cannot fix this; run the verification
  inline, then `sase final submit` the same wrapper file.
- `missing_required_stage:ruff` — the check produced no matching stage evidence for
  'ruff' — re-running the same check cannot fix this; run the verification inline, then
  `sase final submit` the same wrapper file.
- `missing_required_stage:mypy` — the check produced no matching stage evidence for
  'mypy' — re-running the same check cannot fix this; run the verification inline, then
  `sase final submit` the same wrapper file.
- `missing_required_stage:validation` — the check produced no matching stage evidence
  for 'validation' — re-running the same check cannot fix this; run the verification
  inline, then `sase final submit` the same wrapper file.
- `missing_required_stage:scoped_tests` — the check produced no matching stage evidence
  for 'scoped_tests' — re-running the same check cannot fix this; run the verification
  inline, then `sase final submit` the same wrapper file.

## Your next action

Diagnose failures or stale verification, then finish the requested change.
%macros_enabled:true
