# Session: dev-34.cdx

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [dev-34](../users/bbugyi200/machines/apollo/hoods/dev-34/README.md) / dev-34.cdx

Owner: `bbugyi200.apollo` · Hood: `dev-34` · Members: 3

## Lineage

```mermaid
flowchart TD
  n0["dev-34.cdx--0 [completed]"]
  n1["dev-34.cdx--1 [dismissed]"]
  n0 --> n1
  n2["dev-34.cdx--mon [failed]"]
  n0 --> n2
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-0"></a>0 | dev-34.cdx--0 | completed | gpt-6.3-astra / codex | 2026-12-28T18:29:42.577764+00:00 → 2026-12-28T18:50:41.433296+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-34.cdx--0/prompt.md) | [Chat](../agents/bbugyi200.apollo.dev-34.cdx--0/chat.md) |
| <a id="member-1"></a>1 | dev-34.cdx--1 | dismissed | gpt-6.3-astra / codex | 2026-12-28T14:25:57.260433 → 2026-12-28T14:28:58.356917 | 0 | [Prompt](../agents/bbugyi200.apollo.dev-34.cdx--1/prompt.md) | — |
| <a id="member-mon"></a>mon | dev-34.cdx--mon | failed | gpt-6.3-astra / codex | 2026-12-28T18:49:22.703774+00:00 → 2026-12-28T19:13:23.174480+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.dev-34.cdx--mon/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| 1 | `artifacts` | \[{kind: markdown, label: research:202612/bob\_agent\_status\_after\_phase\_retries\_\_cdx.md, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261228141222/bob\_agent\_status\_after\_phase\_retries\_\_… |

#### artifacts

**Role:** `1`

```yaml
- kind: markdown
  label: research:202612/bob_agent_status_after_phase_retries__cdx.md
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261228141222/bob_agent_status_after_phase_retries__cdx-635c6f166ef7.md
  ref: file:explicit:bef0b8e99bb0dd7cf082f883
  source_path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_12/sase/repos/research/202612/bob_agent_status_after_phase_retries__cdx.md
```

Values are truncated for display; see each member's agent meta.json for the full values.

## Neighbors

| Agent | Relation | State |
|---|---|---|
| [dev-34.cld](../agents/bbugyi200.apollo.dev-34.cld/README.md) | dev-34 hood | completed |
| [dev-34.final](../agents/bbugyi200.apollo.dev-34.final/README.md) | dev-34 hood | dismissed |
| [dev-34.gem](../agents/bbugyi200.apollo.dev-34.gem/README.md) | dev-34 hood | completed |
| [dev-34.grk](../agents/bbugyi200.apollo.dev-34.grk/README.md) | dev-34 hood | completed |
| [dev-34.image](../agents/bbugyi200.apollo.dev-34.image/README.md) | dev-34 hood | dismissed |
| [dev-34.linker](../agents/bbugyi200.apollo.dev-34.linker/README.md) | dev-34 hood | dismissed |
| [dev-34.plan](../agents/bbugyi200.apollo.dev-34.plan/README.md) | dev-34 hood | dismissed |
