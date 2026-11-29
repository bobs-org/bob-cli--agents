# Chat History - ace-run (1i4--plan)

- **TIMESTAMP:** 2026-11-29 14:28:05 EST
- **MODEL:** claude/opus
- **AGENT:** 1i4--plan

**Plan:** /home/bryan/.sase/plans/202611/ref_task_highlights_cue.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/ref_task_highlights_cue.md`

> # Inline `⌘↵ Highlights` cue for ref tasks
> ## Goal
> In the editor, when ⌘↵ will open a reference in Highlights, show a quiet end-of-line
> capsule on the cursor line. It should belong to the same family as the existing
> `⌘↵ Gmail` and `⌘↵ Run` cues. The main case is the Pomodoro Task Link line to a ref
> reading task, for example `- [[job#^ref-261123-bryan-bugyi-derrick-blakely]]`. Today ⌘↵
> already opens that PDF in Highlights, but the line shows no cue. The Gmail Task Link
> line just below it shows `⌘↵ Gmail`. The only signal is the `Highlights ⌘↵` chip in the
> status bar, out of the eye's path.
> Success means the cue is:

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli Can you help me start showing a nice `<cmd+enter>` hint on task link lines for
ref tasks just like we already do for gmail tasks? See the
~/tmp/screencasts/20261129_141537.mp4 screencast for context. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Gmail task link lines show a `⌘↩ Gmail` chip when the cursor is on them. Now I'm checking the frames where the cursor sits on the ref task line.

Confirmed: the ref task line shows no chip, yet ⌘↩ opens the PDF. Next I'm finding where the Gmail chip and the ⌘↩ handler live; the plugin code is in the linked `bob-plugins` repo.

I've read how the Gmail chip works. Now I'm reading the ref-PDF ⌘↩ handler to see what it can open.

The `⌘↵ Run` and `⌘↵ Gmail` capsules use the same muted styling. I'm checking the Highlights status-chip styling and the docs sync rules next, then I'll write the plan.

The new hint has to agree with the existing ⌘↵ handler on every line, so I'm checking `docs/ref.md`, how the Gmail chip yields to the run chip, and how the plugins load.

The plan will need a new source fragment, since `677d-highlights-hints.js` is at 974 of its 1000-line cap. I'm checking how fragments are registered and how the existing hint tests load the plugin.

I found a Chromium preview script in bob-plugins that could screenshot the new capsule. Checking how it works, then writing the plan.

I have what I need. Next I'm writing the plan: a single-agent tale covering the new inline `⌘↵ Highlights` cue in bob-navigation-hotkeys, the Gmail cue yielding to it, tests, and docs.

Validation passes. Submitting the plan now.

I've proposed a plan to add a `⌘↵ Highlights` hint at the end of ref task link lines, and it's now waiting for your approval. No plugin files have been changed yet.

**What the screencast showed.** On the Gmail task link line, a muted `⌘↵ Gmail` capsule sits right after the link. On the ref task link line just above it, nothing shows inline, even though ⌘↵ already opens the PDF in Highlights. The only sign is a `Highlights ⌘↵` chip down in the status bar.

**What I designed:**
- **Same look as the existing hints.** The new hint uses the same quiet grey capsule, the same position on the line, and the same wording pattern as `⌘↵ Gmail` and `⌘↵ Run`: the key, then the app it opens. A ref task link reads `⌘↵ Highlights`. A line that opens to a specific page reads `⌘↵ Highlights · p. 12`. Hovering it names the reference, e.g. *Cmd+Enter opens "…" in Highlights — resumes where you left off*.
- **Colour.** The hint stays grey, with no yellow and no icon. The yellow-orange stripe that already marks the line carries the Highlights colour.
- **Motion.** It appears after the same short pause the status-bar chip already uses, with a gentle 120 ms fade. There's no fade if your Mac is set to reduce motion.
- **Only where ⌘↵ will open the PDF.** The hint uses the same lookup as ⌘↵ itself, so it can't disagree with the key. It hides when the PDF is missing or not yet synced, the highlight was removed, you're in Reading view, you're not on a Mac, or **Toggle Highlights hints** is off.
- **It never lingers.** It disappears the instant the cursor leaves the line.
- **Quick `j` then `k` handled.** The plan calls out a trap: moving off the line and straight back, like in your screencast, would otherwise leave the hint gone for good. The fix is required and has its own test.
- **Only one ⌘↵ hint per line.** They follow the order the key tries things: a run chip first, then Highlights, then Gmail. The Gmail hint will step aside on any line where ⌘↵ would go to Highlights instead. No line does both today, but this keeps the rule from breaking later.

The plan also covers 18 behaviour cases, each with a unit test. It includes side-by-side screenshots of all three hints in light and dark mode, doc updates in both repos, and deploying with `bob plugins sync`.

**One decision for you at approval (`scope`).** By default, the hint shows on every line where ⌘↵ opens Highlights. That includes 🔖 bookmark lines and highlight blocks inside ref notes, not just ref tasks and their task links. The narrower option limits it to ref tasks and links to them.

The final check has to be yours on the Mac. The hint is hidden off macOS, so it can't be seen on athena.
