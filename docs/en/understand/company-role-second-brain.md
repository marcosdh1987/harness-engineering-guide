# Company Brain, Role Brain and Second Brain

!!! info "About this page"
    **What you will learn:** how to distinguish knowledge scopes, ownership, and privacy boundaries, and how a brain evolves from passive documentation to proactive assistance.

    **For:** managers, PMs, AI champions, knowledge workers, and teams designing shared context.

    **Read this when:** you are deciding what knowledge should be shared, specialized, or kept personal.

These names describe scopes of context. They do not require four repositories, four products, or a single physical hierarchy.

| Concept | Scope | Ownership | Typical content |
| --- | --- | --- | --- |
| Company Brain | Organizational knowledge | Organization | Policies, decisions, systems, conventions, and trusted sources |
| Team Brain | Team context | Team | Ways of working, current goals, local decisions, and runbooks |
| Role Brain | Functional context | Role or function | Responsibilities, recurring workflows, and role-specific knowledge |
| Second Brain | Personal context | Individual | Notes, projects, sources, preferences, decisions, and learning |

## A composition model

```mermaid
flowchart TB
    BASE["Common base"] --> SHARED["Shared context"]
    SHARED --> ROLE["Role context"]
    ROLE --> PERSONAL["Personal context"]
    BASE -. can be reused with boundaries .-> PERSONAL
```

The layers can be composed logically. They do not have to be implemented as nested repositories. Search, retrieval, connectors, skills, rules, provenance, and security may be shared while the data, access, retention, and owners remain distinct.

## From passive documentation to a proactive Company Brain

A Company Brain does not start proactive, and most should not hurry to become so. The progression below is a conceptual ladder proposed by this guide. Each stage is useful by itself, and each one is the precondition for the next.

```mermaid
flowchart LR
    P["1. Passive documentation<br/>people read it"] --> A["2. AI-enhanced knowledge base<br/>agents read it on request"]
    A --> O["3. Operational Company Brain<br/>skills run governed workflows"]
    O --> R["4. Proactive Company Brain<br/>automations start the work"]
```

| Stage | What it is | Who starts the work | What must exist first | Typical failure if rushed |
| --- | --- | --- | --- | --- |
| 1. Passive documentation | Wikis, shared folders, decision notes | A person who searches | Someone who writes things down | Nobody trusts or finds the content |
| 2. AI-enhanced knowledge base | The same content, structured so an agent can navigate and cite it | A person who asks an agent | Sources, statuses, and provenance, so answers can be checked | Fluent answers built on stale or unverified pages |
| 3. Operational Company Brain | Recurring work runs through governed skills that read and update the brain | A person who invokes a skill | Canonical registers, a promotion workflow, validation gates | Skills that write unreviewed content into canonical files |
| 4. Proactive Company Brain | Automations observe declared sources and prepare information before it is requested | A schedule, an event, or a condition | Everything above, plus declared sources, permissions, operational state, and feedback | Noise, duplicated alerts, or actions nobody authorized |

Stage 4 is the knowledge-side application of the [Proactive Intelligence](../patterns/proactive-intelligence.md) pattern. Moving to it changes who takes the initiative. It does not change who decides: promotion into canonical knowledge stays a human-confirmed step at every stage.

## Skills, automations, policies, and knowledge

An operational or proactive brain keeps four things apart. Mixing them is the most common source of systems that nobody can audit.

| Element | Answers | Is | Changes when | Synthetic example |
| --- | --- | --- | --- | --- |
| **Skill** | How is this capability executed? | A versioned procedure | The way of doing the work improves | "Prepare a renewal brief": which facts to gather, in which order, in which format |
| **Automation** | When does it run, and under which conditions? | A declaration: trigger, sources, budget, delivery | The schedule, the conditions, or the recipients change | "Weekdays at 07:30, if the contract register is reachable, deliver to the contract owner" |
| **Policy** | What is permitted? | A rule enforced outside the model | The organization changes what it allows | "This automation may read the register and write drafts. It may not contact suppliers" |
| **Knowledge** | What is maintained as the canonical source of truth? | Reviewed content with source and status | A fact is confirmed, superseded, or corrected | "Contract C-118 renews on 2027-04-10 (confirmed, source: signed amendment)" |

Three consequences follow:

- A skill works without an automation: a person can run it on demand. An automation without a skill has nothing to execute.
- An automation never grants itself permissions. It references a policy, and the policy is approved separately.
- Neither skills nor automations are knowledge. What a run observed or produced is operational state until a person promotes it.

## Obsidian as an optional human interface

A Markdown brain can be opened as a vault in [Obsidian](https://obsidian.md/) to browse links, backlinks, the graph, and visual canvases. This is useful for people who navigate better visually than by path, and it can serve as a feedback surface: a reader marks a brief as useful or wrong in the note itself, and that mark becomes input for a proposal.

Treat it as an interface, not as a dependency:

- **Optional.** The brain must remain fully usable as plain Markdown in git, with any editor or with no editor at all. Agents, validation, and automations do not require Obsidian.
- **Views are not sources.** A canvas or a graph shows how to reach a document. The document, with its source and status, is what is true.
- **Feedback is a proposal.** A mark written in a note is collected as feedback. It does not edit a policy, a configuration, or a canonical fact by itself.
- **Local settings stay local.** Personal workspace state does not belong in the shared repository.

The [`company-brain-template`](https://github.com/marcosdh1987/company-brain-template) follows this approach: its documentation states that the brain works with no Obsidian configuration at all, and that Markdown, not the canvas, is the source of truth.

## Adoption without infrastructure

Conceptual adoption can begin with a source register, decision log, ownership rules, and a review habit. A reference implementation becomes useful when a team needs repeatable automation, connectors, validation, or agent access.

!!! warning "Privacy and trust"
    Shared organizational knowledge, private personal knowledge, operational telemetry, and performance management are different categories. A Second Brain is not automatically an organizational asset. Individual telemetry is not automatically a performance signal.

For the technical template, see [company-brain-template](../reference-implementation/company-brain-template/index.md).
