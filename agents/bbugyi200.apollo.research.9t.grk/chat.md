# Chat History - ace-run (research.9t.grk)

- **TIMESTAMP:** 2026-12-18 21:06:34 EST
- **MODEL:** grok/grok-4.7
- **AGENT:** research.9t.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_205035.md`

## Prompt

%id(grk, clan=research.9t)
%m:grok/grok-4.7@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher grk in a 3-researcher swarm.
The other researchers, `research.9t.cdx`, `research.9t.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__gem.md`. Your report will end in `__grk.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^youtube-ref-notes task in the ~/bob/gkeep_inbox.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution. 
First run `sase repo open research -r "Write this research report"` and use the path it prints as `<research checkout>`. Write this research to a new markdown file under `<research checkout>/202612/`.
Choose a descriptive filename stem yourself, but the filename MUST end with the
`__grk` suffix, i.e. `<stem>__grk.md` (double underscore before the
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

I'll research the YouTube ref-notes design from the inbox task, starting with the research checkout and the decisions that govern refs.

The inbox search missed the task name, so I'll wait for the research checkout and look through the inbox and ref decisions more carefully.

YouTube is excluded on purpose today, and the two Keep shares are real video titles plus a shorts URL. I’ll write the design against that, including a routing figure I can check.

Yes. File a YouTube video as a reference only when the link is one video and the capture or Keep note is that share. Build it like a Spotify episode: a poster dossier, a reading task, and a Watch chip. Leave every other YouTube link as a task.

The report is `202612/youtube_ref_notes_design__grk.md` in the research repo, registered as `research:202612/youtube_ref_notes_design__grk.md` (`file:explicit:f2f12e536a92bdc3f2f8bcce`).

`^youtube-ref-notes` now lives on `bob.md`. Both Keep shares are already one shorts URL plus the creator's own title. oEmbed on 2026-12-19 returns those titles for the watch URL, the shorts URL, and `youtu.be`. YouTube is a default exclude host today. Removing it and doing nothing else would clip the watch page as an article. The logged-out watch HTML no longer exposes duration or a description.

Adjustments to the task:

- Only a bare share files a reference: the URL, an optional title, an optional route, and at most one preview image. Sentences, citations, channels, playlists, and clip ids stay tasks.
- Admit videos the way Spotify episodes are admitted, including `youtube-nocookie.com` embeds.
- For this host only, a Keep title other than the URL still qualifies. A caption that differs from the video title is kept as a note on the reading task.
- Migrate those two tasks only. Adopt `bob#^goku-vs-satima` as the reading task. Keep `kelly#^grim-reaper-video` as the errand and give that video its own reading task.
- Do not download the video, and do not turn chapters into a book project. `%l` is ignored. oEmbed is enough to file. Duration needs an optional Data API key. Shorts need `duration_seconds` on the ref card.

The routing figure in the report rendered at 538.7 × 538 px, fit 100%.
