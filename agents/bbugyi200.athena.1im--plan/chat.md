# Chat History - ace-run (1im--plan)

- **TIMESTAMP:** 2026-12-01 14:16:21 EST
- **MODEL:** claude/opus
- **AGENT:** 1im--plan

**Plan:** /home/bryan/.sase/plans/202612/pull_in_card_counts_requirement_rows.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/pull_in_card_counts_requirement_rows.md`

> # Pull-In card: give requirement rows height so successors stay on screen
> ## Verdict
> **Confirmed.** When one card shows both requirements and successors, it opens too short.
> Requirement sections come first, so they take the room that should go to the successors,
> which end up below the fold. A card with only requirements is worse: its list is about
> one header tall.
> The bug is in Bob Mac Capture's presentation layer, not in bob-cli. bob sends every
> requirement row (in the `requirements` groups) and every offer (in `unblocked`). The Mac
> card draws all of them, but it sizes its scroll viewport from a count that leaves the
> requirement rows out. Under [[decisions:mac-capture-is-a-thin-client]] the fix belongs

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I'm fairly certain that we do not always show all of the successor tasks on
screen when the successor offer menu is shown by the capture panel. I've observed this
behavior when reqs and other successors are both in the menu. Can you help me
confirm/deny my suspicion, diagnose the true root cause, and fix the issue?

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Reading the successor-offer code in bob-cli and the Mac Capture repo to find where rows go missing when reqs and successors share the menu.

Found the Pull-In card's view code in bob-mac-capture; now checking how it sizes its rows and scroll area.

Likely culprit found: the Pull-In card's height policy counts only successor offer rows, not requirement rows. Checking the panel-side caller and existing tests to confirm.

Still investigating: confirming the panel-level measurement can't make up for the undercount, then checking the requirement row/header heights the policy should count.

Root cause is confirmed in code. Reading how requirement section headers and folds are sized so the plan covers every undercounted piece.

The plan passed validation. Quickly checking whether bob gives hand-off groups a caption, so the worked numbers in the plan are exact.

Hand-off groups have no caption, so the worked numbers stand. Proposing the plan.

You were right: when a successor offer menu has both requirements and successors, it opens too short and the successors end up below the fold. I've proposed a plan to fix it. The bug is entirely in Bob Mac Capture; bob-cli already sends every requirement and every offer.

**Root cause:** the menu sets its list height from `CapturePullInChoiceHeightPolicy` in `Sources/BobMacCapture/CapturePullInChoiceView.swift`, which counts rows with `rowCount: choice.rows.count`. That list holds only successor offers and greyed-out still-blocked rows. Requirement rows live in a separate list, so the height counts their section header but never the rows themselves. The menu then pins its scroll area to that undersized height. Commit `7006f3e7`, which first drew requirement rows in this menu, never updated the height calculation.

Requirement sections are drawn first, so they take the room meant for the successors. With 2 requirements and 2 successors, the menu allows 176pt but needs 264pt. The visible area holds the requirement header, both requirement rows and the successor header, plus about 6pt of the first successor. Both successors are off screen. A menu with 3 requirements and no successors is about 60pt tall and shows only its header; the existing requirement test image is drawn clipped that way.

I found two smaller problems while tracing it:
- **Duplicated header rule:** the section header and the height calculation each decide when a requirement header is tall, and the two versions disagree. Today's bob output doesn't trigger the difference yet.
- **One-header cap:** the cap allows six rows plus one section header. A mixed menu always has at least two headers, so 3 requirements plus 3 successors would still hide most of the last successor even after the main fix.

**The plan** (one agent, `medium` size, changes only in bob-mac-capture):
1. Give each section one shared header-height rule, used by both the header and the height calculation.
2. Compute the height from what the menu actually draws: each header, each fold line, and offer rows plus requirement rows. Filtering, collapsing a group or staging Drop/Carry still won't resize the menu.
3. Add tests:
   - your exact case (2 requirements + 2 successors fit with no scrolling)
   - requirements only
   - a header with only a history line
   - the cap
   - the height staying fixed while you filter or stage choices
   - a check that fails if a future row type is drawn but not counted
   - a test image of a mixed menu
4. Verify the way bob-mac-capture requires. This host has no Swift compiler, so the implementing agent compiles a scratch copy on the Mac, runs `Scripts/macos-ci-check`, and watches the macOS CI run for the pushed commit until it passes.

**One decision for you when you review (`row_cap`):**
- **`walk` (default):** the list is as tall as its first six rows plus the headers above them, so any menu with six or fewer rows never scrolls. A menu with several sections grows by 28–48pt per extra section.
- **`header`:** keep today's one-header cap. Mixed menus with five or six rows will still scroll a little.

The plan is staged for your review; nothing has been changed in either repository.
