# Session: dev-2a

[Agent Hoods](../README.md) / [bbugyi200](../users/bbugyi200/README.md) / [athena](../users/bbugyi200/machines/athena/README.md) / [dev-2a](../users/bbugyi200/machines/athena/hoods/dev-2a/README.md) / dev-2a

Owner: `bbugyi200.athena` · Hood: `dev-2a` · Members: 2 · Bead: [dev-2a](https://github.com/bbugyi200/dev--beads/blob/main/pages/dev-2a/README.md)

## Lineage

```mermaid
flowchart TD
  n0["dev-2a--review [completed]"]
  n1["dev-2a--plan [completed]"]
  n0 --> n1
```

The diagram is an optional enhancement; the ordered table below contains the same lineage in accessible text.

| Role | Agent | State | Model / provider | Timing | Commits | Prompt | Chat |
|---|---|---|---|---|---:|---|---|
| <a id="member-review"></a>review | dev-2a--review | completed | gpt-6.3-astra / codex | 2026-12-26T19:03:33.178907+00:00 → 2026-12-26T19:19:13.962827+00:00 | 0 | — | [Chat](../agents/bbugyi200.athena.dev-2a--review/chat.md) |
| <a id="member-plan"></a>plan | dev-2a--plan | completed | opus / claude | 2026-12-26T18:49:15.009077+00:00 → 2026-12-26T19:19:13.962827+00:00 | 0 | [Prompt](../agents/bbugyi200.athena.dev-2a--plan/prompt.md) | [Chat](../agents/bbugyi200.athena.dev-2a--plan/chat.md) |

## Variables

| Role | Variable | Value |
|---|---|---|
| plan | `artifacts` | \[{kind: markdown, label: research:202612/bob\_macro\_agnostic\_recipes.md, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261226134851/bob\_macro\_agnostic\_recipes-562460a9f4cc.md, ref: file… |
| review | `artifacts` | \[{kind: markdown, label: research:202612/bob\_macro\_agnostic\_recipes.md, path: /home/bryan/.sase/artifacts/agents/gh\_bbugyi200\_\_dev/20261226140328/bob\_macro\_agnostic\_recipes-502ab7d028e9.md, ref: file… |

#### artifacts

**Role:** `plan`

```yaml
- kind: markdown
  label: research:202612/bob_macro_agnostic_recipes.md
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261226134851/bob_macro_agnostic_recipes-562460a9f4cc.md
  ref: file:explicit:4678f5ef0fd9a7ff89d4a464
  source_path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/research/202612/bob_macro_agnostic_recipes.md
```

#### artifacts

**Role:** `review`

```yaml
- kind: markdown
  label: research:202612/bob_macro_agnostic_recipes.md
  path: /home/bryan/.sase/artifacts/agents/gh_bbugyi200__dev/20261226140328/bob_macro_agnostic_recipes-502ab7d028e9.md
  ref: file:explicit:746cca83b71591317bbb2921
  source_path: /home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_11/sase/repos/research/202612/bob_macro_agnostic_recipes.md
```

Values are truncated for display; see each member's agent meta.json for the full values.
