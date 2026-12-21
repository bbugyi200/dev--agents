# Session: k5

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [apollo](../users/bbugyi200/machines/apollo/README.md) / [k5](../users/bbugyi200/machines/apollo/hoods/k5/README.md) / k5

Owner: `bbugyi200.apollo` · Hood: `k5` · Members: 2

## Lineage

```mermaid
flowchart TD
  n0["k5--review [completed]"]
  n1["k5--plan [completed]"]
  n0 --> n1
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | k5--review | completed | gpt-6.3-astra / codex | 2026-12-21T12:05:46.030591+00:00 → 2026-12-21T12:17:37.490239+00:00 | 0 | — | [Chat](../agents/bbugyi200.apollo.k5--review/chat.md) |
| <a id="member-plan"></a>plan | k5--plan | completed | opus / claude | 2026-12-21T11:55:51.929822+00:00 → 2026-12-21T12:17:37.490239+00:00 | 0 | [Prompt](../agents/bbugyi200.apollo.k5--plan/prompt.md) | [Chat](../agents/bbugyi200.apollo.k5--plan/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: markdown, label: research:202612/sase\_blocks\_user\_guide.md, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261221065517/sase\_blocks\_user\_guide-ec8e45fb5001.md, ref: file:explici… |
| review | `artifacts` | \[{kind: markdown, label: research:202612/sase\_blocks\_user\_guide.md, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261221070539/sase\_blocks\_user\_guide-1311bc353ddf.md, ref: file:explici… |

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: research:202612/sase_blocks_user_guide.md
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261221065517/sase_blocks_user_guide-ec8e45fb5001.md
  ref: file:explicit:9d5cef19881f24aef90f06ca
  source_path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/sase/repos/research/202612/sase_blocks_user_guide.md
```

#### artifacts

**Role:** `review`

```yaml
- kind: markdown
  label: research:202612/sase_blocks_user_guide.md
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261221070539/sase_blocks_user_guide-1311bc353ddf.md
  ref: file:explicit:c520a16abce6f7d40c69192b
  source_path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/sase/repos/research/202612/sase_blocks_user_guide.md
```

Values are truncated for display; see each member's agent meta.json for the full values.
