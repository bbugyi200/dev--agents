- **AGENTS:**
  - [bbugyi200.apollo.research.80.image](https://github.com/bbugyi200/dev--agents/blob/main/agents/bbugyi200.apollo.research.80.image/README.md)

%id(image, clan=research.80) %m:gpt-6-astra %wait:research.80.final %q(1.5x, w=0.25)
#gh:gh_bbugyi200__dev #fork:research.80.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}

- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }}
  path={{ a.path }} ref={{ a.ref }} {% endfor %}

#research/diagrams
