# Chat History - ace-run (research.9v.gem)

- **TIMESTAMP:** 2026-12-20 10:21:11 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9v.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261220_100600.md`

## Prompt

%id(gem, clan=research.9v)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.9v.cdx`, `research.9v.cld`, `research.9v.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^ez-event-task-note-edits task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__gem` suffix, i.e. `<stem>__gem.md` (double underscore before the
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

Research for `^ez-event-task-note-edits` (and superseded `^edit-acked-events`) is complete, written, and registered as a durable SASE artifact.

### Report & Artifact

- **Research report:** [gcal_easy_event_note_edits__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_13/sase/repos/research/202612/gcal_easy_event_note_edits__gem.md) (`research:202612/gcal_easy_event_note_edits__gem.md`)
- **Artifact ID / Ref:** `explicit:737f881b444cbb519b87444f` (`file:explicit:737f881b444cbb519b87444f`)
- **Stored snapshot path:** [gcal_easy_event_note_edits__gem-8091ebe6f60b.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261220100604/gcal_easy_event_note_edits__gem-8091ebe6f60b.md)

### Key Highlights

- **Root causes uncovered from live vault & code:**
  - **2026-11-30 clip (`^ez-event-task-note-edits`):** Zero-arg `bob gcal note --edit` errors out (`missing_event`), static `bob gcal note --list` forces a second `gog` round-trip to edit what is already on screen, and orphan cleanup requires copy-pasting 26-char event IDs.
  - **2026-12-20 morning trapdoor (`^edit-acked-events`):** Three notes saved during `bob gcal ack` (`love`, `love`, `kelly`) missed `@` and silently landed as prose bullets instead of `@route` because `note/write.rs` has no bare-route guard, `save_session_note` drops `note.warnings` and discards `apply_if_possible`'s sync result, `ack.rs` prints no post-save effective summary and has no back/undo key, and saving immediately ejected all three from the `ack` queue.
  - **Pre-existing landmines found:** `lookup_orphans` ignores `NoteBook::iter()` (with a `seen.contains` bug dropping re-edited/re-created notes) and runs up to 25 sequential HTTP calls oldest-first; `fetch_candidates` fetches calendars serially with no spinner; `bob gcal note -a` mislabels unnoted rows in human mode; `$EDITOR`'s scissors block omits scope, sibling-scope text, Google description summary, and valid `@routes`.
- **Critique & recommendation:** Build a **zero-dependency Interactive Event Notes Workbench inside `bob gcal note`** (reusing `ack.rs`'s Linux/macOS-verified `libc::termios` stack extracted to `src/native/gcal/tty.rs`, plus RAII `ScreenGuard`, wide split / narrow stacked ANSI layout, live-highlighted lossless inline `n` bar with `@route` Tab completion & live time rail/row preview, 1-key `s` scope toggle, `c`/`C` orphan clearing, `a` ack, `u` session undo, and enriched `$EDITOR` scissors) paired with **surgical safety & feedback fixes in `bob gcal ack`** (`bare_route` `[Y/n/e]` guard, real effective/sync feedback, `b` back-step, empty-queue hint to `bob gcal note`). Reject bolting acked events into `ack`'s linear queue, `fzf` shell-outs, and `ratatui`/`crossterm` bloat; keep v1 `bob-cli`-only with zero journal or Mac Capture JSON breaks.
- **Open decisions for Bryan (non-blocking):**
  1. Make bare `bob gcal note` on a TTY launch the workbench (symmetric with `bob gcal ack`, using `-l` for static stdout — recommended), or keep bare `bob gcal note` static and enter the workbench only on `-e`/`-c`/`-A`?
  2. Have `Enter` in bare `bob gcal note` open the live inline bar (`n`, falling through to `$EDITOR` for multi-line prose, while `-e` always opens `$EDITOR` on `Enter`), or always open `$VISUAL`?
  3. Queue v2 follow-ups beside `bob-cli-l4` for Mac Capture orphan clearing and an Obsidian Ledger Tools Event Task note action?
