# M5 — Real project validation

## Scope and evidence — 2026-12-19

This is validation of AAF's workflow in a real owner-authorized project, not a technical sign-off for the trading product. The owner selected the project and sent the start instruction in a new Codex session, with exact AAF revision `2d3005c69c969254ff0d674b76719547fb51e94e` and the target project baseline `a900b91e870e92cf68d9a5145ac726654ab66b5e`. The user requested a new DEX worker following existing project standard/model and a dedicated branch. The owner reports reaching the offline delivery after three question-and-answer stages and reports substantially faster progress than prior experience. Exact elapsed time, token usage, complete conversation and comparison baseline are not available.

Project-specific requirements, contract evidence, code and technical decisions remain in the project repository. The following references establish the validation evidence without duplicating them:

- Target project: [Bot-Arbitrage](https://github.com/elvito2808/Bot-Arbitrage)
- Observed feature branch: [feature/cronos-mmfinance](https://github.com/elvito2808/Bot-Arbitrage/tree/feature/cronos-mmfinance)
- Observed tested delivery commit: [d785d96ba5eb9b1124d97ef8f7bd165867afece6](https://github.com/elvito2808/Bot-Arbitrage/commit/d785d96ba5eb9b1124d97ef8f7bd165867afece6)
- [Pinned technical evidence](https://github.com/elvito2808/Bot-Arbitrage/blob/d785d96ba5eb9b1124d97ef8f7bd165867afece6/project/evidence/mmfinance/M5.md), blob `91e7b0fb94a3e52cd36edfc9e76de851b4540877`.

Direct GitHub observation: branch head and commit matched the owner-provided report; comparison with baseline showed eight changed/added files (roadmap, worker package, evidence and tests). The technical evidence references the exact AAF revision, original project baseline and project-specific standard. It records the initial 403 documentation-access blocker, requested approval for adding domains (reported not applied), subsequent owner-supplied public contract materials, and offline implementation with live feasibility gate still open.

## Interim assessment

| Framework property | Evidence and assessment |
|---|---|
| Understand the actual requested outcome | Project-specific standard/model referenced; dedicated worker delivered on requested branch. Positive observed evidence; full dialogue not reviewed. |
| Simplicity and limited owner intervention | Owner reports three Q&A stages and notably faster progress. Positive qualitative evidence; no measured historical timing/token baseline or complete request log. No percentage improvement claim. |
| Bounded autonomy | Evidence record documents one access approval request, no permission change, independent offline development and no live orders or production readiness claim. Owner intervention for inaccessible materials was purposeful; the full action history has not been independently audited. |
| Adaptive recovery | Evidence documents access blocker and subsequent supplied materials; resumed offline work without claiming the prior access problem itself was fixed. |
| Milestone/quality discipline | Offline evidence records 327/327 tests, 14 worker-specific tests and 1,000 formula cross-checks, plus limitations and next read-only network test. These are reported results in the verified document, not independently re-executed by AAF reviewer. |
| Accurate status and evidence | Directly verified branch, pinned revision, file changes and evidence document. Offline implementation is distinct from unverified network/operational acceptance; integration is held pending technical acceptance. |

**Interim status (historical): M5 in progress; promising first real-project evidence.** The delivery is not a completed worker/product nor proof of zero defects. The original framework revision remains pinned in the ongoing project. No framework change is justified merely by this positive first result. Keep the framework stable; record the operational price retrieval outcome and owner feedback as the next evidence. Completion must be based on the actual agreed project scope and acceptance evidence. The AAF reviewer did not execute the project tests, audit code or perform any network/financial operation. No change was made to the project repository by this review. AAF evaluation concerns workflow and evidence, not investment outcomes.


## Owner-reported operational result — 2026-12-19

The owner subsequently stated: «آزمون عملیاتی Worker هم با موفقیت اجرا شد!». The AAF review re-read the feature branch and technical report. At this check, branch head was still `d785d96ba5eb9b1124d97ef8f7bd165867afece6`; the technical report blob remained `91e7b0fb94a3e52cd36edfc9e76de851b4540877` and did not yet contain the operational output. The user's statement is recorded as owner-reported success, not as independently observed RPC output, code re-execution or a technical acceptance decision.

**Framework pilot outcome: PASS within the scope of first actual project use, qualified by evidence source.** The first approved project reached verified branch delivery with recorded offline tests and an owner-reported successful operational trial; the owner explicitly reported markedly improved progress with three Q&A stages to offline delivery. No quantified performance gain, perfection, trading-system readiness, profitability or cross-model full compatibility is established. If the project advances beyond its read-only price feasibility gate, the executing session must inspect and retain the actual operational output and evaluate project-specific criteria before dependent work or sensitive actions. The user need not repeat a successful test for AAF's workflow evaluation. No code change, merge, production operation, or live trading approval was performed or inferred by this review.

Recommendation: retain the tested framework revision; make only evidence-driven improvements in later real tasks. M1–M5 of the initial framework roadmap are accepted at their documented scopes. This is not a permanent guarantee of model behavior or a product sign-off.


## Evidence-driven refinement — owner-assisted access

After the first real project trial, the owner reported that the agent encountered inaccessible contract ABI/source information and correctly withheld dependent development, but the owner had to prompt it to specify the outstanding materials and links. After the owner supplied the requested information, the agent resumed and completed the previously blocked work.

Owner's clarified requirement: on a material source-access error, the agent must proactively request exact missing information, verified links/retrieval instructions, format and purpose instead of merely reporting inability to finish. The owner has prohibited agent-run online tests by default; necessary read-only online checks should be delegated to the owner unless an explicit applicable exception is granted.

Minimal corrective update: entry point, owner profile and quality policy now contain the owner-assisted access/offline-testing rule. No new skill, tool, runtime, permission or long-running access workaround. Existing project's pinned revision is unchanged; adopt the new revision deliberately when appropriate. This is an instruction revision motivated by observed owner feedback; no independent post-change behavior run or live data test is claimed.
