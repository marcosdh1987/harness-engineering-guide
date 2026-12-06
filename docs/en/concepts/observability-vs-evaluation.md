# Observability vs Evaluation

!!! info "About this page"
    **What you will learn:** why operational observability and controlled evaluation answer different questions.

    **For:** engineering managers, tech leads, AI champions, Harness Engineers, and teams adopting AI.

    **Read this when:** you need to connect production evidence with a defensible experiment.

Observability and evaluation are complementary. Observability describes activity in a real system. Evaluation compares alternatives under conditions that are controlled enough to support a conclusion.

| Observability | Evaluation |
| --- | --- |
| What happened | Which alternative works better |
| Production or everyday use | Controlled environment |
| Gateway, process telemetry, and delivery data | Harness Lab |
| Detects patterns and associations | Tests hypotheses and proves causality |
| Generates candidate cases and anomalies | Confirms improvements or regressions |

## The Bridge from Usage to Learning

```mermaid
flowchart TB
    REAL["REAL USAGE<br/>Everyday SDLC"] --> OBS["Observability<br/>Process & Gateway Signals"]
    OBS --> PATTERN["Interesting failure or pattern<br/>Descriptive Association"]
    PATTERN --> CASE["Evaluation case<br/>Sanitized Input & Criteria"]
    CASE --> EXP["Controlled experiment<br/>Ablations in Sandbox"]
    EXP --> CHANGE["Harness improvement<br/>Rules, Skills, Adapters"]
    CHANGE --> REG["Regression suite<br/>Permanent Quality Gate"]
    REG --> REAL
```

## Observability: What Is Happening?

Observability captures the runtime signals needed to understand how the system is being used: process telemetry, commits, active engineering windows, model selections, token spend, latencies, and delivery milestones. It follows the core principle:

> "Measure the engineering process without observing the engineering content."

Process telemetry reveals empirical patterns: an expensive workflow, a repeated verification failure, an underutilized skill, or a cohort of work units with elevated cycle time.

However, observational telemetry does not prove that a model, skill, or rule caused a specific outcome. Concluding that "AI caused a cycle time reduction" from observational telemetry commits a post hoc fallacy. Observability yields descriptive associations, not causal proof.

## Four observability planes: a proposed taxonomy

"Observability" covers signals with different owners, sensitivity, and collection points. Treating them as one stream leads to dashboards that mix questions, or to a collector that gathers more content than anyone intended. This guide proposes four planes.

!!! note "Evidence level: guide recommendation"
    The four planes are a taxonomy proposed by this guide to organize responsibilities. They are not an established industry standard. Each plane builds on existing practices (usage accounting at a gateway, execution tracing, delivery flow metrics, job run records), and the examples are technology-neutral.

```mermaid
flowchart LR
    P1["1. AI infrastructure<br/>gateways · models · cost"]
    P2["2. Agent runtime<br/>runs · steps · tools"]
    P3["3. Engineering delivery<br/>work units · flow"]
    P4["4. Proactive automation<br/>triggers · outcomes · feedback"]
    P1 & P2 & P3 & P4 --> J["Shared join keys<br/>project · run · work unit"]
    J --> Q["Candidate patterns<br/>for evaluation"]
```

### Responsibilities and representative metrics

| Plane | Question it answers | Representative metrics |
| --- | --- | --- |
| **1. AI infrastructure** | Are models and gateways available, fast, and affordable? | Request volume, latency, error and rate-limit rates, token usage, cost per project, model mix, cache hit rate |
| **2. Agent runtime** | What did one agent run do, step by step? | Steps and tool calls per run, tool error rate, stop reasons, escalations, run duration, tokens per run, budget or safety limits reached |
| **3. Engineering delivery** | How does work flow from start to delivered change? | Work units, cycle time, verification pass rate, activity windows, AI usage as an attribution dimension |
| **4. Proactive automation** | What ran without being asked, and was it worth it? | Runs by outcome (delivered, nothing to report, degraded, failed, skipped), source availability, signals observed versus delivered, model calls per run, duplicates suppressed, feedback distribution, time to human response |

Plane 3 is the [Engineering Delivery Observatory](../measure-and-improve/engineering-delivery-observatory.md). Plane 4 is the record that the [Proactive Intelligence](../patterns/proactive-intelligence.md) pattern depends on: nobody watches an unattended run, so its run record is the only witness.

### Correlation identifiers

The planes stay useful together only if a few stable keys join them. Prefer identifiers of work and of executions, not of people.

| Plane | Primary identifiers | Joins to other planes through |
| --- | --- | --- |
| 1. AI infrastructure | Request identifier, model identifier, project key alias | Project slug; run identifier passed as request metadata |
| 2. Agent runtime | Run identifier, thread or session identifier, trace identifier, parent run identifier | Run identifier; project slug |
| 3. Engineering delivery | Project slug, work unit identifier, commit, pull request number | Project slug; work unit identifier |
| 4. Proactive automation | Automation identifier, trigger identifier, run identifier, idempotency key, signal identifier | Run identifier; project slug |

Two keys do most of the work: a **canonical project slug**, already described in the Observatory pattern, and a **run identifier** that an agent or automation attaches to the model requests it makes. With those two, the cost of a scheduled automation can be read from plane 1 without plane 4 ever recording a prompt.

### Privacy considerations

Sensitivity differs by plane, so a single capture policy for all four is either too permissive or too blind.

| Plane | Safe by default | Exclude or restrict |
| --- | --- | --- |
| 1. AI infrastructure | Counts, durations, tokens, cost, model names | Prompts and completions |
| 2. Agent runtime | Structure of a run: steps, tool names, statuses, timings | Message and tool content. If captured for debugging, redact it, truncate it, keep it local, and expire it quickly |
| 3. Engineering delivery | Process events and aggregates | Source code, diffs, ticket text, per-person rankings |
| 4. Proactive automation | Automation name, time, outcome, status of each source | Anything read from the sources: subjects, names, figures, message text |

Plane 2 is the one that most easily captures content, and plane 4 reads the most sensitive sources (mail, calendars, chat). Both deserve an explicit capture level rather than an implicit default. The principle of the Observatory applies to all four: measure the process without observing the content.

### Centralized versus distributed collection

| Plane | Natural collection point | Reasonable default |
| --- | --- | --- |
| 1. AI infrastructure | A gateway is already a choke point | Centralized |
| 2. Agent runtime | Each runtime emits its own traces | Local first; export to a shared collector as an explicit opt-in |
| 3. Engineering delivery | Many repositories, one question | Emitter-only clients in each repository, one central collector |
| 4. Proactive automation | Each automation runtime | A local, content-free run log; export only aggregates |

Centralizing gives cross-project comparison and one retention and access policy, at the price of concentrating data and adding a dependency. Distributing keeps data near its owner and works offline, at the price of fragmented views and schemas that drift. A workable rule: **centralize content-free aggregates, keep content-bearing traces local**, and make any export a visible, reversible setting.

As a reference fact, the public [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo) illustrates the local-first default for planes 2 and 3: its run inspector (a proof of concept) records executions locally with a configurable capture level, its delivery telemetry emitter is disabled by default and ships no backend, and its README lists OpenTelemetry export as designed, not built.

## Evaluation: Does It Work Better?

Evaluation executes reproducible test cases under controlled conditions, varying one parameter while holding the prompt, environment, and inputs constant. The [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md) runs:

- **Ablation Studies:** testing performance with and without a specific rule or skill.
- **Controlled Benchmarks:** executing multi-run trials inside isolated Docker containers.
- **Multidimensional Scoring:** combining deterministic test passes, behavioral rubrics, and token efficiency.
- **Regression Suites:** freezing sanitized production failures into permanent checks to prevent behavioral regression.

The object of evaluation is the system around the model: context, rules, skills, tools, routing, execution environment, verification, and workflow. The model is one variable in that system.

## A Useful Handoff

1. **Observe real activity:** identify a pattern, bottleneck, or verification anomaly in the [Engineering Delivery Observatory](../measure-and-improve/engineering-delivery-observatory.md) without jumping to causal conclusions.
2. **Sanitize into a case:** strip proprietary data, isolate the minimal reproducible context, and define clear success criteria.
3. **Run a controlled comparison:** benchmark the baseline harness against the proposed candidate inside the [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md).
4. **Deploy verified improvements:** release the upgraded rules, skills, or adapters to the development team once causal evidence supports the change.
5. **Protect with regression suites:** add the test case to the permanent evaluation suite and observe future operational telemetry.

!!! note "Read next"
    See the [Engineering Delivery Observatory Pattern](../measure-and-improve/engineering-delivery-observatory.md) for the operational plane and [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md) for the evaluation plane.
