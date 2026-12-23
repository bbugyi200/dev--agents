#gh:gh_bbugyi200__dev
%id(image, clan=research.dev-1t) %m:codex/gpt-6.3-astra
%wait:research.dev-1t.final %q(1.5x, w=0.25) #fork:research.dev-1t.final #research/image

The lead researcher's registered report:

{% for a in wait.artifacts if a.kind == "markdown" and a.label and a.label.startswith("research:") %}
- wait_name={{ a.wait_name }} label={{ a.label }} source_path={{ a.source_path }} path={{ a.path }} ref={{ a.ref }}
{% endfor %}

#research/diagrams