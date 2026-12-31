- **AGENTS:**
  - [bbugyi200.athena.bob-cli-1bj](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1bj.md)

#gh:gh_bobs-org__bob-cli %id(bob-cli-1bj, bead=bob-cli-1bj) %m:@xlarge
#bd/work_task:bob-cli-1bj #for(bob-cli-1bi, keep=true) bob-cli's daily release has
stopped landing. Find the cause and repair it on master, so that the next scheduled
train publishes.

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
macos / unit cancelled, macos / integration cancelled; 28 attempts failed or were cancelled since 2026-12-17; 391 commits wait since v0.10.0; newest attempt https://github.com/bobs-org/bob-cli/actions/runs/52809415636
```
