# Spec: team-execution

**Status:** Active behavioral authority — specification approved on 2026-10-10; bounded module outcome accepted on 2026-10-12. The requirements below reflect the approved simplification. [Acceptance, evidence and retained limits](tasks/team-execution-evidence.md#direct-product-owner-acceptance-and-current-authority) preserve the historical delivery decisions, not a universal execution checklist.
**Module:** team-execution.
**Parent:** [approved capability map](CAPABILITY-MAP-agent-team.md).
**Dependency:** [workflow-profiles](SPEC-workflow-profiles.md), accepted in its documented bounded scope.
**Tracking:** [mission35](https://github.com/skunklabs-uk/agent-os/issues/35).
**Historical method:** Osmani at1401c8b8030e023baeebb31781a6653fe8e93026; Pocock was exercised separately. These sources do not impose an exclusive-author workflow on every mission.
**Language:** English is authoritative by user instruction; product-owner summaries are in Italian.

## Objective

Give the user one accountable mission coordinator who turns approved work into verified changes using relevant specialists and proportionate judgment. Continue independent authorized work through local blockers, preserve product decisions and delivery authority, and avoid repetitive handoffs.

Prefer eliminating unnecessary coordination, then existing guidance and native runtime facilities. A small project prompt or reusable skill is justified only by a concrete gap those options cannot cover.

## Confirmed inputs and limits

- The approved capability map places this module after workflow-profiles and before mobile-control/mcp-access.
- The workflow-profiles [outcome](tasks/workflow-profiles-evidence.md#accepted-outcome-and-closeout) proves native profile propagation, read-only observation concurrency and bounded gate/recovery behavior. It does not prove isolated implementation workers, full delivery, mobile/MCP, interactive setup or inviolable enforcement.
- The original [mission35 clarifications](https://github.com/skunklabs-uk/agent-os/issues/35#issuecomment-6098056024) and [candidate assessment](https://github.com/skunklabs-uk/agent-os/issues/35#issuecomment-6099400149) explain the original review, retrospective and inventory experiments. Those procedures are not universal requirements after the approved simplification. The assessment of mission-team v0.3 was not implementation approval; its ZIP and reported hashes are assessment provenance, not fresh local validation.
- OMP18.8.7 atb07a1c146d0d12cfc855a2c65d52f892ef319040 was the investigated runtime. Verify the actual runtime and relevant capabilities before relying on version-specific behavior.
- The Active REQ-0001 Codex/Developer Workspace contract remains unchanged. This module cannot silently migrate that consumer or authorize other repositories.

## Functional requirements

1. **Accountable coordination.** Read the original mission and relevant current authority. Reuse the existing mission record for scope, ownership, dependencies, material decisions, evidence and unfinished work. Keep enough context for recovery without imposing a form or parallel ledger. Distinguish observations, inferences and unknowns.
2. **Relevant responsibilities.** Use specialists only where they add value: analysis/functional acceptance, architecture, development, UX/UI, QA and DevOps; security/privacy, data and performance depend on actual risk. A responsibility need not be a separate agent. Small work does not require a team, spec or checkpoint.
3. **Guidance without workflow lock-in.** Honor explicit user choices and applicable project rules. Reuse relevant skills with honest source/version identity; guidance from different authors may be combined when useful and compatible. A profile is not an exclusive catalog or a new source of authorization. Explain a material departure from an approved commitment, not every tactical choice.
4. **Actual invocation and setup.** Use only supported runtime actions. A user-only invocation or missing setup blocks the action that needs it, not unrelated preparation or implementation. Give the user the precise remaining action when their participation is necessary; never claim an invocation or capability that was not observed.
5. **Independent work and ownership.** Identify task dependencies, permitted writes and integration ownership. Run independent tasks concurrently when safe; settle only the contracts they actually share. Isolate writers where necessary, or serialize overlapping edits. Multiple active workstreams are allowed; there is no single-wave restriction.
6. **Real workers and returns.** Use actual agents when delegation helps, never simulated workers or reviews. Return changed paths/revisions, checks actually run, unresolved findings and useful next actions. The coordinator resolves inconsistencies and verifies the affected integrated result. Duration alone does not prove concurrency.
7. **Implementation and functional acceptance.** Check the original need and relevant error paths, not just technical test success. Use the smallest meaningful checks for the changed behavior and its callers, including test-first work where applicable. Documentation work does not need fabricated application builds or TDD evidence.
8. **Review where warranted.** Use independent review when required by branch policy, the mandate or material risk; otherwise targeted self-review may suffice. Reuse an independent verdict that still covers the exact result, evidence and criteria. For a new review, give a separate reviewer a fresh session with the exact artifact/revision, original mandate, authoritative sources and relevant evidence, not the author's transcript or conclusions. State whether the reviewer can see the prior discussion: independence from authorship is not blindness, and a separate session does not prove security isolation. The implementer may contest findings with evidence. Resolve or explicitly accept material findings within the applicable authority before delivery; refresh the review if a change invalidates its verdict.
9. **Delivery authority.** Honor actual branch policy, required checks, permissions and applicable review on the final revision. Do not merge with failed/unknown required checks, stale required review or missing authorization. Absent CI is not green CI. Existing delegation can authorize PR and merge without repeated confirmation; new spending remains subject to RFC-0001.
10. **Separate deployment.** After an authorized merge, report the exact merge revision and proportionate smoke evidence where applicable. Deployment requires distinct explicit user authorization after the smoke test; continue or merge is not production permission. Documentation delivery does not invent a deployed application.
11. **Recovery and continuation.** Recover scope, relevant guidance, worker results, ownership and unresolved prerequisites from authoritative artifacts. Resume the next authorized action without mechanical confirmation. Block only dependent work; continue independent work. Saved results do not prove interrupted processes remain alive. State limits of artifact-only recovery honestly.
12. **Proportionate closeout.** Match the mission's completion criteria to the smallest sufficient checks on the exact delivered result. Record the outcome, evidence, unproven claims and any decision still reserved to its owner in the existing mission record. Reconcile affected authoritative sources and lifecycle states; retire only obsolete mission-owned resources without losing evidence or disturbing concurrent work. If an indispensable check, decision or cleanup remains, state what would unblock it and keep the affected work open. A retrospective or full skill inventory is useful only for a specific question, recurring problem or explicit request; neither is a universal completion gate. Propose process changes only for evidenced gaps, without automatically editing global rules.

## Choosing an execution path

- **Execute directly** when the result and verification are clear, one writer is sufficient, and no separate dependency or material risk changes the order. Reuse the mission issue; do not create a spec, ticket graph, or worktree just to follow a method.
- **Specify or slice only where it changes execution.** Clarify material uncertainty about outcomes, interfaces, or authority in the existing source. For work with real dependencies, cut independently verifiable end-to-end slices, test the riskiest assumption early, and start only slices whose prerequisites are met. Record dependencies and ownership in the authoritative GitHub issue. Check active sessions and runs in the execution environment before assigning work; do not duplicate the backlog. Use `to-tickets` and `implement-spec` as optional techniques when authorized and available; do not import their tracker or branch workflow by default.
- **Delegate for expertise or independent progress.** Give each writer a disjoint surface, or serialize overlapping writes. Before an irreversible step, recheck any writer or prerequisite that can invalidate the plan. If a concurrent change overtakes the planned action, verify what actually happened and replan the remainder rather than replaying the action. A separate session provides a separate context, not a separate checkout. A workdir is a filesystem location; a Git worktree separates checked-out files but shares repository metadata. Concurrency means runs actually overlap. None of these alone establishes an OS, filesystem, or credential security boundary.
- **Use the runtime you have.** Check the relevant skill's source and revision, installation, discovery, and invocation rules separately. Use incremental implementation, test-first development, systematic debugging, or isolated workers only where the work benefits and the runtime supports them. Do not assume OMP and Codex behave alike.

## Native-first decision boundary

Prefer deletion, reuse, native facilities and standard tools before minimal custom coordination. Add an artifact only when it solves a concrete uncovered failure; explain why simpler alternatives are insufficient and what maintenance it introduces. No custom router, database, policy engine, relay or persistent service is selected here.

Agent OS owns this specification and mission. A global skill belongs in its owning skills repository only within authorized scope. A pilot requires an authorized repository and slice. Candidate assessments do not authorize other-repository writes, new repositories, services, VMs or homelab changes.

## Commands and project structure

This phase changes Markdown only. Existing executable checks:

```bash
git diff --check origin/main...HEAD
git diff origin/main...HEAD -- SPEC-team-execution.md CAPABILITY-MAP-agent-team.md
```

There is no application build, test or dev-server command for this specification. Verify relevant runtime commands and native isolation/authorization settings before executable trials. Do not invent SDK startup/provider discovery or repeat the rejected hyper.charm.land path. Any authenticated proof uses existing operator login without displaying/copying credentials; missing login blocks only the dependent operation and is not a request for secrets in chat.

- SPEC-team-execution.md: this module's behavioral specification.
- CAPABILITY-MAP-agent-team.md: module boundary/dependency index.
- tasks/workflow-profiles-evidence.md: accepted provider-module outcome and native startup constraints.
- requirements/ and rfcs/: governing Active authority.
- Existing mission issue/tracker: authoritative work state and closeout; reuse it for any further authorized work.

## Handoffs

Use original upstream skill names and actual revisions where relevant. Give workers the goal, owned scope, dependencies, result destination and evidence needed to act independently. Reuse existing task artifacts rather than imposing a new handoff schema.

## Acceptance scenarios and verification strategy

| Scenario | Observable outcome |
|---|---|
| Start a mission | Original requirement, approved scope and relevant responsibilities are understood without a fixed team or compulsory profile-selection ceremony. |
| Implement independent tasks | Actual workers, safe write ownership and integrated results; concurrency is claimed only when observed. |
| One activity is blocked | The dependent action waits for its real prerequisite; authorized independent work continues. |
| A skill or setup is unavailable | The limitation is disclosed accurately; supported alternatives within authority are considered without pretending the missing action ran. |
| Implement a bounded change | The original functional need and affected error paths are checked proportionately. Documentation-only work does not fabricate executable proof. |
| Review or checks reveal a defect | Fix the cause, repeat affected checks and refresh required review; do not bypass branch policy or authorization. |
| Merge and recover work | Exact delivery evidence and durable context support authorized continuation; deployment remains separately authorized. |
| Close the mission | Affected authoritative sources reflect the result and remaining limits, without mandatory retrospective or complete skill inventory. |

Use small real acceptance slices and existing tooling. Preserve relevant original and corrected observations with privacy protection. Runtime inference, CI and repository writes require their existing cost and permission authority; a specification alone does not grant them.

Historical acceptance includes complete selected-profile inventories, source-specific setup/recovery exercises and clean-context final reviews. Their original observations and limits remain in the linked evidence; they are not recurring requirements for every task or mission.

## Boundaries

Apply [RFC-0001](rfcs/RFC-0001-principles.md) for authority, proportionate verification, security, integrity, licensing and costs. Within approved scope, choose local reversible actions autonomously, make consequential uncertainty visible and continue independent work.

This module does not authorize scope expansion, credential migration, global operator changes, wider consumer permissions, spending outside existing limits or deployment. Never fabricate workers, review, CI or acceptance, erase failed proof, or merge against applicable branch policy.

## Approval scope and historical decisions

The original specification approval on 2026-10-10 enabled planning; it did not authorize implementation, other-repository writes, migration, deployment or spending outside existing limits. The later acceptance at9559131 authorized Agent OS documentation PR/merge and subsequent mobile/MCP specification, not IWANT main merge or deployment. The completed execution plan is archived.

Those delivery decisions and retained limits remain historical authority for their bounded outcomes. The requirements above govern current coordination; the original phase sequence, proposed inventory labels and review/retrospective experiments do not create new approval gates.

## Primary sources

- [Osmani specification workflow](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/spec-driven-development/SKILL.md).
- [Osmani skill router](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/using-agent-skills/SKILL.md).
- [Pocock routing/setup/context rules](https://github.com/mattpocock/skills/blob/24fe0ef7737efae15c87225755e9f6f5965e4888/skills/engineering/ask-matt/SKILL.md) and [user-invoked retro](https://github.com/mattpocock/skills/blob/24fe0ef7737efae15c87225755e9f6f5965e4888/skills/engineering/retro/SKILL.md), read as product sources only.
- [OMP native task documentation](https://github.com/can1357/oh-my-pi/blob/b07a1c146d0d12cfc855a2c65d52f892ef319040/docs/tools/task.md); documented features remain candidates until the affected real path is verified.
- [AGENTS](AGENTS.md), [REQ-0001](requirements/REQ-0001-software-factory.md), [RFC-0001](rfcs/RFC-0001-principles.md).
