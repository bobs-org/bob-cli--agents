- **AGENTS:**
  - [bbugyi200.athena.research.bob-cli-13n.image](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13n.image/README.md)

#gh:gh_bobs-org__bob-cli %id(image, clan=research.bob-cli-13n) %m:codex/gpt-6.3-astra
%wait:research.bob-cli-13n.final %q(1.5x, w=0.25) #fork:research.bob-cli-13n.final
#research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
