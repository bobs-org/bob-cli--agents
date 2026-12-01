#gh:gh_bobs-org__bob-cli We currently replace the standard Obsidian bullet symbol with a custom icon for
task reqs and drawers. I would like to build upon this functionality by requiring that
the only task sub-bullets that use the default Obsidian bullet symbol are "note
bullets", which are are bullets that can go in a drawer (i.e. not a task req, link
bullet, drawer header bullet, or log bullet). Note bullets can only be top-level if the
task has no reqs (these are implicit members of the "Notes" drawer). All other bullets
should have their bullet symbol replaced with an appropriate symbol of some sort. Can
you help me implement this?

- The goal of this change is to make the different components of a task (i.e. the groups
  of sub-bullets under a task that make up its "anatomy") visually clear at a glance.
- As a part of this change we should add an excellent new glossary term for "note
  bullet".
- We should also add a new decisions memory strand that describes a task's expected
  "anatomy". This decisions memory strand should include the most important decisions we
  have ever made (not just this particular change) related to a task's "anatomy". Think
  hard about getting this decisions memory strand right.
- See the ~/tmp/screenshots/20261201_101300.png screenshot for an example of what these
  different task sub-bullet groups look like now.
- Review the task_anatomy_marks.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- #beau

#plan %m:@xlarge %w:research.71.linker