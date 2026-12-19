---
name: arbitrage-feasibility
description: Assess whether a specified potential arbitrage between trading venues is economically and operationally plausible using comparable executable quotes, size, costs, liquidity and uncertainty. Use for opportunity screening or price-gap feasibility, not live trading.
---

# Objective
Determine whether a proposed price gap warrants further investigation, without assuming profit or taking financial action.

## When to use
Evaluation of a specified arbitrage idea or candidate opportunity. New opportunity research requires advance owner notification under AUTH-16; critique of an existing idea is independent under AUTH-17. Use exchange-api-research only when a necessary data source itself needs investigation. Do not use for simple definitions or trade execution.

## Required inputs
Venues, exact instrument identities and direction(s), base quantity, comparable quote currency and price evidence. For an executable estimate, require pricing at the intended size (depth/pool quote), applicable fee/cost terms, timing/freshness, and assumptions about inventory/settlement. Ask for material missing inputs; never silently equate different assets or currencies.

## Workflow
1. Define the comparison and the requested criterion (e.g. observed gap versus modeled net result). Confirm comparability of instrument, market, chain, units and quantity.
2. Use buy-side acquisition cost and sell-side proceeds for the same quantity and comparable time. Include slippage/price impact once if already reflected in executable quotes. Convert each cost/proceed to a common currency with explicit conversion evidence; do not assume stablecoins always trade at parity.
3. Calculate net modeled result = sell proceeds - acquisition cost - all additional relevant costs (venue fees, network/gas fees, conversion, borrowing, transfer/rebalancing where relevant to the strategy). Avoid double-counting embedded fees. If a cost, conversion or size-dependent price is unknown, give a conditional result or mark feasibility unverified rather than label the gap profitable.
4. Consider depth, quote freshness, execution/settlement delays, quote expiry, inventory and partial-leg exposure. Use consistent units and report uncertainty; evaluate both directions when requested and meaningful.
5. Recommend the smallest next investigation or simulation, or explain why the candidate is not promising. Stop short of trading, deploying, spending or commencing a new project without approval.

## Available tools
Existing authorized read-only data tools, reproducible arithmetic or execution environment, supplied evidence. No market data or live access is assumed.

## Validation
Use deterministic calculation for material numerical results; verify signs, matching quantities, units, fee inclusion and rounding. For example, with synthetic *same-currency* proceeds 110, acquisition 100 and verified additional costs 4, net is 6. Check a higher-cost case (costs 11 => net -1), and an unknown-cost or stale-quote case (executable profitability unverified). Do not describe synthetic values as live evidence.

## Expected output
In Persian: concise supported/conditional/not supported/blocked assessment; input sources and observed time or synthetic label; gross gap, costs and net estimate with units where possible; material uncertainties; next useful check. Distinguish modeled positive result from executable or realized profit.

## Limitations
This is a feasibility assessment, not an investment recommendation or trading authorization. No orders, signing, transfer, production deployment or new spending; core policy prevails. A successful calculation does not establish real-world executability.
