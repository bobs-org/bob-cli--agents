# Chat History - ace-run (research.a5.gem)

- **TIMESTAMP:** 2026-12-21 23:06:59 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.a5.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_224751.md`

## Prompt

%id(gem, clan=research.a5)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.a5.cdx`, `research.a5.cld`, `research.a5.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^gmail-task-indicator task in the ~/bob/bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

I have completed the independent design and architectural research for `^gmail-task-indicator` and written the full report to [gmail_task_status_bar_indicator__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_18/sase/repos/research/202612/gmail_task_status_bar_indicator__gem.md).

- **Registered artifact:** `file:explicit:6e6271764ba6b958f4194366` (label `research:202612/gmail_task_status_bar_indicator__gem.md`)
- **Stored snapshot path:** [gmail_task_status_bar_indicator__gem-55bfe9cb8365.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261221224756/gmail_task_status_bar_indicator__gem-55bfe9cb8365.md)

### Key Findings & Critique Summary

- **Is it a good idea? Yes — conditionally.** Live vault forensics show that `bob gmail sync` with `route_prefixes: ["#", "+"]` routes threads directly into area/project notes (`job.md`, `dev.md`, etc.), leaving `gmail_inbox.md` at `0` so the Keep `📥` inbox tray almost never fires for email. Meanwhile, the walker footer is modal (`s`/`t`/`w`/`n`/`b`), hiding new email arrivals whenever you work in `t` or `n`. Because email carries external counterparty latency (`turn: yours`), an ambient Obsidian indicator closes a real gap and keeps you out of Gmail's web UI.
- **Five justified adjustments called out in the report:**
  1. **Use local Bob truth, never Gmail's `UNREAD` label or a background poller.** Bob never tracks/mutates Gmail `UNREAD` and `bob tick` already runs `bob gmail sync` hourly on the Mac; local Tasks + `metadataCache` reads are `<1 ms`, offline-safe, and require zero `bob-cli` changes for v1.
  2. **One zero-at-rest pill (`0 px` when calm), dual-encoded by icon + OKLCH hue + border** so it does not crowd the already tight status bar shown in `img/20261221_151942.png`:
     - `unread > 0` (unstamped `NEW`, unseen `turn: yours` reply per `ML1`–`ML10`, or overdue `#awaiting_reply` nudge per `NR1`–`NR2`): solid soft-crimson capsule (`--color-red`), Lucide `mail-unread` icon, total count (`unread + rotten`).
     - `unread === 0 && rotten > 0` (Ready `rotten` or scheduled `tickler`): quieter dashed amber/orange capsule (`--color-orange`), Lucide `mail` icon, total count (`rotten`).
  3. **Actionable click behavior (never `gmail_inbox.md`).** Left-click jumps directly to the task line when `total === 1`, or opens a read-only, keyboard-first picker modal when `total >= 2` (`Enter` → source task line, `⌘↵` → Gmail web, `⇧↵` → saved `mail/` note, `Esc`/`q`/`Ctrl+[` → close). Right-click offers `Sync Gmail now`, `Preview Gmail sync…`, `Open mail.base`, `Gmail setup check`, and `Hide until restart`.
  4. **Exclude routine daily `WIP`/`NEXT` lane checks and unstamped deferred `[?]` rows** unless a strictly newer `turn: yours` reply arrived (verified that `[?]` rows with a newer reply can be cleanly dismissed with `Alt+F` via `freshnessStampLine`).
  5. **Mount in `bob-ledger-tools` (`setupStatusBarItems()`), not `bob-mail`.** `bob-mail` loads after `bob-navigation-hotkeys` (placing its items right of `[[ s t w n b ]]`), whereas `bob-ledger-tools` mounts natively immediately left of `(💡 3)` and already owns `freshnessEnsureMemo()`, `mail-link-marks`, `bob-keep-inbox`, and `bob-agents-status`.

### Open Choices for `/plan`

1. Confirm showing a **single total (`unread + rotten`)** on one severity-styled pill (recommended) vs two separate numbers.
2. Confirm excluding routine daily `WIP`/`NEXT` lane reviews when there is no unseen reply (recommended).
3. Confirm **enabled by default** (hiding at `0`, with `gmail.status_bar: false` opt-out + session toggle, matching `bob-keep-inbox`) vs opt-in gating like `agents_dash.status_bar`.
