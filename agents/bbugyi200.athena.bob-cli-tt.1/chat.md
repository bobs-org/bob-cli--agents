# Chat History - ace-run (bob-cli-tt.1)

- **TIMESTAMP:** 2026-12-03 12:45:53 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** bob-cli-tt.1

## Prompt

#gh:gh_bobs-org__bob-cli
%id(bob-cli-tt.1, bead=bob-cli-tt.1)
%clan(bob-cli-tt, tribe=epic, summary_script=sase_clan_summary_epic)
%model:@medium
%auto
Can you complete the work for bead bob-cli-tt.1? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-tt.1` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-tt.1` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-tt.1 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-tt.1 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-tt.1 --note "<what you verified>"`. Honor the epic's DECISIONS shown by
`sase bead read`; they are final, and only memory notes they authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-tt.1`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-tt.1 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

Done — phase `bob-cli-tt.1` closed.

**What landed (uncommitted in workspace):**
- New shared engine: [callouts.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/highlights_ref/callouts.rs), [callouts.lua](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/highlights_ref/callouts.lua), [callouts.tex](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/highlights_ref/callouts.tex) — GitHub `alert_semantics` (important Purple, caution Red), default titles with `TL;DR`/`FAQ`, fold/`|meta` ignored.
- Wiring in [create.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/highlights_ref/create.rs): `RenderFilters.callouts`, first `--lua-filter`, header-includes appended, `freeze_markdown_source` projects while `source.md` keeps original bytes, Output help +1 sentence.
- Catalog in [attach.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/ref_library/attach.rs): same projection for `markdown`/`plain_note`/`attached`.
- Packages in [render_tex.rs](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/src/native/highlights_ref/render_tex.rs): `footnotehyper.sty` declared, `framed` noted, callouts header in gate test.
- Docs in [highlights-create.md](/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/docs/highlights-create.md): new `## Callouts` (syntax, kinds table, print behavior, content, limitations), Prerequisites mentions `framed`+`footnotehyper`.

**Verified:**
- `cargo test callouts --lib`: 20 passed.
- `callout_full_render`: passes — 6-page gallery, no `[!]` leak, long box spans pages, footnote at foot, code/table/image inside boxes present.
- `native::highlights_ref`: 1287 passed; `ref_library::attach`: 12 passed.
- Gallery PNG review (pages 1–6): full-width 2.5pt rule + tint, title row icon/gap/sans-bold, nested/banner/subhead/code/table correct, fragments repeat rule+tint.
- Mac best-effort over `ssh mac`: pandoc 3.11 filter ok, xelatex render ok, `framed`/`footnotehyper`/`needspace`/`tikz` present.
- `just docs-gen` + `just docs-check`: passed.

**Follow-up recorded:** `just all` lint fails on clean tree in unrelated `pomodoro_close.rs`/`clip_placement.rs` (`collapsible-if`) — noted on the bead, does not block close.

Declaration submitted: commit of the callouts work with `bead_action: close` for `bob-cli-tt.1`.
