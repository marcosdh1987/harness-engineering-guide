# Drift Control

Drift happens when rules, skills, docs, adapters, and automation stop matching each other.

## Why drift matters

Drift makes AI tools less reliable and human reviews slower. People stop trusting the documented process when generated artifacts no longer match the source intent.

## How to reduce drift

Use CI checks, sync commands, documentation reviews, and small maintenance loops to keep the harness aligned.

## Initialization is a migration

Drift does not only accumulate over months. It can be created in one command, when a project is generated from a template. An initializer renames a package, selects options, and removes what the new project does not need. That is a migration of every artifact that refers to the template's identity, and it deserves the same verification as any other migration.

The rule: **a generated project must be validated independently, after initialization, as the project it now is.**

### Why a green template does not certify the generated project

A passing test suite in the template is evidence about the template. It says little about what the initializer produced, for four reasons:

1. **The tests ran before the transformation.** They exercised the template's names, paths, and option set, not the ones the new project has.
2. **Many harness artifacts fail silently.** A path-scoped AI rule whose glob no longer matches any file simply never loads. No test fails, no tool reports an error, and the agent works without the rule.
3. **The initializer rewrites fewer files than the ones that mention the identity.** Code is usually covered. Rules, diagrams, documentation, CI configuration, and container names are easy to miss.
4. **Removing an option can remove its tests.** The suite stays green because it got smaller, not because the remaining combination was verified.

```mermaid
flowchart LR
    T["Template<br/>its own gate passes"] --> I["Initialize<br/>rename · select · remove"]
    I --> G["Generated project"]
    G --> V{"Independent validation<br/>fresh clone, own gate"}
    V -->|"passes"| R["Release or hand over"]
    V -->|"fails"| X["Fix the initializer<br/>add a regression test"]
    X --> T
```

### What to verify in the generated project

| Surface | What breaks after initialization | Independent check |
| --- | --- | --- |
| **Package renaming** | Imports, entry points, configuration keys, container and image names still carry the old name | Search the whole tree for the old identity, not only source files; install and run from a fresh clone |
| **Path-scoped AI rules** | Rule globs still point at the old package path, so the rules never load | A test that asserts every rule glob matches at least one existing file |
| **Architecture diagrams** | Diagrams describe options that were removed or a structure that was renamed | Generate diagrams from code and fail the gate when the committed file differs |
| **Quality gates** | Gates reference paths, base branches, or targets that do not exist in the new project | Run the complete gate in the generated project, including drift checks for generated files |
| **Private configuration references** | Defaults that point at a private upstream, a registry, or an internal service | A project that works from a fresh clone with no access to the template or to any private service |
| **Optional capabilities** | A removed capability leaves imports or documentation behind; a kept one loads when it should stay inert | A test that the default path loads no optional dependency and opens no connection |
| **Regression tests** | A defect found after initialization is fixed by hand in the generated project and reappears in the next one | Fix it in the initializer and pin it with a test that travels with the template |

### Evidence from a public repository

The lesson comes from preparing [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo), a public project generated from a private agent template and then prepared as a standalone repository. These are facts that can be read in that repository:

- Its test for the AI tool configuration asserts that every path-scoped rule matches a file that exists, and records the reason: renaming the package once left two rules pointing at the old package path.
- Its architecture diagram is generated from the compiled agent graph, and a test fails when the committed diagram drifts.
- A footprint test fails if a default agent loads an opt-in dependency or opens a socket.
- Its provenance notes state that the project needs no access to the template or to any private service, and its decision record index marks the template-only mechanisms that inherited records still mention.

This is one project and one template. It supports the rule as a guide recommendation, not as a measured result across teams.

### A minimal practice

1. In the template's CI, run the initializer into a scratch directory for each supported option set.
2. Run the generated project's own gate there, from a clean environment.
3. Search the generated tree for the template's identity and for private references.
4. When a generated project reveals a defect, fix the initializer, add the regression test to the template, and regenerate.
