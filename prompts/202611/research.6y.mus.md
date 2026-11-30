- **AGENTS:**
  - [bbugyi200.apollo.research.6y.mus](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.6y.mus/README.md)

%id(mus, clan=research.6y) %m:muse/muse-spark-1.3-contributor@xhigh %q(1.5x, w=0.25)
#gh:gh_bobs-org__bob-cli You are researcher mus in a 5-researcher swarm. The other
researchers, `research.6y.cdx`, `research.6y.cld`, `research.6y.grk`, `research.6y.gem`,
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

I would like to add a new, configurable behavior to relation labels that is used with
either a label that is configured as a `complete_labels` label or a label that is
configured as a `cancel_labels` and specifies that any task dependencies on the source
task should be handed off to (i.e. moved to) the destination task.

- I'm thinking that the `cancel_labels`/`complete_labels` config fields should support
  complex values (i.e. `{ label: "verified by", transfer_deps: true }`) for this, but
  I'm not sure if that is the right solution. You should think hard about what the best
  configuration schema for this is.
- As our first use-cases, we should configure the "superseded by", "verified by", and
  "implemented by" relation labels to use this functionality (i.e. transfer source task
  deps to the destination task).
- We should make it very clear on the complete/canceled source task which dependencies
  were moved to the destination task.
- #beau

Can you do some research with the goal of helping me decide the best way to implement
this? Also, critique this plan in general. Is this a good idea? Would you take a
different approach? Make any adjustments to the requirements that you think are
justified but clearly call these out. End your analysis with a recommended solution.
#research(suffix=mus)
