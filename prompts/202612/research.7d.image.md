- **AGENTS:**
  - [bbugyi200.athena.research.7d.image](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.image/README.md)

%id(image, clan=research.7d) %m:codex/gpt-6.3-astra %wait:research.7d.final %q(1.5x,
w=0.25) #gh:gh_bobs-org__bob-cli #fork:research.7d.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
