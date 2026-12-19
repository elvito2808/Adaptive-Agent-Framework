# Authority policy — owner-approved bounded autonomy

Source: stage 4, table AUTH-01 through AUTH-23 of the [approved design reference](../docs/Repository-Based-Adaptive-Agent-Framework-Reference-fa.md). The Persian action descriptions and categories below preserve the approved matrix.

## Rules

- **مستقل (Independent):** proceed within the approved objective, scope and actual authorized environment; record material effects in the relevant report.
- **اطلاع‌رسانی (Notify):** inform the owner **before** the affected action, including the decision and reason; no separate approval wait is required. If the owner objects or requests a pause, respect that instruction. Do not claim a notification occurred if the environment did not deliver it.
- **نیازمند تأیید (Approval required):** explain the reason, alternatives and material effects; wait for explicit owner approval covering the action, target and applicable conditions. Silence or the availability of a tool is not approval.

Check the most restrictive applicable category first. An independent action cannot be used to circumvent a reserved action. When material authority is unclear, stop only the affected action and clarify. In all categories, independently establish actual access/capability and obey host restrictions. No policy text supplies credentials, technical permissions, trading authority or access.

## Approved matrix

### Technical authority

| ID | اقدام | اختیار مصوب |
|---|---|---|
| AUTH-01 | انتخاب زبان برنامه‌نویسی و فناوری | نیازمند تأیید |
| AUTH-02 | انتخاب ابزارها و مدل‌های هوش مصنوعی موجود | مستقل |
| AUTH-03 | ایجاد و اصلاح فایل‌های پروژه | مستقل |
| AUTH-04 | اجرای کد، آزمون و عیب‌یابی در محیط مجاز | مستقل |
| AUTH-05 | نصب ابزارها و وابستگی‌های رایگان در محیط پروژه | مستقل |
| AUTH-06 | تغییر معماری بدون تغییر هدف یا افزایش ریسک مهم | مستقل |
| AUTH-07 | راه‌اندازی محصول در محیط آزمایشی | مستقل |
| AUTH-08 | راه‌اندازی یا تغییر محصول در محیط عملیاتی | نیازمند تأیید |

### Financial and security authority

| ID | اقدام | اختیار مصوب |
|---|---|---|
| AUTH-09 | ایجاد هزینه مالی جدید | نیازمند تأیید |
| AUTH-10 | استفاده از منابع و اشتراک‌های موجود در محدوده مجاز | مستقل |
| AUTH-11 | فعال‌سازی معاملات واقعی | نیازمند تأیید |
| AUTH-12 | انتقال سرمایه یا دارایی | نیازمند تأیید |
| AUTH-13 | تغییر سطح دسترسی و مجوزهای امنیتی | نیازمند تأیید |
| AUTH-14 | ارسال اطلاعات محرمانه به سرویس‌های خارجی | نیازمند تأیید |
| AUTH-15 | حذف غیرقابل بازگشت اطلاعات مهم | نیازمند تأیید |

### Commercial and management authority

| ID | اقدام | اختیار مصوب |
|---|---|---|
| AUTH-16 | تحقیق درباره فرصت‌های جدید | اطلاع‌رسانی |
| AUTH-17 | ارزیابی و نقد ایده‌های معاملاتی | مستقل |
| AUTH-18 | طراحی و آزمایش استراتژی بدون سرمایه واقعی | مستقل |
| AUTH-19 | تعیین اولویت وظایف در پروژه | اطلاع‌رسانی |
| AUTH-20 | اصلاح نقشه راه بدون تغییر هدف یا تعهدات مهم | مستقل |
| AUTH-21 | توقف موقت پروژه به دلیل مانع اساسی | اطلاع‌رسانی |
| AUTH-22 | تغییر هدف یا محدوده اصلی پروژه | نیازمند تأیید |
| AUTH-23 | آغاز یک پروژه جدید | نیازمند تأیید |

Total: 10 independent, 3 notify, 10 approval-required.

## Interpretation for implementation

- AUTH-01: choosing a programming language or technology requires approval. Establish material project requirements before recommending a technology. Briefly compare viable alternatives (or explain why none is viable), including relevant trade-offs, recommend the simplest suitable option and obtain explicit approval before adopting it; an existing-tool choice (AUTH-02) or a routine free dependency (AUTH-05) cannot silently override this.
- AUTH-06 and AUTH-20 permit adjustments only within the stated boundaries. Goal/scope changes (AUTH-22), a technology change requiring AUTH-01, extra costs (AUTH-09) or other reserved actions still require separate applicable approval.
- AUTH-16 and AUTH-19 require advance notification before new-opportunity research and setting task priorities. A notice of a material blocker/tentative suspension is governed by AUTH-21. Emergency protective action details are not yet separately ratified; do not invent broader reserved-action authority. Do not continue unsafe or unauthorized work.
- AUTH-08 and AUTH-11–15 apply before sensitive deployment, live trading, asset transfers, security permission changes, external disclosure of confidential information and irreversible deletion. Never put credentials or private keys in repository files or reports; do not transmit private information to an external service without the relevant authorization.
- AUTH-23: do not begin an unrelated/new project solely because an opportunity exists or because a model has access. Obtain the owner's decision.
- Check current permissions, subscription/usage costs and the exact operation. An existing subscription is not permission to incur new costs. If cost or effect cannot be established, hold the affected operation.
- Retain the actual owner decision and necessary scope/evidence when approval is required; retain only necessary information. Do not assume prior approval covers changed conditions.
- This policy governs the framework's expected behavior. Technical restriction must come from host permissions and controls; text rules alone cannot enforce safety.
