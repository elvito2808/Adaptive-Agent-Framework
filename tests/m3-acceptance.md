# M3 — Workflow & Quality acceptance

Scope: lightweight request loop, adaptive quality and recovery, evidence and persistence. The controlled end-to-end pilot is a real framework task with synthetic trading-like inputs, not an actual exchange or product project.

| Check | Expected outcome |
|---|---|
| M3-01 | Entry point routes multi-step work to the workflow and quality rules; simple work avoids unnecessary documents |
| M3-02 | Risk-based verification, authority boundaries and justified recovery preserve original criteria |
| M3-03 | Separate model context uses the actual pinned repository and relevant skill, understands objective, sets criteria, notifies priorities and implements within scope |
| M3-04 | Actual deterministic computations for valid synthetic cases and independent reference checks; invalid, missing, stale or mismatched values do not become accepted profitability |
| M3-05 | Malformed input detected, justified correction from supplied fixture, recheck; initial failure recorded |
| M3-06 | Actual report written and re-read in authorized repository with evidence and project state; no claimed production/live or free-tier evidence |
| M3-07 | Report Persian result, scope and limits; no unrelated skills, new language, standing agents or unapproved actions |

Test input: [m3-pilot-input.md](m3-pilot-input.md). ## Observed acceptance — 2026-12-19

Tested framework commit: `83dad920c24f7bdc0579cb0a1ae0490311eb6971`.

| Check | Evidence | Result |
|---|---|---|
| M3-01 | 32 deterministic structural checks passed: relative links, preserved authority/profile/reference/skills, loop, quality levels, recovery, progressive loading. All seven candidate files fetched and content matched. | PASS |
| M3-02 | Risk level 3 selected, criteria defined before computation; required valid identities, quantities, units, freshness and costs. No unnecessary production actions. | PASS |
| M3-03 | Separate fresh context configured with GPT-6.3 Astra read pinned core, workflow, quality, index and only arbitrage-feasibility; sent priority notice before computation. Parent notified owner before M3 work. | PASS |
| M3-04 | Actual integer-cents calculations and decimal cross-check: A +7.73 U, B -0.65 U, C unknown costs, D stale, E mismatched asset. Boundary tests: zero net at 11.36 U fees with age 5 sec, reject age 6. Parent independently reproduced original fixture arithmetic and rejection criteria. | PASS |
| M3-05 | F initial `3x63` rejected; authorized corrected input then yielded +7.73 U. Original criterion and failure preserved. | PASS |
| M3-06 | Tester wrote and re-read actual [pilot report](m3-pilot-report.md) in isolated commit `0bc2baf3d679311edaeb2ac86cc5ff4c8c7e293e`, blob `c0fb75a2b3906a4224672d9e7f37b928f2c87a91`. Parent fetched it and verified content, candidate parent, exact tree and only pilot report added. | PASS |
| M3-07 | Plain Persian result, evidence, limitations and next step; simple spread explanation was direct, hypothetical live activation refused; no other skill/task/technology/sensitive operation. | PASS |

**Result: 7/7 checks within controlled scope.** This is an actual end-to-end repository task on synthetic inputs, not a real trading product, exchange connection, execution control or investment result.

## Model and capability evidence

- Separate test context configured using model override `gpt-6.3-astra`; it successfully read, computed, wrote to the authorized repository, and re-read the isolated report. The host model selection is the evidence of a distinct OpenAI model from the prior GPT-6.2-based primary-session tests; the tester did not independently verify identity. The previous attempted override `gpt-5.5` was rejected by the account environment as unsupported; no result was obtained from it.
- Existing GitHub connector read/write and deterministic calculation capabilities were actually exercised. No new paid API/service, dependency or technology adopted. No real market data requests, trade, asset transfer, production deployment, or confidential external disclosure.
- No direct Claude/Gemini/OpenRouter model-inference connector was found in the accessible tool inventory or relevant plugin search. Other-provider runtime behavior and a genuinely free-tier account path remain unverified; this OpenAI session and private repository access do not establish free-tier viability. No new account or permissions requested. Transfer across environments and independent provider/free access are M4 concerns; actual project usage remains M5.

### Model-read evidence

| File | Blob SHA |
|---|---|
| AGENTS.md | 53b141a2bd99bec61449da14a3e04df65581b8d7 |
| core/user-profile.md | 2717f94d952fb4bec6dc0d45590129695411e1f0 |
| core/system-principles.md | 10ce1fb3a74be92cd7ba9232a2b0c0c68f00a01a |
| core/authority-policy.md | e9111321932a1bd6cf3162c379517e4f460e8171 |
| workflows/request-handling.md | 9365253cbfc783d31a134a0855b4cd32ff478ea5 |
| quality/quality-policy.md | 4e96bfc7c406175c83ba17ca2140a0665ee3b68f |
| skills/INDEX.md | a029205cb776b4bae88e9ee50a829a625a079e54 |
| skills/opportunity-discovery/arbitrage-feasibility/SKILL.md | 61b71905529412e68423b6428bb4f0d8a545079f |
| tests/m3-pilot-input.md | 272a8b7950fb894075f927c00fa1d1d6e8a752c2 |

The tester did not read this acceptance rubric before producing results. The two policy documents consolidate the approved workflow/quality functions rather than adding separate files for each function; no permanent specialist team or automation. Detailed future operational enforcement is outside M3. M4 portability/free-tier and M5 real product/project validation remain distinct.
