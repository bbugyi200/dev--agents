# Chat History - ace-run (jw--code)

- **TIMESTAMP:** 2026-12-18 16:52:16 EST
- **MODEL:** muse/muse-spark-1.3-contributor
- **AGENT:** jw--code

## Prompt

%model:@small
#gh:gh_bbugyi200__dev @plan:202612/dev_tailnet_readme_links.md

The above plan has been reviewed and approved. Implement it now.

%macros_enabled:false
Reviewer decisions for this plan (final · reviewer via ACE):
- memory_public_research_links = yes 🧠. Memory edits are authorized for public_research_links.md only. Context: "Update public_research_links.md to carve out dev's README companion link to bbugyi200/tailnet?".
No other memory note may be edited.
Implement only the branches selected above.
%macros_enabled:true


## Response

Done. Both READMEs now link each other with matching `Related projects` sections, and the memory exception is in place.

- [dev `README.md`](/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/README.md): `tailnet` row is a live link tagged _(private)_, with a `> [!NOTE]` 404/access callout pointing to `#public-repository-research`; `Choosing a project` links consistently. No hostnames added.
- [tailnet `README.md`](/home/bryan/.local/state/sase/workspaces/bbugyi200/dev/dev_10/sase/repos/external/projects/tailnet/README.md): new `Related projects` section (dev/nut/roost with _(public)_ tags) above nested `### Public development research`; relative `hosts/...` paths verified to exist.
- `sase/memory/public_research_links.md`: ban now scopes to research reports and covered repo docs, with dev's README as the sole companion-link exception; `sase memory init` republished.

Verified with `prettier --check` and `git diff --check` clean in both checkouts. Commits declared for `main` and `external:tailnet` via `/sase_final`.
