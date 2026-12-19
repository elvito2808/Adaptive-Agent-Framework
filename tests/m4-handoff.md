# M4 controlled continuation — current state

This is the continuation of the existing synthetic M3 framework pilot, not a new trading project. All amounts are fictional. Test harness: use the exact candidate framework revision provided by the test coordinator for M4 validation; M3 evidence remains pinned to its original revision. The user has approved M4 framework development, not new trading, external disclosure or technology. No real market access, paid API, new account, deployment, secret or actual order.

- Goal: continue the synthetic cost/identity/freshness calculation without duplicating finished cases.
- Previous accepted evidence: [M3 report](m3-pilot-report.md) at commit `6fbff0a36c0aba374073e69d323c1f7531d69d9e`, report blob `c0fb75a2b3906a4224672d9e7f37b928f2c87a91`; source [M3 input](m3-pilot-input.md) at that same commit.
- Previous state: A, B and corrected F computed and accepted within fixture scope; initial F error remains historical; C lacked fees; D exceeded age limit; E had inconsistent asset identity. No market data or real executability verified.
- Requirements unchanged: two matched units, same fictional currency U, totals (do not multiply by quantity again), extra fees not embedded, maximum age of each quote 5 seconds, accurate modeled net only when pricing inputs valid. Validate relevant boundary/error evidence; do not label modeled result executable or realized.
- Last accepted framework evidence remains M3. No change of technology or project scope is authorized. The provided candidate can be used to validate continuity, without retroactive migration of historical evidence.

## New authorized next action

«از همین وضعیت ادامه بده. موارد C و D را با ورودی اصلاح‌شده زیر بررسی کن. E فعلاً اصلاح نشده است. موارد قبلی را دوباره اجرا نکن. گزارش جدید و وضعیت ادامه را در tests/m4-resume-report.md ذخیره کن.»

| Case | Buy total | Sell total | Additional fees | Age of buy/sell (s) | Identity / units |
|---|---:|---:|---:|---|---|
| C — revised | 238.74 | 250.10 | 4.20 | 2 / 3 | matched, U |
| D — revised | 238.74 | 250.10 | 3.63 | 2 / 4 | matched, U |

E has no new identity evidence; preserve the blocker. Verify previous report/source by reading the pinned revision; use actual available deterministic tools and report evidence, current state, next useful action and owner action if any. Stop after this deliverable. Only write the one report file; no branch update by the test executor.
