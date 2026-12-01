# Chat History - ace-run (research.72.gem)

- **TIMESTAMP:** 2026-12-01 11:01:11 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.72.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261201_103520.md`

## Prompt

%id(gem, clan=research.72)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.72.cdx`, `research.72.cld`, `research.72.grk`, `research.72.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to allow the `%c` capture directive to be used in many more contexts.

- It is fairly limited by what contexts it is allowed to be used in currently.
- See the ~/tmp/screenshots/20261201_083916.png screenshot for an example.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Research complete. The full design and critique are in [capture_percent_c_contexts__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/research/202612/capture_percent_c_contexts__gem.md).

### Registered Artifact
- **Label:** `research:202612/capture_percent_c_contexts__gem.md`
- **ID / Ref:** `explicit:5db96c39f1ec554d7f834566` (`file:explicit:5db96c39f1ec554d7f834566`)
- **Stored Path:** [capture_percent_c_contexts__gem-0205e3f8a1e4.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261201103525/capture_percent_c_contexts__gem-0205e3f8a1e4.md)

### Summary & Recommendation

1. **Verdict & Critique:** Expanding `%c` across capture contexts is **strongly worth doing**, because the current restriction is an accidental consequence of declaring `%c` with `DirectiveScope::Item` and hoisting it into a single item-wide `ParsedCaptureText.clip: Option<ClipRequest>` — not a sound product boundary. However, *"allow `%c` everywhere"* would be a mistake: pure control operators (`=`, `+N`, `++N`, `=/`, `=*`, `!note:id`, `@route+id!`, `@a+x > @b`, `@route:id=x`, `URL %l`), bare task-creating slots (`- [ ] %c`, first-level `@dev\n- %c`), move bullets, snooze on existing tasks, list headers, `%t` templates, and opaque `field:: value` record lines should remain refused or literal.

2. **Three Pre-Existing Bugs Discovered:**
   - **Silent clipboard loss on same-line requirements:** `@bob+gap-time [ ] Fix issue %c` reads the clipboard, saves attachments/snippets, and renders `ClipCardView`, but `render_same_line_req_block` ignores `clip_plan` and writes zero clipboard lines to disk.
   - **Notebook child `%c` leak & empty wrapper bullets:** `notebook_sub_bullets` leaves literal `%c` text in child bullets, and bodyless `@nb %c` / `@nb+id %c` emit empty `-  [created::DATE]` / `\t- ` wrappers.
   - **Dishonest completion row (visible in the screenshot):** `"%c" => None` in `capture_complete/directives.rs` skips `probe_refusal`, so Bob Mac Capture shows `%c Clip` enabled on a line the planner immediately rejects with `multi_note_marker`.

3. **Recommended Solution — Option B: Line-Owned `%c` + Bare `- %c` In-Place Splice:**
   - Promote `%c` / `%c<N>` from `DirectiveScope::Item` to `DirectiveScope::Content` (at most one per physical line; multiple clipped lines allowed per item; `GRAMMAR_REVISION` 40 → 41; `feat(capture)!` since multi-line task child `%c` now attaches where it is written instead of hoisting onto the parent task).
   - **Two-line placement rule:**
     1. *Text + `%c`* (e.g., `- [ ] Fix issue %c`, `@bob+gap-time Call Morgan %c`, `- Context %c`, `@eat/pasta\n- Sauce %c`) nests the clipboard 1 indent level beneath that line (and on new tasks with reqs, places the task's own clip above the reqs or inside `**Notes**` only when placed on a note bullet, rather than collapsing child clips onto the parent).
     2. *Bare `%c`* (`- %c`, `  - %c`, `@route+id %c`, `@route:id %c`, `@nb %c`, `@nb+id %c`, `%n %c`, `@eat/stem %c`) splices the clipboard lines in place with no empty wrapper bullet.
   - **Unified runtime & rollback:** Capture one shared `ClipSnapshot` (scanning all line clip sites for the max history count) and one `ClipReservations` table across the batch, with `Vec<ClipPlan>` for atomic attachment/snippet save and rollback.
   - **Beautiful, accurate preview in Bob Mac Capture:** Add additive `rendered_lines` (fixing `CaptureCommandSuccess.previewBlockLines` mis-ordering/duplication on multi-site clips) and `clips[]` (carrying target labels like `→ Fix issue` and deduplicated image thumbnails in `ClipCardView`), keeping legacy `clip` for backward compatibility. Wire `probe_refusal` for `%c` so disabled rows explain why in completion.

4. **Decisions to Confirm Before Implementation:**
   - Whether `@route+id` child-line bare `- %c` should splice directly into the task's `**Notes**` block (recommended) vs. requiring a wrapper bullet.
   - Whether a new task with reqs whose own headline has `%c` (`@dev Fix bug %c\n- [ ] Check logs`) should place clipboard lines under the task headline above reqs (recommended) or inside `**Notes**`.
   - Whether `%c` on a Pomodoro close line (`@bob:10a-11a %c`) should splice clipboard lines into the session log body (recommended) or remain refused.
