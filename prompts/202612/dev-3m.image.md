- **AGENTS:**
  - [bbugyi200.athena.dev-3m.image](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.athena.dev-3m.image/README.md)

#gh:gh_bbugyi200__dev %id(image, clan=dev-3m) %m:codex/gpt-6.3-astra %wait:dev-3m.final
%q(1.5x, w=0.25) #fork:dev-3m.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
