# Chat History - ace-run (1jf--plan)

- **TIMESTAMP:** 2026-12-03 08:25:04 EST
- **MODEL:** claude/opus
- **AGENT:** 1jf--plan

**Plan:** /home/bryan/.sase/plans/202612/gap_note_offer_decode.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202612/gap_note_offer_decode.md`

> # Fix: Bob Mac Capture never shows the Gap Note card
> Implements `bead:bob-cli-tp`. Evidence:
> `research:202612/gap_note_prompt_missing_after_x_capture.md`.
> Governing decisions: `decisions:mac-capture-is-a-thin-client` (the app decodes bob's
> additive JSON tolerantly with `decodeIfPresent`; bob stays the authority),
> `decisions:gap-notes-are-pin-keyed-annotations` (bob offers one optional card after a
> write; skipping writes nothing).
> ## Root cause (verified)
> Bryan's two `x=` captures on 2026-12-03 each settled a 30m gap. bob produced a correct
> `gap_note.offer` both times, but Bob Mac Capture threw the offer away.

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I just closed two pomodoros that resulted in 30m of gap time each. I was
expecting to be prompted for a gap note when recording each of these pomodoros (using
the `x=` capture syntax), but was not. Can you help me diagnose the root cause of this
issue and fix it? See the gap_note_prompt_missing_after_x_capture.md file in the
research sidecar repo for context.

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge

## Response

Now let me read the research report.

I found the research artifact; reading it now via its explicit file reference (the sidecar isn't cloned in this workspace).

The research already points to a Mac Capture decode bug. I'll verify it against the actual code in both repos before planning.

Confirmed `running: Bool` is required in Swift. Now checking the bob-side serializer for every field, not just `running`.

Bob-side confirmed: `running` is omitted when false and is the only required-in-Swift field bob can omit. Now the Mac decode site, the presentation path, and the test fixture.

Root cause verified in code on both sides. Checking the Mac app's logging facility so the plan can surface decode failures instead of swallowing them.

Patterns confirmed (vendored bob vectors with byte-for-byte provenance). Now reading the governing decisions and docs guidance.

Let me reproduce the bob side live with a scratch vault so the plan rests on observed output, not just source reading.

bob output reproduced: for `x=`, **both** `before` and `after` beads omit `running`. Let me confirm the Swift decode failure locally if a toolchain is present.

I have the full picture; checking one last detail (which decoded object carries `gap_note` on submit) and then writing the plan.

Validation passes. Proposing the plan.

I found the cause. Bob Mac Capture (the Mac app) received the gap-note prompt and threw it away. Your config is fine and `bob` is working. I wrote and submitted a fix plan, and nothing has been changed yet.

## Root cause

I reproduced this on athena, beyond what the research report says:

1. **`bob` sends a correct prompt.** I ran `x=build` against a scratch vault. `bob capture -f json` returned a `gap_note` offer (the prompt data). Its two neighbouring-session entries, `before` and `after`, both leave out `running`. `bob` only writes that field when it is `true`, which matches its documented contract and its own test vectors. After an `x=` neither session is running, so neither entry has the field.
2. **The Mac app can't read it.** In `Sources/CaptureCore/GapNoteModels.swift`, `CaptureGapNoteBead` declares `running: Bool` as a required field. I compiled the app's own gap-note model code with the Swift install on athena and fed it `bob`'s real output. It failed with `keyNotFound("running")` at `offer.before`. Adding `"running":false` made it decode fine.
3. **The error is hidden.** `CaptureModels.swift` reads the offer with `try?`, so the failure turns into "no offer". The panel then closes like any normal capture.

This hits every gap-note prompt on the Mac — after a start, an `x=`, or a late close — because the `before` session is never running. Obsidian already treats a missing `running` as false and works correctly.

The tests missed it because both test samples were written by hand with `"running":false` added, which real `bob` never sends.

## The plan

It's a single plan, sized medium, and it tracks the existing bug bead `bob-cli-tp`:

1. **Fix the decoding:** treat a missing `running` as false. The app's day-strip code (`CaptureAgendaDaySpan.swift`) already handles the same field this way.
2. **Test against `bob`'s own data:** copy `bob`'s gap-note test vectors into the Mac repo exactly, the same way the repo already copies the requirement-close vectors. A new test decodes every offer in them, so future mismatches fail in CI.
3. **Fix the test samples** to match what `bob` really sends, and add an `x=`-shaped case. The existing panel test then fails without the fix.
4. **Stop the silent drop (your choice, default on):** if a future offer still can't be read, the capture notification adds `bob`'s own gap hint instead of showing nothing.
5. **Document the rule** in bob-cli's `docs/gap-notes.md`: `running` only appears when it's true, so a missing value means false. `bob`'s behaviour doesn't change.

Checks: `just portable-check` on athena for the shared code, a scratch type-check on the Mac for the app-only parts, `Scripts/macos-ci-check`, and the macOS CI run watched to green after pushing.

## Your decision

- **When an offer can't be decoded, should the notification say so?** Default: yes, show `bob`'s gap hint in the capture notification. The alternative keeps dropping it silently and relies only on the new CI test.

## Today's two gaps

The fix won't re-offer this morning's gaps, so note them by hand:

```sh
bob gaps note -a 0655 -- "<what filled 06:55–07:25>"
bob gaps note -a 0730 -- "<what filled 07:30–08:00>"
```
