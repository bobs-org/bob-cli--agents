# Chat History - ace-run (research.7f.gem)

- **TIMESTAMP:** 2026-12-03 10:15:54 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7f.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261203_094003.md`

## Prompt

%id(gem, clan=research.7f)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.7f.cdx`, `research.7f.cld`, `research.7f.grk`, `research.7f.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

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

The design research report is complete, verified against its durable SASE artifact snapshot, and declared for host commit via `sase final submit`.

- **Report:** [album_ref_notes_and_pdf_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/research/202612/album_ref_notes_and_pdf_design__gem.md) (`54,576` bytes, SHA-256 `8aa3a8847fa7cb4712f228899fdd0fbcb9c868d9f2260a9e1fff0e19ec2500bf`)
- **Artifact Ref:** `file:explicit:e1aed9a5d6c9c8c3fb313a25` (`explicit:e1aed9a5d6c9c8c3fb313a25`)
- **Label:** `research:202612/album_ref_notes_and_pdf_design__gem.md`

### Summary of Findings & Recommendation

1. **Why today's album PDF (`sase_blog_zettel_261203.pdf`) fails:** `classify_note_kind` in [classify.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/highlights_ref/note_snapshot/classify.rs#L414-L430) falls through to `NoteKind::Ordinary`, never loads the underlying record files, places the generated `[!records]` index callout inside an unbreakable `\begin{minipage}` in [note.tex](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/highlights_ref/note_snapshot/note.tex#L124-L128) (leaving page 1 ~85% blank and clipping ~20 zettels off page 2), double-escapes index text (`\'#research_swarm\'`, `Turn \< Session`), leaks `.base`/`Schema:`/`bob-bank` scaffolding, and omits `summary:` from ref-note frontmatter.
2. **Critique of the premise:** Rendering album notes into ref notes and reading PDFs is a strong fit for linear editorial passes (`sase_blog_zettel`), margin `#task` workflows in Highlights, and `-L/--listen` narration — provided the design accounts for living-album drift, one-way Highlights annotations, legacy Zorg `## Source` dumps (`eat`, `podcasts`), and the wide structural spread across all 7 live albums (252 records).
3. **Recommended architecture:** Implement first-class `NoteKind::Album` (and low-cost `NoteKind::Record`) inside `note_snapshot/` via a dedicated `album.rs` projection module backed by `albums::parse_album_declaration`, `records::RecordCatalog`, and `albums::grouping::group_records`. Keep the existing Pandoc + XeLaTeX stack with **zero new TeX packages** (`framed.sty` + `bookmark.sty`) and bundled static fonts for macOS Highlights PDFKit fidelity, while replacing `\begin{minipage}` in `BobCallout`/`BobEmbed` globally in [note.tex](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/highlights_ref/note_snapshot/note.tex#L124-L128) with breakable `framed.sty` rules.
4. **Adaptive, zero-config visual design (validated across all 7 live vault albums):**
   - Automatically promotes long non-list, non-`suggest` text fields (album max ≥ 80 chars, e.g., `claim`) into full-serif breakable `BobClaim` left-bar blocks, demotes record-internal `## Draft`/`## Notes` into subtle micro-kickers, compresses sparse bodyless albums (`tv`, `movies`) into tight inline rows, and resolves intra-album record links to internal `#rec-<stem>` anchors with automatic `↩ p. N` return pills while keeping clickable `obsidian://` record titles.
   - End-to-end prototyping compiled all 7 real albums (252 records: `sase_blog_zettel` 10p, `adventures` 9p, `subscriptions` 9p, `podcasts` 3p, `movies` 2p, `tv` 2p, `eat` 17p) in 3.6–5.6s each with **0 missing glyphs and 0 overfull boxes**.
5. **Key requirement adjustments called out in the report:**
   - Omit empty `index_group_by` groups from the PDF body and summarize them in one muted Page-1 coverage line under Contents (`No zettels yet (6): ...`).
   - Suppress single-fence legacy Zorg `## Source` sections and `record.legacy` keys by default (opt-in via `-C/--closed`).
   - Keep `ref_type: notes` and add zero new CLI flags; stamp `summary:` into ref-note frontmatter (adding `"summary"` to `COMMON_USER_FIELDS` in [mod.rs](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/src/native/highlights_ref/mod.rs#L270-L283)) so Obsidian's `Ref Card` renders the dek automatically; compute a composite `source_digest` across the album and included records; and match `-S/--section` by exact heading, emoji-stripped heading, or choice key.
   - When updating `[[sase_blog#^ref-sase-blog-zettel-261203]]` on a date after `2026-12-03`, pass `-N sase_blog_zettel_261203 -T "SASE Blog Zettel · 2026-12-03" -f overwrite` to update in place rather than minting a new dated stem.
