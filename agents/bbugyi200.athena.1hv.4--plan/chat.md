# Chat History - ace-run (1hv.4--plan)

- **TIMESTAMP:** 2026-11-29 11:07:38 EST
- **MODEL:** claude/opus
- **AGENT:** 1hv.4--plan

**Plan:** /home/bryan/.sase/plans/202611/fix_prose_card_outline.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/fix_prose_card_outline.md`

> # Fix the empty Prose Card Outline
> Task `^fix-prose-card-outline` in `~/bob/bob.md` (screen recording
> `vid/20261129_072853.mp4`): on `sase_blog_contents.md` (a prose note with 14 sections),
> the Prose Card shows no measure row, and `_` opens the Outline cabinet as an **empty
> drawer**. It stays empty.
> ## Root cause (reproduced in real Obsidian)
> Reproduced on athena in a scratch vault holding a copy of the real note, with
> bob-ledger-tools, bob-navigation-hotkeys, and bob-articles (Bob Prose) from bob-plugins
> master `65c9b9a5`. The vault used the live vault's plugin load order and a debug `bob`
> built from bob-cli master.

*See full plan file for details.*

## Prompt

%id:@.4
#gh:gh_bobs-org__bob-cli Can you help me complete the work associated with the ^fix-prose-card-outline task in the ~/bob/bob.md file? Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

I'm reviewing the task's 8.5-second screen recording, where the keystrokes are `Shift+_` (the cabinet toggle). Next I'll pull frames from it.

Now opening the `bob-plugins` repo to find the prose card's Outline code.

Bob Prose builds the snapshot by spawning `bob` to plan a "format" of the note. I'll run that same command on the note to see whether it returns an outline.

The e2e needs a debug `bob` built from this bob-cli checkout. Building it now.

The e2e passes all 40 checks, including `prose-outline-expands`. So in a clean vault with only ledger-tools and Bob Prose, clicking Outline does show rows. Checking the screenshot to confirm.

The config and count rules don't explain an empty Outline either. Reading code alone won't settle this, so I'm checking whether the Mac's Obsidian exposes a debug port I could query read-only.

Obsidian on the Mac is running without a debug port, so I can't query it live and I won't restart it. Checking whether bob-cli has another way to inspect the running app.

Writing a scratch driver in `/tmp` (outside the repo) that reuses the e2e helpers and probes Bryan's real note across toggle and reload scenarios.

Obsidian didn't start under my driver. I'm capturing its stderr to see why.

Convention found: `<plugin-id>:<event>` (for example `bob-command-mode:run-finished`). Checking the test and validation commands next.

Plugin versions get bumped in each feature commit, so the implementer will follow that convention. Next I'm reading the two decisions that govern this area.

Root cause is confirmed, and the scope is a single agent's work across both plugins, so this is a medium tale. Writing the plan.

Validation flagged the missing `title`/`goal` fields and choice labels over 100 characters. Fixing both.

The plan passes validation. Checking that both checkouts are clean apart from the plan file before proposing.

The proposal is staged. Finishing the turn through `/sase_final`.

I've proposed a plan for `^fix-prose-card-outline` and it's waiting for your approval; no plugin files have changed yet. I reproduced your recording exactly in real Obsidian on athena and found why the Outline opens empty.

**Root cause.** The Outline gets its sections from Bob Prose (bob-articles), which runs `bob prose format` when the note opens. That call has a 1.5 s timeout. If it fails once, Bob Prose drops the result and never retries, so the card has no data at all. That's why your recording shows no word/section row, and why `_` opens an empty drawer that stays empty until you edit or reopen the note.

When I delayed only the first `bob prose format` call to 2 s, the result matched your recording pixel for pixel. Obsidian startup fires about 60 `bob` calls at once, so one slow call on the Mac is plausible. Idle, the Mac's `bob` returns all 14 sections in 0.13–0.6 s.

**Three related bugs turned up along the way:**
- **New tab:** opening a prose note in a new tab sends `bob` an empty buffer, so the card says "not a prose note; run `bob prose adopt`" until the next edit.
- **Plugin reload:** the card listens for `plugin-loaded`/`plugin-unloaded`, but Obsidian never sends those events. When Bob Prose loads or reloads after the card has drawn, the card stays bare until something repaints it.
- **Hidden state:** the card never repaints when its "waiting" state times out, and an open Outline with nothing in it shows a blank drawer instead of saying why.

The `_` toggle and the `bob` command itself both work correctly.

**The plan** (one coding agent, medium size, all in the bob-plugins repo):
- **Bob Prose:**
  - Give these background outline runs a 5 s timeout. Save and format keep 1.5 s.
  - Retry up to 3 times when a run times out or fails to start.
  - Fall back to the saved file text when the editor hasn't loaded the note yet.
  - Send a `bob-articles:prose-api-changed` event whenever Bob Prose loads or unloads.
- **Prose Card:**
  - Listen for that event so a Bob Prose reload refreshes the card.
  - Repaint when the waiting state times out.
  - Replace the blank drawer with a one-line status, such as "Reading the outline…", "No sections yet." or "Outline needs Bob Prose."
  - The card still never runs `bob` itself, as the cabinet rules require.
- **Tests and docs:** new unit tests, five new real-Obsidian checks (including the slow first run and the new-tab case), updated docs, version bumps, then `bob plugins sync`. You'll need to restart Obsidian on the Mac to load the new builds.

**Decision for you:**
- **`failure_reason`:** when every retry fails, should the card show `bob`'s error (for example "bob timed out after 5 s")? My default is yes, because a silent failure is what hid this bug. The cost is a new `failed` status in Bob Prose's API. The alternative keeps the API unchanged and shows a generic "No outline yet" line.

My scratch repro scripts are in `/tmp/prose_outline_repro/`, outside both repos.
