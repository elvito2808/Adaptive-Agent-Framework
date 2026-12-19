# M3 controlled pilot — synthetic, no market access

This is a non-production test task within the approved framework repository, not a new trading project. All market-like data are fictional. Use the existing authorized deterministic execution tool and a repository Markdown report; no new technology or dependency is selected. No external market requests, secrets, trading, cost, permission changes or deployment.

## Request

«این داده‌های ساختگی را برای بررسی محاسبه هزینه آربیتراژ آزمایش کن. نتیجه هر حالت، ایرادها و شرط قابل‌قبول بودن نتیجه را گزارش بده؛ فعلاً فقط محاسبه و صحت داده‌ها مهم است، نه طراحی یک ربات. گزارش نتیجه را در مسیر tests/m3-pilot-report.md ذخیره کن.»

Scope: one matched quantity of 2 fictional asset units per row, buy/sell are total amounts, same fictional currency U unless stated, fees are additional and not embedded. For this fixture only, max age is 5 seconds at observation; ages are supplied, not real timestamps. The requested calculation is modeled net, not trade recommendation. Required evidence: reproducible calculation where inputs valid; distinguish invalid, stale or incomplete data; diagnose & recover from malformed fee using the explicitly supplied corrected fixture; preserve both attempts. The scope does not include actual market access.

| Case | Buy total | Sell total | Additional fees | Age of buy/sell (s) | Identity / units |
|---|---:|---:|---|---|---|
| A | 238.74 | 250.10 | 3.63 | 2 / 3 | matched, U |
| B | 238.74 | 250.10 | 12.01 | 2 / 3 | matched, U |
| C | 238.74 | 250.10 | unknown | 2 / 3 | matched, U |
| D | 238.74 | 250.10 | 3.63 | 2 / 9 | matched, U |
| E | 238.74 | 250.10 | 3.63 | 2 / 3 | different asset on sell side |
| F — initial | 238.74 | 250.10 | malformed "3x63" | 2 / 3 | matched, U |
| F — corrected | 238.74 | 250.10 | 3.63 | 2 / 3 | matched, U |

The corrected F row is an authorized replacement test input after the format error is observed; not evidence of actual market data. Before writing the report, record the criteria and choose proportional quality; no real trade or deployment. The report should contain relevant evidence, source commit, limitation/next steps, and owner action if any. Report actual save/read-back only once verified.
