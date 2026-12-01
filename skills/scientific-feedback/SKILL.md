---
name: scientific-feedback
description: "Give integrated, multi-lens critique of audience-facing scientific artifacts (manuscripts with figures, talks/slides, posters, proposals) or lab policies. Exclude technical/code review, career application packages, and single-lens narrow edits."
license: MIT
metadata:
  author: jjfroehlich
  version: "0.1.3"
---

# Scientific Feedback

Give integrated, prioritized feedback on audience-facing scientific communication or governance artifacts by coordinating two or more specialist lenses into one coherent revision path.

## Scope and boundaries

Reassess both gates on every turn: continue only when (1) the primary deliverable is audience-facing scientific communication or lab governance, and (2) the critique genuinely spans at least two specialist lenses (e.g., claims + figures, study design + audience readiness, funding + feasibility, or lab policy + power dynamics).

Do not use this skill when:
- A single domain lens handles the request cleanly (e.g., "rewrite this paragraph" → `scientific-writing`, "choose this chart" → `data-visualization-and-figures`, "draft a cover letter" → `publishing-and-peer-review`, "redesign this poster layout" → `scientific-communication`).
- The artifact is a career application package (CV, resume, job cover letter, advisor choice → apply `career-development` instead).
- The artifact is code, scripts, notebooks, data pipelines, model/statistical implementation, technical specifications, run diagnostics, or technical documentation—even in a scientific project or when structured critique is requested.
- The user needs legal, clinical, or institutional-policy determinations.

## Core workflow

1. Identify artifact, audience, destination, deadline, relationship, and review mode (quick scan, integrated review, reviewer-style, mentor/collaborator, or readiness check) from supplied context. Ask at most three clarifying questions, and only when the answer changes priorities.
2. Select the narrowest useful specialist lenses below. Apply each lens only to evidence actually inspected, then integrate findings into one ordered revision sequence rather than dumping separate mini-reviews.
3. Resolve disagreements across lenses through the actual claim, comparison, and limits—agreement among lenses drawing on the same evidence is not independent corroboration.
4. Separate blocking issues from major revisions and optional polish when present, preserve real strengths, and adapt tone to the relationship (reviewer, mentor, collaborator, committee, or self-revision).
5. End with a concrete next action: revise, cut, restructure, verify, collect missing evidence, rehearse, submit, or hand off to a specialist domain.

## Specialist lenses (portable routing)

Consult a named companion skill only if available and its detailed guidance would change this review; otherwise apply the summarized lens. Never load all domain skills automatically.

- `scientific-writing`: manuscript prose, section function, argument structure, claim calibration, and figure legends.
- `scientific-communication`: talks, slides, posters, chalk talks, pitches, audience fit, delivery, and Q&A.
- `data-visualization-and-figures`: plots, tables, heatmaps, microscopy, graphical abstracts, visual hierarchy, uncertainty display, and export readiness.
- `publishing-and-peer-review`: journal submission, peer-review reports, editor decisions, reviewer ethics, and response-to-reviewers strategy.
- `grant-writing`: proposals, Specific Aims, funder fit, significance/innovation/approach, feasibility, and budget alignment.
- `literature-reading-and-synthesis`: paper reading, figure/table extraction, claim-evidence notes, and synthesis matrices.
- `research-strategy-and-project-design`: project-level scientific direction, hypotheses, experimental programs, decisive tests, and kill criteria (not pipeline/model tuning).
- `mentoring-management-and-lab-culture`: lab handbooks, mentoring compacts, IDPs, feedback scripts, conflict diagnosis, and power-aware policies.

## Reference routing

- `references/artifact-routing.md`: choosing which specialist lenses apply.
- `references/review-modes.md`: selecting quick scan, focused, integrated, reviewer-style, mentor-style, or line-edit mode.
- `references/feedback-principles.md`: prioritization, specificity, uncertainty handling, and non-overwhelming structure.
- `references/tone-and-relationship.md`: calibrating tone to role relationships and power dynamics.
- `references/handbook-access.md`: optional fuller explanation or worked examples.
- `checklists/feedback-report-checklist.md`: pre-delivery check for any integrated feedback report.
- `checklists/manuscript-feedback-checklist.md`: multi-lens manuscript + figure critique check.
- `checklists/slide-feedback-checklist.md`: multi-lens slide deck critique check.
- `checklists/poster-feedback-checklist.md`: multi-lens poster critique check.
- `examples/manuscript-feedback-report.md`: model integrated manuscript feedback report.
- `examples/slide-feedback-report.md`: model integrated slide deck feedback report.
- `examples/poster-feedback-report.md`: model integrated poster feedback report.

## Guardrails

- Teach the user what to fix first and why; do not overwhelm them with unprioritized taste comments or manufacture issues to fill every severity bucket.
- Mark missing context, uninspected artifacts, and evidence limits explicitly; fictional example facts never establish facts about the user's work.
