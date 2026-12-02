- **AGENTS:**
  - [bbugyi200.apollo.research.7b.mus](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7b.mus/README.md)

%id(mus, clan=research.7b) %m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli You are researcher mus in a 5-researcher swarm. The other
researchers, `research.7b.cdx`, `research.7b.cld`, `research.7b.grk`, `research.7b.gem`,
are independently investigating the same request and will write their own self-named
reports ending in `__cdx.md` and `__cld.md` and `__grk.md` and `__gem.md`. Your report
will end in `__mus.md`.

Conduct your research independently and form your own conclusions. Do NOT attempt to
locate, open, read, or otherwise consult the other researcher's report from this swarm,
even if it becomes available before you finish. Do not obtain that peer's findings
indirectly through its chat transcript, summaries, or requests to the peer. You may
independently use the same external sources, shared input material, and unrelated prior
research. You may check filenames or file existence to avoid overwriting your own
output, but do not inspect the peer's report contents. If you encounter its filename,
leave the report alone. The lead researcher will read every report and synthesize their
findings after you have all finished.

The capture panel is way too slow. I would like to make it faster.

- In particular, completion (e.g. of tasks when using `+` or of task types when using
  `#` or `=`, for example) and preview (of the new tasks / task links that will be
  added, for example) is much slower than it needs to be.
- As a part of this change, we should add an excellent decision memory that helps make
  sure that future agents keep performance in mind when working on the capture panel.

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.
#research(suffix=mus)
