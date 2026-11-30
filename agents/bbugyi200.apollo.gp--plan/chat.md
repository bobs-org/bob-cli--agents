# Chat History - ace-run (gp--plan)

- **TIMESTAMP:** 2026-11-30 12:04:25 EST
- **MODEL:** claude/opus
- **AGENT:** gp--plan

**Plan:** /home/bryan/.sase/plans/202611/dot_to_star_work_log_alias.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/dot_to_star_work_log_alias.md`

> # Expand `.` to `*` at the start of a Work Log bullet
> ## Goal
> Bob vault task `^dot-to-star-bulk-work` ("Expand `.` to `*` for bulk work logs!", in
> `bob.md`) asks for a new capture alias. Its screenshot shows Bob Mac Capture with the
> draft
> ```text
> x=read2=!
> - .
> ```
> The preview logs a literal `.` Work Log entry. Typing `*` takes Shift, so the user wants

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Can you help me add a new behavior for the `.` capture alias? Namely, when used
at the start of a work log bullet (supported with the `x` and `x=` capture syntaxes),
then we should expand `.` to `*`. See the ^dot-to-star-bulk-work task in the
~/bob/bob.md file for context.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm reading the capture-alias rewrite code and glossary to map how `.` currently behaves on `x`/`x=` work-log bullets.

Still mapping the grammar: checking how the editor parser lexes `x`/`x=` child bullets and star heads, so the new alias can be proved from bob's own grammar.

I'm probing the installed `bob` to see how the editor parser treats `- .` vs `- *` under `x`, `x=`, and chain closes.

Found the draft-level editor parser (`parse_for_editor`). Checking how the drawer-marker rule probes it, since the new rule should mirror that pattern.

Now checking the Bob Mac Capture side: how it decides which aliases "hold" edits and Return, and how it maps alias ids to tip lessons.

Bob-side picture is clear. Now reading Mac Capture's AGENTS.md and the docs memory note so the plan's validation and doc steps are right.

The glossary `capture-alias` strand will go stale with this change, so I'm checking the memory-write routing before putting that edit in the plan.

Nearly done exploring. Checking the Mac typing-tips doc for an untipped-alias list and the existing bob rewrite test layout, then I'll write the plan.

I have everything I need. Writing the tale plan now.

Fixing two sloppy test-list entries before validating.

Fixing the frontmatter: adding `title`/`goal` and turning the memory decision into a proper memory toggle.

Validation passes with one coverage warning about how the body names the strand file. Trying to clear it.

Validation is clean (0 warnings). Submitting the plan.

I've written a single-agent plan (tale, sized medium) for the `.` → `*` Work Log alias, validated it with no warnings, and submitted it. It now waits for your approval in the plan gate; I haven't changed any source files.

**What the plan does**

- **Where it fires:** when the caret ends a `.` that is the first token of a top-level Work Log bullet under `x` or `x=`, `bob capture-rewrite --cursor` turns it into `*`. That makes it a star bullet, which logs the entry to every worked task that has no entry of its own. So `x=read2=!` followed by `- .` becomes `- *`.
- **How bob decides:** it swaps the `.` for `*` and runs the existing editor parser on the result. The alias fires only if that parser reads the `*` as a star bullet. This covers plain `x`, numbered or sized closes, `x` inside a chain line, and both `x=` forms.
- **Where it stays literal:**
  - two-space detail bullets
  - a `.` glued to text, like `- .gitignore`
  - checkbox bullets
  - link-form closes like `@r:id=x`
  - ordinary task, project-note, notebook and record bullets (a project note's `- .` still opens the Move picker)
  - drafts where a `*` at that spot would be an error
- **Same rules as the other aliases:** it only happens while typing. `bob capture`, `capture-parse`, paste and templates keep the literal `.`. The alias gets a new id, `work_log_star`, but no "Next time" tip, because a star bullet opens no list or picker to show one in.
- **Scope:** code and tests in `rewrite.rs` and `alias_tip.rs`, the `capture-rewrite` help, `docs/capture.md`, and the regenerated reference docs. In bob-mac-capture it touches only docs: the `.` row in `docs/keyboard.md` and one sentence in `docs/capture-panel.md`.

**Decision I made for you:** Mac Capture will not hold later keystrokes until bob answers for this alias, the way it does for `x`/`s` and the `.` inside `x=`. The hold buffers every key, so a fast `..` would come out as `- *.` instead of one literal `.`. bob answers in about 5 ms, and if a key does get there first, the `.` just stays visibly literal. This also means the Mac app needs no Swift change; the current app already applies bob's edit.

**Decision for you at approval:** whether to update the glossary note on capture aliases (default yes). Its claim that an alias fires "only where that sigil would act at the caret by opening its picker or filling a close slot" stops being true, because a star bullet does neither.

**Left out:** `;` → `*` in the same spot, and a `*` on the `x` line itself (`x . text`), since star bullets only exist as child bullets.
