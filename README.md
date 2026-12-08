# UI Audit

**Evidence-aware UI reviews, from design decisions to actionable improvements.**

[راهنمای فارسی](README.fa.md) · [Skill instructions](skills/ui-audit/SKILL.md) · [Example report](examples/sample-review.md) · [Contributing](CONTRIBUTING.md)

Created by [Ali Babaei](https://github.com/alibabaeinote), Product/UX Designer and UX Design Coach.

UI Audit is an AI agent skill for reviewing screenshots, Figma frames, prototypes, HTML and live interfaces. It connects observable design choices to user tasks, relevant criteria, likely consequences, concrete corrections and acceptance checks. Both reports default to professional English (LTR). Explicitly request Persian for precise professional Persian reports with native RTL layout; the reviewed interface language does not determine report language.

This is a structured **expert inspection**. It does not replace research with target users, establish measured conversion impact, or certify accessibility compliance.

## What makes it useful

| Capability | What you get |
| --- | --- |
| Artifact readiness | An explicit account of what the supplied material can and cannot support. |
| General review | Cognitive ergonomics, readability, interaction, navigation and accessibility risks. |
| Specific review | Fit with the actual product, user tasks, domain rules and stated business goals. |
| Complete decision inventory | Copy, navigation, color, typography, graphics, content, layout, components and information architecture. |
| Traceable findings | Stable IDs, exact locations, evidence, severity, confidence, correction and acceptance checks. |
| Recurrence analysis | Repeated root causes merged without counting the same issue several times. |
| Two report depths | Detailed audit and simple guided improvement report from the same findings. |
| Re-review | Stable IDs and resolved, partial, remaining or unassessed status. |

The framework preserves 18 core criteria (C01–C18), seven context lenses (P01–P07) and nine element families (E01–E09). These are practical inspection aids, not a validated scoring instrument.

## Quick start

1. Install the `skills/ui-audit` directory in a supported agent's skill directory.
2. Supply the actual artifact and, when known, its primary task, intended users and platform.
3. Invoke `ui-audit`. Ask for a quick chat review or both full reports.

Example prompt:

```text
Use $ui-audit to review these appointment-booking screens.
Primary task: find a suitable doctor and reserve an available appointment.
Platform: mobile web, Persian RTL.
Produce a detailed audit and a simple guided improvement report.
Separate observed evidence from assumptions; include acceptance checks.
```

For a short review:

```text
Use $ui-audit on this screenshot. Chat only.
Give the strongest supported findings, their severity and confidence,
specific fixes, and a short coverage statement.
```

## Installation

Migration from 4.1.0: replace the old `usability-audit` installed folder with `ui-audit` and invoke `$ui-audit`. The GitHub repository URL remains unchanged.

For Codex, clone this repository and copy the complete skill folder into your personal skills directory:

```bash
git clone https://github.com/alibabaeinote/usability-audit-skill.git
mkdir -p ~/.codex/skills
cp -R usability-audit-skill/skills/ui-audit ~/.codex/skills/
```

If a folder with that name already exists, compare or back it up before replacing it. The installable skill is the inner `ui-audit` directory, not the repository root. Reload the client if the skill list does not refresh.

Other agents may accept `SKILL.md` and its relative resources, but their installation paths, invocation syntax and tool support differ. Compatibility across clients has not been runtime-tested. GitHub publication does not automatically install the skill in ChatGPT.

## Workflow

1. Open the artifact and define the inspected scope.
2. Assess visual, structural, behavioral and contextual readiness.
3. Record known facts, assumptions and selected task scenarios.
4. Inventory observable design decisions and select applicable criteria.
5. Perform General inspection, then Specific scenario walkthroughs.
6. Connect evidence to task consequences, corrections and validation.
7. Deduplicate root causes and prioritize severity separately from confidence and reach.
8. Render reports and recheck acceptance criteria on revisions.

## Inputs and dependencies

| Input/output | Requirement |
| --- | --- |
| Screenshot or document | A host that can actually inspect the supplied image/pages. |
| Figma | Authorized Figma access or exported frames; inaccessible content stays unassessed. |
| Live UI | Authorized browser access; review does not authorize production transactions. |
| HTML/source | File access; a browser is needed to verify rendered/runtime behavior. |
| Google Doc | An available, authorized document connector. |
| Visual PDF | Document/PDF generation tools and suitable fonts. Kalameh is preferred when available, but not bundled. |
| FigJam | Optional, authorized collaborative workspace; not a mandatory third report. |

The skill contains instructions and resources, not bundled connectors or a standalone application. Missing tools must be disclosed; the agent must never invent a completed document or inspected state.

## Reports and evidence

The default full review produces a detailed editable audit (preferably Google Docs) and a concise visual PDF guide. FigJam is optional for collaborative flow work. Explicit chat-only or single-version requests take precedence. File creation depends on host capabilities.

Each finding links evidence → criterion → task mechanism → consequence → correction → acceptance check. Severity uses S1–S4; confidence remains a separate field. Missing screenshots do not prove that a state was never designed. Static images cannot establish keyboard order, screen-reader behavior, timing, true hit areas or user success rates.

See the [evaluation protocol](skills/ui-audit/references/evaluation-protocol.md) for the complete contract and [synthetic sample](examples/sample-review.md) for report shape.

## Version and validation

Published package: **5.1.0**, with English-default reports and explicitly requested Persian RTL output; the evaluation methodology remains unchanged. See [CHANGELOG.md](CHANGELOG.md). This update adds balanced coverage and evidence gates, explicit scenario-execution records, reusable action/retest templates and an update-time GitHub mirror workflow. Structural validation and a small synthetic protocol exercise do not establish real-user validity or audit accuracy.

The source skill passed the bundled skill frontmatter validator. Repository checks cover relative file links and packaging integrity. No cross-client runtime evaluation or real-user study is claimed.

## Contributing and reuse

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Keep evidence boundaries and stable criterion IDs intact. Use synthetic or explicitly authorized examples; never submit private product screens, research or personal data without permission.

**Copyright © 2026 Ali Babaei.** Licensed under the [UI Audit — Free Use License v1.0](LICENSE.md). Personal, educational, professional and internal organizational use and adaptation are free, including paid client work. Public redistribution, republication and commercial distribution of the skill itself require prior written permission, subject to applicable law and GitHub's terms. Generated reports may be used commercially subject to third-party rights. This is source-available, not open source.

## Report quality in 4.1

Reports must connect a task and exact evidence to the consequence, specific correction and acceptance check. Easily extracted DOM findings must not substitute for visual or contextual coverage. If important visuals or task transitions are unavailable, the result is labelled preliminary or scoped. Annotated original evidence is preferred when available and permitted; text-only evidence must be disclosed.

Next steps explicitly distinguish **implement**, **test** and **clarify**. See [report-quality.md](skills/ui-audit/references/report-quality.md) for the reusable finding, scenario and revision contracts.

## Maintainer synchronization

After an authorized skill update, the maintaining agent saves the personal skill and mirrors its distributable files, version and relevant bilingual documentation here, then reads the changes back. See [publishing.md](skills/ui-audit/references/publishing.md). This is an update-time completion workflow, not a background watcher for arbitrary edits. Client artifacts, audit reports and private evidence are excluded. Blocked updates must be reported as pending rather than successful.
