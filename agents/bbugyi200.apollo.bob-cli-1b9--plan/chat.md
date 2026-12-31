# Chat History - ace-run (bob-cli-1b9--plan)

- **TIMESTAMP:** 2026-12-30 20:22:38 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1b9--plan

**Plan:** /home/bryan/.sase/plans/202612/relation_picker_opens_on_typed_sigil.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/relation_picker_opens_on_typed_sigil.md`

> - **BEAD:** bob-cli-1b9
> # Open the `~` picker only when `~` is typed
> ## Problem
> In the capture panel, the Links To picker opens while Bryan types ordinary words. It
> should open only when he types `~`, or `=` where `=` stands for `~`.
> It happens whenever an edit leaves the caret touching a `~` link that is already in the
> draft:
> - **Typing in front of a link.** With `~tasks:foo` in the draft and the caret before it,
>   typing `Fix the bug ` opens the picker three times, once per space. Escape does not
>   help: the next word moves the link, so the app treats it as a new one.

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli
%id(bob-cli-1b9, bead=bob-cli-1b9)
%m:@xlarge
Can you complete the work for task bead bob-cli-1b9 by running the `sase bead read bob-cli-1b9 -r "Need the task scope"` command,
reviewing the command's output, doing the work, and then closing the bead by running the
`sase bead close bob-cli-1b9 --note "<what you verified>"` command? If SASE says your bead changed, read it
before you continue.

If the host notice says the task bead was already closed when this run started, the run is attached to the closed
bead. Only the host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you
copied the wrong ID — re-copy `bob-cli-1b9` from this prompt before concluding anything. Check whether the
earlier work landed before redoing anything. Only when the host notice said the bead was already closed and the
work is genuinely unfinished, run `sase bead open bob-cli-1b9` first; otherwise never run `sase bead open` on
your own bead, and view it with `sase bead read bob-cli-1b9 -r "<why you need this bead>"` instead.
The `sase bead close` step is then a safe no-op or the real close.
Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.


## Response

I'll read the Mac repo's rules and find the `~` code, running the independent reads in parallel.

`bob-cli-1b8` has the same title and is closed, so I'll check why. I'll also simulate typing against the real `bob` to see when it reports the relation context.

The exact-match rule works on open tasks, but my script didn't separate out closed ones, so I'll check those. I also need `fake-bob`'s relation replies to see which tests are feasible.

One existing test may depend on the ungated opening (`…@file ~ta`, around line 154–224). Checking it before finalizing the plan.

I have what I need. The sibling pickers already have this gate, so this is a small fix in one shared handler. Writing the plan.

I found why the `~` prompt keeps popping up while you type, and the plan to fix it is staged for your approval. No code has changed, and `bob-cli-1b9` stays open until the fix lands.

**Cause:** the capture panel opens the Links To picker on any edit that leaves the caret touching a `~` link already in the draft, not just when you type `~`. That happens in three cases:
- **Typing in front of a link:** the picker opens after each space. Escape doesn't help, because the next word moves the link and the app treats it as a new one.
- **Backspacing after a link:** deleting the space added after a picked task opens it again.
- **Editing inside a link:** any key does it.

I checked with the installed `bob` that it reports the link context at both edges of a link, which is correct. The bug is in the Mac app. The `:`, `^` and `((` pickers already check that you typed the trigger, but `~` never got that check.

**Fix:** the picker opens only when the edit actually typed `~`, or `=` standing in for it. `~~`, `&` and `*` share the same code and the same bug, so they get the fix too.

**What you'll notice:**
- With the caret just before a link, nothing appears.
- When you backspace onto a link or edit inside one, you get the small reopen chip, and Tab opens the picker.
- Pasting a finished link to a closed task will still open the picker, the same limit `:` and `^` have.

It's a small, single-agent change in `bob-mac-capture`; `bob-cli` itself doesn't change. The new panel tests can only run in macOS CI, so the plan requires that to pass before and after landing. It doesn't depend on your approved `bob-cli-1b7` plan, though both edit the same panel file.
