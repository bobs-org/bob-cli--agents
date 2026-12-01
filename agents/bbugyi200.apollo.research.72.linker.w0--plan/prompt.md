#gh:gh_bobs-org__bob-cli I would like to allow the `%c` capture directive to be used in many more
contexts. Can you help me implement this?

- It is fairly limited by what contexts it is allowed to be used in currently.
- See the ~/tmp/screenshots/20261201_083916.png screenshot for an example.
- Review the capture_clip_line_owned.md file in the research sidecar repo for context and inspiration
  before planning. I agree with all of the requirements recommended in that research
  file (except for any sase memory file changes, which should only be implemented if I
  approve them or explicitly asked for them in this prompt), but keep in mind that you
  are responsible for planning and splitting up this work appropriately.
- #beau

#plan %m:@xlarge %w:research.72.linker