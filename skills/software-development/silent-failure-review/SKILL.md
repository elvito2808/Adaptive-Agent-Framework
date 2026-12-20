---
name: silent-failure-review
description: Review trading code for swallowed errors, fabricated/default prices, stale data, partial results reported as complete, missing error propagation and unsafe fallbacks. Use for suspected silent failures or risk-appropriate review of financially important changes.
---

# Objective
Detect failures that appear successful while corrupting data, state or trading decisions.

## When to use
Investigating suspicious or inconsistent results, missing errors, or risk-appropriate review of pricing, balances, order state, retry and recovery code. This is a skill, not a standing reviewer agent. Routine low-risk work needs only proportionate checking.

## Workflow
1. Inspect relevant changed code and actual callers, supported error/status contract, logs and tests. Identify required inputs and the expected success criteria; follow the existing repo pattern.
2. Look for swallowed exceptions, empty catches, log-and-continue without valid recovery, malformed or stale inputs treated as current, absent results converted to zero/empty/defaults, failed API/RPC calls reported as success, stale cache treated as a fresh response, partial fills/operations reported as complete, lost async errors, missing timeouts, inappropriate retries or uncertain writes repeated without reconciliation.
3. Trace each candidate to its downstream effect. Distinguish a valid zero/empty value from missing/invalid data. Reject invalid prerequisites or propagate an explicit status; use a fallback only if independently valid for the same semantics, provenance and freshness, never to hide failure. Keep secrets and sensitive payloads out of logs.
4. For each confirmed finding, record location, severity, trigger, consequence and evidence; distinguish hypotheses. In approved scope fix the smallest affected path and add offline regression case(s) that fail on the original defect and pass after correction. Exercise dependent paths when warranted. Do not let a review alone replace required independent verification.

## Validation and output
Prefer reproducible fixtures and observed tests over confidence or agreement. Example: missing price must be invalid/blocked, not the numeric price 0; a real valid zero must be handled according to the actual interface. A swallowed error that blocks acceptance remains open until verified. Provide concise Persian findings with evidence, material gaps and next required action.

## Limitations
The AAF core, authority and risk-based quality policies override this skill. No new technology, dependency outside existing authority, paid service, security permissions, production changes, live trades, signing or fund transfers are authorized by this skill. Assistant-run online tests are prohibited unless explicitly and specifically approved; use offline fixtures and owner-assisted access for essential live evidence.

Source: adapted from [ECC source](https://github.com/elvito2808/ECC/blob/794513ac4b188d2bca645a9e44e258c89c8ba92e/agents/silent-failure-hunter.md) at the recorded ECC revision, under MIT; see [source policy and license](../../EXTERNAL-REFERENCES.md). Examples and procedures were rewritten for AAF.
