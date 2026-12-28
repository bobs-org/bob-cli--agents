- **AGENTS:**
  - [bbugyi200.apollo.bob-cli-195.image](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-195.image/README.md)

#gh:gh_bobs-org__bob-cli %id(image, clan=bob-cli-195) %m:codex/gpt-6.3-astra
%wait:bob-cli-195.final %q(1.5x, w=0.25) #fork:bob-cli-195.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
