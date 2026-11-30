# Chat History - ace-run (research.6x.linker.w0--plan)

- **TIMESTAMP:** 2026-11-30 12:29:46 EST
- **MODEL:** claude/opus
- **AGENT:** research.6x.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202611/cabinet_minus_zero_dash_ladder.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/cabinet_minus_zero_dash_ladder.md`

> # Plan: Cabinet keys: `-0` for Properties and a two-way `--` ladder that previews itself
> ## Context
> Bryan asked for four things on Obsidian property cards:
> 1. Move the Properties cabinet key from `_` to `-0`.
> 2. When Properties is open, `--` always closes it, as `-0` would.
> 3. Keep `--`'s collapse ladder (top cabinet first) and add an expansion ladder that
>    opens the lowest collapsed cabinet first.
> 4. Make it very clear, on the first `-`, exactly what `--` will do.
> Bryan asked me to lead the design and said he agrees with every requirement in the
> consolidated research report

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I would like to migrate the `_` cabinet keymap in Obsidian to `-0` and improve
the `--` keymap. Can you help me implement this?

- When the properties cabinet is expanded, the `--` keymap should always collapse it
  (just like the `-0` keymap would).
- The `--` keymap already collapses cabinets one at a time (starting from the top) as it
  should when all (non-properties) cabinets are expanded. I would now like this keymap
  to support an expansion ladder that is similar to this collapse ladder. Namely, when
  any (non-properties) cabinets are collapsed, the `--` keymap should expand them, one
  at a time, starting with the lowest (i.e. closest to the bottom) collapsed cabinet.
- We should make it very clear to the user exactly what the `--` keymap would do when
  the user presses `-` for the first time somehow (think hard about the best way to do
  this).
- Review the cabinet_minus_zero_and_dash_ladder.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.6x.linker

## Response

Still exploring: I've opened the research sidecar and the bob-plugins repo, and I'm finding the cabinet ladder research file next.

The file was renamed during consolidation: `cabinet_minus_zero_and_dash_ladder` became `202611/cabinet_dash_prefix_ladder/cabinet_dash_prefix_ladder.md`. Reading it through the audited path.

Research read. Now checking the governing decisions, glossary, and the bob-plugins code paths the research names.

Reading the cabinet view and chrome code so the plan's file split and payload shapes match what exists.

Checking how Properties is found on day–year cards, which decides whether `-` can always arm there.

Next I'm checking whether every toggle path updates `aria-expanded` synchronously. Fast `----` reliability depends on it.

Now checking which glossary strands state the old keys. Under your rule, those would need an approved memory decision.

Checking the existing drawer-front CSS so the plan's target treatment fits the current look.

Checking how Command Mode orders those two commands before I decide whether to rename `toggle-card-details`.

Checking bob-cli's own docs for the old keys, since the Bank Card strand points at `docs/bank.md` here.

I have the design. Before drafting, I'll get the epic schema from the validator.

The validator caps a plan at 5 decisions, so the nine strands go into two grouped memory decisions. Checking the strand slugs for the selectors.

I have the design and the constraints. Writing the epic plan now.

The validator treats all glossary strands as one note, so the two memory decisions overlap. Merging them into one.

Validation passed. Re-reading once for coherence before proposing.

The proposal is staged. Finishing the turn through the final declaration.

I've written the plan as a 5-phase epic and submitted it for your review. It passed validation, and nothing starts until you approve it.

The file you named (`cabinet_minus_zero_and_dash_ladder.md`) was renamed when the research was consolidated. I used the published report, `202611/cabinet_dash_prefix_ladder/cabinet_dash_prefix_ladder.md`.

**Why the ladder needs a direction.** Read literally, the expand rule undoes every collapse: close the top drawer and the next `--` reopens it. As the research recommends, `--` remembers which way it's moving (per note, this session only) and turns around only when every drawer is open or every drawer is closed. In order, `--`:
- closes Properties if it's open (it never opens it; that's `-0`);
- opens the lowest drawer when all are closed;
- closes the top drawer when all are open;
- otherwise keeps going the way the stack last moved, and that includes your own digit presses and clicks.

**How the first `-` shows what `--` will do.** One rule: while armed, every key shown on screen is the next key to press.
- **On the card:** every drawer shows its digit, and Properties shows `0`. The drawer `--` will act on gets a small `[-] open` or `[-] close` tag. A drawer about to open gets a dashed outline; one about to close gets a solid stripe on its edge. Row heights don't change, and the open/closed arrows always show the current state, never the coming one.
- **In the footer:** it starts with what will happen, e.g. `[-] open Albums`, then shows `0 Properties` followed by `1…N`, filled when open and outlined when closed, so the row reads like a level gauge. When the card is scrolled off-screen, the footer appears instantly.

**Where I departed from the research:**
- The footer shows `[-]` (the key left to press), not `--`, so the whole armed display follows the one rule above.
- On cards with nothing for `--` to do, the footer reads `[-] no other cabinets` instead of a long sentence.
- `--` re-checks the card before acting and refuses with "Cabinets changed — press - again" if things changed since the preview. It never toggles a drawer that's already where it was promised to end up, so typing `----` fast always means exactly two steps.

**Phases:**
1. The ladder logic and direction memory, tested on their own, plus two existing bugs on the same code: a listener leak in the pick, and day–year cards never showing a hover keycap.
2. The footer and card preview pieces, built but not yet switched on.
3. One switch that ships everything at once: `-` always arms, `-0` toggles Properties, `_` goes back to Vim, and the ladder with its preview. This includes tooltips, commands and tests, then deploy.
4. Docs, plus live checks in a real Obsidian window for each card type.
5. Glossary and the generated docs in bob-cli.

Each phase lands on its own without leaving a half-changed set of keys; only phase 3 changes what the keys do.

**Two choices for you when you review the plan:**
- **`_` hint:** the first bare `_` each session shows "Properties moved to -0" in the footer for about 2.5 seconds, and the cursor still moves. Default is on.
- **Glossary updates:** a rewrite of the nine glossary entries that will describe the old keys, on by default. It only runs if you approve it. The validator treats all glossary entries as one memory note, so this had to be a single decision rather than one per entry.
