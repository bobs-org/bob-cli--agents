# Chat History - ace-run (research.7f.cld)

- **TIMESTAMP:** 2026-12-03 10:01:19 EST
- **MODEL:** claude/opus
- **AGENT:** research.7f.cld
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261203_094003.md`

## Prompt

%id(cld, clan=research.7f)
%m:claude/opus@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher cld in a 5-researcher swarm.
The other researchers, `research.7f.cdx`, `research.7f.grk`, `research.7f.mus`, `research.7f.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md` and `__mus.md` and `__gem.md`. Your report will end in `__cld.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to make album notes render into excellent ref notes (with visually
appealing PDFs).

- See the ^fix-ref-album-notes task in the ~/bob/bob.md file for context.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Reading the vault's album note and the current `bob ref create` output now, then I'll trace the render pipeline in bob-cli.

Reading the relevant glossary terms (Album Note, Record Note, Reference Note) and decisions before diving into the snapshot renderer.

Album notes classify as `Ordinary` today — no album awareness in the snapshot engine. Now checking the LaTeX/Lua print profile for why the callout box won't break across pages.

Now reading the records/albums docs to understand the album schema and the JSON reports that could feed a structured renderer.

Mapping how PDF highlights flow back into the ref note (annotation sections), since per-record sections in the PDF would make that loop work well.

Reading three relevant prior research reports (the blog-in-records workflow, the zettel album guide, and the original note-snapshot PDF design) through the audited artifact reader.

Quantifying the scope of the callout-clipping bug and checking whether I can run a real render spike here (xelatex + bob with a throwaway vault).

Status: I've confirmed the root causes. Next I'm checking which album/record report APIs a structured renderer could reuse, then I'll build a real render spike.

Setting up a throwaway vault so I can render a real spike PDF through bob's own print profile without touching ~/bob.

Workdir retained. Now reading the Lua filter so my spike can reuse its masthead/chip/callout vocabulary rather than inventing new styling.

Spike design is forming. Checking how return-link pills treat TOC lists (so a Contents block won't sprout 35 pill rows) and whether a breakable left-rule environment is already loaded.

Now the album print macros (an addition to the note profile) and the build script.

Big improvement already. Two spike artifacts to fix: emoji in raw-TeX strings bypass bob's glyph fallback (tofu bars in the contents/tally), and the body subheading label. Checking later pages first.

Spike renders cleanly (escapes fixed, emoji covered, Draft prose reads well). One ordering tweak for the separator, then the 107-record `eat` stress test.

Spike-harness gap (the zettel preamble lacked pandoc's highlight macros because it had no code). Pulling those macros from a throwaway pandoc run.

`framed.sty` is already a doctor-checked dependency (`render_tex.rs:129`), so a breakable callout fix costs no new package. Adding it to the spike harness.

Verifying the "every record appears" invariant on the spike PDFs via text extraction, plus outline and font checks (no Type 3 fonts).

All 107 `eat` titles are present (the three flagged ones are a `mutool` punctuation-extraction quirk: "BUnos", "Sushi Nichi Wonder"). Rendering final comparison pages for the report.

Mixed full entries and compact rows read well together. Timing the largest render and checking the live zettel count before writing up.

Renders take 5.5 s (zettel) and 7.6 s (107-record eat) with two xelatex passes. Building the report's figures now.

The before/after figure tells the story. Gathering exact code citations for the report.

Checking whether a later-day `-f overwrite` can replace the existing 0-highlight snapshot in place (affects the "re-generate" requirement).

Last verification: font embedding in the spike PDF (the established gate is "no Type 3 fonts in body text").

All fonts are CID (Type0), zero Type 3 — the spike passes the established text-layer gate. Writing the report now.

Report written and registered. Cleaning up the retained bob scratch workdir, then submitting the final declaration.

The report is written to `202612/album_notes_as_ref_pdfs__cld.md` in the research repo and registered as `research:202612/album_notes_as_ref_pdfs__cld.md`. To test the design I built a working prototype and rendered real PDFs through bob's own print profile, fonts and Lua filter. I used a throwaway copy of the vault, so nothing was written to `~/bob`.

**Today's album PDF is broken.** `sase_blog_zettel_261203.pdf` is missing 22 of the 35 record titles. There are three general bugs and one missing feature:
1. **The `[!records]` box can't break across pages.** Callouts and embeds are printed as one unbreakable block (`note.tex:124,128`), so anything taller than a page gets cut off. This also hits long catalogs in area and project snapshots. bob only printed a width warning (`Overfull \vbox … while \output is active`), so nothing flagged the lost content.
2. **Backslash escapes leak.** The snapshot parser doesn't understand Markdown backslash escapes, so `\<` gets escaped a second time and shows up as `Turn \< Session` (`obsidian.rs:1746`, `serialize.rs:952`).
3. **Album notes are treated as ordinary notes.** The PDF is labelled `NOTE`, and page 1 is just one how-to sentence.
4. **No record content.** None of the records' Notes or Draft text is printed, only the index.

**My recommendation is to build an "album edition".** `bob ref create <album>` would detect albums automatically and print every record in one booklet:
- **Top of the document:** album heading with summary and counts, then a two-column contents list with page numbers.
- **Groups:** one divider per group (sections for the zettels).
- **Each record:**
  - choice fields as small chips;
  - the claim as a lead paragraph;
  - the authored Notes and Draft text;
  - links between records jump within the PDF;
  - PDF bookmarks per group and per record.
- **Records with only fields** collapse to one-line rows.

It needs no new flags, keeps the current xelatex engine, and reuses bob's existing album and record code.

| Album | Records | Pages | Titles missing | Render time |
|---|---|---|---|---|
| `sase_blog_zettel` | 35 | 11 | 0 | 5.5 s |
| `eat` | 107 | 14 | 0 | 7.6 s |
| `tv` | 23 | 2 | 0 | not measured |

All fonts embed cleanly, which is what keeps Highlights quotes accurate. A fix to the box alone gets back all 35 titles in 4 pages, but you still get only the index, with the escape bug — needed, but not enough. The report includes before/after images.

**Requirement changes I'm proposing:**
- **R1 – "All records" is a checked rule.** Every record appears exactly once. If the PDF comes out short, the render fails instead of shipping it.
- **R2 – The PDF prints the records.** The `[!records]` index becomes the contents list at render time. `-M` still prints the album note as written.
- **R3 – Fix the three general bugs first, for every snapshot.**
- **R4 – Single records get the same treatment.** Snapshotting one record note uses the same layout.
- **R5 – No new flags in v1.** `-S` picks groups. A per-album `print:` setting waits until an album actually needs it, such as `eat`'s 90 `## Source` blocks, which take 13 of its 30 pages.
- **R6 – Order follows the album's index grouping, not `walk_by`.** For the zettels these are the same.
- **R7 – Regenerating.** Same day: `bob ref create sase_blog_zettel -f overwrite`. A later day makes a new dated snapshot; then mark the empty 261203 reading `[-]`.

**Decisions for you:**
- **Order for `eat`:** its walk is by category but its index is by status. I recommend the index. Setting `index_group_by: category` would switch both the PDF and the Obsidian index.
- **Which fields print as paragraphs:** the rule is "a single-value text field without `suggest`". Across your 7 albums only `claim` qualifies. Is inferring that acceptable, or do you want an explicit setting?
- **Overwriting older snapshots:** should `-f overwrite` also replace an earlier-day snapshot that has 0 highlights? That would stop unread snapshots piling up, but it goes against snapshots having a fixed dated identity.

I didn't file task beads; the general bugs are the first phase of this same fix.
