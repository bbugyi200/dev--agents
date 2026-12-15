#gh:gh_bbugyi200__dev %m:claude/claude-fable-5 You are the subtask-1 planner in the ^bob handoff chain (attempt 2, dev project).
Governing plan: plan:202612/bob_handoff_chain_dev.md - read it first with: sase
artifact read plan:202612/bob_handoff_chain_dev.md "chain planner needs the governing
plan". Also read the ^bob anchor block in ~/bob/sase.md ("Clean up and finish
sase-bob!"). You run on claude/claude-fable-5. Apply the governing plan's bind_bob
behavior to yourself now.

Your job: author, validate, and propose (with your /sase_plan skill, then "sase plan
propose") the plan for subtask 1 ONLY: rename the GitHub repo bobs-org/bob-sase to
bobs-org/sase-bob and give it the GitHub repository topic sase--plugin so it appears
in the TUI plugin catalog. Key facts already verified, with sources, are in the
governing plan's Context: the catalog topic is sase--plugin (singular) even though the
vault task writes "sase--plugins label"; bob-sase is a registered SASE project whose
registration lives in the chezmoi-managed global sase config (open chezmoi with
/sase_repo); GitHub renames leave redirects, but local clones, hidden sidecar clones,
chezmoi config, and plugin install state do not follow automatically; the beads-2 epic
built this plugin, its land agents were running when the chain was planned, and open
task bead beads-8 works in this same repo - so verify live state (sase bead read
beads-2 beads-8; /sase_agents_status) and choose your own timing precondition or
approval wait.

Decide inside your plan, as reviewer decisions where the answer is reviewer-worthy:
whether internal names (Python package/dist name, plugin id, the "sase bob" command
mount, project key/tag/display name) rename too or only the repo + registration; how
gated gh mutations are sequenced (honor decisions:gates-never-block and
decisions:host-owned-completion); and which memory notes in the projects you touch
mention bob-sase and need corrections governed by /sase_memory_write.

HARD REQUIREMENT - chain continuation, one subtask at a time: your plan's final step,
owned by whichever vehicle verifies the landed rename (coder or gate follow-up), is
hop 2: start the subtask-2 planner by following the governing plan's "Hop protocol"
section exactly (pre-flight at turn start, token plan2, model claude/claude-fable-5,
reason "plan ^bob subtask 2 (beads lineage rename)", run_fallback = fallback), with a
body that is the governing plan's "Prompt P2" section copied verbatim. Copy the Hop
protocol's commands into your plan so your vehicle needs no other source. That hop
must not happen before subtask 1 is verifiably done. Implementation starts only after
Bryan approves your plan through the PlanApproval gate.