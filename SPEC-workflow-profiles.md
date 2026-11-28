# Spec: workflow-profiles

**Status:** Active — originally approved on 2026-10-10; current requirements reflect the approved simplification. Original acceptance experiments remain historical evidence, not a universal workflow.
**Module:** workflow-profiles.
**Parent:** [approved capability map](CAPABILITY-MAP-agent-team.md).
**Tracking:** [issue 35](https://github.com/skunklabs-uk/agent-os/issues/35).
**Language:** English is authoritative by explicit user instruction; the Italian conversation version is a review translation.

## Objective

Let the user choose Osmani or Matt Pocock guidance when useful, and preserve explicit preferences, source identity and relevant mission context across delegation and reconnection. Profile selection is optional: completing the mission does not require an exclusive-author workflow or a profile-selection ceremony.

This specifies behavior and a contract. It does not select the runtime, UI, hosting or MCP transport.

## Assumptions and verified context

- A profile is a mission-level preference, not an installation-wide restriction or permission grant.
- On resume, preserve explicit user choices. Explain changes that materially affect approved outcomes or commitments; ordinary compatible skill selection is autonomous.
- Repository authority, user decisions, branch policy and economic limits apply regardless of profile.
- Reuse skills from codex-skills and upstream sources with honest attribution; do not copy or rename originals to hide their identity.
- The original experiment pinned Osmani to 1401c8b8030e023baeebb31781a6653fe8e93026 and Pocock to 24fe0ef7737efae15c87225755e9f6f5965e4888. Preserve those pins for reproducing its evidence; identify the actual applicable source for current work rather than silently substituting upstream HEAD in a pinned task.
- Osmani's imported alias osmani-test-driven-development retains internal name test-driven-development, which collides with Superpowers. Name alone is insufficient identity.
- Existing configuration and authoritative instructions may satisfy this capability. No custom router or separate catalog is presumed necessary.

## Functional requirements

1. Honor an explicit mission profile when provided, and recover it on resume. Without one, use relevant available guidance; ask only when the choice materially changes a decision the user must make.
2. Identify invoked skills by their actual author/repository, revision where relevant and path. Compatible guidance from different authors may be combined transparently; external MCP tools and native runtime facilities are not methodological skills.
3. Use upstream instructions for the task they actually serve, subject to current user and repository authority. Do not turn their full phase sequence, catalog or optional artifacts into universal requirements. Honor genuine approval, security, permission, licensing, cost and branch-policy constraints.
4. Use the relevant router or originating guidance when it helps locate a skill. Osmani and Pocock workflows remain available approaches, not compulsory chains or mutually exclusive catalogs.
5. Give delegated agents relevant guidance, approved scope, dependencies and authoritative pointers. Judge returns by the actual work and evidence, not author purity or completed forms.
6. Explain material departures from explicit commitments with enough rationale and evidence to understand their impact. Do not demand a deviation dossier for ordinary reversible choices or misattribute another author's work.
7. Select review, retrospective and skill inventory according to actual risk, a concrete learning need or explicit requirements. They are not universal mission gates.
8. Missing skills, incompatible invocation or unmet prerequisites block only the dependent action. Disclose the limitation and continue independent authorized work; use a suitable authorized alternative without claiming it is the unavailable skill.
9. Preserve sufficient context for recovery in the existing authoritative mission artifact. A fixed schema, extra database or ledger is unnecessary.

## Provider boundary

team-execution consumes any explicit profile preference, relevant source references, approved scope/artifact pointers and actual pending constraints.
It returns performed work, sources where relevant, evidence, remaining limits and the next useful authorized action.

This is a semantic contract, not a JSON/API design. mobile-control and mcp-access must not define competing copies of mission profile/state.

## Tech stack and commands

This is an approved Markdown behavioral specification in Agent OS. Bounded verification uses OMP18.8.7 native CLI configuration and the existing MISSION.md artifact; the exercised configurations, commands and preserved results are recorded in [workflow-profiles evidence](tasks/workflow-profiles-evidence.md). This acceptance experiment does not select or replace the production Codex/Developer Workspace runtime.

For a local checkout with origin/main and the specification branch:
```bash
git diff --check origin/main...HEAD
git diff origin/main...HEAD -- CAPABILITY-MAP-agent-team.md SPEC-workflow-profiles.md
```
Build, lint, application test and dev-server commands are not applicable to this documentation-only artifact. For executable changes, select relevant commands from the authorized implementation's actual stack.

## Project structure and style

- CAPABILITY-MAP-agent-team.md: approved boundaries and specification index.
- SPEC-workflow-profiles.md: this module's behavioral source.
- Existing requirements/ and rfcs/: governing sources; this module does not overwrite them.
- Bounded configuration/artifact paths, commands and results: the [accepted outcome source](tasks/workflow-profiles-evidence.md#accepted-outcome-and-closeout). Further executable changes remain within their own authorized scope.

Use stable kebab-case ids and preserve upstream identifiers. Keep context in the existing mission artifact without imposing a new runtime schema.

## Verification and historical acceptance

Verify changed behavior with small real scenarios: preserve explicit preferences across delegation/recovery; resolve ambiguous skill names by actual identity; distinguish performed from unavailable actions; continue independent work when a real prerequisite blocks another action; retain enough evidence to understand the result.

The original bounded experiment exercised one mission per author, exclusive catalogs, exact source pins, profile propagation, gate recovery and declared deviations. Its accepted observations, corrected proofs, limitations and failures remain in the [outcome record](tasks/workflow-profiles-evidence.md#accepted-outcome-and-closeout). They establish only the paths exercised, not arbitrary future configurations or mandatory author isolation, inventories, retrospectives or review ceremonies.

## Boundaries

Apply [RFC-0001](rfcs/RFC-0001-principles.md) and current repository authority. Profiles organize guidance; they cannot grant permissions, replace branch policy, fabricate runtime evidence or silently alter an explicitly pinned task.

Within approved scope, use proportionate judgment and reversible action. Ask only for a material decision outside existing authority; a guidance gap does not stop unrelated authorized work.

## Scope and historical approval

The completed plan demonstrated native OMP discovery/configuration, delegation and artifact/gate recovery in the documented bounded experiment without custom orchestration. The user accepted that scope at Checkpoint B. No production runtime, client, hosting or transport was selected by those proofs.

Changing the existing Codex/Developer Workspace contract requires reconciliation of REQ-0001 and affected Active sources within authorized scope. This module does not itself replace that architecture.

Original specification approval did not authorize a custom implementation, source migration, merge or deployment. Subsequent bounded acceptance and conditional merge authority remain in the outcome record; deployment and production runtime replacement remain unauthorized. Historical phase gates do not become new universal requirements through this record.

## Sources

- [Osmani router](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/using-agent-skills/SKILL.md).
- [Osmani spec workflow](https://github.com/addyosmani/agent-skills/blob/1401c8b8030e023baeebb31781a6653fe8e93026/skills/spec-driven-development/SKILL.md).
- [Pocock engineering catalog](https://github.com/mattpocock/skills/blob/24fe0ef7737efae15c87225755e9f6f5965e4888/skills/engineering/README.md).
- [Import identities](https://github.com/skunklabs-uk/codex-skills/blob/main/config/global-skill-upstreams.tsv), read on 2026-10-10, blob 7fcc32d29bc19f655a8fbad5486b6212f8c4baf0.
- [AGENTS.md](AGENTS.md), [REQ-0001](requirements/REQ-0001-software-factory.md), [RFC-0001](rfcs/RFC-0001-principles.md).
