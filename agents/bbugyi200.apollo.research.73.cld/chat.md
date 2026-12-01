# Chat History - ace-run (research.73.cld)

- **TIMESTAMP:** 2026-12-01 13:50:14 EST
- **MODEL:** claude/opus
- **AGENT:** research.73.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_133127.md`

## Prompt

%id(cld, clan=research.73)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.73.cdx`, `research.73.grk`, `research.73.mus`, `research.73.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to have the capture panel's task type completion (triggered by typing `#`,
for example) start expanding (i.e. selecting the corresponding task type) after the
minimal number of characters have been typed to uniquely identify a particular
configured task type.

- See the ^type-cmpl-in-one-key task in the ~/bob/bob.md file for context.
- We should do something very similar for the `=` and `x=` capture syntaxes, both of
  which trigger task type completion (these should not insert a space after the task
  type name on expansion).
- This might require that we start disallowing custom pomodoro names, which are a
  historical artifact anyway (i.e. an old architecture choice that I was too afraid to
  fully migrate away from at the time, but I'm ready now).

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__cld` suffix, i.e. `<stem>__cld.md` (double underscore before the
suffix). Create the report without overwrite: if the exact file already exists, pick a
different stem instead of replacing it.


After the write succeeds, register the report as a durable snapshot:

sase artifact create -p "<absolute-report-path>" -l "research:<repo-relative-report-path>"

Use the report's actual absolute path under the opened research checkout and its path relative to the research repo root
(for example
`research:202609/topic__a.md`),
including any subdirectory the steps above put it in. Do not derive the label from
the current month, the clock, or a guessed name.
Do not pass `--move`; the source stays in the research repo for later reorganization. If
registration itself fails, report that failure — do not report the research task as
fully complete.

## Response

Reading the governing decisions and the capture completion code next.

Next I'm mapping the bob-side completion contexts, then the Mac app's acceptance code.

Probing the full candidate shape for `=`/`x=` rows (create rows are what custom names hang on).

Key data point: zero non-type Pomodoro names since Oct 20 (all 670 named sessions in Nov/Dec use the 7 configured types). Now reading the type docs for labels/containers/strict mode.

Now opening the Mac app repo to see how completions are accepted and how existing Backspace-reversal precedents (type leads, req markers) are implemented.

Tracing how the Mac app triggers the rewrite lane per keystroke and its hold/backspace precedents.

Mac side is clear (it has an "arm" pattern for overtype/peel/restore). Now the bob-side task_type and Pomodoro-name completion code.

Checking how commit-time `=`/`x=` resolution handles a bare prefix today (dry-run only, no writes).

Inventorying other surfaces that can author custom Pomodoro names (Obsidian plugins), to size the "retire custom names" migration.

Checking the research repo for prior (unrelated, earlier) reports on type leads / Pomodoro names that I can cite — filenames only for anything from this swarm.

Evidence gathering is done. Loading the Mermaid conventions skill before drafting the report's state diagram.

Figure renders cleanly (656×958 px, 93% fit). Now writing the report.

Report written and registered. Submitting the final declaration.

I've written the report and registered it as an artifact. My recommendation: build this, but have bob decide when a typed prefix is unique and have the Mac panel only apply bob's answer. For `#` that needs no other change. For `=` and `x=`, it means no longer allowing new custom Pomodoro names.

- **Report:** `202612/one_key_type_completion__cld.md` in the research repo
- **Artifact:** `research:202612/one_key_type_completion__cld.md` (`explicit:6d75732801c5b8aaeecdb736`)

**What I found**
- **Your types:** all seven (BUILD, CHORE, FIX, MEET, PLAN, READ, WRITE) start with different letters, so one key always picks the type.
- **Custom names are already unused:** none of the 670 named sessions since Oct 20 used a name outside your types. The last ones (MEMORY, BUGS, PUBLIC) were on Oct 19.
- **`#` is ready now:** the `#type` marker already refuses names that aren't configured types.
- **`=` and `x=` are not:** today `=f` offers both "start FIX" and "create a Pomodoro named F". While that second option exists, bob can't honestly treat `f` as unique.
- **Guessing in the Mac app would go wrong:** `#o` currently returns exactly one usable row, CHORE (because "o" appears inside CHORE). A "one row, so accept it" rule would turn `#o` into `#chore`.

**Recommended approach**
1. **bob:** `bob capture-complete` gains a new `auto_accept` field. It says which row to apply, what Backspace should restore, and which further letters to absorb. Each row also gets an `accelerator` (its shortest unique prefix) so the menu can highlight it. There's a config switch to turn it off.
2. **Mac app:** a new editor state applies bob's answer, only when you type a character (never on paste, delete or undo):
   - Letters you keep typing from the rest of the name are swallowed.
   - Backspace reverts and reopens the menu.
   - Tab types the lead.
   - ⌘Z gives back what you typed.
3. **Custom names:** new Pomodoro names must be made of configured types; any other name is refused with a hint to add it under `types:`. Old notes, Stats and rename tools are untouched, and nothing changes if `types:` isn't configured. This is a behaviour break, so its commit needs a `!`.
4. **Then:** turn on auto-accept for `=` and `x=` (no trailing space), and limit the "new" rows in the Obsidian pickers the same way.

**Changes to your requirements**
- **What "unique" means:** the letters you typed must start exactly one configured type's name and must not be the whole name. Hidden types and the reserved clock tags (`#off`, `#on`, …) count as competitors.
- **What Backspace restores:** the longest prefix that is still ambiguous. Today that is always `#`, `=` or `x=`, matching your example.
- **Typing past the expansion:** if you keep typing the name (`#fix`), those letters are swallowed instead of producing `#fix ix`.
- **Leads:** auto-accept types the marker only (`#fix `), and Tab adds the lead, so `#f⇥` still gives exactly `#fix Fix`. The alternative (auto-insert the lead too) is about a third of a key cheaper on FIX and worse on every other type.
- **Space after `#`:** always added, even at the end of a line. Today accepting at the end inserts no space, so the next letter would stick to the marker.
- **Return during the transition:** a Return within 350 ms of the expansion acts like Tab. This stops the old `=f⏎⏎` habit sending a stray Return to whatever app is in front after the panel closes. That leak is plausible but I didn't measure it.
- **Bare `=`:** it has no menu today. For Backspace from `=fix` to show the choices again, bob would need to open the menu on a bare `=` with nothing selected.

**Decisions for you**
- Marker-only auto-accept with Tab for the lead, or auto-insert the lead as well?
- Keep the 350 ms Return window?
- Stop allowing LATER, MISC and NEW FEATURES in new names? If MISC stays, `m` no longer picks MEET.
- Should a bare `=` open the menu?
- Include `@route:id#f` link names now, or later?
- Allow any escape hatch for one-off custom names? I recommend none: add the type to `types:` instead.

The task's work log shows an athena agent started on this at 13:23, so check for work in progress before planning.
