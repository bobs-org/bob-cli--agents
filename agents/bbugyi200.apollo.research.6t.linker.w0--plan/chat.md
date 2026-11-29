# Chat History - ace-run (research.6t.linker.w0--plan)

- **TIMESTAMP:** 2026-11-29 14:24:51 EST
- **MODEL:** claude/opus
- **AGENT:** research.6t.linker.w0--plan

**Plan:** /home/bryan/.sase/plans/202611/capture_percent_task_directives.md


## Proposed Plan Preview

*Plan submitted for review.*

**Plan file:** `/home/bryan/.sase/plans/202611/capture_percent_task_directives.md`

> # Plan: Capture `%` task directives
> Today capture answers "how" in two dialects. `%c` / `%n` / `%t` / `%l` are edge
> directives with a menu, but schedule (`s:<N>`), snooze (`z:<when>`), and priority
> (`$<N>`) are trailing-only markers. `$2` gets expanded by the shell, `Pay Bob $3`
> collides with prose, and none of the three appear in the `%` menu. There is also no way
> to say "I triaged this at capture": a plain capture lands in NEW this morning. This epic
> makes `%` the single "how" sigil, as `decisions:capture-sigils-say-where-what-how`
> already intends, and adds `%f`.
> Design source:
> `research:202611/capture_percent_how_family/capture_percent_how_family.md`. Its

*See full plan file for details.*

## Prompt

#gh:gh_bobs-org__bob-cli I would like to add support for a new `%f` (fresh) directive to captures. Can
you help me implement this?

- This directive will only be valid when capturing a new task and will allow me to
  specify that the new task should be given a `fresh` property, so that it is doesn't
  show up in the GTD review walk right away.
- By default, this directive should result in the task being created using the next
  status, but we should also support `%f0`, which should be able to be used to specify
  that the task should have a ready (i.e. P0) status instead.
- As a part of this change, I would like to migrate some other capture functionality to
  new directives.
  - The `s:<N>` syntax should be migrated to a new `%s<N>` (schedule) diretive, where
    `<N>` defaults to 1 if not specified.
  - The `z:<Z>` syntax should be migrated to a new `%z<Z>` (snooze) directive.
  - The `$<N>` syntax should be migrated to a new `%p<N>` (priority) directive.
- Make sure each of the new directives that we add have excellent completion support and
  descriptions associated with them.
- Review the capture_percent_how_family.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- I want you to lead the design on this one. Make sure you design this feature so it is intuitive, reliable, and (last but not least) beautiful!

Think this through thoroughly and create a plan using your `/sase_plan` skill. Choose and author the appropriate
tier, validate and revalidate until it passes, then submit it with `sase plan propose` (as the skill instructs)
before making any file changes.
 %m:@xlarge %w:research.6t.linker

## Response

I'm reading the `%` directive research report from the research sidecar before I dig into the capture code.

I've read the research report. Next I'm reading the decision records that govern this change, then I'll check the research's claims against the capture code.

I'm now tracing how directives are masked in `item.rs` and how `s:`/`$`/`z:` reach the planners, so I can decide where the new tokens should be parsed.

Status: the design is mostly settled. I'm checking one edge case before writing the plan: where an unrouted capture lands, since Next `[*]` is cleared automatically on daily-note tasks.

Status: design is settled and verified against the code. I'm now writing the epic plan (six phases), then I'll run validation.

Validation passes with no warnings. I'll reread the edited sections once before proposing.

The plan validates. I'm making one last accuracy fix, naming the repo's real CI gate (`just all`), then I'll propose the plan.

The proposal is staged. I'll finish the turn through `/sase_final`.

I've written the plan as a six-phase epic. It passed validation with no warnings, and `sase plan propose` staged it for your approval. Nothing has been implemented; this turn changed no repository files.

## The design

`%` now answers every "how" question about a capture:

- **Item directives** (`%c %n %t %l`) shape the whole item and are unchanged.
- **Task directives** (`%f %s %z %p`) configure the task their own line writes. They can sit at the start or the end of that line, using the same position rule `%c` uses today.

| Token | Writes |
|---|---|
| `%f` | Next `[*]` plus `[fresh:: today]`. It isn't linked into Today, so it skips today's walk and comes back in NEXT tomorrow (with the default `next_interval`). |
| `%f0` | Ready (P0) plus the stamp. It stays quiet for the Ready interval (7 days by default), then shows up as ROTTEN. |
| `%s` / `%s<N>` | Same as `s:<N>`; bare `%s` means 1 day. |
| `%z<when>` | Same as `z:`; a bare `%z` opens the time picker. |
| `%p` / `%p<N>` | Same as `$<N>`; bare `%p` means P1. |

Key choices, following the research:
- **Old spellings fail loudly with a one-click fix.** `s:3`, `z:1530` and `$2` produce errors that teach the new spelling (`%s3`, `%z1530`, `%p2`).
- **`$` is retired only where it meant priority.** Amounts like `$50` or `$19.99` become plain text right away.
- **`%f` only works on a new task.** It also refuses alongside `%s`, `%p` or `%z`, since they all answer "when does this task come back?".
- **Prerequisites still win.** A task captured with `%f` that has an open prerequisite is still Blocked, and it comes back as a TICKLER instead of NEW.
- **The `%` menu teaches.** It is split into Item and Task groups. Each task directive has a second menu of real dates, configured priority windows and snooze times. Rows that wouldn't work stay visible but greyed out, with the same error text a capture would print.
- **The Mac gets a snooze-time picker for the first time.** It has never shown one before; this comes from bob's data and needs no new Swift parsing code.

## Phases

1. `groundwork` (small): one shared table for every `%` directive, plus fixes for three existing bugs:
   - a second `%` token is mislabelled as a duplicate `%c`;
   - the live parser tracks every directive as one flag;
   - one file hardcodes the directive list.
2. `migrate` (large): `%s`/`%z`/`%p`, retiring the old spellings, about 400 test edits, and the matching snooze text in bob-plugins. This is the one breaking change.
3. `fresh` (large): `%f` and `%f0`.
4. `complete` (large): the two-level completion menus, including shell completion.
5. `docs` (medium) and 6. `mac` (small): these run in parallel once completion lands.

## Where I departed from the research

- **Two grammar revisions instead of one.** The migration is revision 35 and `%f` is 36. The daily release train could ship the migration a day before `%f`, and one revision number shouldn't mean two grammars. The breaking change still ships only once.
- **Quieter menus on items that write no task.** References, records and similar items don't list the Task group at all. If you type `%f` there, the row still appears greyed out with the reason.

## Decisions for you at approval

- **Upkeep meter:** does a `%f0` capture count toward "✓ N today"? The default is yes, because it's a real confirmation and excluding it means changing both the Rust and bob-ledger-tools counters.
- **Glossary memory:** defaults to on. It updates the task-freshness, schedule-log and snoozed-task entries, which this work would make false.
- **Two new decision records:** defaults to off, per your instruction that memory changes need your approval.
