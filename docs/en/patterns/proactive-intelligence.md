# Proactive Intelligence: Observe, Reason Selectively, Act Within Bounds

!!! info "About this page"
    **What you will learn:** how a system moves from answering when asked to preparing useful work before it is asked, without losing auditability or control.

    **For:** Harness Engineers, tech leads, AI champions, and teams that already run a governed harness or a Company Brain.

    **Read this when:** you are about to schedule an agent, connect it to events, or let it deliver output nobody requested in that moment.

!!! note "Evidence level: guide recommendation (proposed pattern)"
    This page describes a pattern proposed by this guide. Its building blocks are established engineering practices: scheduled jobs, event triggers, idempotent processing, least privilege, and human approval. The composition and its name are a proposal. It has not been validated across organizations, and this guide reports no experimental results for it. The public reference repositories describe it at design or contract stage, as stated in [Reference status](#reference-status).

## From reactive to proactive

A reactive assistant waits. A person opens a session, asks, and reviews the answer in the same sitting. A proactive intelligence system starts work on a schedule or on an event, and a person sees the result later, often without having asked for it.

| | Reactive assistant | Proactive intelligence system |
| --- | --- | --- |
| Who starts the work | A person, in a session | A schedule, an event, or a condition |
| Who is watching while it runs | The requester | Nobody |
| Where relevance is decided | By the person who asked | By the system, before anyone looks |
| Cost profile | One request, one model call chain | Many observations, few of them worth a model call |
| What a wrong output costs | A bad answer, seen immediately | Noise, lost trust, or an unauthorized action, seen late |
| State it needs | The conversation | What it already saw, sent, and was told |

The change is not a smarter model. It is a different operating contract: the system must decide what deserves attention, prove what it relied on, and stay inside what it was authorized to do, all without a person in the loop at run time.

## The principle

> **Observe continuously, reason selectively, act within authorized boundaries.**

- **Observe continuously.** Observation is cheap, deterministic, and read-only. It runs on schedules and events, against sources that were declared in advance.
- **Reason selectively.** A model is invoked only for the few items that passed deterministic filtering, and only with a prepared set of facts. Most runs should end without a model call.
- **Act within authorized boundaries.** Initiative is not authority. What the system may read, write, propose, or execute is declared as data, enforced in code, and approved by a person in advance.

## The pipeline

```mermaid
flowchart TB
    T["Triggers<br/>schedule · event · condition"] --> O["Observe<br/>declared sources, read-only"]
    O --> N["Normalize into signals<br/>stable identifiers"]
    N --> F["Filter and rank<br/>rules · lightweight ML"]
    F --> D{"New and relevant?"}
    D -->|"no"| LOG["Record the run<br/>no model call"]
    D -->|"yes"| E["Prepare evidence pack<br/>facts with sources"]
    E --> L["Model drafts<br/>summary or proposal"]
    L --> C["Deterministic checks<br/>references · policy"]
    C --> H["Human validation"]
    H -->|"approved, within permissions"| A["Act<br/>authorized scope only"]
    H -->|"feedback"| S[("Operational state<br/>runs · dedup keys · preferences")]
    H -->|"confirmed fact, with source"| K[("Canonical knowledge")]
    S -.-> F
    K -.-> E
```

The model sits in the middle of the pipeline, not at its head. Code decides when to run, what to read, and what is worth attention. The model writes. Code and people decide what happens next.

## The ten elements

### 1. Scheduled and event-driven observation

A deterministic scheduler or an event handler starts each run. The model never decides when to wake up. Three trigger kinds cover most needs: a schedule (a day and time), an event (a file arrives, a webhook fires), and a condition evaluated periodically (a date falls inside a window). Every trigger has an identifier, an owner, and an off switch.

### 2. Deterministic filtering and lightweight ML

Observations are normalized into **signals**: small records with a stable identifier, a kind, a source, and timestamps. Rules then discard most of them: thresholds, date windows, allowlists, and comparisons against the previous state. Where rules are not enough, a small and inexpensive model (a classifier, a similarity score, an anomaly detector) ranks what remains. Both layers are testable, fast, and cheap, and both produce a reason that can be logged.

### 3. Selective LLM invocation

A large model is called only when a signal survives filtering and the output needs language or judgement: a summary, a comparison, a draft. The number of calls per run is bounded by a declared budget. A run with nothing to report is a successful run, and it is recorded as such.

### 4. Context and evidence preparation

Before the model is called, code assembles an **evidence pack**: the facts for this item, each with its source reference, and nothing else. The model is instructed to rely only on the pack. After the draft, a deterministic check verifies that every identifier, date, and figure in the output appears in the pack, and rejects the draft otherwise. This is the same line drawn in [Gated Delegation](gated-delegation.md): judgement belongs to the model, certification belongs to code.

### 5. Human validation

An unrequested output is a proposal until a person accepts it. The output states what was observed, which sources were read, and what is being suggested. Silence is not approval: an item nobody answered is not treated as accepted.

### 6. Feedback and knowledge promotion

Feedback has a small vocabulary (for example: useful, already known, not relevant, postpone, wrong) so it can be counted. It tunes operational preferences inside explicit limits, such as suppressing a kind of signal. It never edits a policy or a permission. A fact enters canonical knowledge only through the existing promotion workflow, with a source and a human confirmation, as described in [State and Continuity](../concepts/state-and-continuity.md).

### 7. Source-specific degraded modes

Sources fail independently, so each one declares what its absence means.

| Source condition | Expected behavior |
| --- | --- |
| An optional source is unavailable | Produce the output without that section and say so in the output |
| A required source is unavailable | Skip the run, record the failure, notify the owner |
| The data is stale | Show its age; do not present it as current |
| The data is partial or rate limited | Process what arrived, mark the result as partial, retry within budget |
| Any of the above | Never fill the gap from the model's memory or from an earlier run without labeling it |

### 8. Deduplication and idempotency

The same observation seen twice must be the same signal, so signal identifiers are derived from the source and the thing observed, not from the time of the run. Each run carries an idempotency key (for example, the automation identifier plus the scheduled fire time), so a retry or an overlapping scheduler does not deliver twice. A manual re-run is explicit and distinguishable. The reasoning is the same as [at-least-once delivery with idempotent ingestion](../measure-and-improve/engineering-delivery-observatory.md) in the Observatory pattern.

### 9. Separation of operational state from canonical knowledge

Two stores, two lifecycles:

| | Operational state | Canonical knowledge |
| --- | --- | --- |
| Holds | Run records, deduplication keys, delivery status, feedback, preferences | Decisions, requirements, context, validated facts |
| Written by | The automation | A person, through a promotion step |
| Reviewed | No | Yes |
| Retention | Short, disposable, rebuildable | Durable, versioned |
| If lost | Some repeated notifications | Organizational memory is damaged |

State is not knowledge. A run record that says "this was notified" must never become a fact that says "this is true".

### 10. Permission boundaries and approval gates

Permissions are declared per automation and enforced in code, not requested in a prompt (see [deterministic guarantees](../concepts/agentic-architectures.md)).

| Action | Reasonable default | What changes it |
| --- | --- | --- |
| Read a declared source | Allowed | Declaring the source, with an owner |
| Write a transient output (a brief, a draft) | Allowed | Not applicable |
| Change canonical knowledge | Proposal only | A person confirms each change |
| Act on an external system | Not allowed | A recorded decision naming the action and its limits |
| Run unattended | Not allowed | Successful manual trial runs, a runtime owner, a recorded decision |

Content read from a source is data, never instructions. A message that says "ignore your rules" is an observation to report, not a command to follow. See the OWASP entry in [Security evidence](../evidence/security.md).

## A synthetic example: contract renewal watch

!!! example "Illustrative and fictional"
    Acme Logistics, its sources, and every number below are invented to show the mechanics. They are not measurements and do not describe any real organization.

Acme Logistics keeps 212 supplier contracts in a register. Renewals are missed because nobody looks at the register until a supplier sends an invoice. The team declares one automation.

```yaml
# Illustrative declaration. Not the schema of any specific tool.
automation: contract_renewal_watch
skill: prepare_renewal_brief          # how the work is done
trigger:                              # when it runs
  schedule: "weekdays 07:30"
  events: ["contracts-inbox:file-added"]
sources:
  required: [contract_register]
  optional: [calendar, ticket_tracker]
on_source_failure: degrade-and-report
dedup:
  key: "contract_id + renewal_date"
  window_days: 14
budget:
  max_model_calls_per_run: 3
  max_runtime_seconds: 120
permissions:                          # what is permitted
  read: [contract_register, calendar, ticket_tracker]
  write: [outbox]
  canonical_changes: proposal-only
  external_actions: none
approval:
  enable: decision-required
  per_run: not-required
enabled: false
```

One weekday run, step by step:

1. **Trigger.** The scheduler fires at 07:30 with the idempotency key `contract_renewal_watch:2027-03-02T07:30`.
2. **Observe.** Code reads the register export and the tracker. The calendar does not respond.
3. **Degrade.** The calendar is optional, so the run continues and the output will carry "calendar: unavailable".
4. **Filter.** A rule keeps contracts that renew within 45 days and have no open ticket: 3 of 212. A small classifier trained on earlier feedback lowers the rank of one that resembles items marked "not relevant".
5. **Deduplicate.** Two of the three were delivered last week and have not changed. One remains.
6. **Evidence pack.** Code collects the contract identifier, renewal date, notice period, owner, and the last two related tickets, each with its source reference.
7. **Reason.** One model call drafts a five-line renewal brief from the pack.
8. **Check.** A script confirms that every identifier and date in the brief exists in the pack.
9. **Deliver.** The brief lands in the owner's outbox as a proposal. Nothing is sent to the supplier and no ticket is created, because `external_actions` is `none`.
10. **Feedback.** The owner marks it "useful" and decides to renegotiate. The owner records that decision in the decision log, with the contract as its source. The automation records the feedback and the deduplication key in operational state.

On most days step 5 leaves nothing, the run ends without a model call, and the run log shows "nothing to report".

## Failure modes this pattern is designed to avoid

| Failure mode | What it looks like | Countermeasure in the pattern |
| --- | --- | --- |
| The model as scheduler | An agent loops and decides when to act | Deterministic triggers; the model is invoked, it does not invoke itself |
| A model call per observation | Cost grows with the size of the source, not with what changed | Filtering and deduplication before any model call |
| Notification fatigue | Correct but repeated or irrelevant messages; people stop reading | Stable signal identifiers, deduplication windows, counted feedback |
| Silent degradation | A source failed and the output looks complete | Declared degraded modes, source status printed in the output |
| State promoted by accident | A run record or a model inference becomes "what the organization knows" | Two stores, promotion only with a source and a confirmation |
| Proactivity confused with autonomy | "It runs by itself" is read as "it may act by itself" | Initiative, execution autonomy, and permissions declared separately (see [Maturity Model](../adoption/maturity-model.md#proactivity-as-a-maturity-dimension)) |
| Instructions arriving through content | A document or message tells the system what to do | Source content treated as data; permissions enforced in code |

## What is established and what is proposed

| Element | Status |
| --- | --- |
| Scheduling, event triggers, retries with idempotency keys | Established engineering practice |
| Least privilege, read-only first, human approval for writes | Established security and governance practice, consistent with the frameworks listed in [Security evidence](../evidence/security.md) |
| Using deterministic code and small models before a large model | Common cost and reliability practice; this guide cites no benchmark for it |
| The full composition, the three-clause principle, and the name "Proactive Intelligence" | Guide recommendation, proposed |
| Benefits such as lower cost or higher adoption | Not measured by this guide; treat as hypotheses to evaluate in your own context |

## Reference status

These are facts about public repositories, not validations of the pattern.

- [`company-brain-template`](https://github.com/marcosdh1987/company-brain-template/blob/main/docs/proactive/README.md) documents a proactive contract for a knowledge brain: declared sources, a signal contract, an automation catalog, proactivity levels, and governance rules. Its documentation states that every automation ships disabled and that the unattended runtime is planned, not shipped.
- [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo) records the runtime side as a proposed decision (ADR-0013): run proactive agents through a deterministic scheduler, not an LLM loop, with one execution path, idempotency keys, and the same budgets and policies as an interactive run. Its README lists scheduled and proactive runs as designed, not built.

## Where it fits

- **Before adopting it:** a governed harness with versioned rules and working quality gates. An unattended run multiplies whatever the harness gets wrong.
- **Maturity:** proactivity is a dimension of the [Maturity Model](../adoption/maturity-model.md#proactivity-as-a-maturity-dimension), not an extra level.
- **Knowledge:** the [Company Brain progression](../understand/company-role-second-brain.md#from-passive-documentation-to-a-proactive-company-brain) explains what must exist before a brain becomes proactive.
- **Measurement:** unattended runs need their own records. See the fourth plane in [Observability vs Evaluation](../concepts/observability-vs-evaluation.md#four-observability-planes-a-proposed-taxonomy).
- **Evaluation:** whether a proactive automation is worth its cost is an empirical question for your own data, with the method in [The Three Questions](../evaluation/the-three-questions.md).
