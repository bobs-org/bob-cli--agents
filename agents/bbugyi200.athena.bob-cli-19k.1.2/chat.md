# Chat History - ace-run (bob-cli-19k.1.2)

- **TIMESTAMP:** 2026-12-28 13:19:16 EST
- **MODEL:** claude/opus
- **AGENT:** bob-cli-19k.1.2

## Prompt

#gh:gh_bobs-org__bob-cli
%id(2, clan=bob-cli-19k.1, bead=bob-cli-19k.1.2)
%model:@medium
%auto
Can you complete the work for bead bob-cli-19k.1.2? The bead is already reserved for you and assigned to your agent
name: it was set to status=in_progress before you started reading this, either by the `sase bead work` launch
checkpoint or by the runtime promoting an ad-hoc wait-time claim. Do not set the status by hand. If the host
notice says the bead was already closed when this run started, the run is attached to the closed bead. Only the
host notice tells you that; if `sase bead read` shows a closed bead and no host notice said so, you copied the
wrong ID — re-copy `bob-cli-19k.1.2` from this prompt before concluding anything. Check
whether the earlier work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-19k.1.2` first. Otherwise never run
`sase bead open` on your own bead: it demotes an `in_progress` bead back to `open`. To view a bead, run
`sase bead read bob-cli-19k.1.2 -r "<why you need this bead>"`. Read its
description and design file with `sase bead read bob-cli-19k.1.2 -r "Need the phase scope and design file"`, do the work, and close only this bead with
`sase bead close bob-cli-19k.1.2 --note "<what you verified>"`. If SASE says your bead changed, read it before you
continue. Honor the epic's DECISIONS shown by `sase bead read`; they are final, and only memory notes they
authorize may be edited. Before closing, run
`sase bead epic-symbols bob-cli-19k.1.2`. If this phase still has `--epic-symbol` entries, resolve each symbol or
re-key the Justfile line to a still-open bead (the parent epic or a later phase). `sase bead close` refuses while
leftovers remain; they go stale the instant this phase closes and turn unrelated agents' `just check` red. Closing
an assigned phase bead is unaffected by the parent-close descendant guard. Do NOT close the parent epic or any ancestor plan bead. Any instruction in a phase
description or child plan to close an ancestor is preparation and evidence for that ancestor's land agent, not
authorization for a phase worker. Do not create beads yourself: record discovered follow-up work as a
`PROPOSED FOLLOW-UP:` entry via
`sase bead note bob-cli-19k.1.2 'PROPOSED FOLLOW-UP: <one-line summary — detail>'`; the epic's land agent triages
these into task beads. A check failure that reproduces identically on the clean base tree does not keep this bead
open: record it as a `PROPOSED FOLLOW-UP:` entry (citing any task bead that already tracks it) and close anyway;
nothing relaunches a phase left open. Before planning, check the phase's notes: if an earlier agent already
worked this phase and left it open with recorded remaining work, that remainder did not fit one agent, so author
a child epic whose phases each fit one coding agent and whose land agent closes this phase instead of another
single-agent tale unless one coder can clearly finish everything left.

## Response

I've read the phase scope, and the word rules are clear. Next I'm opening the research repo for the 38 sample drafts and reading the capture span and parse code before I build the splitter.

The installed `bob` may already be a usable baseline, since HEAD is docs-only on top of it. I'm checking that while I read the parse assembly code.

The rules and seams are clear, so I'm writing it now: widen the TODO mask, add the shared splitter, then blank the spans in the draft layer.

Only my new record test fails. I'm looking at what it reported and running the Mac bench at the same time.

Good catch by that test: single-item drafts leave `items` empty and put the record at the top level, so my field lookup missed it. I'm fixing that and adding a bulk case, so both shapes are covered.

`bob capture-parse -f json` now always ends with `spelling.words`: the byte ranges of the words in a draft worth checking. The full check and the docs gate pass, and `bob-cli-19k.1.2` is closed. The host commits the work when this turn ends.

For `Ask teh dentist @health#Teeth %p1` it returns `[[0, 3], [4, 7], [8, 15]]`: the three words, and nothing from the route or the priority.

- **What counts as a word:** the rules follow the plan's tables. The word splitter is in `src/native/spelling.rs`, ready for the vault word list phase to reuse. Every kind of capture syntax must now be marked as prose or not, or the code won't compile.
- **Speed:** no parse lane is more than 6% slower at p95 on athena or the Mac, well inside the 20% limit. I added a `parse-long` lane with a 1,906-character draft.
- **How I timed it:** `scripts/dev/bench_capture` didn't finish on the live vault in 15 minutes. I timed the same lanes with a short script that uses its helpers, and proposed fixing that as a follow-up.
- **Samples:** 32 of the 38 research drafts match their original labels. The other six differ because the plan's tables win. For example, `reciept/voucher` is skipped because of the slash, and a wikilink's alias is read. All six are named in the bead notes.

Two choices the plan left open:

- **Other punctuation inside a word:** a comma, ellipsis or parenthesis splits it, so `yes,no` is two words.
- **Template placeholders:** text touching one, like `{0}ing`, is skipped because it is only part of a word.

The contract is in `docs/capture.md` under "Spelling words", and the timings are in `docs/develop/capture-performance.md`.
