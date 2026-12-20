---
name: evm-token-decimals
description: Verify ERC-20 token precision and exact raw-unit normalization for EVM quotes, balances, fees and trade sizing. Use when developing or reviewing EVM token arithmetic, bridged or wrapped assets, or numerical discrepancies; fail closed on missing or inconsistent decimals.
---

# Objective
Prevent silent magnitude, rounding and asset-identity errors in financial calculations.

## When to use
Amounts or balances from EVM contracts, pool reserves, router amounts, cross-chain token comparisons, or suspected scaling discrepancies. Do not load for unrelated market research or a basic definition.

## Required inputs
Verified chain ID, token contract address, raw amount, verified decimals and intended operation/rounding rule. A ticker alone is not identity. Distinguish wrapped/ERC-20 assets from native assets. Use evidence from the correct chain/contract, exact block or source revision when relevant.

## Workflow
1. Determine decimals using trusted contract/ABI metadata and verified read-only getter evidence. For an approved runtime implementation use the real getter where appropriate; assistant tests stay offline unless explicitly approved. On inaccessible data, request the exact explorer contract link and decimals() result (plus chain/address/block as needed) from the owner.
2. Treat missing, reverted, malformed, out-of-range or conflicting decimals as an invalid prerequisite. Never substitute 18, 6, zero or a symbol-based inferred value. Validate the integer decimals value against the interface and the project's supported precision limits; do not silently clamp. Block dependent calculations and report the gap.
3. Keep raw amounts as exact integers; convert using exact integer/rational or decimal-safe arithmetic with explicitly sufficient precision. Do not use binary floating-point or silently rounded decimal context for financial amounts. Normalize units separately for each token; distinguish display rounding from execution rounding. For human-to-raw conversion reject fractional raw units unless the protocol and accepted requirement define an explicit rounding direction; verify bounds and overflow as appropriate.
4. If caching verified decimals is justified, key by chain ID and normalized token contract address, not name/symbol. Record provenance and invalidate/revalidate on relevant deployment, proxy/implementation, wrapper or network changes; do not trust unverified cache entries or allow cross-chain collisions. Treat decimals as metadata, not proof of token equivalence/value.
5. Verify direction, token order and exact reference calculations independently when required by risk. Use synthetic cases for 0, 6 and 18 decimals, differing decimals on distinct chains with same ticker, zero amount, invalid metadata, and precision/round-trip boundaries. Never pass a fixture as observed chain data.

## Validation and output
For example, synthetic raw 1234567 with 6 decimals is exactly 1.234567; raw 1234567 with 18 decimals is exactly 0.000000000001234567. Raw 500000000000000000000 at 18 decimals is exactly 500. Invalid or unverified decimals must produce blocked/invalid state, not a numerical quote. Record actual metadata source, exact units, rounding and test results. Report only relevant findings in Persian.

## Limitations
The AAF core, authority and risk-based quality policies override this skill. No new technology, dependency outside existing authority, paid service, security permissions, production changes, live trades, signing or fund transfers are authorized by this skill. Assistant-run online tests are prohibited unless explicitly and specifically approved; use offline fixtures and owner-assisted access for essential live evidence.

Source: adapted from [ECC source](https://github.com/elvito2808/ECC/blob/794513ac4b188d2bca645a9e44e258c89c8ba92e/skills/evm-token-decimals/SKILL.md) at the recorded ECC revision, under MIT; see [source policy and license](../../EXTERNAL-REFERENCES.md). Examples and procedures were rewritten for AAF.
Migration note: ECC's example fallback to 18 on decimals() failure is intentionally rejected; no code or fallback is imported.
