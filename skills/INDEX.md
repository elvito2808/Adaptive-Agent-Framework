# Skill catalog — AAF v0.2

Read this light index only when the request needs specialized guidance. On a match, load the corresponding SKILL.md, not the entire skill tree. On a simple question, answer directly under the core rules. The owner-facing report remains Persian.

| Skill | Use when | File |
|---|---|---|
| exchange-api-research | Researching market data availability, venue APIs, order books, quotes or blockchain RPC interfaces | [SKILL.md](market-research/exchange-api-research/SKILL.md) |
| arbitrage-feasibility | Evaluating a specified price gap or arbitrage candidate at comparable size, costs and liquidity | [SKILL.md](opportunity-discovery/arbitrage-feasibility/SKILL.md) |
| market-data-prototype | Scoping or implementing a minimal read-only price or quote retrieval prototype in an approved project; clarify missing inputs and obtain technology approval before implementation | [SKILL.md](software-development/market-data-prototype/SKILL.md) |

| trading-connector-development | Adding or materially adapting a Worker, exchange connector or data provider in an approved existing trading project | [SKILL.md](software-development/trading-connector-development/SKILL.md) |
| evm-token-decimals | Verifying ERC-20 precision, exact raw-unit scaling or EVM token arithmetic | [SKILL.md](software-development/evm-token-decimals/SKILL.md) |
| silent-failure-review | Suspected hidden errors, invalid defaults, stale data or risk-appropriate review of financially important paths | [SKILL.md](software-development/silent-failure-review/SKILL.md) |
| change-impact | Cross-module, shared interfaces, downstream regression or other material change impact | [SKILL.md](software-development/change-impact/SKILL.md) |

Use a second skill only if a separate need emerges. No match is not a blocker to ordinary core-governed work. Only if a material capability gap remains consult [external skill reference rules](EXTERNAL-REFERENCES.md); do not read ECC by default. Do not instantiate specialists just to load skills. No skill extends authority, capability or cost approvals.

The first three capabilities remain unchanged. Four ECC-inspired skills were adapted for v0.2; source/license and scope are documented in the external reference policy. Other skills and tools remain deferred until justified. No trading project is initiated by this catalog.

Each package uses the [Agent Skills format](https://agentskills.io/specification) (YAML name and description followed by Markdown). The repository index is the portable manual discovery path. Native client auto-discovery is environment-dependent and not presumed.

To add a skill, use the [minimal skill template](../templates/skill/SKILL-template.md) only when a recurring task justifies it. Add a precise discovery entry; test selection and output against a relevant scenario. For external material, apply the promotion and provenance requirements in the external reference policy. The mandatory owner-assisted access and offline-testing policy applies to all skills, including previously existing ones.
