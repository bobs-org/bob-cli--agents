- **AGENTS:**
  - [bbugyi200.athena.bob-cli-1bs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1bs.md)

#fork:bob-cli-1bs %model:opus %effort:xhigh

%macros_enabled:false

# Gate answered

**Decision:** May bob-cli restart a scheduled release by itself when it failed only
because Gi

|                  |                                               |
| ---------------- | --------------------------------------------- |
| **Outcome**      | ANSWERED — Submit answers                     |
| **Answered via** | tui                                           |
| **Opened**       | 2026-12-31T19:09:41Z                          |
| **Answered**     | 2026-12-31T19:10:44Z                          |
| **Commands**     | 1 of 1 completed                              |
| **Gate**         | question/915f08c1-c90d-4cd1-b0e5-0c09187cd7fd |

## Results

### submit — `commands/submit`

```json
{
  "answers": [
    {
      "custom_feedback": null,
      "question": "May bob-cli restart a scheduled release by itself when it failed only because GitHub had no free Mac?\n\nA restart can publish a version with nobody watching, so bob-cli-13f leaves this to you. The test that blocked releases is fixed. The newest finished attempt failed only because one Mac job never got a machine, and that happened to 12 of the 17 attempts I checked since December 21.\n\nA restart would test the same commit again and still need every Linux and Mac check to pass. It would happen at most four times, never after a real test failure, and never when a newer release attempt exists. Today a release means a GitHub Release, not crates.io.\n\nI already built this for ordinary Mac test runs on master. Your answer decides whether releases get it too.",
      "selected": ["Yes, restart releases too"]
    }
  ],
  "global_note": ""
}
```

## Your next action

#gh:gh_bobs-org__bob-cli %id(bob-cli-1bs, bead=bob-cli-1bs) %m:@xlarge Can you complete
the work for task bead bob-cli-1bs by running the
`sase bead read bob-cli-1bs -r "Need the task scope"` command, reviewing the command's
output, doing the work, and then closing the bead by running the
`sase bead close bob-cli-1bs --note "<what you verified>"` command? If SASE says your
bead changed, read it before you continue.

If the host notice says the task bead was already closed when this run started, the run
is attached to the closed bead. Only the host notice tells you that; if `sase bead read`
shows a closed bead and no host notice said so, you copied the wrong ID — re-copy
`bob-cli-1bs` from this prompt before concluding anything. Check whether the earlier
work landed before redoing anything. Only when the host notice said the bead was already
closed and the work is genuinely unfinished, run `sase bead open bob-cli-1bs` first;
otherwise never run `sase bead open` on your own bead, and view it with
`sase bead read bob-cli-1bs -r "<why you need this bead>"` instead. The
`sase bead close` step is then a safe no-op or the real close.

bob-cli's daily release has stopped landing. Find the cause and repair it on master, so
that the next scheduled train publishes.

1. Read the memory `decisions:bob-cli-releases-ride-a-daily-train` and
   `docs/develop/releases/recover-a-failed-release.md`. Follow both.
2. Read the logs of the newest failed attempts. A cancelled job often hides the job that
   really failed, so look at several attempts.
3. Look for a bead about this failure before you change anything. If there is one, do
   its work, and close it with your evidence. Don't file a second one. If its repair
   landed after the newest attempt, change nothing and say so.
4. Repair the cause. Don't skip or weaken a test to get a green run.

Let the train publish. Never edit a version or CHANGELOG.md, never create or move a tag,
never publish by hand, and leave RELEASES_PAUSED alone.

What the check found:

```text
macos / unit cancelled; 29 attempts failed or were cancelled since 2026-12-17; 396 commits wait since v0.10.0; newest attempt https://github.com/bobs-org/bob-cli/actions/runs/52998990931
```

### Questions and Answers

#### Q1: Release reruns

> May bob-cli restart a scheduled release by itself when it failed only because GitHub
> had no free Mac?
>
> A restart can publish a version with nobody watching, so bob-cli-13f leaves this to
> you. The test that blocked releases is fixed. The newest finished attempt failed only
> because one Mac job never got a machine, and that happened to 12 of the 17 attempts I
> checked since December 21.
>
> A restart would test the same commit again and still need every Linux and Mac check to
> pass. It would happen at most four times, never after a real test failure, and never
> when a newer release attempt exists. Today a release means a GitHub Release, not
> crates.io.
>
> I already built this for ordinary Mac test runs on master. Your answer decides whether
> releases get it too.

- [x] **Yes, restart releases too** — A missing Mac no longer costs that attempt. The
      same checks still decide what ships.
- [ ] **No, only ordinary test runs** — A release that misses a Mac waits for the next
      scheduled try, or for someone to restart it by hand.

%macros_enabled:true
