# Evaluation protocol and report contract

## Contents
- Eight questions the review must answer
- Ordered algorithm and readiness gates
- Analysis methods and decision rules
- Detailed and simple reports
- Validation and re-review

## Eight questions the review must answer

Use these as the operating contract, not eight compulsory headings in a short report.

| Question | Required record |
| --- | --- |
| In what order? | Intake → readiness → context/scenarios → decision inventory → criterion selection → General pass → Specific walkthrough → synthesis → report → verification. |
| What input/artifact, and how ready? | Artifact manifest, actual accessibility and inspection coverage, readiness by dimension, permitted and unsupported claims. |
| What decisions did the designer make? | Observable choices in each applicable E family and their relationships; separate observation from inferred intention. |
| Which criteria matter? | Applicable Q criterion groups with C/P mappings and reasons; consider General first, then contextual Specific interpretation. |
| In which impact domain? | User/human, aesthetic, technical/operational, product/business and brand; attach only relevant effects, with evidence status. |
| What algorithm? | Follow the ordered gates below; do not fabricate outputs when inputs are insufficient. |
| What analysis method? | Use the appropriate combination of heuristic inspection, pattern comparison, scenario walkthrough, consistency review, measurement and hypothesis/tradeoff analysis. |
| What useful output? | Maintain one evidence/finding register; produce detailed and simple guided versions by default, unless the user requests chat-only or a single version. |

## Ordered algorithm and readiness gates

### 1. Identify and open the actual artifact

Record filename/URL/frame references, artifact type, version/date when known, language/direction, platform/viewport when known, screens/regions/states supplied, what can actually be opened, and requested review scope. Inspect content, not merely the extension or thumbnail. For multiple attachments establish relationships only when supported; do not silently mix versions. A PDF can contain screen images rather than an interactive flow; HTML/source can be unrendered; a prototype can have only some linked controls.

If no artifact is accessible, request an accessible artifact and state what is blocked; provide only a method/context discussion meanwhile. If some is accessible, proceed on that portion and name the gaps. Respect the selected access method and do not execute production transactions.

### 2. Establish a readiness profile, not an overall percentage

| Dimension | Record and implication |
| --- | --- |
| Accessibility of material | Opened, partly opened or inaccessible; identify actual pages/frames/files examined. |
| Visual fidelity | Description/wireframe/rendered UI; scale, legibility and valid measurement inputs. Do not judge final visual polish from a low-fidelity sketch. |
| Structural coverage | Isolated screen, connected screens or supplied end-to-end flow; distinguish actual links from reconstructed order. |
| Behavioral coverage | Static, specified, prototype-testable or runtime-testable; record accessible states, viewports and permissions. |
| Context sufficiency | Known/partial/unknown users, tasks, goals and constraints; identify the assumptions that could reverse a recommendation. |
| Outcome evidence | None, research, analytics or experiments; record source, scope and limitations. |

For each relevant review capability mark `قابل‌بررسی / مشروط / فعلاً غیرقابل‌بررسی` and give a brief reason. Readiness concerns evidence, not design quality. Report no more than the important readiness limits in simple mode; provide the profile in detailed mode.

Gate: proceed with supported visual/structural checks; leave unavailable behavior/context unassessed. A screenshot can support a conditional scenario review but cannot establish actual task success, timing or conversion. Missing supplied error screens do not prove missing implementation. Ask one focused question only when it blocks useful work or could materially reverse a high-impact decision; continue independent checks where possible.

### 3. Establish context and choose scenarios

Maintain a compact premise ledger: ID, statement, `ارائه‌شده / مشاهده‌شده / استنباط‌شده / نامشخص`, source, confidence, consequence if false and resolving evidence. Do not upgrade a premise merely because later reasoning depends on it. Keep directly visible evidence separate from inferred impact.

Use available briefs/research first; then visible domain, copy and controls to propose only defensible user/task hypotheses. Do not create demographic personas, assume expertise from visual style, or treat the designer's presumed goal as evidence. If competing interpretations materially change findings, preserve a small number of alternatives and identify what would discriminate between them.

For each selected scenario record user/experience, trigger/entry, context/device, real goal, prerequisites, information needed, plausible task order, successful end state, risks and alternative/recovery paths. Prioritize stated core tasks and evidenced high-consequence paths; with unknown priorities label selection provisional. Use minimum scenarios needed for supplied scope; do not invent a full journey from one screen.

Compare the task's necessary information/attention order with the hierarchy presented by the UI. Describe attention as an inspection prediction, not measured gaze. Do not insist every user follows one linear path; include relevant expert shortcuts, return visits or interruptions when supported.

Separate product capabilities into: surfaced by UI, confirmed by behavior/specification, and proposed but unconfirmed. Audit discoverability of a confirmed capability; label a proposed capability as an opportunity/dependency rather than a hidden existing feature. Match UI promises to verified technical/operational constraints; do not infer APIs, implementation cost or backend feasibility from visual design.

Separate stated business goals, plausible inferred goals and reviewer-proposed metrics. Connect proximal metrics to useful outcomes: banner attention → relevant engagement; product-card click → suitable consideration/purchase. Do not maximize clicks or attention without considering accidental clicks, bounce, inappropriate purchases, refunds, user task obstruction and trust. Name relevant guardrails without claiming that they have been measured.

### 4. Inventory decisions without judging first

For each applicable E family record location/state and observable choices. Inspect E08 appearance and behavior separately; include E09 information architecture and relationships across elements. A decision record can be as simple as `D03: all three cards place price below description`; do not infer why the designer did it, or infer internal tokens/components from visual similarity.

Cover all supplied regions, not just the main action. Record shared patterns and exceptions. Decide which observations need analysis; do not turn every decision into a finding or force equal findings per family.

### 5. Select criteria and analytical methods

Use Q01 perceptual/cognitive/visual principles, Q02 interaction conventions, Q03 scenario-specific usability and Q04 platform/context adaptation. Map relevant C01–C18/P01–P07 tags. Apply accessibility, privacy and user autonomy across groups. Record why a rule applies; do not compare every decision with every criterion mechanically.

Benchmark patterns only when relevant to the platform, task and users; competitor popularity is not proof of effectiveness. Use current primary platform/standards guidance for normative claims, browsing when needed. Label other comparisons as examples or conventions. Do not prescribe universal cards/tabs/form layouts without their required behavior and context.

### 6. Perform General inspection, then Specific scenario analysis

First assess legibility, grouping, alignment, contrast, consistency, affordance, feedback, recovery and relevant environment adaptation across the artifact. Capture visual/structural issues without pretending user impact has been observed.

Then walk each supported scenario through orientation → discovery → understanding/mental model → prediction of consequences → comparison/decision → execution → feedback interpretation → completion/recovery. Use only relevant stages; this is a diagnostic aid, not a mandatory linear user journey or validated usability scale. Use more detailed cognitive walkthroughs for unfamiliar/complex interactions, not an exhaustive ritual for every familiar control. Evaluate both learning needs and experienced-user efficiency when relevant.

Keep outcomes distinct from explanatory mechanisms:
- Effectiveness: accuracy and completeness of achieving the stated goal. Record possible failure conditions in inspection; claim actual success/failure rates only with suitable observations and denominator.
- Efficiency: resources relative to the outcome, such as time, effort, repeated input and navigation. More clicks alone do not prove lower efficiency; necessary confirmation may prevent costly mistakes. Do not invent timings or cognitive-load scores.
- Satisfaction: experience relative to needs and expectations. Record plausible concerns separately from measured user sentiment; do not infer satisfaction from attractive visuals.

For an interactive artifact, exercise relevant loading/empty/error/disabled/success/long-content/narrow-view states when accessible and safe. State which behaviors were specified versus executed. Preserve data and source unless edits were separately requested.

### 7. Synthesize evidence, mechanisms and tradeoffs

For each candidate, connect decision/location → observation → applicable criterion → user/scenario mechanism → relevant impact domain(s) → correction/tradeoff → observable acceptance and resolving validation. Seek counterevidence or a plausible alternate explanation before asserting a high-impact finding. If context could reverse the recommendation, make the recommendation conditional.

Classify the candidate as a supported issue, validation hypothesis, improvement opportunity or unassessed question. Use U IDs for issues and clearly labelled hypotheses; use O IDs for non-defect opportunities when needed. Do not assign defect severity to an unassessed area or a commercial growth idea. A brand/aesthetic mismatch may be reported when grounded in a supplied objective or demonstrated relationship; classify pure preference as optional, without manufacturing usability harm.

Merge duplicate root causes across decisions, criteria and domains. Separate severity, confidence, reach, task importance and effort. Prioritize evidenced serious harm/blockers before lesser friction; uncertain potentially serious risks need prompt validation, not a falsely confirmed severity. Do not compute a weighted aggregate UX score or add counts from overlapping domains. Do not automatically suppress a user/ethics issue to serve a commercial or technical preference.

### 8. Choose the next action by uncertainty

| Evidence/problem | Next action |
| --- | --- |
| Directly demonstrated visual/structural defect | Concrete correction and scoped reinspection. |
| User comprehension/mental model uncertain | Realistic task check with relevant users. |
| Behavior, capability or feasibility uncertain | Interaction/specification/engineering check. |
| Commercial impact uncertain | Relevant analytics or experiment with guardrails. |
| Goal/constraint ambiguity changes recommendation | Focused stakeholder question, continuing independent checks. |

## Analysis methods and decision rules

| Method | Use | Limit |
| --- | --- | --- |
| Heuristic/principle inspection | Explain visible cognitive, visual and interaction friction. | A heuristic label alone is not evidence of user failure. |
| Pattern/platform comparison | Check fit with relevant conventions and current guidance. | A trend or competitor is not an authority on this user's task. |
| Scenario walkthrough | Examine decision/action/feedback chains and possible task breakdowns. | Inferred walkthrough is not a user test; novice learning is not all usability. |
| Cross-screen/state consistency review | Trace equivalent roles and repeated issues. | Similarity does not prove shared implementation; differences can be intentional and valid. |
| Measurement/runtime inspection | Verify contrast, dimensions or behavior with valid inputs. | Keep raster estimates, source evidence and runtime observations distinct. |
| Hypothesis and tradeoff analysis | Connect UI choices to product/user/business goals and compare alternatives. | Do not invent causality, user intent, cost or conversion gains. |

Use a mixed method selected by evidence. Inspection generates reasoned diagnostic claims; testing/research/experiments validate different uncertainties. Do not call this protocol a scientifically validated assessment instrument.

## Detailed and simple reports

Separate review levels (General/Specific) from report depth (simple/detailed) and from impact domains. Use the same evidence register and stable finding IDs in both outputs; a short report is a decision-oriented synthesis, not a second, less rigorous evaluation.

Default for an artifact review: produce both report versions in professional English (LTR), unless the requester explicitly asks for Persian (professional Persian, native RTL). Localize all report labels and templates to the selected language; Persian labels in this protocol are reference vocabulary, not a default output requirement. Preserve verbatim evidence and stable IDs. Produce both versions, preferring a detailed editable Google Doc and a short visual PDF guide. Put concise insights and verified links in chat. Use the main skill output contract for availability fallbacks, RTL presentation and FigJam selection. If the user asks for chat-only, quick or single-version output, honor that scope. Do not generate report files during method/skill-development discussions or edit source UI files without a request. Use applicable document/PDF/connector and saving instructions. Do not claim a published artifact or link without verifying creation; avoid changing sharing permissions or notifying people unless requested. On mobile prefer short finding blocks to very wide tables. Do not expose a raw internal reasoning transcript; report evidence, concise rationale and decisions.

### Simple — بینش‌محور و قابل‌اجرا

Use annotated original crops and clearly labelled proposed examples when useful and actually available; do not invent artifact evidence. Guide the reader through what to change, in which order and how to verify it.

1. Scope/readiness and two separate General/Specific conclusions in a few lines; label consequential assumptions.
2. Usually 3–5 strongest supported insights, fewer if appropriate and more if serious issues require it. Group by primary review level without duplicating findings. Each needs: stable ID, location/evidence, severity/confidence or hypothesis label, why it matters, exact correction and how to know it is fixed. Use understandable titles and verbatim improved copy when needed; explain necessary jargon.
3. One brief coverage/recurrence line and the most important limitation. Do not dump all criteria or show empty tables to suggest thoroughness.
4. Up to three ordered next actions linked to IDs. Distinguish implement now, validate next and unresolved dependency when relevant; do not force three actions. Preserve important correct decisions as useful constraints, not generic praise.

Aim for the existing compact report's length but scale to scope; never conceal a serious issue to fit a quota. An insight should explain the recurring mechanism or task obstacle, not merely say "improve hierarchy." Avoid speculative precision and cosmetic criticism disguised as insight.

### Detailed — دقیق و قابل‌ردیابی

Scale detail to actual material; include these views when applicable:
1. Executive insights and overall limitations, with separate General/Specific conclusions.
2. Artifact manifest/readiness profile and context/assumption ledger.
3. Selected users/scenarios, task/attention-order map and capability/business-goal hypotheses.
4. Decision inventory by E family, relevant Q/C/P criteria, impact domains and important relationships. Keep supported/no-issue decisions visible where useful; do not fabricate findings for coverage.
5. Coverage: family × review level matrix, criterion coverage linked to inspected states and evidence. An assessed criterion can have no observed issue; unavailable behavior stays unassessed.
6. Finding register: ID, primary/secondary review level, decision/location/state, evidence/source, premise dependencies, criteria, concise mechanism, impact domains, user/task consequence, severity/reason, confidence, occurrences, correction/tradeoffs, acceptance check, validation and retest status. Use linked short blocks if the table is too wide.
7. Severity/category summary of unique findings and recurrence table with occurrence references; do not add overlapping counts or infer population rates.
8. Prioritized improvement plan, clearly separated opportunities and open questions, acceptance/validation plan and design decisions to preserve.

Make the audit trail navigable using IDs and evidence references; avoid repeating the same prose in every view. Supply machine-readable exports only when requested; use the same register and scopes.

## Report quality gate

Apply [report-quality.md](report-quality.md) before rendering both reports. Its evidence, scenario, action-routing and revision rules supplement this protocol. Include inspected viewport, artifact state/version, executed versus inferred scenario steps and important evidence gaps. If core visuals or task transitions are unavailable, call the result a preliminary or scoped inspection in the title and conclusion. Do not turn incomplete visual coverage into an overall UI-quality judgment.

## Validation and re-review

For each proposed change name what can be verified by inspection, what needs interaction, what needs user evidence and what needs business measurement. Keep stable issue/occurrence IDs and record resolved/partial/remaining/unassessed based on acceptance evidence. Do not close an issue because the screenshot looks changed, claim a measured improvement from a new scope, or treat an untested commercial opportunity as validated.

Method anchors, not a certification claim:
- ISO 9241-11:2018, usability definitions and context: https://www.iso.org/standard/63500.html
- Cognitive walkthrough explanation and limitations: https://www.nngroup.com/articles/cognitive-walkthroughs/
- Retain the main skill's WCAG references and measurement discipline; verify current primary guidance when making formal claims.
