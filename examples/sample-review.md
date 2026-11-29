# Synthetic example — two report depths, one finding

This is an invented teaching fixture, not an audit of an attached image or a real product. It demonstrates report shape only. The fixture states that a Persian booking form has three inputs with placeholders but no persistent visible labels. No HTML, interaction or user research is supplied.

## Detailed view

**Scope/readiness:** one described screen, static/low fidelity. Visual measurements, keyboard behavior, accessible names and completion rates are unassessed. Scenario: check and submit entered patient details. The booking goal is supplied by the fixture; target-user expertise is unknown.

**General conclusion:** disappearing field guidance creates a plausible checking/recovery obstacle. **Specific conclusion:** the issue matters when patient details need verification before booking; the actual consequence depends on surrounding guidance and review steps, which are unknown.

### U01 — Preserve field meaning after entry

| Field | Record |
| --- | --- |
| Evidence | Fixture states that all three fields use placeholders as their only visible labels. |
| Decision | D01: guidance is inside empty inputs and does not persist after entry. |
| Level / family | General, with conditional Specific interpretation; E01/E08. |
| Criteria | C11 form guidance; C03 UI copy. |
| Evidence status | Given in the synthetic description; not independently observed in a rendered artifact. |
| Mechanism | After entry, the user may need to recall which detail belongs in each field. |
| Severity / confidence | Provisional S2; medium confidence in task impact. No measured failure rate. |
| Reach | Three described occurrences on one described screen; no population inference. |
| Correction | Add persistent labels for each actual field. Keep placeholders only for optional examples or format hints. |
| Acceptance | After all fields are filled, each field's meaning remains visible without clearing values. Verify label associations separately in implementation. |
| Validation | Inspect filled/error states, then check any uncertain comprehension with relevant users. |
| Retest status | Unassessed; no revised artifact supplied. |

One parent finding covers the three occurrences because the described cause and correction are the same. Do not count C11 and C03 as two separate defects. Do not infer that accessible names are absent merely because visible labels are missing.

## Simple guided view

**U01 — معلوم بماند هر مقدار برای کدام فیلد است.**

در مثال ساختگی، راهنمای سه فیلد فقط داخل آن‌هاست و پس از ورود مقدار ناپدید می‌شود. هنگام بررسی اطلاعات بیمار، ممکن است کاربر مجبور شود معنای فیلد را از حافظه بازیابی کند.

**شدت موقت: متوسط؛ اطمینان: متوسط.** برای هر فیلد برچسب دائمی بنویس؛ مثلاً اگر واقعاً فیلد کد ملی است، «کد ملی». مثال فرمت می‌تواند داخل فیلد باقی بماند.

**معیار پذیرش:** وقتی همهٔ مقادیر پر شده‌اند، معنای تک‌تک فیلدها همچنان دیده شود. اتصال برچسب به ورودی باید جداگانه در پیاده‌سازی بررسی شود.

**ترتیب اقدام:** برچسب‌ها را اضافه کن؛ سپس حالت پرشده و خطا را بررسی کن. یک علت در سه محل توصیف شده؛ رفتار تعاملی و اثر واقعی بر کاربر هنوز ارزیابی نشده‌اند.
