# Chat History - ace-run (research.9t.gem)

- **TIMESTAMP:** 2026-12-18 21:09:43 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.9t.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261218_205035.md`

## Prompt

%id(gem, clan=research.9t)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 3-researcher swarm.
The other researchers, `research.9t.cdx`, `research.9t.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__grk.md`. Your report will end in `__gem.md`.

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

I have completed independent research on `^youtube-ref-notes` (triaged from `gkeep_inbox.md` to [bob.md](file:///home/bryan/bob/bob.md#L49-L54)) and written the full design, critique, live probe results, and phased recommendation to [youtube_ref_notes_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/sase/repos/research/202612/youtube_ref_notes_design__gem.md).

### Registered Artifact

- **Artifact ID:** `explicit:47712e6b1d7b3cfdc7f583b1` (`file:explicit:47712e6b1d7b3cfdc7f583b1`)
- **Label:** `research:202612/youtube_ref_notes_design__gem.md`
- **Stored path:** [youtube_ref_notes_design__gem-af8ea7c3fb1c.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261218205038/youtube_ref_notes_design__gem-af8ea7c3fb1c.md)
- **Research checkout path:** [youtube_ref_notes_design__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_15/sase/repos/research/202612/youtube_ref_notes_design__gem.md)

### Summary of Findings & Recommendation

- **Verdict:** **BUILD — with four targeted requirement adjustments.** Model YouTube as a first-class **`ref_type: videos`** Video Dossier route (paralleling Spotify `podcasts` and Audible `books`), preserving Bob's PDF-backed library invariants across `bob-cli`, `bob-plugins`, and `bob-mac-capture`.
- **Empirical bot-gate finding:** Live probes against four real vault videos (`CikQoscoTsQ`, `zASe_52Wtfw`, `CPLdltN7wgE`, `ddHQQtjIOpw`) showed that unauthenticated `yt-dlp --dump-single-json` and watch-page `ytInitialPlayerResponse` both fail 4/4 on this host with `LOGIN_REQUIRED ("Sign in to confirm you're not a bot")`. In contrast, watch-page `ytInitialData` (title, channel, publish date, full description, creator & auto-chapters), `/shorts/<ID>` (`lengthSeconds`), and `oEmbed` (39–94 ms, portrait vs. landscape aspect) all succeeded 4/4 without login. The recommended metadata ladder is **optional YouTube Data API v3** (1 unit/video out of 10k free/day, API key only, guaranteed exact duration) → **watch `ytInitialData` + `/shorts/`** → **`oEmbed` floor**, with `yt-dlp` transcripts deferred as fail-open Phase 3.
- **Key adjustments called out:**
  1. **Keep the bare-URL capture boundary** (bare URL + `@route` in `bob capture`; Android YouTube Share in `bob gkeep pull`), leaving prose+URL captures and non-video YouTube URLs (channels, playlists, `music.youtube.com`, search/billing pages) as ordinary tasks.
  2. **Fix Android YouTube Share → Keep in `gkeep/plan.rs`:** Beyond removing `youtube.com`/`youtu.be` from `DEFAULT_EXCLUDE_HOSTS`, `link_title_matches` must compare canonical video IDs, tolerate ` - YouTube`, and fall back to a 50 ms `oEmbed` title match when Keep's async `WebLink` preview is absent/generic — while keeping custom human-authored Keep titles as tasks.
  3. **Use `ref_type: videos`, `duration_seconds` + optional `video_format: short`, and `#hashtag` title hygiene** so 42–45 s Shorts display accurately (`45 sec` instead of `0 min`) and stop polluting Obsidian's tag index (`#shorts #shortvideo #goku #saitama`).
  4. **Adaptive dossier & video-native delight:** Two Video Dossier PDF layouts (16:9 editorial plate with clickable `?t=` chapters vs. compact 1-page 9:16 Short card); Obsidian Ref Card **`🎬 Video`** kind, **`▶ Watch`** chip, passive click-to-play **`Player` cabinet** (`youtube-nocookie.com` facade, zero network on load), and bob-owned **`Chapters` cabinet**; Bob Refs `RefKind.video` (`.red` tint, page-1 thumbnail, `W` watch shortcut).
  5. **Non-duplicating migration for the two Keep Shorts:** Migrate [bob.md](file:///home/bryan/bob/bob.md#L84-L86) `^goku-vs-satima` into an open `ref/videos/` reading task and retire the tag-polluted Keep task as superseded; migrate [kelly.md](file:///home/bryan/bob/kelly.md#L21-L24) `zASe_52Wtfw` as `-s read` (already watched) linked from `^grim-reaper-video` ("Show grim reaper video to Kelly!") so `kelly.md` keeps one clean open task.
