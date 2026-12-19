---
name: market-data-prototype
description: Build and verify the smallest read-only prototype that retrieves and normalizes market prices or quotes from an identified source. Use when scoping or implementing the first data-retrieval milestone of an approved trading project; resolve missing inputs and technology approval before writing code.
---

# Objective
Produce concrete evidence that the required price or quote can be retrieved, interpreted and tested before adding trading features or architecture.

## When to use
The owner requests a small market-data implementation or feasibility prototype in an approved project, including clarification of missing inputs. Use exchange-api-research separately only when a specific source or market-data requirement needs investigation; clarify an entirely unspecified target first. Do not use to start an unapproved project, choose a new language without approval, evaluate profitability, or implement an entire trading bot.

## Required inputs
Approved project and language/technology, actual writable/executable environment, target source and market identifiers, required data semantics, expected units/size and freshness, clear success criterion. Check access and cost; if a material input/approval is missing, resolve only the affected work. Existing authorized tools may be used for exploration.

## Workflow
1. Inspect relevant existing project files and approved decisions. Notify before setting project task priorities. Identify the smallest deliverable (one source/market, one repeatable retrieval path and meaningful tests unless scope requires more).
2. Prefer public, read-only documented endpoints/methods and existing approved dependencies. Keep code isolated from order execution, signing, private keys or asset movement.
3. Implement a minimal retrieval and normalization path using the approved technology. Preserve source, market identity, units, timestamps and size-related semantics. Validate error/absent/stale/malformed data; never substitute invented or zero prices. Avoid scaffolding unrelated to this milestone.
4. Run relevant offline tests with explicit fixtures: valid result, decimals/units, invalid or missing data, stale data and source failure where applicable. Use an expected/reference result to check financial logic. Keep fixtures and observed network data distinct.
5. When authorized and possible perform a small read-only live data check. Record sanitized command, outcome, relevant data identity/time and test evidence. If network is unavailable, state that live retrieval remains unverified; do not pass an acceptance gate that requires it.
6. Deliver the minimal project files and reproducible usage instructions, report what works and what remains; do not automatically advance to order execution or production.

## Available tools
Existing repository read/write, approved runtime/test tools, authorized public read-only HTTP/RPC access. Confirm availability; this skill neither bundles executable code nor supplies any permission.

## Validation
Acceptance criteria must be agreed or derived from the clear requested outcome before implementation. Match the requested source and market, units, timestamp and size semantics against an appropriate reference; test failure paths. Report executed tests separately from proposed tests, and live observation separately from fixture tests.

## Expected output
Concise Persian milestone report: changed files, reproducible usage, observed test results and limitations, whether the feasibility gate is met, and next smallest step. Record details in the project repository when authorized, not in this framework.

## Limitations
Do not select new programming technology without AUTH-01 approval, start a new project without AUTH-23 approval, spend money, change permissions, place orders, sign transactions, move funds, or deploy production. A read-only prototype is not a validated trading bot.
