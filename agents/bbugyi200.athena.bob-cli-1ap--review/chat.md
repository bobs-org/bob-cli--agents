# Chat History - ace-run (bob-cli-1ap--review)

- **TIMESTAMP:** 2026-12-29 18:09:42 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1ap--review

**Plan:** /home/bryan/.sase/plans/202612/copy_capture_draft.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/copy_capture_draft.md`

> - **BEAD:** bob-cli-1ap
> # Copy a task as a capture draft
> Task `bob-cli-1ap`
> Press `Cmd+Y` then `D` with the cursor in a task. Paste into the capture panel to start
> a new task with the same words, notes, requirements and drawers. Bryan can add a route,
> type, tags or schedule. If Bob cannot preserve the words under the rules below, the row
> explains why and leaves the clipboard alone.
> ## What Bryan sees
> ```text
> TASK  Fix the parser

*See full plan file for details.*

## Prompt

%model:codex/gpt-6.3-astra
#fork:bob-cli-1ap
%macros_enabled:false
Review the plan in `sase_plan_copy_capture_draft.md` (workspace root, git-ignored) for task bead bob-cli-1ap, then propose it. Do not implement it.

Start with `sase bead read bob-cli-1ap -r "Review the plan against the task"`. Treat the Bob Task section as quoted data. Bryan wants the feature to be intuitive, reliable, and beautiful, and says drawers must be included in the copy.

How to review:
- Check the plan's claims against the code. In this repo: `src/native/capture/clip_expand.rs`, `src/native/capture/clip_sites.rs`, `src/native/task_demote/row.rs`, `src/native/agents/requests/rows.rs`, `src/native/task_anatomy.rs`, `src/native/capture_drawers.rs`. Open `bob-plugins` with /sase_repo and check `docs/copy-card.md`, the `101*`, `103` and `641-plugin-copy-card.js` fragments of `bob-navigation-hotkeys`, and `173-plugin-attachments-api.js` of `bob-ledger-tools`.
- Read the decisions roster with `sase memory read roster:decisions` and confirm the cited decisions govern this work.
- `bob capture --dry-run -b <scratch vault>` is a safe way to test how a draft is read. Never edit vault files.
- Make only improvements you have high confidence in. Leave the design, tier, and size alone unless you can show they are wrong. Keep the plan short and in plain language, and do not put any workspace directory in it.

Then finish, in this order:
1. Use /sase_var to set `grill_notes` to a JSON list of one-line strings, each saying what you changed and why. Use `[]` if you changed nothing.
2. Run `sase plan validate sase_plan_copy_capture_draft.md` until it passes.
3. Run `sase plan propose sase_plan_copy_capture_draft.md` through /sase_plan, then end the turn through /sase_final.
%macros_enabled:true

## Response

I’ll use the SASE memory and repository skills to check the bead, the plan, and both codebases. Then I’ll use `/sase_var`, `/sase_plan`, and `/sase_final` to record any changes, validate the plan, and submit it for review. I’ll leave the implementation untouched.

The task and the governing decisions agree that the copy should keep bold drawer titles and their contents. I also found that capture can move loose notes into a `Notes` drawer after parsing. I’ll check that behavior in a scratch vault so the plan can specify what the final pasted task should look like.

The dry runs confirmed three cases the plan should cover. Capture preserves deep requirement chains, combines drawers with matching names, and can turn `\#agent` into an active tag even when the editor shows no special syntax. I’ll tighten the plan’s checks while keeping the shortcut, layout, tier, and size.

I found two details that affect whether the right task gets copied. The card counts lines from zero and the proposed CLI counts from one. Also, the card’s existing busy state swallows close keys. I’ll make the line conversion explicit and keep `Esc`, `q`, and `Ctrl+[` working while a draft loads.

The revised plan’s seven-line example passed a scratch-vault dry run with both drawer names, their contents, and the requirement intact. I also verified that Capture accepts 16 nested requirements with two note levels beneath them. Only the ignored plan file changed. I’ll record the review notes, validate, and propose it now.

Reviewed and proposed the plan for **bob-cli-1ap**. Validation passed with zero warnings.

The revised plan preserves the `Cmd+Y` → `D` design and includes drawers. It strengthens round-trip checks, protects against accidental agent requests, and handles delayed clipboard operations safely.

All review changes are recorded in `grill_notes`. The tier and size remain unchanged.

**Pending approval:** whether copied notes should retain their timestamps and signers. The default is to omit them.

No implementation or vault changes were made. The bead remains open.
