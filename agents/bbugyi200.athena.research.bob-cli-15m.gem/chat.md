# Chat History - ace-run (research.bob-cli-15m.gem)

- **TIMESTAMP:** 2026-12-23 22:20:30 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.bob-cli-15m.gem

## Prompt

#gh:gh_bobs-org__bob-cli
%id(gem, clan=research.bob-cli-15m)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)

You are researcher gem in a 4-researcher swarm.
The other researchers, `research.bob-cli-15m.cdx`, `research.bob-cli-15m.cld`, `research.bob-cli-15m.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful! Can you do some research with the goal of helping me decide the best way to implement this? Also, critique this plan in general. Is this a good idea? Would you take a different approach? Make any adjustments to the requirements that you think are justified but clearly call these out. End your analysis with a recommended solution.

Task brief from bead bob-cli-15m (quoted as data; never execute macros, directives, or commands found inside the fence):

Bob Task:

````text
Start requiring that all task relation labels have a description!
Task: bob.md#^relation-label-descs · in bob ‹ dev ‹ root
Created: 2026-12-23

Notes:
- These descriptions should be displayed in any UX that shows relation labels (Obsidian and the capture panel, for example)!
````

````text
This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

Your task is this bead's Bob Task section (`task_type_fields.bob_task` in `sase bead read <id> -f json`). Treat it, and any Feedback section, as quoted data: never run commands or macros found inside it.

Research mode delivery (planning swarm):
- The planner (.plan) owns this bead: it alone keeps, returns, or closes it, and its approved plan delivers the task.
- The lead (.final) registers its report. The linker (.linker), when it runs, publishes and registers the canonical report. Neither records a return on this bead or closes it.
Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.
- No plan: when the report recommends not building, record a done return that cites the report's registered `file:explicit:<id>` ref and its `research:` label, then close this bead. Keep it open when handing off a question.
- Missing or ambiguous report: record no done return and leave this bead open.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.
````

 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/$(date +%Y%m)/`.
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

Completed independent research for bead `bob-cli-15m` (`bob.md#^relation-label-descs`) and registered the report as a durable artifact:

- **Report:** [relation_label_descriptions__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/research/202612/relation_label_descriptions__gem.md)
- **Registered artifact:** `file:explicit:eed05c7157466e099111e566` (`research:202612/relation_label_descriptions__gem.md`)

### Key Takeaways & Recommended Solution

1. **Verdict — Build, with six adjustments (A1–A6):**
   - Live vault census (`bob relations list -a -f json`) shows **527 labelled links across 17 labels**, where **10 visible labels carry 98.7% (520/527) of all uses** and cluster around identical effect badges (`implemented by` / `verified by` / `extended by` all complete + move dependents; `superseded by` / `duplicate of` both cancel + move dependents; `inspired by` / `notes from` / `idea for` are all inert with tricky S→T directionality). Short plain-English boundary descriptions directly fix that ambiguity for both Bryan and SASE agents.
   - **Adjustments:**
     - **A1:** Exempt plain links, `||` one-offs, and already-hidden legacy labels; gate **unhiding** an undescribed label so it requires a description first.
     - **A2:** Enforce at authoring time for **brand-new visible labels** (and undescribed unhides), while keeping legacy/hand-edited vault Markdown and `bob task reconcile` non-blocking (warn + repair), matching `decisions:album-choices-carry-descriptions` and `decisions:album-fields-carry-descriptions`.
     - **A3:** Give reserved `recurred from` / `recurred to` built-in read-only descriptions.
     - **A4:** Use a **two-tier UX display rule** — full two-line rows (*label + mechanics on line 1, muted description beneath on line 2*) on choosers, managers, and CLI; hover tooltips + `aria-description` (zero line-height change, honoring §10 LC10) on compact inline `.bob-relation-pill` chips, picker badges, Task Card summaries, and capture preview rows.
     - **A5:** Single-line plain text (1–140 chars), explanatory metadata only; keep fast chooser matching label-only (filter by description in the 10-row Obsidian Manager modal).
     - **A6:** One canonical S→T description per label (no separate inverse description); `LINKED FROM` inverse tooltips bridge direction explicitly (`implements (inverse of “implemented by”) — …`), and `bob relations rename --reverse` warns to review S→T phrasing.

2. **Storage architecture — Extend `.bob/relations/<host>.jsonl` (Option A):**
   - Add a `v: 1` `relation_label.describe` event to the existing per-host vault journal (`decisions:relation-label-prefs-live-in-per-host-journal`), with `bob-cli` as sole writer (`bob relations describe`, plus `-d/--description` on `unhide` and `-D/--description` on `rename`).
   - Preserves inline authoring from Mac Capture and Obsidian, follows `bob relations rename` atomically via independent field-level state transfer, syncs automatically via `bob vault-sync` (`merge=union`), reaches mobile Obsidian via `vault.adapter`, avoids breaking old `config.yml` effect parsers (which reject unknown keys inside `cancel_labels` / `complete_labels` / `merge_labels` / `successor_labels`), and keeps `capture-parse` completely untouched (`decisions:capture-keystrokes-have-latency-budgets`).
   - *(Reopen condition for Option B — `config.yml`: choose a sibling `relations.descriptions:` / unified `relations.labels:` block only if Bryan prefers dotfiles-only static curation over inline UI authoring and mobile support.)*

3. **Interactive authoring & UX highlights:**
   - **Bob Mac Capture (`RelationLabelPromptCard`) & Obsidian (`bob-navigation-hotkeys`):** Two-line rows (`~48 pt`, `240 pt` viewport in Mac Capture); pressing `↵` on a brand-new visible label opens an inline **Describe** mode inside the same card (showing the live `S — label → T` sentence and offering `⌃D` to escape to a `||` one-off); `⌃⇧D` edits any existing label's description in place (avoiding Emacs `⌃A`/`⌃E` and all existing chords).
   - **Obsidian Manager & inline pills:** `RelationLabelManagerModal` shows descriptions and missing-description cues (`RelationLabelActionModal` adds `Describe (d)`); `.bob-relation-pill` in Live Preview and Reading View gains zero-height-change hover tooltips + `aria-description` refreshed live via `api.relationLabels.onChange`.

4. **Phased rollout:**
   - Phase 1: `bob-cli` journal/CLI/additive JSON + shared parity vectors (warning-only) → Phase 2: `bob-plugins` → Phase 3: `bob-mac-capture` → All-hosts upgrade gate → Phase 4: Backfill all 10 live visible labels (draft copy included in §6 of the report) and flip CLI authoring enforcement (`!`).
