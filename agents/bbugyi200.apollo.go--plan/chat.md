# Chat History - ace-run (go--plan)

- **TIMESTAMP:** 2026-11-30 11:07:17 EST
- **MODEL:** claude/opus
- **AGENT:** go--plan

**Plan:** /home/bryan/.sase/plans/202611/record_card_walk_tag.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/record_card_walk_tag.md`

> # Record card: mark the field the album walks by
> ## Problem
> When an album sets `walk_by` (for example `adventures.md` has `walk_by: category`, and
> `sase_blog_zettel.md` has `walk_by: section`), the record card's rail grows a group row:
> `⏮ 🦁 Animals & nature   ▮■▮▮   🧋 Treats & eats ⏭`. By design, the rail never names
> the current group. Its centre is only the member ticks, because "the field's chip
> already names it" (`docs/record-card.md`, Record walk rail). But nothing says _which_
> chip that is. Status, Category, Slot, and Setting all paint as identical choice chips,
> so the reader has to guess from the neighbour names that ⏮/⏭ step through
> **Category**. Bryan's screenshot of `adventures/cranford_public_library` shows exactly

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Can you help me make it much clearer which field the current album walks by in
record notes?

- For example, in the ~/tmp/screenshots/20261130_105409.png screenshot, the "Libraries &
  bookstores" category field should be clearly (visually) marked (or maybe the name
  should be duplicated somewhere else on the card?) as the `walk_by` field somehow.
- Make sure this marker is concise enough that it doesn't cause formatting issues in the
  record card.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm reading the record-card and album-walk code in bob-plugins so I can design how the card marks the `walk_by` field.

I'm reading the record sheet model/DOM and the group rail to see where field rows render and how `walk_by` reaches the card.

I'm checking what bob's album report sends for `walk_by` / `group_field`, then the CSS and kit group row, before designing the marker.

I'm checking how the card body and walk model reach the row renderer, then I'll draft the design.

I'm checking the existing visual preview and test harnesses so the plan can require a rendered before/after check.

I'm checking how the album Schema rows already tag index fields, so the walk tag can use the same vocabulary everywhere.

Writing the plan file now.

Validation passed. Submitting the plan.

I've written a plan for marking the `walk_by` field on record cards; it passed validation and is submitted for your review. Nothing is built yet. All the work goes in `bob-plugins`, with no bob-cli changes.

## The design: a walk tag

The rail's group row doesn't name the current group: it relies on "the field's chip" for that. But all four choice chips look the same, so you can't tell which one the rail is stepping through. The fix gives the card one mark in the card's own colour:

```text
Status          🔖 To try
Category WALK   ⟦📚 Libraries & bookstores⟧
Slot            🌙 Evening
```

- **`WALK` tag after the label.** Four letters in the same style and colour as the `RECORD` word at the top of the card, on a faint pill. It fits within the label column; a long label wraps and the tag moves with it, so the layout never breaks. Hovering it shows the same tooltip the album card already uses: "Record walk: grouped by Category, then title".
- **Ringed chip.** The walk field's chip gets a thin ring in the same colour as the highlighted tick on the rail below, so the chip and that tick read as one thing. It stays ringed when the card is collapsed.
- **Hover link (CSS only).** Hovering the rail's group row brightens the walk chip and its tag.
- **Every state is covered.** A missing required value keeps the tag with the amber `missing` pill. An empty optional field shows `＋ Category WALK`. Invalid values are not ringed. Screen readers hear "Category (walk): …". High-contrast mode and narrow widths are handled.
- **No new text on the rail.** Long group names like `🔁 Turn < Session < Clan < Tribe` would crowd its arrows.

## Reliability

The tag reads the same walk data the rail, the links footer and `[N` / `]N` use, so it can't disagree with them. It doesn't flicker while a walk line is re-syncing, and it disappears exactly when grouping isn't available. Records in albums without `walk_by` must look exactly as before; the plan requires a pixel-identical check.

## Your call at approval

There's one choice, **surfaces**. The default is `family`: the same tag also appears in the record editor (`=`), and the album's Schema rows say "groups the walk", next to the existing "groups the index". The alternative, `card`, limits the change to the record card itself.

The plan also requires before/after screenshots before it counts as done: light and dark, wide and narrow, and collapsed, plus the record-walk end-to-end check in Obsidian. It then runs the full build, test and docs checks, and deploys with `bob plugins sync`.

Plan file: `sase_plan_record_card_walk_tag.md`
