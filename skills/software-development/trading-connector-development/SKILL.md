---
name: trading-connector-development
description: Add or substantially adapt a DEX worker, CEX connector or trading-data provider within an approved existing trading project. Match the repository's current integration standard and existing worker pattern; cover registration, contracts, pricing and offline verification without inventing a second architecture.
---

# Objective
Deliver the smallest repo-native market connector or worker that meets the requested milestone.

## When to use
Adding a worker/provider to an existing approved trading codebase or materially extending its integration. For an isolated read-only feasibility prototype with no integration work, prefer market-data-prototype. A simple API documentation question uses exchange-api-research instead.

## Required inputs
Approved scope and technology, target venue/network/market and data or execution interface, intended milestone, repository access, current project development standard and the approved reference worker(s). Resolve only material gaps.

## Workflow
1. Read the relevant existing project standard in full if required by the owner. Locate the approved reference worker and its actual callers, registration, configuration, interfaces, error handling and tests; compare another current implementation only when necessary to resolve uncertainty. Follow the authoritative current pattern, not a stale example.
2. Inventory differences in the new venue: chain/market identity, base/quote orientation, token precision, executable quantity, fees (including fee source/denominator), reserves or depth, order direction, timestamps/block identity, relevant ABI/API schema, rate limits and authorization model. Verify official sources or request exact missing inputs via owner-assisted access; never guess.
3. Prioritize prerequisites such as obtaining and calculating a valid quote before execution features. Notify the owner before setting task priorities (AUTH-19). Preserve the existing architecture and approved technology. Implement only requested layers, including required registration, config, adapter and error contracts; skip unrelated scaffolding.
4. For requested execution-related code, keep it isolated from real orders/signing and use approved safety boundaries. Do not start execution or dependent phases before required pricing evidence is accepted. Use evm-token-decimals when EVM precision needs attention; use change-impact for cross-module risks.
5. Verify the changed integration offline with project-standard tests, exact/reference calculations, invalid inputs, stale data and source failure where relevant. Check affected interfaces and regression tests; preserve previous accepted results. If live evidence is required, ask the owner for the smallest safe retrieval/test with verified links or commands and expected sanitized output. Mark it pending until verified.

## Validation and output
Report in concise Persian: newly verified milestone, changed files/commit, observed offline results, unresolved/live criteria and owner action only if required. Do not conflate an implemented worker, an offline pass, a live quote, or permission to trade. No new architecture or duplicated integration unless independently justified and authorized.

## Limitations
The AAF core, authority and risk-based quality policies override this skill. No new technology, dependency outside existing authority, paid service, security permissions, production changes, live trades, signing or fund transfers are authorized by this skill. Assistant-run online tests are prohibited unless explicitly and specifically approved; use offline fixtures and owner-assisted access for essential live evidence.

Source: adapted from [ECC source](https://github.com/elvito2808/ECC/blob/794513ac4b188d2bca645a9e44e258c89c8ba92e/skills/api-connector-builder/SKILL.md) at the recorded ECC revision, under MIT; see [source policy and license](../../EXTERNAL-REFERENCES.md). Examples and procedures were rewritten for AAF.
