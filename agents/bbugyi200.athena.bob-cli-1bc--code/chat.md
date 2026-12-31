# Chat History - ace-run (bob-cli-1bc--code)

- **TIMESTAMP:** 2026-12-30 23:09:49 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-1bc--code

## Prompt

%queue(capacity=20)
%model:@medium
#gh:gh_bobs-org__bob-cli
@plan:202612/task_headline_on_top.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- room_below_last_tasks = yes (planner default: yes). Implement the "room_below_last_tasks = yes" branch; ignore "room_below_last_tasks = no". Context: "Should a task near the end of a note also reach the top, with blank space below it?".
- record_landing_rule = yes 🧠. Memory edits are authorized for decisions:task-jumps-put-the-headline-on-top only. Context: "Record \"a jump to a task puts its headline on top\" as a project decision?".
No other memory note may be edited.
Implement only the branches selected above.
%macros_enabled:true


## Response

The baseline walk profile is running in the background against a private vault copy and an unmodified clone. Meanwhile I'm reading the rest of the jump call sites before writing the helper.

The implementation is in place, and the baseline run finished with a 503 ms median and an 841 ms worst case. Next I'm building, running the affected tests, and writing the new unit tests.

The landing decision is recorded, and the after-change walk profile is running by itself so other work doesn't skew its timings. While it runs I'm checking upstream and reviewing the diff.

The fixture failure is already filed as `bob-cli-18x`, so I'll add this sighting there. The docs page still needs about 30 more words cut.

Lint passes now. The remaining failure is bob-cli's generated decisions page, which needs regenerating because I added a decision.

Landed and deployed. Last steps: record the return, close the bead, and delete my private vault copy.

Jumping to a task in Obsidian now puts its headline at the top of the note, fully visible, like Vim's `zt`. It's committed to bob-plugins (`ed9e373b`) and synced to your vault; **reload Obsidian to pick it up**.

- **What it covers:** `<Enter>` or a click on a task link, Control-F search, the bracket walks, `Ctrl+Shift+J/K`, task moves and splits. Gmail, Keep and bank flag tasks open the same way.
- **What stays the same:** Pomodoros, bank rows, headings and other lines scroll as before, and so do `<C-o>` and `<C-i>`.
- **Tasks near the end of a note:** these reach the top too. Bob adds blank space below the note when a jump needs it, and removes it when the tab shows another note.
- **Your scrolling wins:** for one second after a jump, Bob puts the headline back if cards above it redraw. Any key, click, touch or scroll in the note stops that.
- **Reading view:** Obsidian still places the task there, so one near the end of a note can stop short of the top.

**Checks**
- **Real Obsidian:** all 19 checks passed. Headlines sat about 5 px below the top of the pane, both on landing and two seconds later.
- **Unit tests:** one of 15,790 fails, and it fails without this change too. It is already filed as `bob-cli-18x`, so I added this sighting there.
- **Walk speed:** unchanged. The median is 503 ms before and after, 3 ms over your half-second target; the worst case went from 841 to 820 ms.

**Docs:** `docs/bob-navigation-hotkeys.md` was at its word limit, so the full explanation is in `docs/goto-task-uri.md`. I also trimmed a few unrelated sentences on the first page to make room for a short pointer.

I recorded the landing rule as a project decision in bob-cli; it gets committed when this turn ends. Bead `bob-cli-1bc` is closed.
