# Chat History - ace-run (research.7d.gem)

- **TIMESTAMP:** 2026-12-20 10:23:15 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.7d.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261220_100516.md`

## Prompt

%id(gem, clan=research.7d)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.7d.cdx`, `research.7d.cld`, `research.7d.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^fix-sase-bob task in the ~/bob/sase_bob.md file.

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

Independent research for `^fix-sase-bob` (`~/bob/sase_bob.md`) is complete, written to [sase_bob_full_task_mirror__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_14/sase/repos/research/202612/sase_bob_full_task_mirror__gem.md), and registered as durable snapshot `file:explicit:940fb296d59b220be6275323` (`research:202612/sase_bob_full_task_mirror__gem.md`).

### Key Takeaways

- **Verdict:** Endorse the goal, refine the literal "full mirror" wording to an **Intent-Complete, Boundary-Safe Mirror**, and enforce a **fail-closed zero-silent-drop invariant** so authored embeds/clips never silently turn into `- ·` (as `sase-21q`'s 948 KiB `.mp4` did).
- **Parity audit (22 gaps across 4 repos, backed by an aggregate vault census of 656 open tasks and 2,548 tech tasks):**
  - *Media & files:* `.mp4`/video embeds (74 in tech notes), `[[file/clip-*.md]]` clipboard snippets (10), audio, PDFs, and note embeds are silently dropped; `sase-core`'s `classify_magic` misclassifies ISOBMFF `heic`/`heif`/`avif` images and `m4a` audio as `video/mp4`; `.svg` fails Pillow probing; `sase-bob` strips image embeds from titles/requirements without inserting labels and defaults unknown stored MIME types to `image/png`; `bob-cli`'s 16 MiB base64 JSON cap sits below SASE's 25 MiB public / 50 MiB git caps.
  - *Anatomy & links:* Drawers (`**The Goal**`, `**Notes**`, etc., 62 occurrences), checklists inside notes/drawers, non-SASE fenced code blocks, continuations, requirement-attached notes (24 tasks — currently detached to the bottom), nested requirement depth/path, `created_at` birth stamps, managed link lines (806 tasks — 31.6%), external `https://` URLs (121 tasks), inline wikilink display text / sibling bead links (732 tasks), and authored task-line metadata (`[type::]`, `[priority::]`, `[due::]`, domain tags) are dropped, flattened, or truncated (12-req / 240-char / 160-char caps).
- **Explicit requirement adjustments called out in the report:**
  1. Keep personal GTD churn (managed logs, decay/freshness fields, refusal rows, operational tags), Gmail wires, and `private_sources` content out of public beads.
  2. Scope `^fix-sase-bob` to creation/claim/redo snapshot parity; keep continuous post-claim edit syncing in `^better-bob` (building a clean canonical projection it can diff later).
  3. Enforce fail-closed handling on missing/unsupported local embeds instead of silent `- ·` fallback.
  4. On `public_ok` public bead stores, publish verified images, videos, and scan-`Clean` `file/clip-*.md` clips ≤ 25 MiB as 🌐 public, while falling back to 🔒 private in `attachments-private` for over-cap (25–50 MiB) or opaque (`pdf`/`audio`) media; keep agent `claim` 100% 🔒 private with the `bob-cli-117.1` publish-gate reminder generalized to all attachments.
  5. Replace blanket `_STRIPPED` / `harvest.leaks_links` with surgical link/URL sanitization and sibling `bead:<id>` rewriting + derived SASE `related` bead links.
- **Recommended 2-wave, 5-phase plan (`bob-cli-117.1`-conflict-free):**
  - **Wave 1 (no overlap with `bob-cli-117.1.2`):** Phase 1 in `sase-core` (fix ISOBMFF/MP3/AVI magic + add `task_attachment_import_audience_decision`) and Phase 2 in `bob-cli` (`requests` `schema_version: 3` with ordered `snapshot.blocks`, `relations`, `metadata`, unified `attachments[]`, and `--attachment-index` / `--attachment-out`).
  - **Wave 2 (after `bob-cli-117.1` closes):** Phase 3 in `sase` (generalize `task_import.py` on top of `bob-cli-117.1.1`), Phase 4 in `sase-bob` (block-tree projection, surgical link policy, unified host/agent uploaders, generalized publish-gate reminder), and Phase 5 E2E parity & privacy proofs.
