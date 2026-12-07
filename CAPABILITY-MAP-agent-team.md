# Capability Map: Mobile-controlled IT agent team

**Status:** Active — approved by the user on 2026-10-10.
**Tracking:** [Agent OS issue 35](https://github.com/skunklabs-uk/agent-os/issues/35).
**Language:** English is authoritative for these artifacts, as explicitly requested by the user. Italian review translations are provided in the conversation.

## Objective

Take an idea through clarification, design, implementation, verification, review and release with a specialized agent team that the user can supervise from a tablet or phone.

## Modules

These are functional boundaries, not a mandate for separate services, pods or always-running agents.

| Module id | Responsibility | Depends on |
|---|---|---|
| workflow-profiles | Optional Osmani/Pocock guidance; preserve explicit preferences and actual source identity across delegation and recovery | — |
| team-execution | Accountable coordination, relevant specialists, safe independent work, durable results, proportionate verification/review, functional acceptance and authorized release/closeout | workflow-profiles |
| mobile-control | Start/resume work, inspect coordinator and specialist progress, answer questions, interrupt/steer and approve from a mobile browser | team-execution |
| mcp-access | Delegate work, inspect status/results and interrupt through a compatible MCP client; determine v1 inclusion through actual feasibility analysis | team-execution |

Logical order: workflow-profiles → team-execution → mobile-control and mcp-access.
Assess MCP feasibility during specification without waiting for mobile implementation. This order does not defer MCP by default.

## Team responsibilities

The coordinator reads the mission and relevant current authority, assigns work, manages dependencies and keeps the existing tracker useful. Honor explicit user preferences without imposing an exclusive-author workflow. Verify the repository access needed for actual operations.

Relevant responsibilities cover PM, analysis, architecture, UX/UI, development, testing and DevOps; they need not each be separate agents. Run independent activities concurrently with safe write ownership. Multiple active workstreams may coexist; serialize only actual shared-write or integration conflicts.

Check the original functional need and error paths. Use security/privacy expertise for relevant authentication, credentials, personal data, exposed services and permissions; DevOps includes reliability, observability and rollback. Data/performance expertise is conditional.

Independent review is available when required by branch policy, acceptance criteria or material risk. It examines the relevant requirement, exact revision/diff and evidence without inheriting the implementer's verdict; refresh it for material corrections. Neither independent review nor a dedicated reviewer is mandatory for every change.

Keep affected authoritative sources current at closeout. Retrospectives and complete skill inventories serve concrete learning questions or explicit requests, not universal completion gates. Propose process changes only for evidenced gaps; preserve genuine approval and authority constraints.

## Cross-cutting constraints

Prefer homelab only with proportionate implementation/operating effort. Choose a new project or Waypoint/waypoint-db after reality-check. GitHub retains durable project context. Do not automate ChatGPT UI through unsupported mechanisms or presume an MCP endpoint is usable from the user's actual client.

## Specification index

- [workflow-profiles](SPEC-workflow-profiles.md): Active behavioral authority; bounded module acceptance is recorded in the outcome source below.
- [team-execution](SPEC-team-execution.md): Active specification. Historical [bounded native execution evidence and selected-profile inventories](tasks/team-execution-evidence.md) retain the original experiments, not recurring procedures. The sandbox's exact-head final review is [Task50](https://github.com/skunklabs-uk/agent-os/issues/50). The real Osmani pilot is merged and closed with an explicitly accepted evidence-retention exception; [its owning closeout decision](https://github.com/skunklabs-uk/waypoint-db/issues/20#issuecomment-6116611891) records the outcome and limits. A separate [positive Pocock delivery](tasks/team-execution-evidence.md#positive-pocock-delivery--iwant523) was observed on IWANT#523. Final review at9559131 had no remaining findings; on 2026-10-12 the Product Owner accepted the bounded module and authorized Agent OS documentation PR/merge.
- Mobile control and MCP access: [mission #35](https://github.com/skunklabs-uk/agent-os/issues/35) remains open. The separate upstream OMP UI in [Homelab #2095](https://github.com/skunklabs-uk/homelab/issues/2095) was retired; its closeout does not demonstrate mobile team control or MCP access. [Homelab #2098](https://github.com/skunklabs-uk/homelab/issues/2098) records the bounded adoption of Multica. For current operation and remaining rollout work, see [Homelab current state](https://github.com/skunklabs-uk/homelab/blob/main/doc/current-state.md) and [#2626](https://github.com/skunklabs-uk/homelab/issues/2626).

The accepted workflow-profiles and team-execution outcomes and their bounded evidence remain in their module outcome sources. The completed execution plan is archived. The retired Homelab #2095 UI does not establish acceptance of Agent OS mobile-control/mcp-access. No complete MVP acceptance, IWANT main merge, production or deployment is inferred; mission35 stays open.

## Process trace

The original issue was created after interview-me/idea-refine before specification, acknowledged then as a sequencing deviation. Map and module approvals subsequently followed the original Osmani process. This history does not impose that phase sequence on current work. Map approval alone does not authorize module implementation, merge or deployment.

## Ambito del ritiro e stato corrente

Il 16 ottobre 2026 il Product Owner ha autorizzato la dismissione del vecchio
progetto omp-web e della sua infrastruttura dedicata, dopo il confronto con le
capacità native.
Non sono più richiesti manutenzione del fork, npm, bundle desktop, updater,
integrazione MCP dedicata o onboarding di runner per questi canali.

Quella decisione riguarda esclusivamente il vecchio fork, i relativi asset e
l'infrastruttura dedicata; non chiude la missione generale #35. L'8 novembre
2026 il Product Owner ha autorizzato in Homelab #2095 un percorso nuovo e
distinto: UI upstream mantenuta per OMP, alternativa ai tre accessi SSH.
La distinta UI è stata successivamente ritirata: #2095 è chiusa con evidenza
del ritiro. Nessuna delle due iniziative è riattivata; mission35 resta aperta
per la propria DoD più ampia. Lo stato operativo è linkato sopra.
