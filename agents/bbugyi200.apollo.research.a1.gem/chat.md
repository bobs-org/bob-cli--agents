# Chat History - ace-run (research.a1.gem)

- **TIMESTAMP:** 2026-12-21 15:31:29 EST
- **MODEL:** agy/gemini-4-neon-xhigh
- **AGENT:** research.a1.gem
- **PROMPT:** `~/.sase/multi_prompts/202612/gh_bobs_org__bob_cli-multiprompt-261221_151311.md`

## Prompt

%id(gem, clan=research.a1)
%m:agy/gemini-4-neon-xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli 
You are researcher gem in a 4-researcher swarm.
The other researchers, `research.a1.cdx`, `research.a1.cld`, `research.a1.grk`, are independently investigating the same request and will write their own self-named reports ending in `__cdx.md` and `__cld.md` and `__grk.md`. Your report will end in `__gem.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

I want to work the ^on-apollo task in the ~/bob/sase_bob.md file. I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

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

Completed independent design research and architecture critique for `^on-apollo` in [sase_bob.md](file:///home/bryan/bob/sase_bob.md).

### Report & Artifact
- **Report:** [sase_bob_on_apollo__gem.md](file:///home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_17/sase/repos/research/202612/sase_bob_on_apollo__gem.md)
- **Label:** `research:202612/sase_bob_on_apollo__gem.md`
- **Artifact ID:** `explicit:a085dab24ac1c493f80a1434` (`file:explicit:a085dab24ac1c493f80a1434`)
- **Stored snapshot:** [sase_bob_on_apollo__gem-f5bcd6a6865d.md](file:///home/bryan/.sase/artifacts/agents/gh_bobs-org__bob-cli/20261221151315/sase_bob_on_apollo__gem-f5bcd6a6865d.md)

### Summary of Findings & Recommended Solution
1. **Why `%dispatch` fails in `sase-bob` today (3 structural defects):**
   - `sase bead work` (`launch_planned_bead_work_agents`) never invokes `maybe_dispatch_launch`, so `%dispatch:apollo` in single-worker `sase` blocks is stripped and silently runs locally on `athena`.
   - `#research_swarm` hard-fails compile-time validation (`work_sase_swarm.py` → `scan_dispatch_directive`) because V1 `%dispatch` forbids `%clan`, `%wait`, `%queue`, and `%hold`.
   - `sase-bob`'s harvest loop (`sase.agent.host_completion.lookup` / `lookup_research_clan`) reads local `~/.sase/projects/` only.
2. **Architectural verdict:** **Hardened Multi-Host `sase-bob`** (running `bob_dispatch` directly on both `athena` and `apollo` with disjoint fence-based ownership) beats both fixing V1 `%dispatch` and building a 4-RPC fleet proxy (`bead_work` + remote `host_completion`), while keeping the vault envelope (`%sase:<machine>` → ```` ```sase:<machine> ````) transport-agnostic.
3. **Key adjustments called out in the report:**
   - **Additive `<machine>` qualifier** (keep bare `%sase: <recipe>` / ```` ```sase ```` resolving to the default machine `athena` instead of breaking existing tasks).
   - **Allow empty-body machine-qualified fences** (`%sase:apollo` → ```` ```sase:apollo\n``` ````) so plain direct tasks on `apollo` submit cleanly (`%o:a` → `p` → `Return`).
   - **3-tier machine accelerator rule** (explicit `accelerator:` override → unique prefix with overtype absorption → first globally unique character for 1-key `%sase:t` / `%sase:p`).
   - **Guarded `%o:a` → `%o:agent %sase:` EOL chaining** (only when `≥ 2` machines configured; `Backspace`/`⌘Z` peels just the ` %sase:` lead like `type_leads`; `overtype: "gent"` preserved; on `@route+id` existing tasks, chain only when settled dry-run already proved `existing_sase_block == "absent"`).
   - **Single `agents.machines` config block** in `bob/config.yml` driving capture completion, multi-host `writer_pin` authorization, default-host ownership for untargeted/invalid blocks, card badge colors, and per-host Obsidian Agent Card `gateway_url`s (surfaced via `bob agents requests` `schema_version: 3` so older `sase-bob` fails closed, paired with claim-time `dispatch_host` on Agent Notes).
   - **Explicit Telegram gap callout:** `apollo` gates are visible in `sase tui` and Obsidian Agent Cards (once upgraded to per-URL `v2` pairing), while unified Telegram delivery requires a separate follow-up in `sase` (`axe` remote-attention sync) + `sase-telegram` (`RemoteAttention` handling).
