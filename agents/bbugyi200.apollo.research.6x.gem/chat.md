# Chat History - ace-run (research.6x.gem)

- **TIMESTAMP:** 2026-11-30 11:33:36 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.6x.gem
- **PROMPT:** `~/.sase/multi_prompts/202611/gh_bobs_org__bob_cli-multiprompt-261130_110941.md`

## Prompt

%id(gem, clan=research.6x)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 5-researcher swarm.
The other researchers, `research.6x.cdx`, `research.6x.cld`, `research.6x.grk`, `research.6x.mus`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__mus.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I would like to migrate the `_` cabinet keymap in Obsidian to `-0` and improve the `--`
keymap.

- When the properties cabinet is expanded, the `--` keymap should always collapse it
  (just like the `-0` keymap would).
- The `--` keymap already collapses cabinets one at a time (starting from the top) as it
  should when all (non-properties) cabinets are expanded. I would now like this keymap
  to support an expansion ladder that is similar to this collapse ladder. Namely, when
  any (non-properties) cabinets are collapsed, the `--` keymap should expand them, one
  at a time, starting with the lowest (i.e. closest to the bottom) collapsed cabinet.
- We should make it very clear to the user exactly what the `--` keymap would do when
  the user presses `-` for the first time somehow (think hard about the best way to do
  this).
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202611/`.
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

I have completed independent research on migrating the `_` cabinet keymap to `-0`, redesigning the `--` cabinet ladder, and making armed `-` feedback unmistakable, reliable, and visually cohesive.

### Report & Artifact
- **Research report:** [cabinet_minus_zero_and_ladder_keymap__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_20/sase/repos/research/202611/cabinet_minus_zero_and_ladder_keymap__gem.md)
- **Registered durable snapshot:**
  - **Label:** `research:202611/cabinet_minus_zero_and_ladder_keymap__gem.md`
  - **Artifact ref / ID:** `file:explicit:45b648d87890b0080824e5d1` (`explicit:45b648d87890b0080824e5d1`)
  - **Stored path:** [cabinet_minus_zero_and_ladder_keymap__gem-bcf0d46e8cbd.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261130110947/cabinet_minus_zero_and_ladder_keymap__gem-bcf0d46e8cbd.md)

### Key Findings & Recommended Direction

1. **`_ → -0` is an unequivocal win — and requires `-` to arm universally across all 12 card species (Adjustment A1).**
   - Moving Properties to `-0` returns Vim's native `_` motion (first non-blank character on the current line) on every card note and puts all cabinets into one unshifted `0..N` bottom-up space.
   - Today `-` only arms on cards with `2+` extra cabinets (3 of 12 card shapes). Making `-` arm on every card with a mounted cabinet stack (0-extra temporal and details cards, 1-extra Bank/Prose/single-catalog cards, and 2+-extra cards) makes `-0` and `-1..-N` universal and retires the 350 ms `propertyCardMinusGuardUntil` habit-guard hack.

2. **A stateless single-key `--` rule cannot support both an expansion ladder and a collapse ladder; split into a stateless LIFO pair `--` / `-=` (Adjustment A2).**
   - Under a literal stateless rule ("collapse from top when all extras are open; expand from bottom when any extra is closed"), collapsing cabinet `N` immediately puts the stack into a state where cabinet `N` is closed, so the next `--` re-expands `N` in an infinite 2-cycle loop.
   - **Recommended:** Pair **`--` (Collapse / POP:** Properties first if open, else topmost open extra `N → 1`, else 0-extra compact details, idempotent at all-closed) with **`-=` / `-+` (Expand / PUSH:** lowest closed extra `1 → N`, else 0-extra compact details, never auto-opening Properties). All cabinet controls live on one adjacent unshifted row (`1..9`, `0`, `-`, `=/+`) with zero hidden state and zero turnaround tax on 5-cabinet Area cards.
   - *(The report also specifies **Alternative A: Stateful Bounce-Wave on `--`** as a clean drop-in fallback if single-key cycling is strongly preferred.)*

3. **Two synchronized, zero-obstruction armed preview surfaces (Adjustment A4).**
   - **On-card drawer fronts (0 ms):** Replace today's uniform keycap glow with a 3-tier visual hierarchy — quiet outlined digits `0..N` on every cabinet, an illuminated left-striped open drawer front + `<kbd>-</kbd> close` cue on the exact `--` target, and a distinct dashed-outline closed drawer front + `<kbd>=</kbd> open` cue on the exact `-=` target (keeping chevrons `▸`/`▾` honest as current state).
   - **Structured walker-footer overlay (150 ms when card visible; 0 ms when scrolled off-screen):** Replace the regex parser in `122-walker-footer-host.js` with a typed view model (`0 Properties ▸/▾ │ 1 Albums ▸ · …`), real miniature keycap styling, inline `- close` / `= open` badges on the target chips, 3-stage shedding down to `420 px`, and upgraded `aria-live="polite"` announcements.

4. **Three pre-existing codebase defects surfaced for cleanup alongside implementation:**
   - Stale armed-Properties selector `[data-cabinet-rest-key="-"]` in `styles.css:15382` left over from commit `6f0a0751`.
   - Missing `keyLive` propagation on Day/Week/Quarter/Year cards in `296da-plugin-intention-card-foot.js:103-111`.
   - Workspace event listener leak per arm/disarm cycle in `240wm-plugin-cabinet-pick.js:398-415` (`workspace.off(name, undefined)` instead of `workspace.offref(ref)`).
