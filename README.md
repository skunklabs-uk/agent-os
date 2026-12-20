[🇮🇹 Italiano](README.it.md)

# Software Factory

**Status:** Active. This English README is the authoritative version. An [Italian translation](README.it.md) is available for convenience. Keep it aligned when updating this page. Linked documents retain their original language.

This repository defines and validates a process for AI-assisted software development.

The goal is to reduce repetitive manual work, keep decisions in the repository, and gradually automate only activities that are mature enough, verifiable, and feasible with the available tools.

## Active documents

- [`requirements/REQ-0001-software-factory.md`](requirements/REQ-0001-software-factory.md)  
  The project's original requirement.

- [`rfcs/RFC-0001-principles.md`](rfcs/RFC-0001-principles.md)  
  The founding principles that govern the project.

- [`PROMPT-HANDOFF.md`](PROMPT-HANDOFF.md): concise handoff and model-selection guidance.

## Strategic roadmap

See the [Software Factory roadmap](ROADMAP.md) for cross-project strategic direction and links to the owning missions. It does not duplicate or authorize their execution.

## Retrospectives

[Software Factory in Orca — 20 December 2026](reviews/2026-12-20-retrospettiva-software-factory-orca.md)
(in Italian): why completed tasks did not always lead to completed missions.
Historical findings, not operating instructions.

## Mobile team control

The Product Owner [closed mission #35](https://github.com/skunklabs-uk/agent-os/issues/35#issuecomment-7760011622)
because Orca Mobile meets the need for mobile team control. The
[capability map](CAPABILITY-MAP-agent-team.md) distinguishes this outcome
from MCP access and the scope of earlier module approvals.

## Documents under validation

- [`software-factory.md`](software-factory.md)  
  The Software Factory's minimal functional workflow.

- [`backlog/decision-review-process.md`](backlog/decision-review-process.md)  
  A proposed review process to validate against further use cases.

## Operating rules

Instructions for working in this repository are defined in [`AGENTS.md`](AGENTS.md).

Keep the repository lean. Introduce new documents, directories, workflows, or automation only when they address a real need and cannot be avoided or consolidated.

### Prompt, handoff, and model-selection guidance

[`PROMPT-HANDOFF.md`](PROMPT-HANDOFF.md) is the authoritative policy for useful handoffs and proportionate model selection; generated prompts do not require YAML front matter. Codex can load it as `$CODEX_HOME/AGENTS.md`, and OMP as `RULES.md` in the active agent directory, including named profiles. Use a persistent checkout and preserve existing instructions. The project scaffold refers to the policy but does not synchronize existing projects.

Update the persistent checkout through the repository's normal reviewed workflow; do not remove or move it while instruction paths point to it. Check each runtime's effective home and profile and verify loading in a new session after changes. Existing Codex sessions must be reopened; OMP reloads rules on a new session or `/new` or `/clear`. To remove the installation, first inspect and remove only links created for it, preserving pre-existing instructions. These instructions guide model behavior; they do not enforce it.

#### Distribution evidence and current adoption

The three legacy SSH workers are retired; their shared checkout and home-link reconstruction procedure are historical, not instructions for current workspaces. The previous procedure and its bounded observations remain in [the recorded revision](https://github.com/skunklabs-uk/agent-os/blob/23e88ce70cd722112e28e9969c0a2ca81362e3ca/README.md#prompt-handoff-and-model-selection-guidance) and [PR #70](https://github.com/skunklabs-uk/agent-os/pull/70).

The WSL rollout remains open. The historical README translations disagree about Ubuntu distribution/loading, and the Arch evidence retains unresolved persistence and session references. The bounded observations remain in [PR #74](https://github.com/skunklabs-uk/agent-os/pull/74), [PR #75](https://github.com/skunklabs-uk/agent-os/pull/75) and [PR #77](https://github.com/skunklabs-uk/agent-os/pull/77). This documentation cleanup neither resolves those discrepancies nor verifies current consumers; use the actual installation when adoption is required.

For adoption, inspect the actual persistent checkout and instruction links of the runtime in use, preserve local changes and update through the existing installation mechanism. A merge does not update consumer checkouts or already-running sessions. Verify the loaded policy after adoption; do not reconstruct removed workers or require the old YAML prompt front matter.

## Execution and retired workspace connection

The serial ChatGPT → Codex connection and its `publish_paths`/RETURN protocol are retired ([consumer retirement](https://github.com/skunklabs-uk/homelab/issues/1505), [SSH workspace retirement](https://github.com/skunklabs-uk/homelab/issues/2459)). Do not use that protocol for assignments, publication, or scheduled maintenance. For current agent assignments, use the [strategic roadmap](ROADMAP.md) and follow the owning project's instructions. For Homelab workspace availability and rollout evidence, see [Homelab current state](https://github.com/skunklabs-uk/homelab/blob/main/doc/current-state.md).

Agent OS contains documentation and the bootstrap script [`scripts/init-project.sh`](scripts/init-project.sh), with tests in [`scripts/test-init-project.sh`](scripts/test-init-project.sh). It contains no GitHub Actions workflow or HTTP application. Documentation-only changes need review of the affected content, without bootstrap execution, web preview or the retired RETURN protocol. Operational automation remains in the owning project under the [REQ-0001 scope](requirements/REQ-0001-software-factory.md#ambito).

## Initial scaffold for new repositories

The project scaffold lives in `templates/project/`. It contains the minimum operating rules, the documentation index, a pointer to execution state, and templates for issues, pull requests, and waves.

```text
agent-os
      │ scripts/init-project.sh
      ▼
new local project
      ├── creates directory (if needed)
      ├── git init
      ├── copies templates/project/
      └── independent project
                └── origin (optional)
```

The bootstrap provides a common starting point, not a permanent connection to Agent OS.

Reusable skills are not part of the project scaffold: their authoritative source is the [codex-skills repository](https://github.com/skunklabs-uk/codex-skills). Projects must install them through symlinks using `scripts/install-project.sh` and must not track local copies.

To create a new local project from the scaffold:

```bash
./scripts/init-project.sh /path/to/project
./scripts/init-project.sh --no-prompt /path/to/project
./scripts/init-project.sh --remote git@github.com:user/project.git /path/to/project
```

To preview what would be created without changing the destination:

```bash
./scripts/init-project.sh --dry-run /path/to/project
./scripts/init-project.sh --dry-run --remote git@github.com:user/project.git /path/to/project
```

The script creates the directory if it is missing, runs `git init` if the destination is not already an independent Git repository, and copies all files from `templates/project/`.

The destination is accepted only if it does not exist, is empty, contains only `.git`, or is a project already initialized with the same scaffold files. If contents differ or additional files exist, the script exits with `ERROR` before changing the destination.

The remote is optional. By default, no remote is configured; in an interactive terminal, the script may offer to configure `origin`. `--no-prompt` disables all questions. `--remote` configures `origin` directly with the supplied URL, without creating a remote repository or pushing. The user can also configure `origin` later with standard Git commands.

The script does not create commits or branches, push, or change global Git configuration. Existing remotes in an empty Git repository remain unchanged.

After initialization, copied files belong to the new repository. Future changes to `templates/project/` apply only to new initializations and do not automatically synchronize existing projects.

## Aligning an existing project

Do not overwrite a populated repository with `init-project.sh`. When alignment is authorized, compare the current template with local instructions and applicable project sources; preserve domain-specific constraints and update only the rules affected. A blocked action does not stop independent authorized work.
