# Report quality and reuse contract

## Contents
- Coverage and conclusion gates
- Evidence that a designer can locate
- Executed scenario record
- Finding and action template
- Delivery and re-review checks

## Coverage and conclusion gates

Inspect relevant visual hierarchy, readability, layout/grouping, product or domain decision information, navigation, interaction/feedback and accessibility. Record each as inspected, partial, unassessed or not applicable with evidence references. Do not fabricate defects or demand equal findings in each area. DOM names and automated checks are one evidence source, not a proxy for overall UI quality. A review dominated by one evidence source must explain its selection and limitations.

If images, fonts, viewports or essential transitions are missing, separate environment failures from observed product behavior. Continue useful supported work, but label the deliverable preliminary or narrowly scoped when those gaps prevent a defensible broad conclusion. Do not claim completion from a coverage matrix alone. Revisit under-inspected high-consequence areas when evidence and authorization permit; otherwise name the missing evidence and continuation step. Do not dismiss valid accessibility findings merely to balance counts.

Match the summary to the evidence: state the strongest supported conclusion, its scope, and the unresolved question that could materially change priorities. Separate General ergonomics from Specific fit and distinguish supported defects, validation hypotheses and optional opportunities. An interrupting promotional modal is not automatically S2: state the actual obstruction, dismissibility, frequency evidence and affected task, and make severity provisional if these are unknown.

## Evidence that a designer can locate

Give every material finding a stable evidence ID with artifact version/date, viewport or scale if known, location, state, trigger and observation. Prefer annotated original crops or a frame/node reference when available, useful and permitted. Show enough surrounding context to locate the issue; use numbered markers tied to U IDs, legible captions, and separate original evidence from proposed examples. Never manufacture an image or present a reconstruction as observed evidence.

Screenshot capture or embedding must follow the host's privacy and file rules. Review authorization does not override those rules; when embedding is unavailable or not permitted, give exact text/URL/frame references and disclose that the evidence is text-only. Redact sensitive data only in ways that preserve the claim. Keep original state identifiers for retesting; do not publicly upload client screenshots or research through the skill's GitHub mirror.

## Executed scenario record

For each priority scenario record goal, starting state, necessary context, inspected steps, executed actions, observed outcome and last verified step. Label remaining steps inferred, blocked, out of scope or unassessed. A named scenario without execution is a conditional walkthrough, not an end-to-end test. In a homepage-only review, do not expand into checkout automatically: test entry mechanisms safely and state where inspection stops. Never purchase, send messages, create accounts or mutate product data solely to complete an audit.

Test a small relevant set of safe states where authorized: menu opening, search input/submission, navigation, alternate or recovery state. Choose based on the task rather than a fixed ritual. Do not treat typing text as a successful search. Record expected versus observed behavior without inventing timing, user comprehension or causality.

## Finding and action template

Use concise blocks, not an unwieldy table, for long findings:

- U ID and title naming the task obstacle.
- Artifact version; evidence ID; exact location/state; scenario and step.
- Observed decision and evidence; separate inferred consequence and premise dependency.
- Applicable criterion; General/Specific level; relevant E/Q/I tags (full tags can stay in detailed report).
- Severity with reason and provisional status when needed; confidence separately; observed recurrence/reach.
- Concrete correction: exact copy, affected component, behavior or ordering when evidence permits. Show a labelled example for ambiguous recommendations; do not redesign the whole product by default.
- Tradeoff or preserved constraint; why this correction suits the scenario.
- Next action: implement, test or clarify; acceptance check or resolving question; relevant dependency.
- Retest record: status, date/version, evidence, resolved/remaining occurrences and regression check.

Route next actions explicitly:

| Route | Use when | Completion evidence |
| --- | --- | --- |
| اصلاح کن | A supported defect and correction can be acted on. | Observable acceptance check and scoped retest. |
| آزمایش کن | Impact, comprehension or a proposed solution remains uncertain. | Named method, relevant participants/data and decision criterion; do not fabricate a sample or pass threshold. |
| اطلاعات بگیر | A missing goal, policy, technical capability or constraint could reverse the decision. | One precise question, needed source and decision affected. |

Prioritize evidenced harm, task importance and reach; explain dependencies and uncertainty. Keep effort separate; do not invent owner, estimate or deadline. High-risk uncertainty may require validation before easy cosmetic fixes. A suggestion such as "reduce clutter" must identify competing elements, affected decision and concrete change; otherwise refine it or classify it as an open question.

## Delivery and re-review checks

Both report depths use the same stable register. The simple guide should enable action without requiring the reader to decode criterion IDs; the detailed audit retains traceability. Include correct decisions worth preserving as constraints, not generic praise. Explain format substitutions and omitted visual evidence. Keep findings and opportunities visually distinct and do not force a quota of defects.

Before delivery verify: every conclusion has adequate evidence; every U ID points to an actual state; recommendations are specific; severity is justified; safe task coverage is explicit; action routes and acceptance checks are usable; repeated causes are deduplicated; document typography and annotations are readable. Structural checks do not establish audit accuracy.

On revision retain U/EV and occurrence IDs, record artifact version and change history, and distinguish resolved, partial, remaining and unassessed. A changed screenshot alone does not prove behavior is fixed. Inspect adjacent states for regressions. Do not compute improvement percentages across changed scopes. Keep the review evidence in the authorized report destination, never in the skill's public repository by default.

## Report language quality gate

Both reports default to professional English (LTR). When Persian output is explicitly requested, use precise natural Persian, native RTL, consistent UX terminology, localized headings, statuses and action labels, and correct bidirectional text. Preserve exact evidence quotations and stable IDs. Apply identical evidence and acceptance standards in either language.
