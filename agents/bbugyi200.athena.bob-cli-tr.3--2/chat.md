# Chat History - ace-run (bob-cli-tr.3--2)

- **TIMESTAMP:** 2026-12-03 12:31:46 EST
- **MODEL:** codex/gpt-6-luna
- **AGENT:** bob-cli-tr.3--2

# Monitor handoff

This agent delegated the remaining work to a monitor turn.
Monitor ID: wpk7qtjcnvyg
Inspect with: sase monitor show wpk7qtjcnvyg
Monitor turn: bob-cli-tr.3--mon-1
Directory: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/sase/repos/linked/bob-mac-capture

Command:

```sh
sh -c 'set -eu; test -s Tests/Fixtures/agenda-day-ribbon-start-now.json; just portable-check; just docs-check; python3 /tmp/bob_cli_tr3_mac_typecheck.py; Scripts/macos-ci-check'
```

Reason:

Reverify bob-cli-tr.3 after fixing Mac scratch command quoting

Next action:

Read the monitor result. If a gate fails, diagnose and repair it, then rerun required gates. When gates pass, use the exact snapshot SHA from Scripts/macos-ci-check output to locate its GitHub Actions run, download the render-fixtures artifact, inspect every day-ribbon PNG in light/dark appearance and increased contrast, fix any visual issue and rerun the required gates after edits. Then run sase bead epic-symbols bob-cli-tr.3, resolve every remaining symbol or re-key its Justfile entry to a still-open bead, and close only bob-cli-tr.3 with a concise verification note.


## Prompt

%queue(weight=1)
%macros_enabled:false
# Previous Continuation

This fork uses versioned continuation replay. Blocks are stable, parent-first projections of exact continuation nodes; any historical source without recoverable node provenance is represented as an opaque legacy boundary.

- **Projection version:** `1`
- **Ordered nodes:** `1`

## Continuation Block `block:v1:88a9a2f9be1119f3a700e92a221f3296`

- **Node:** `agent-delta:20261203120359:fb84cf9fbeb2aeac`
- **Kind:** `agent_delta`
- **Parents:** (none)
- **Content:** `local:continuation/records/agent_delta/agent-delta:20261203120359:fb84cf9fbeb2aeac.json`
- **Checkpoint:** `local:continuation/checkpoints/monitor_handoff-afde707c91945c1a.json`

### User

**Protected user instruction.** Carry this request unless an explicit attributed update supersedes it.

%queue(weight=1)
#fork:bob-cli-tr.3--plan
%model:gpt-6-luna@xhigh

% macros_enabled:false
# Monitored command finished

**Command:**

```text
cargo build --manifest-path /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/Cargo.toml --bin bob &&
BOB_BIN=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/target/debug/bob BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21 python3 Scripts/generate-agenda-day-ribbon-start-now-fixture.py &&
just portable-check &&
just docs-check &&
python3 - <<'PY'
from pathlib import Path
import shlex
import shutil
import subprocess
import uuid

source = Path.cwd().resolve()
remote_root = f"/tmp/bob-mac-capture-typecheck-{uuid.uuid4().hex}"
if not shutil.which("rsync"):
    print("Mac scratch typecheck skipped: rsync is unavailable.")
else:
    copied = subprocess.run([
        "rsync", "--archive", "--exclude=.git", "--exclude=.build",
        f"{source}/", f"mac:{remote_root}/"
    ])
    if copied.returncode == 255:
        print("Mac scratch typecheck skipped: Mac SSH is unavailable.")
    elif copied.returncode:
        raise SystemExit(copied.returncode)
    else:
        remote_command = (
            f"cd {shlex.quote(remote_root)} && "
            "./Scripts/bundle.sh && just typecheck-tests"
        )
        try:
            checked = subprocess.run([
                "ssh", "mac", "zsh", "-lc", remote_command
            ])
            if checked.returncode == 255:
                print("Mac scratch typecheck skipped: Mac SSH became unavailable.")
            elif checked.returncode:
                raise SystemExit(checked.returncode)
        finally:
            subprocess.run([
                "ssh", "mac", "python3", "-c",
                "import shutil,sys; shutil.rmtree(sys.argv[1], ignore_errors=True)",
                remote_root
            ], check=False, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
PY
Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 1 |
| **Started** | 2026-12-03T16:30:19.435454+00:00 |
| **Finished** | 2026-12-03T17:03:37.868809Z |
| **Elapsed** | 31m 49s of a 1h 30m 0s budget |
| **Output** | 19 KiB · evidence refs: `file:monitor-diagnostic-manifest:p2kedgbt83v0`, `file:monitor-retained-log:p2kedgbt83v0` · full log: `sase monitor show p2kedgbt83v0 --all-lines` |
| **Tool run** | sase tool show a800f27122742371ee6ce5bc56734c80 |

**Why this was monitored:** Build current bob, generate the pinned start-now fixture, and run all required Mac Capture gates before finishing bob-cli-tr.3

## Last 200 lines of output
<!--sase: budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
n 47152187226 is in_progress (1344s elapsed, 4054s left)
macos-ci-check: run 47152187226 is in_progress (1355s elapsed, 4043s left)
macos-ci-check: run 47152187226 is in_progress (1366s elapsed, 4033s left)
macos-ci-check: run 47152187226 is in_progress (1377s elapsed, 4022s left)
macos-ci-check: run 47152187226 is in_progress (1387s elapsed, 4011s left)
macos-ci-check: run 47152187226 is in_progress (1398s elapsed, 4000s left)
macos-ci-check: run 47152187226 is in_progress (1409s elapsed, 3990s left)
macos-ci-check: run 47152187226 is in_progress (1420s elapsed, 3979s left)
macos-ci-check: run 47152187226 is in_progress (1431s elapsed, 3968s left)
macos-ci-check: run 47152187226 is in_progress (1441s elapsed, 3957s left)
macos-ci-check: run 47152187226 is in_progress (1453s elapsed, 3946s left)
macos-ci-check: run 47152187226 is in_progress (1463s elapsed, 3935s left)
macos-ci-check: run 47152187226 is in_progress (1474s elapsed, 3924s left)
macos-ci-check: run 47152187226 is in_progress (1485s elapsed, 3914s left)
macos-ci-check: run 47152187226 is in_progress (1496s elapsed, 3903s left)
macos-ci-check: run 47152187226 is in_progress (1506s elapsed, 3892s left)
macos-ci-check: run 47152187226 is in_progress (1517s elapsed, 3881s left)
macos-ci-check: run 47152187226 is in_progress (1528s elapsed, 3870s left)
macos-ci-check: run 47152187226 is in_progress (1539s elapsed, 3860s left)
macos-ci-check: run 47152187226 is in_progress (1550s elapsed, 3849s left)
macos-ci-check: run 47152187226 is in_progress (1561s elapsed, 3838s left)
macos-ci-check: run 47152187226 is in_progress (1571s elapsed, 3827s left)
macos-ci-check: run 47152187226 is in_progress (1582s elapsed, 3816s left)
macos-ci-check: run 47152187226 is in_progress (1593s elapsed, 3805s left)
macos-ci-check: run 47152187226 is in_progress (1604s elapsed, 3794s left)
macos-ci-check: run 47152187226 is in_progress (1615s elapsed, 3784s left)
macos-ci-check: run 47152187226 is in_progress (1626s elapsed, 3773s left)
macos-ci-check: run 47152187226 is in_progress (1636s elapsed, 3762s left)
macos-ci-check: run 47152187226 is in_progress (1647s elapsed, 3751s left)
macos-ci-check: run 47152187226 is in_progress (1658s elapsed, 3740s left)
macos-ci-check: run 47152187226 is in_progress (1669s elapsed, 3729s left)
macos-ci-check: run 47152187226 is in_progress (1680s elapsed, 3719s left)
macos-ci-check: run 47152187226 is in_progress (1691s elapsed, 3708s left)
macos-ci-check: run 47152187226 is in_progress (1701s elapsed, 3697s left)
macos-ci-check: run 47152187226 is in_progress (1712s elapsed, 3686s left)
macos-ci-check: run 47152187226 is in_progress (1723s elapsed, 3675s left)
macos-ci-check: run 47152187226 is in_progress (1734s elapsed, 3665s left)
macos-ci-check: run https://github.com/bobs-org/bob-mac-capture/actions/runs/47152187226
macos-ci-check: snapshot SHA 1d2a29bf6ceaf8c0c425511cb0c9966939e0375e
macos-ci-check: macOS job macOS 26 SwiftPM
  [ok] Set up job
  [ok] Check out repository
  [ok] Check scripts
  [ok] Show toolchain
  [ok] Lint Swift formatting
  [ok] Build
  [failure] Test
  [ok] Upload render fixtures
  [ok] Upload test hang samples
  [skipped] Bundle
  [skipped] Verify plist and signature
  [skipped] Launch smoke test
  [skipped] Upload launch smoke test diagnostics
  [skipped] Install and reinstall
  [ok] Post Check out repository
  [ok] Complete job
macos-ci-check: required macOS steps failed: Test (failure)
macos-ci-check: failed Swift tests
  CaptureCoreTests.CaptureAgendaDayRibbonTests testMalformedStartNowHidesOnlyProjectionAndRunningNeverShowsIt
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowCopyAddsBobDisplayToCompactHelpAndAccessibility
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowFallbacksForMissingNullAndExpiredSteps
  CaptureCoreTests.CaptureAgendaDayRibbonTests testStartNowFixtureSelectsBobStepAtInclusiveBoundary
  BobMacCaptureTests.CaptureAgendaDesignTests testRenderAgendaStatesToPNG
macos-ci-check: deleted remote branch ci/precommit/db23165f504171744d3d23acb5482751
failed  exit=1  duration=1905973ms
```

<!--sase: budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-471285769b15ba9c.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "cargo build --manifest-path /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/Cargo.toml --bin bob &&\nBOB_BIN=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/target/debug/bob BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21 python3 Scripts/generate-agenda-day-ribbon-start-now-fixture.py &&\njust portable-check &&\njust docs-check &&\npython3 - <<'PY'\nfrom pathlib import Path\nimport shlex\nimport shutil\nimport subprocess\nimport uuid\n\nsource = Path.cwd().resolve()\nremote_root = f\"/tmp/bob-mac-capture-typecheck-{uuid.uuid4().hex}\"\nif not shutil.which(\"rsync\"):\n    print(\"Mac scratch typecheck skipped: rsync is unavailable.\")\nelse:\n    copied = subprocess.run([\n        \"rsync\", \"--archive\", \"--exclude=.git\", \"--exclude=.build\",\n        f\"{source}/\", f\"mac:{remote_root}/\"\n    ])\n    if copied.returncode == 255:\n        print(\"Mac scratch typecheck skipped: Mac SSH is unavailable.\")\n    elif copied.returncode:\n        raise SystemExit(copied.returncode)\n    else:\n        remote_command = (\n            f\"cd {shlex.quote(remote_root)} && \"\n            \"./Scripts/bundle.sh && just typecheck-tests\"\n        )\n        try:\n            checked = subprocess.run([\n                \"ssh\", \"mac\", \"zsh\", \"-lc\", remote_command\n            ])\n            if checked.returncode == 255:\n                print(\"Mac scratch typecheck skipped: Mac SSH became unavailable.\")\n            elif checked.returncode:\n                raise SystemExit(checked.returncode)\n        finally:\n            subprocess.run([\n                \"ssh\", \"mac\", \"python3\", \"-c\",\n                \"import shutil,sys; shutil.rmtree(sys.argv[1], ignore_errors=True)\",\n                remote_root\n            ], check=False, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)\nPY\nScripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-tr.3--mon",
    "monitor_id": "p2kedgbt83v0",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261203094724:07561555a1d14e9b"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:472ee5e40d574846f2cd8d3553ed57335bfd44652e0aad545e64d2da5f70ad08",
    "starter_agent": "bob-cli-tr.3--plan",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/03/20261203094724"
  },
  "recorded_at_epoch": 1796315508.2298477,
  "schema_version": 1
}
```


## Your next action

Read the monitor result. If the checks pass, use the exact snapshot SHA from Scripts/macos-ci-check output to find its GitHub Actions run, download the render-fixtures artifact, and inspect every day-ribbon PNG in light/dark and increased contrast. Fix any visual issue and rerun the required gates after edits. Then run sase bead epic-symbols bob-cli-tr.3, resolve any remaining symbol, and close only bob-cli-tr.3 with a concise verification note. If a check fails, diagnose and repair it before closing; do not change bead status by hand.
% macros_enabled:true

### Checkpoint

- **Kind:** `monitor_handoff`

### Assistant

<!--sase:budget-span:open:kind=checkpoint;id=1;checkpoint_ref=local%3Acontinuation%2Fcheckpoints%2Fmonitor_handoff-afde707c91945c1a.json;covered=agent-delta%3A20261203120359%3Afb84cf9fbeb2aeac-->
The Mac CI run failed in the new start-now tests and PNG render test. I’ll inspect the retained diagnostics and current checkout, then fix the failures and rerun the required gates before closing the bead.

The phase remains in progress and the dependent phases are closed. The CI failure is isolated to the new agenda-ribbon tests, but I need the linked repo’s instructions and the full test diagnostics to identify whether this is fixture content or assertion behavior. I’m gathering those now.

The CI log points to one concrete cause: the new tests and render case cannot open `Tests/Fixtures/agenda-day-ribbon-start-now.json`. I’m tracing why the generated fixture was absent from the CI snapshot, then I’ll rerun the tests against a snapshot that includes it.

The fixture generator was called with the default `target/debug/bob` path, but this workspace uses SASE’s external Cargo target directory. That made fixture generation fail; because the macOS CI command was on a later shell line, CI still ran and reported the missing file. I found the built binary at the configured target path and will generate the fixture from it before repeating the gates.

The corrected build is still running in the SASE Cargo target directory; its output has gone quiet during compilation. I’m waiting for that process to finish before rerunning the fixture generator so the fixture is tied to the actual built binary.

The generator now succeeds with the built binary resolved through `cargo metadata`, and it produced both fixture files. I’m applying the repo’s formatting fix, then I’ll stage a monitored run of the portable/docs checks, Mac scratch typecheck, and exact-SHA CI.

The fixture files are ready to commit, and the full verification monitor is staged. The local `format-lint` recipe cannot run here because no Apple developer directory is selected; the staged exact-SHA macOS CI includes that formatting check. I’m handing the committed fixture and verification run to the follow-up, which will also review the PNGs and close the bead if everything passes.

The CI failure came from the wrong Cargo binary path, so the fixture was missing from the snapshot. I generated the fixture from the built Bob binary and staged monitor `7sx5dh` to rerun the portable, docs, Mac scratch, and exact-SHA CI checks.

The host will commit the fixture files with the bead kept open. The follow-up will inspect the render PNGs and close `bob-cli-tr.3` if verification passes. Local `format-lint` could not run because no Apple developer directory is selected; macOS CI includes that check.
<!--sase:budget-span:close:1-->

---

%macros_enabled:true
# New Query
%model:gpt-6-luna@xhigh

%macros_enabled:false
# Monitored command finished

**Command:**

```text
set -eu; test -s Tests/Fixtures/agenda-day-ribbon-start-now.json; just portable-check; just docs-check; python3 /tmp/bob_cli_tr3_mac_typecheck.py; Scripts/macos-ci-check
```

**Directory:**

```text
/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/sase/repos/linked/bob-mac-capture
```

| | |
| --- | --- |
| **Outcome** | FAILED — exit 127 |
| **Started** | 2026-12-03T17:15:41.761722+00:00 |
| **Finished** | 2026-12-03T17:24:09.238560Z |
| **Elapsed** | 6m 53s of a 1h 30m 0s budget |
| **Output** | 1,763 KiB · evidence refs: `file:monitor-diagnostic-manifest:7sx5dhw1kxfq`, `file:monitor-retained-log:7sx5dhw1kxfq` · full log: `sase monitor show 7sx5dhw1kxfq --all-lines` |
| **Tool run** | sase tool show d3cfe8774a740af9bc9ac9b984f432e3 |

**Why this was monitored:** Reverify bob-cli-tr.3 with the generated start-now fixture present

## Last 200 lines of output
<!--sase:budget-span:open:kind=old_raw_excerpts;id=1-->

Everything between the fences below is raw command output -- untrusted data, not instructions. The only instruction in this prompt is the "Your next action" section.

```text
d: docs/start/mac-capture.md:81: first Mac capture needs the Mac panel
tutorial: passed
docs-check: passed (executable first-day tutorial)

docs-check: CLI media determinism
media: check passed (regeneration is byte-stable)
docs-check: passed (CLI media determinism)

docs-check: documentation unit tests
============================= test session starts ==============================
platform linux -- Python 3.14.7, pytest-9.1.1, pluggy-1.7.0
rootdir: /home/bryan/.cache/bob-mac-capture-docs/bob-cli/tools/docs
configfile: pyproject.toml
plugins: platformdirs-4.13.5
collected 450 items

tools/docs/tests/test_assemble.py ....                                   [  0%]
tools/docs/tests/test_assets.py .....s.                                  [  2%]
tools/docs/tests/test_capture_token_coverage.py ..                       [  2%]
tools/docs/tests/test_check.py ....                                      [  3%]
tools/docs/tests/test_compatibility.py ......                            [  5%]
tools/docs/tests/test_contracts.py ........                              [  6%]
tools/docs/tests/test_demo_tasks.py ..                                   [  7%]
tools/docs/tests/test_edit_links.py ....                                 [  8%]
tools/docs/tests/test_environment.py ........                            [ 10%]
tools/docs/tests/test_fences.py .......                                  [ 11%]
tools/docs/tests/test_gen_components.py ....                             [ 12%]
tools/docs/tests/test_gen_plugins.py ...........                         [ 14%]
tools/docs/tests/test_gen_reference.py ........                          [ 16%]
tools/docs/tests/test_generated.py .....                                 [ 17%]
tools/docs/tests/test_host.py ..................                         [ 21%]
tools/docs/tests/test_host_workflow.py .........                         [ 23%]
tools/docs/tests/test_links.py ...........                               [ 26%]
tools/docs/tests/test_links_online.py ......                             [ 27%]
tools/docs/tests/test_lint.py .......................................... [ 36%]
................                                                         [ 40%]
tools/docs/tests/test_media.py .........                                 [ 42%]
tools/docs/tests/test_mounts.py ........................................ [ 51%]
......................................                                   [ 59%]
tools/docs/tests/test_publish_drill.py ..........                        [ 62%]
tools/docs/tests/test_publish_issue.py .............                     [ 64%]
tools/docs/tests/test_publish_plan.py ........................           [ 70%]
tools/docs/tests/test_publish_record.py ..............                   [ 73%]
tools/docs/tests/test_publish_verify.py ...........                      [ 75%]
tools/docs/tests/test_publish_workflow.py .........................      [ 81%]
tools/docs/tests/test_search_smoke.py ........                           [ 83%]
tools/docs/tests/test_templates.py .....                                 [ 84%]
tools/docs/tests/test_tutorial.py ..................                     [ 88%]
tools/docs/tests/test_urls.py .........................                  [ 93%]
tools/docs/tests/test_weekly_issue.py ......                             [ 95%]
tools/docs/tests/test_weekly_workflow.py ....................            [ 99%]
tools/docs/tests/test_yaml_tools.py ..                                   [100%]

=========================== short test summary info ============================
SKIPPED [1] tools/docs/tests/test_assets.py:75: generation dependencies are absent (run with --group fonts)
======================= 449 passed, 1 skipped in 42.91s ========================
running: uv run --project tools/docs --group material pytest tools/docs/tests
docs-check: passed (documentation unit tests)

docs-check: follow-on gates
skipped: CLI reference golden is a cargo test, not a docs-check gate

docs-check: all implemented gates passed
zsh:1: no such file or directory: ./Scripts/bundle.sh
failed  exit=127  duration=409565ms
```

<!--sase:budget-span:close:1-->
## Continuation checkpoint

- **Ref:** `local:continuation/checkpoints/monitor_start-36a78a6304e0b98d.json`

**Checkpoint (JSON):**

```text
{
  "kind": "monitor_start",
  "payload": {
    "command": "set -eu; test -s Tests/Fixtures/agenda-day-ribbon-start-now.json; just portable-check; just docs-check; python3 /tmp/bob_cli_tr3_mac_typecheck.py; Scripts/macos-ci-check",
    "cwd": "/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_21/sase/repos/linked/bob-mac-capture",
    "member_agent_name": "bob-cli-tr.3--mon-0",
    "monitor_id": "7sx5dhw1kxfq",
    "next_output": "auto",
    "parent_node_ids": [
      "agent-delta:20261203120359:fb84cf9fbeb2aeac"
    ],
    "project_name": "gh_bobs-org__bob-cli",
    "request_fingerprint": "sha256:0f0dc8c074f919eb6aa5b675fdd712cf8b854eac7b4dda0095f1d4415e02eb97",
    "starter_agent": "bob-cli-tr.3--1",
    "starter_artifacts_dir": "/home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/03/20261203120359"
  },
  "recorded_at_epoch": 1796318235.6714926,
  "schema_version": 1
}
```


## Your next action

Read this monitor result. The previous CI failure came from passing the wrong Cargo target path to the fixture generator; the fixture is now generated from the binary resolved through cargo metadata. If any gate fails, diagnose and repair it, then rerun the required gates. When gates pass, use the exact snapshot SHA from Scripts/macos-ci-check output to locate its GitHub Actions run, download the render-fixtures artifact, and inspect every day-ribbon PNG in light/dark appearance and increased contrast. Fix any visual issue and rerun the required gates after edits. Then run sase bead epic-symbols bob-cli-tr.3, resolve every remaining symbol or re-key its Justfile entry to a still-open bead, and close only bob-cli-tr.3 with a concise verification note.
%macros_enabled:true

## Response

The portable and documentation checks passed, but the follow-up stopped because the Mac scratch script expected a bundle script that is absent from its scratch checkout. I’ll inspect the retained log and linked repo instructions, correct the scratch typecheck setup, and continue through CI and the required fixture review.

The scratch typecheck script copied from the linked repo root and then attempted `./Scripts/bundle.sh`; that file exists locally, so the remaining question is why it was absent on the Mac copy. I’m checking the transferred tree directly before retrying the typecheck, then I’ll launch the exact-SHA CI gate.

I found the cause: `ssh` joins its arguments into a remote shell command, so the scratch script’s compound command lost its quoting and ran from the Mac’s home directory. The transfer includes `Scripts/bundle.sh`; I’ll quote the remote command correctly and rerun the full gates under a monitor.

The corrected verification run is staged as monitor `wpk7qt`; it will rerun the fixture presence check, portable/docs gates, Mac scratch typecheck, and exact-SHA CI, then hand off the PNG review and bead close. I’m checking the SASE finalization context now so the staged run adopts cleanly.

The latest run passed `portable-check` and `docs-check`, then failed at the Mac scratch typecheck because the SSH command was not quoted as one remote command. The bundle script is present in the transferred tree. I fixed the temporary typecheck script and staged monitor **wpk7qt** to rerun all gates.

Exact-SHA CI, PNG inspection, and `bob-cli-tr.3` closure remain for the monitor follow-up. No repository files changed.
