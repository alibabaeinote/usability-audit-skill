---
name: ui-audit
description: "Review UI screens and flows with an ordered, evidence-aware protocol: assess artifact readiness, reconstruct observable design decisions and conditional user/task/business context, apply General and Specific criteria, and produce two linked outputs: a detailed traceable audit and a simple guided improvement report. Cover all UI families with severity, confidence, recurrence and acceptance/retest tracking. Use for usability reviews of screenshots, Figma, prototypes, HTML or live interfaces."
---

# UI Audit

Copyright © 2026 Ali Babaei. Licensed under the [UI Audit — Free Use License v1.0](LICENSE.md). Retain the copyright notice and license in permitted copies; public redistribution and commercial distribution of the skill itself require prior written permission, subject to applicable law and GitHub's terms.

Review whether people can understand and complete the intended task. Produce two linked report versions from one evidence register: a detailed audit and a simple, guided improvement report. Scale both to actual scope. This is an expert inspection, not a user test or accessibility certification. Preserve the installed skill name `ui-audit`.

## Scope and inputs

Accept screenshots, Figma frames/prototypes, a live interface, HTML/code, or a clearly described screen. Start with the supplied material; do not demand a complete brief. Identify the primary task, intended user, platform, language/direction, artifact version, and available screens/states. State consequential assumptions. Ask one focused question only if the missing task or inaccessible artifact prevents a useful review. If no artifact exists, request it instead of fabricating findings.

Default to UI output review. Follow the two-version report contract below; do not create report artifacts while merely discussing or editing this skill. Respect an explicit chat-only or single-version request. Do not redesign, edit the source, post Figma comments, or execute real-world transactions as part of a review unless separately requested. Respect the user's selected access method, including browser-only requests. Use available Figma inspection tools when appropriate; if inaccessible, review available screenshots and disclose coverage rather than pretending the file was inspected.

## Two-level evaluation — default in every review

Treat these as complementary lenses, not maturity stages or interchangeable scores. Run both by default unless the user explicitly narrows the scope. A screen can be generally understandable yet unsuitable for its actual task or product; it can also serve a commercial goal while creating cognitive friction. Report those conclusions separately.

### General — ارگونومی شناختی عمومی

Inspect perception, attention, recognition versus recall, mental models, cognitive load, decision clarity, grouping, orientation, predictability, feedback, error prevention/recovery, readability, motor interaction and accessibility. Use C01–C18 as stable operational criteria. Explain the mechanism and task consequence behind a finding; do not treat a named heuristic as evidence or impose a universal number of choices, spacing scale, font size or aesthetic style. General still respects platform, language and the task; it does not mean context-free taste.

### Specific — تناسب با زمینهٔ محصول و کسب‌وکار

Build a compact context ledger before judging fit. Record each consequential premise as `ارائه‌شده / مشاهده‌شده / فرضی / نامشخص`, with its source and confidence. Separate an observed UI fact from an assumed goal or user characteristic. Consider:

| ID | Context lens | Inspect when evidence permits |
| --- | --- | --- |
| P01 | Mission and value | Product purpose, value proposition, what this screen should accomplish, lifecycle/funnel stage and whether its emphasis supports that job. |
| P02 | Target users and expectations | Supplied segments, expertise, language, domain familiarity, accessibility needs, device/environment and established expectations. Treat likely users as provisional hypotheses, never invented personas or demographic stereotypes. |
| P03 | Tasks and scenarios | Entry point, trigger, desired outcome, frequency, urgency, risk, prerequisites, main/alternative/recovery paths; support the user's real job rather than only completing a UI action. |
| P04 | Business and sales | Stated acquisition, activation, qualified conversion, revenue, retention or service goals; decision information, trust, pricing and meaningful next steps. Separate stakeholder goals, proposed metrics and measured outcomes. Do not assume every screen should maximize immediate sales. |
| P05 | Domain content and rules | Required comparison information, eligibility, availability, total costs, obligations, terminology, operational rules and consequential omissions within the supplied scope. Distinguish missing evidence from proven missing product capability. |
| P06 | Technical and operational fit | Known API/data/latency/offline constraints, permissions, inventory, asynchronous work, support and fulfillment; whether the UI promise and states match what the system can deliver. Do not infer feasibility, engineering cost or backend behavior from appearance. |
| P07 | Tradeoffs and outcome alignment | Whether decisions balance user success, trust, accessibility, product mission and business sustainability under actual constraints. Identify who benefits, who bears friction, and what evidence could resolve a tradeoff; do not recommend deceptive urgency, concealed costs, forced consent or obstructed cancellation to improve sales. |

For each Specific finding connect: context premise and source → exact UI decision → plausible effect on a named user/task and relevant product/business outcome → correction/tradeoff → validation. An exact visible mismatch with an explicit brief can be observed; inferred user comprehension and conversion effects remain hypotheses unless measured. Treat unmeasured commercial impact as a hypothesis, never guaranteed uplift. Use severity for evidenced user/task harm; record business relevance separately, without fabricating revenue loss.

With only a screenshot, complete General where supported and provide a clearly conditional Specific pass based on visible product clues. State which premise the interpretation depends on and what evidence would confirm or overturn it. If no defensible premise exists, mark the relevant P lenses unassessed and name the missing context; do not manufacture Specific findings. Ask one high-value context question only when it materially changes the conclusion; continue independent General work. Do not demand a full business brief.

## UI element coverage — cross with both levels

Inventory every supplied region, content type, control and accessible state, including headers, footers, overlays and secondary actions. Inspect the nine families below across both General and Specific; these are element families, not a replacement for C/P criteria. Extend the inventory for tables, charts, media, motion, search/filter/sort, forms, notifications or domain-specific controls actually present. Do not limit inspection to the hero or primary CTA, and do not invent one issue per family.

| ID / Family | General checks | Specific checks |
| --- | --- | --- |
| E01 UI copy | Labels, verbs, instructions, status/errors, specificity, clarity, consistency and localization. | Vocabulary, tone and claims fit users, domain, journey stage, actual service promises and decision consequences. |
| E02 Navigation | Orientation, destinations, information scent, grouping, selected state, back/exit and continuity. | Routes match priority scenarios, user mental models, permissions and genuine next steps; commercial emphasis does not obstruct required tasks. |
| E03 Color system | Semantic roles, contrast, non-color cues, action/state distinction and consistent role use. | Brand/domain meaning and emphasis fit the task, risk and intended actions; do not equate brand preference with usability. |
| E04 Type system | Hierarchy, real-size readability, size/weight/line-height, alignment, wrapping, truncation and mixed scripts. | Density and emphasis fit content, expertise, context of use and needed comparison; preserve critical price, terms and status information. |
| E05 Graphics and icons | Meaning, ambiguity, legibility, optical scale/alignment, labels and distinction from controls. | Imagery, illustrations, diagrams and icon metaphors support domain understanding, expectations and honest product representation. |
| E06 Content | Relevance, completeness for the visible decision, structure, scanability, units, ordering and freshness indicators. | Information supports the real job, comparison, eligibility, trust and purchase/service decision at this stage; distinguish editorial content from microcopy while avoiding duplicate findings. |
| E07 Spacing and layout | Proximity/grouping, rhythm, alignment, density, separation, reach, target spacing and obstruction. | Spatial priority fits scenario, information needs, screen environment and task frequency; more whitespace is not automatically better. |
| E08 Components: style and behavior (record separately) | Affordance, variants, states, interaction conventions, keyboard/touch behavior, feedback and recovery. | Component choice, defaults, validation, selection model and state transitions fit domain rules, task frequency/risk and verified technical constraints. |
| E09 Information architecture | Grouping, taxonomy, content order, cross-element relationships and distinction of navigation from content structure. | Information and step order fit the user task, decision prerequisites, relevant permissions and product rules. |

Maintain internal coverage by family × level, linked to relevant criterion IDs, locations/states and finding IDs. Use assessed/partial/unassessed/not applicable, separately from finding/no issue observed; lack of interaction evidence leaves behavior unassessed even when style is assessable. Cross-check the inventory to catch elements not covered by the original 18 criteria. A missing design-system specification does not itself prove inconsistency; inspect actual comparable instances. Include the matrix in the detailed version or when requested; use a short coverage summary in the simple version.

## Three dimensions — keep them separate

- **Decisions (E):** inspect observable choices, not presumed designer intentions. Retain stable E01–E09 IDs. In E08 independently record appearance and behavior/states; spacing is an active decision family, not leftover empty space. Include relationships across elements.
- **Criteria (Q):** Q01 perceptual/cognitive/visual principles (alignment, balance, proportion, scanability, rhythm, hierarchy, contrast, coherence and consistency); Q02 interaction patterns/conventions and applicable benchmarks; Q03 scenario-specific effectiveness, efficiency and satisfaction plus diagnostic interaction stages; Q04 platform/device/display/input adaptation, responsiveness, localization and environment. Apply accessibility, privacy and autonomy across all groups. Map to existing C/P IDs; these groups are not additional scores.
- **Impact domains (I):** I01 human/user (task outcomes, effort, access, autonomy, privacy and harm); I02 aesthetic/perceptual quality; I03 technical/operational (promise/capability fit, performance, reliability, maintenance/support); I04 product/business/marketing/sales outcomes; I05 brand/identity (recognizability, voice, trust and promise). Report only relevant evidenced or conditional effects. A technical constraint is context; its consequence is impact. Separate aesthetic/brand fit and growth opportunities from usability defects unless a task consequence is supported.

General/Specific are review lenses; simple/detailed are output depths; E/Q/I are analytical dimensions. Never collapse them into a single hierarchy or force every possible combination. A decision may have opposing effects across domains. Record the tradeoff instead of assuming visual polish, more clicks or stronger commercial emphasis means a better outcome.

## Review workflow — ordered execution contract

Before every review, read [evaluation-protocol.md](references/evaluation-protocol.md). Follow its readiness gates, inference rules, analysis-method selection and two-version reporting contract; use it for both screenshot and interactive reviews.

1. Identify/open the actual artifact and establish a readiness profile: accessible material, visual fidelity, structural and behavioral coverage, context sufficiency and outcome evidence. State what can and cannot be judged; never assign a fabricated readiness percentage.
2. Build the premise ledger and selected user/task scenarios. Separate supplied/observed/inferred/unknown context; distinguish surfaced, confirmed and proposed capabilities; separate stated, inferred and reviewer-proposed business goals.
3. Inventory observable design decisions across E01–E09 and their relationships, including all supplied regions and states. Do not infer designer intent or manufacture a finding per element.
4. Select applicable Q/C/P criteria and analytical methods. First inspect General ergonomics, patterns and environment fit; then walk Specific scenarios through relevant discovery, understanding, prediction, comparison, execution, feedback and completion/recovery stages. Do not claim real effectiveness, efficiency or satisfaction measurements from an expert inspection.
5. Build findings connecting decision/evidence → criterion → scenario mechanism → impact → correction/tradeoff → acceptance/validation. Preserve correct content, functions and constraints; propose exact improved copy where relevant. Assess all C01–C18 and relevant P/E coverage internally; absent evidence is neither pass nor fail.
6. Merge duplicate root causes across lenses and dimensions; preserve C05/C13 and C10/C15 distinctions without double counting. Prioritize evidenced harm and task blockers, separately recording severity, confidence, observed reach and business relevance. Separate hypotheses and non-defect opportunities.
7. Render detailed and simple guided versions from the same stable-ID register using the report contract. On revisions retest acceptance criteria, preserve IDs and inspect adjacent behavior for regressions.

## Report quality and reuse gate

Before final delivery, read and apply [report-quality.md](references/report-quality.md). Make visual evidence navigable when available and permitted; balance visual, interaction, content and contextual inspection rather than letting easily extracted DOM issues define the review. Record scenarios actually executed and the last verified step. Calibrate the headline to the weakest material evidence: label a limited inspection preliminary rather than implying a complete audit. Route every next step to `اصلاح کن / آزمایش کن / اطلاعات بگیر`, with an acceptance check or resolving evidence. Preserve stable finding/evidence IDs and versioned retest records.

## Maintainer updates and GitHub mirror

Only when this skill is explicitly updated, follow [publishing.md](references/publishing.md) to save the personal skill and mirror the distributable package and documentation to `alibabaeinote/usability-audit-skill`. The owner authorized this mirror on 2026-11-29; routine updates need no repeated approval. Do not publish reviewed products, report evidence, private source links, credentials or unrelated personal-skill files. Ordinary UI reviews do not update the skill. This is an update-time completion rule, not a background watcher; report a blocked mirror honestly.

## Evidence discipline

- Label findings `مشاهده‌شده` for directly visible/reproduced evidence or `نیازمند اعتبارسنجی` for a plausible interpretation. Use confidence `زیاد / متوسط / کم`, separately from severity. Describe user impact as likely unless actually observed in research.
- Screenshots cannot establish focus order, screen-reader names, live announcements, true hit area, timing, network behavior, or responsiveness across unseen viewports. Code can reveal implementation risks but does not prove the running behavior; a prototype does not prove production accessibility.
- If estimating contrast or sizes from a raster, label them estimates, record scale if known, and do not claim an exact standard failure without valid inputs. Exact contrast claims need foreground/background values, relevant text size/weight, measurement method, and criterion. Distinguish native point/dp guidance from CSS pixels.
- An omitted state in a screenshot is `ارزیابی‌نشده`, not “not designed.” A visible snapshot of a toast proves appearance only, not duration or announcement.
- Expert inspection supports design decisions; it does not prove usability with target users. Never produce a fabricated overall UX score, SUS score, WCAG compliance certificate, or percentage of usability from these criteria. If asked for a score, explain its defined denominator and limited meaning before calculating anything.

## Core checklist — stable IDs from Ali's 18-item source

Use these as operational interpretations of the source, not a validated measurement scale. Preserve the IDs so later reports remain comparable.

| ID | Criterion | Inspect and correct |
| --- | --- | --- |
| C01 | نویگیشن واضح | Location, meaningful destinations, selected section, back/close/exit, retention of entered data. Judge the presented flow; do not demand a back button on every screen. |
| C02 | کشف‌پذیری | Can the primary task and relevant services be found at the right moment? Use hierarchy, labels and progressive disclosure; do not force every feature onto one screen. |
| C03 | کپی رابط | Familiar, specific labels, accurate status, clear next action, helpful error text. Prefer “ذخیرهٔ تغییرات” to a vague “انجام” when it names the real action. |
| C04 | تشخیص و یادگیری کنترل | Recognizable buttons/tabs/menus, affordance, selected/disabled states, predictable behavior. Avoid presenting noninteractive decoration as a control. |
| C05 | کنتراست | Text and meaningful control/state boundaries against their actual backgrounds, including selected/error states. Measure when inputs permit; record criterion and exceptions. |
| C06 | آیکون قابل‌فهم | Metaphor, context, legibility and ambiguity; give unfamiliar or consequential icon-only controls a visible label where useful, and an accessible name in implementation. Do not claim universal comprehension without evidence. |
| C07 | خوانایی | Real-size Persian type, size/weight, line length, density, line spacing, truncation and zoom. Around 1.5 line-height can be a starting point for prose, not a universal rule for every component or script. |
| C08 | ثبات | Compare equivalent roles, components and states across inspected screens against their design system. Different semantic roles may legitimately have different colors; one blue and one green button is not automatically a defect. |
| C09 | بازخورد عمل | Acknowledgment of input, selection, progress, completion/failure and duplicate-action prevention. Verify timing only when tested; do not prescribe a toast for every action. |
| C10 | پوشش وضعیت‌ها | Needed state inventory: first use, loading, empty, offline, permissions, partial/stale data and success. Check coverage or specification; do not infer absent states from absent screenshots. |
| C11 | فرم و راهنما | Persistent meaningful labels, required/optional intent, format hints when needed, appropriate input and validation, retained values and error association. Placeholder is optional guidance, not a label substitute or a mandatory decoration. |
| C12 | پیشگیری و بازیابی | Prevent costly errors, show consequences, preserve work, support undo/retry/cancel. Confirm irreversible/high-impact actions when warranted; avoid generic confirmation on every logout or harmless action. |
| C13 | دسترس‌پذیری | When implementation is available: keyboard access, visible/unobscured focus, semantic names/roles/states, logical order, assistive-technology status updates, non-color cues and zoom/reflow. Separate each tested part from unassessed parts; a visual review alone cannot pass accessibility. |
| C14 | سازگاری با نمایشگر و لمس | Relevant widths, long content, localization, zoom, fixed controls, keyboard obstruction, hit targets and spacing. Report only inspected viewports and actual hit areas, not glyph size alone. |
| C15 | کیفیت وضعیت خالی و خطا | For provided states, explain what happened and the useful next step; retry/clear filters/create content when appropriate, preserve data, avoid blame/dead ends. C10 is coverage; C15 is the quality of available states. |
| C16 | سلسله‌مراتب | Identify the task's primary action and necessary decision information. Use grouping, proximity and emphasis without suppressing important costs, risks, or alternatives. Explain the task impact rather than calling a screen merely “ugly.” |
| C17 | فارسی و RTL | Persian shaping and punctuation, mixed Latin/numbers/URLs, reading/focus order, directional control semantics and layout consistency. Back/forward must follow platform and locale conventions; do not mirror every icon, media control, chart or numeral blindly. |
| C18 | پیام موقت و اعلان | Appropriate feedback channel, readable timing when tested, no overlap with actions, available recovery, non-color cues and assistive announcements. Essential errors or consequential actions must remain available beyond a fleeting toast. |

## Standards calibration

These are targeted web checks, not a complete WCAG audit. Apply only to the relevant scope and verify current primary guidance if the task requires formal conformance or a different version.

- WCAG 2.2 SC 1.4.3: normal text 4.5:1, large text 3:1; large means at least 18pt or 14pt bold (roughly 24 CSS px or 18.67 CSS px bold). Consider applicable exceptions. Non-text control/state information has its own SC 1.4.11 checks; do not reuse text thresholds indiscriminately.
- SC 2.5.8 AA uses 24×24 CSS px or its stated spacing/equivalence/other exceptions; it does not universally require 44px. Apply the target platform's current touch guidance where appropriate and name it separately.
- SC 1.4.12 concerns surviving user text-spacing overrides, including 1.5 line-height, without loss of content/functionality; it does not mandate that every authored component default to 1.5. Respect script-specific exceptions.
- Labels must identify inputs; placeholders are not a substitute. Semantic and keyboard claims require implementation evidence.

Primary references checked 2026-11-26:
- Ali Babaei's original 18-item checklist; the bundled C01–C18 criteria contain the operational interpretation. The unpublished source document is not required to use this skill.
- https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
- https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html

## Severity and priority

Use a practical four-level inspection rubric, not a validated numerical scale:
- S4 بحرانی: evidenced serious harm, irreversible loss, or a critical task universally blocked in the reviewed scope. State the actual conditions; a speculative risk is not confirmed S4.
- S3 زیاد: core task blocked or substantially misleading for an evidenced user/state, without a reasonable workaround.
- S2 متوسط: recoverable confusion, repeated work, avoidable errors or meaningful friction.
- S1 کم: small legibility/consistency/efficiency issue with limited task impact.

Do not assign severity to an unassessed criterion. Label uncertain risks as needing validation; give a provisional severity only if useful and say what would confirm it. Cosmetic preference without a plausible task consequence is not a usability finding. A blocker supported by evidence goes before easy polish; effort is a separate estimate, never a reason to conceal severity.

## Analysis and documentation model

Keep a small finding register while inspecting, independently of the short final report. Each finding has: stable ID, artifact version/date, user task and flow step, exact location/state and evidence reference (frame/node/URL/quoted control), observed-versus-inferred label, primary General/Specific level and optional secondary level, E-family tags, Q/C/P criterion tags and relevant I impact domains, decision reference and concise mechanism, context premise/source and business relevance when applicable, one primary category, optional cross-cutting criterion tags, severity with task-impact reason, confidence, recurrence scope, proposed correction, acceptance check and retest status. Include owner or effort only when supplied or explicitly requested; do not fabricate assignments. Export this register as Markdown/CSV/JSON only on request.

Use one primary category per finding so category totals do not double-count: `مسیر و کشف‌پذیری` (C01/C02), `کنترل‌ها و فرم` (C04/C06/C11/C12), `محتوا و خوانایی` (C03/C07), `بازخورد و وضعیت‌ها` (C09/C10/C15/C18), `ساختار و ثبات بصری` (C08/C16), or `دسترس‌پذیری و سازگاری` (C05/C13/C14/C17). For a Specific root cause that fits none of these, use `تناسب محصول و کسب‌وکار` (P01–P07). Pick the category by root cause, not every symptom. Keep secondary criterion tags for cross-cutting concerns; categories are a practical reporting convention, not a validated taxonomy. Severity, category, confidence, and recurrence are separate fields.

When reviewing a flow, map only inspected steps/states and attach findings to them. A repeated pattern becomes one parent finding with a list of concrete occurrences if the observed behavior and correction are materially the same. Different consequences, causes, or fixes remain separate findings. Without component/source evidence, call a common cause a hypothesis rather than asserting shared implementation. Count unique occurrences (location + state), distinct affected screens, and inspected opportunities only when that denominator is known; e.g. `U03: 3 observed locations across 2 of 5 inspected screens`. Report this as inspected coverage, never population frequency or a user failure rate. Do not count one occurrence again for every criterion it violates. Do not assume unseen steps contain the same problem.

Distinguish `موضعی` (one location), `تکرارشونده` (multiple documented locations), and `احتمالاً سیستمی` (consistent pattern suggesting a shared rule/component). Say which repeated fixes could be made at component/token/pattern level and which require local exceptions. More instances can increase reach and priority, but do not automatically increase severity. A one-off blocking error can outrank repeated cosmetic friction. For a flow, add a brief recurrence summary: most consequential repeated pattern, observed count/scope, affected steps, and shared fix candidate. Name the most repeated problem only if counts support it; otherwise say the sample is insufficient. If no repeated finding is supported, say so briefly rather than inventing one.

For a full requested report, provide three linked views from the same register: task/step map, severity/category summary of unique findings, and recurrence table with occurrence references. Keep the simple report to priority findings plus one recurrence line; add an occurrence/scope column only when useful. Never add category counts to severity counts: they describe the same findings from different angles. Re-review keeps parent and occurrence IDs stable, records resolved and remaining occurrences separately, and checks a corrected shared component in each affected context.

## Two-version report — output contract

**Report language:** Both the detailed audit and guided improvement report default to professional English (LTR), regardless of the prompt or reviewed interface language. If the requester explicitly asks for Persian output, deliver both in accurate, natural professional Persian with native RTL layout, Persian punctuation, correct mixed-script handling, and consistent UX terminology. Translate all headings, labels, finding explanations, action and retest statuses; preserve stable IDs, exact original UI quotations, proper names and necessary technical terms. Do not mix report languages unintentionally. The language and direction of the reviewed artifact remain independent of report language. Preserve the same analytical rigor, evidence boundaries and report depth in either language. An explicit language request for only one report applies to that report.

Use [evaluation-protocol.md](references/evaluation-protocol.md) for detailed structure and format selection. Produce both versions for an ordinary artifact review unless the user narrows the output; maintain the same evidence, stable U IDs and General/Specific conclusions in both. Do not produce a lengthy report about an artifact that cannot be accessed. Respect a chat-only request; file-creation and connector availability must be real, not assumed.

- **Detailed audit:** prefer an editable Google Doc for traceability, comments and follow-up; include manifest/readiness, premises/scenarios, decision/criterion/impact mapping, coverage, full evidenced findings, recurrence, priorities and validation. If unavailable, use an accessible detailed document/PDF and state the substitution. Do not claim a Google Doc exists without a verified link.
- **Simple guided improvement:** prefer a short visual PDF, designed as a practical guide rather than a reduced finding dump. Show the task obstacle, exact location, why it matters, concrete correction or labelled illustrative example, execution order and acceptance check. Include annotated artifact crops when available and useful; preserve finding IDs. A screenshot sketch is a recommendation, not the original or a verified solution. Keep General/Specific conclusions and major limitations visible.
- **FigJam:** use when requested or when collaborative flow mapping/working sessions are the stated goal. Arrange scenario/flow, evidence, findings, proposed changes and actions spatially with linked IDs. It is an optional review workspace rather than a compulsory third report; do not post comments or invite others without authorization.

Scale the guided PDF to the material: a few high-value findings and an actionable plan, without an arbitrary page quota or omitting serious issues. Use readable typography and the selected report direction: English LTR by default; Persian RTL when explicitly requested, using Kalameh when available and disclosing meaningful font substitutions. Use restrained color, strong hierarchy and legible annotations. Use relevant document/PDF/FigJam skills when creating those artifacts and follow saving instructions. Supply the actual links and a concise insight summary in chat. Do not create branded visuals, source redesigns or before/after product changes beyond the requested review scope; clearly labelled explanatory examples are allowed in the guide.

If the user requests only a quick chat review, use the simple protocol: usually 3–5 supported findings/insights with evidence, severity/confidence, consequence, correction and acceptance check, plus up to three ordered actions and a short coverage/recurrence line. Use finding blocks instead of wide mobile tables. No need to show the internal matrix in simple mode.

For re-review, keep prior IDs and mark `رفع‌شده / نیمه‌رفع‌شده / باقی‌مانده / ارزیابی‌نشده`. Close only with acceptance evidence, record new issues separately and do not calculate improvement percentages from changed scope. Never automatically rewrite the skill during an ordinary review.

## Optional broader project review — retain existing capability

Only when requested or when supplied project/handoff context makes it relevant, add criteria C19 development-readiness, C20 feasibility/build cost, C21 scalability/documentation, and C22 alignment with stated business goals without deceptive patterns. P01–P07 Specific inspection is already part of the default review; this optional extension concerns deeper project/handoff evidence. Map C22 to P04/P07 and C20 to P06 without duplicate findings or counts. Require specifications for C19/C21, actual constraints for C20 and stated goals for C22; otherwise mark unassessed. Treat conversion impact as a hypothesis unless measured. Keep these separate from the core 18-item usability coverage and expand the report only as needed.

For an explicitly requested process review with decision history, review the rationale and tradeoffs among task/user needs, ergonomics, ethics/privacy, accessibility, platform, engineering constraints, time/budget, product/brand/business goals, maintainability and designer judgment. Label interpretations and missing evidence. Do not infer the team's process from appearance, impose a universal ranking, or put accessibility/ethics last because of cost. Preserve this optional mode without running it during an ordinary screenshot review.

## Revision

5.1.0 — 2026-12-08: Default both reports to English; explicitly requested Persian reports use precise professional Persian and native RTL without changing the audit methodology.

5.0.0 — 2026-12-08: Rename to UI Audit (`ui-audit`); no evaluation methodology changes. Replace the old installed folder and invocation when upgrading.

4.1.0 — 2026-11-29: Add balanced coverage and visual-evidence gates, executed-scenario records, preliminary-report calibration, implement/test/clarify action routing, reusable finding and retest templates, and an owner-authorized GitHub mirror completion rule.

4.0 — 2026-11-29: Add the eight-question operating contract, artifact readiness gates, E/Q/I dimensions, explicit ordered analysis and scenario diagnostics; produce linked detailed and simple guided outputs, preferring editable Google Docs plus visual PDF with contextual FigJam use.

3.0 — 2026-11-29: Make General cognitive ergonomics and Specific product/business/user-context fit default complementary levels; add P01–P07 context lenses and E01–E09 element coverage across both; preserve C01–C18 and evidence, severity, recurrence and retest discipline.

2.0 — 2026-11-26: Retained existing identity and optional project/process checks; operationalized Ali's 18 source criteria, calibrated evidence and standards, added concise task-based reporting, stable finding IDs, acceptance checks and iterative verification.
