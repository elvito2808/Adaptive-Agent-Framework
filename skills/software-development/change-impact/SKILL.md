---
name: change-impact
description: Trace evidence-backed dependencies before a cross-module, interface, data, or higher-risk change and compare the actual diff and regression evidence afterward. Use when a change to one trading module may affect other workers, shared pricing, execution, configuration or downstream compatibility.
---

# Objective
Limit scope drift and prevent changes from breaking other parts of an existing project.

## When to use
A shared interface, central pricing or execution logic, configuration/schema, multiple interdependent modules or other materially risky change. For an isolated low-risk edit, use proportionate checks without a separate impact document.

## Workflow
1. Read the approved requirement, current repository standard and relevant decisions. Identify the actual changed entrypoints, callers, consumers and dependencies using imports, references, configuration, interface definitions, tests and diffs; directory names alone are not evidence.
2. Before implementation, identify affected interfaces (including units, error semantics and compatibility), data/state, downstream modules and tests, documentation and any operational/rollback effect that matters. Mark unknown paths unverified. Keep the impact list compact; do not require new documentation trees, ADRs or tooling merely to perform this review.
3. Define relevant acceptance/regression evidence for changed and affected consumers. Preserve unrelated work and pinned versions. Respect scope, notify before setting priorities, and obtain reserved approvals for changes in technology, goal/scope, material permissions, deployment or cost as applicable.
4. After an authorized change, compare actual diff/changed files with the intended impact. Check unintended changes, untested consumers and interface drift; run appropriate existing offline checks for the changed path and affected dependents. For high-risk irreversible or migration work, identify recovery/rollback and require applicable approval and evidence before acceptance; do not execute production rollback without authority.
5. Record only material changes, findings, actual test evidence, unverified paths and next required action. Keep affected acceptance blocked when required evidence is missing; continue independent work if useful.

## Validation and output
Example: modifying a shared quote return schema requires inspecting actual downstream consumers and exercising their relevant offline acceptance tests, not only the edited worker. For a local isolated change, no broad regression infrastructure is required. Report a brief Persian impact delta, evidence and remaining risk; never claim checks not executed.

## Limitations
The AAF core, authority and risk-based quality policies override this skill. No new technology, dependency outside existing authority, paid service, security permissions, production changes, live trades, signing or fund transfers are authorized by this skill. Assistant-run online tests are prohibited unless explicitly and specifically approved; use offline fixtures and owner-assisted access for essential live evidence.

Source: adapted from [ECC source](https://github.com/elvito2808/ECC/blob/794513ac4b188d2bca645a9e44e258c89c8ba92e/skills/change-impact/SKILL.md) at the recorded ECC revision, under MIT; see [source policy and license](../../EXTERNAL-REFERENCES.md). Examples and procedures were rewritten for AAF.
