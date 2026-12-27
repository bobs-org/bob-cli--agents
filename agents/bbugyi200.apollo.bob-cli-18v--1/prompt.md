#fork:bob-cli-18v
%model:opus
%effort:xhigh

%macros_enabled:false
# Gate answered

**Decision:** Fix the Projects page: change two lines in dash_projects.md

| | |
| --- | --- |
| **Outcome** | ANSWERED — Apply the two-line edit |
| **Answered via** | tui |
| **Opened** | 2026-12-27T18:00:32Z |
| **Answered** | 2026-12-27T18:04:27Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-a5de8282-f706-4fa2-a69c-cab9a7f638f0 |

## Results

### apply — `commands/apply_page_edit`

```json
{
  "diff": "--- a/dash_projects.md\n+++ b/dash_projects.md\n@@ -9,6 +9,6 @@\n \n [[dash|\u2190 Dashboard]]\n \n-Active and waiting projects: the larger collection behind the Dashboard Browse badge.\n+Active projects: the larger collection behind the Dashboard Browse badge.\n \n-![[projects.base#\ud83d\ude80 Active & Waiting]]\n+![[projects.base#\ud83d\ude80 Active]]\n",
  "outcome": "applied",
  "path": "/home/bryan/bob/dash_projects.md"
}
```

## Your next action

Finish the approved plan plan:202612/projects_badge_active_view.md for bead bob-cli-18v: do its Finish steps 2, 3 and 4. Read the plan first.

Already done by the previous turn, so do not repeat it:
- The code, tests and docs in bob-plugins and bob-cli. Both repositories were declared for commit.
- bob-ledger-tools 1.227.1 is deployed to ~/bob on apollo.
- The scratch-vault check in real Obsidian on athena passed: the badge counted 2, and clicking it listed exactly the two visible projects. The pre-sync smoke check passed there too.
- The post-sync smoke check could not run: apollo has no Obsidian. apollo also has unrelated drift in bob-navigation-hotkeys and task-status-cycler. Report both. Do not sync those plugins and do not claim a full rollout pass.
- Known test failures that this change did not cause: bob-cli-w5, bob-cli-10f, bob-cli-141 and bob-cli-18x.

Do now:
1. Confirm the bob-plugins commit with version 1.227.1 is on origin/master and note its SHA. Then preview the Mac update with: ssh mac 'bob plugins sync -p bob-ledger-tools --dry-run'. Check that the preview includes 1.227.1 and no unrelated removals. Then run: ssh mac 'bob plugins sync -p bob-ledger-tools --no-pull', and confirm the installed version. If the Mac cannot be reached, give Bryan both commands. Never pass -F.
2. Read this gate's result. If the outcome is applied, compare the returned diff with the two lines in the plan and read back ~/bob/dash_projects.md. If it is not_applied, or the command failed, leave the vault alone and report that.
3. Record the return, then close the bead, using the commands in Finish step 4. Use -o done only if the page edit is verified. Otherwise use -o partial and say what remains.
4. Tell Bryan the outcome, and that Obsidian on the Mac needs a reload.
%macros_enabled:true