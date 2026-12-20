# Chat History - ace-run (research.7d.grk)

- **TIMESTAMP:** 2026-12-20 10:17:35 EST
- **MODEL:** grok/grok-4.7
- **AGENT:** research.7d.grk
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261220_100516.md`

## Prompt

%id(grk, clan=research.7d)
%m:grok/grok-4.7@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher grk in a 4-researcher swarm.
The other researchers, `research.7d.cdx`, `research.7d.cld`, `research.7d.gem`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__gem.md`. Your report will end in `__grk.md`.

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

I'll research the `^fix-sase-bob` task independently and write a report in the research checkout. First I'll open that checkout and read the task plus the artifact and memory rules that govern the write.

The flicker task’s snapshot still carries the raw video embed and an empty image list. I’ll write that up as the parity recommendation and register the report.

`^fix-sase-bob` should attach local task videos or refuse to create the bead. A full copy of the Obsidian task block is the wrong job.

The report is `research:202612/fix_sase_bob_bead_mirror__grk.md`, registered as `file:explicit:23d6b871aecd18d7fd30e953`.

`sase-21q` is the evidence. The vault task is only `![[vid/20261220_080231.mp4|400]]` (970,614 bytes). `bob agents requests` still returns that embed as a note and an empty `images` list. sase-bob then strips every wikilink, and a note that becomes empty is stored as `·` (`NEUTRAL_NOTE`) while the bead is still created. Image tasks fail closed. Video tasks fail open.

The bridge already copies the authored spec: title, open requirements, notes, images, and the opaque SASE recipe. Logs, managed links, subtasks, wires, and vault paths are excluded on purpose (`decisions:task-block-anatomy`, `decisions:task-owned-sase-blocks`). Mirroring those would republish the vault graph and the bridge's own work log.

Recommended shape:

- Add `snapshot.videos` and `--video-index` in bob-cli, same guards as images, 16 MiB cap. Every current file in `~/bob/vid/` fits. The largest is about 6.8 MiB.
- Add a sase media importer beside `prepare_task_image_import`. Do not send mp4 through the image probe. That path requires pixel dimensions and would label unknown bytes `image/png`.
- In sase-bob, replace the embed with `video-N.<ext>`, confirm the bytes, and otherwise hold the request. A note that is only a link to another note stays `·`.
- Use the same audience rules as images. Dispatch follows the bead store and `public_ok`. Claim stays private until a human publishes, which is what `bob-cli-117.1` is already deciding.
- Land the sase-bob edit after `bob-cli-117.1` closes. That epic is in `draft.py`, `claim.py`, and `store.py` now. Bob export and the new importer can start immediately.

Adjustments called out in the report: no live sync (that stays on `^better-bob`), no backfill of closed beads, keep the 12-open-requirement cap but say when it truncates, and leave mp3 and checklist prose out. The dependency `^fix-research-swarm-launches` is already closed.
