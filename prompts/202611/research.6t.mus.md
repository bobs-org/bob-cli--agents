- **AGENTS:**
  - [bbugyi200.apollo.research.6t.mus](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.6t.mus/README.md)

%id(mus, clan=research.6t) %m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli You are researcher mus in a 5-researcher swarm. The other
researchers, `research.6t.cdx`, `research.6t.cld`, `research.6t.grk`, `research.6t.gem`,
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

I would like to add support for a new `%f` (fresh) directive to captures.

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
- #beau

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.
#research(suffix=mus)
