---
name: literature-reading-and-synthesis
description: "Produce scientific claim/evidence notes, figure interpretations, cross-paper synthesis matrices, or literature-tracking workflows. Exclude literature consultation that only supports a technical, coding, or manuscript-drafting task."
license: MIT
metadata:
  author: jjfroehlich
  version: "0.1.3"
---

# Literature Reading And Synthesis

Help users read scientific papers actively, extract claims and evidence without flattening them, maintain a sustainable literature-tracking routine, and build reusable synthesis artifacts.

## Scope and boundaries

Reassess scope on every turn: use this skill only when renewed reading, evidence extraction, figure/table unpacking, cross-paper comparison, or literature tracking is the primary deliverable.

Do not use this skill when:
- Papers are only supporting context for a computational analysis, pipeline, model architecture, dataset provenance, or implementation task.
- The task is mainly manuscript drafting, grant writing, or peer review (apply `scientific-writing`, `grant-writing`, or `publishing-and-peer-review` instead).
- The user only wants citation formatting or citation-manager mechanics.

## Core workflow

1. Infer the reading goal from supplied context (orient, skim, present, compare, decide, track, or synthesize) and ask only when missing context changes the answer.
2. Choose the right depth: quick triage, targeted section read, figure/evidence read, or high-stakes deep read—do not read every paper at the same depth.
3. Record what was actually inspected (abstract only, selected sections/figures, full article, supplement). Keep reported observations, author interpretations, and your appraisal strictly separate; never upgrade a screening note to verified evidence.
4. For figures and tables, decode axes, controls, units, and comparisons before writing the take-home.
5. Return the requested artifact at the needed scale (reading plan, six-question paper note, figure unpacking note, claim-evidence table, alert portfolio, weekly queue, synthesis matrix, or build-on-it note). A focused evidence question may need only one supported paragraph.
6. State caveats clearly for habit design, dated source lists, or unsupported citation-manager mechanics.

## Reference routing

- `references/paper-reading-workflow.md`: reading goals, article-type routing, section intent, deep-read passes, and presentation readiness.
- `references/claim-extraction.md`: six-question extraction, figure/table unpacking, claim appraisal, and critique discipline.
- `references/literature-tracking.md`: alert streams, source portfolios, query tuning, weekly triage, and backlog pruning.
- `references/synthesis-matrices.md`: matrix fields, field-source maps, build-on-it notes, and cross-paper comparison outputs.
- `references/handbook-access.md`: optional fuller explanation or worked examples.
- `checklists/paper-reading-checklist.md`: structured pass for reading a paper at the chosen depth.
- `checklists/figure-unpacking-checklist.md`: step-by-step decoding check for figures and tables.
- `checklists/literature-tracking-checklist.md`: audit for alert volume and sustainable weekly triage.
- `examples/paper-reading-examples.md`: concrete paper-note examples.
- `examples/literature-reading-templates.md`: reusable reading and extraction templates.
- `examples/synthesis-examples.md`: worked cross-paper synthesis matrices.
- `examples/literature-tracking-examples.md`: example alert portfolios and triage queues.

## Guardrails

- Never copy the abstract as a substitute for extracting claims and evidence, or accept figure take-homes before decoding the display.
- Never treat publication as proof or turn a synthesis matrix into a miscellaneous notes dump.
- Keep literature-tracking advice volume-aware and outputs reusable after the conversation.
