---
name: scientific-writing
description: "Draft or revise manuscripts, abstracts, introductions, Methods, Results, Discussions, figure legends, thesis chapters, and scientific arguments for readers. Exclude technical documentation, grant writing, and publication-process strategy."
license: MIT
metadata:
  author: jjfroehlich
  version: "0.1.3"
---

# Scientific Writing

Draft, diagnose, and revise scientific prose so readers can recover the claim, evidence, caveats, and section logic without losing scientific accuracy.

## Scope and boundaries

Use this skill only when audience-facing scientific prose or argument is primary: abstracts, introductions, Methods, Results, Discussions, conclusions, figure legends, thesis chapters, author contribution statements, or acknowledgements.

Do not use this skill when:
- The artifact is a computational/analysis plan, pipeline doc, README, code comment, or script terminology without a primary audience-facing scientific argument.
- The task is mainly journal selection, cover letters, or peer-review response strategy (apply `publishing-and-peer-review` instead).
- The task is grant/fellowship strategy (apply `grant-writing`), slide/poster structure (apply `scientific-communication`), figure design (apply `data-visualization-and-figures`), or literature synthesis without a writing deliverable (apply `literature-reading-and-synthesis`).
- Authorship questions require institutional or legal determinations beyond wording and documentation guidance.

## Core workflow

1. Match the intervention to the request. Edit directly from supplied prose and constraints for local wording or compression; for structural review, establish audience, claim, and evidence boundary first and ask only for missing context that changes the revision.
2. Diagnose the intervention level before rewriting:
   - **Structure:** missing claim, wrong section job, obscuring chronology, overloaded paragraph, or weak transition.
   - **Rhetoric:** missing gap, result, implication, limitation, comparison, or contribution.
   - **Sentence:** hidden actor, noun stack, vague verb, unstable term, overlong modifier chain, or overclaim.
3. For whole manuscripts or thesis chapters, trace question → evidence → finding → conclusion → limits; for excerpts, check only the claims made.
4. Preserve meaning, uncertainty, statistical direction, actor, scope, caveats, and searchable terminology while tightening language. Add facts only from supplied evidence; flag consequential omissions or insert explicit placeholders.
5. Return a concrete output: diagnosis + rewrite, section plan, readiness review, compression pass, or contribution wording.

## Reference routing

- `references/abstracts.md`: abstracts, summaries, graphical-abstract text, and compressed paper descriptions.
- `references/introductions.md`: gap, significance, aim, scope, and field-context problems.
- `references/methods-sections.md`: Methods reporting, reproducibility details, shared procedures, placement, and tense.
- `references/results-sections.md`: Results paragraphs, figure callouts, local interpretation, and placement of broader claims.
- `references/discussions.md`: interpretation, limitations, implications, conclusions, and overclaim control.
- `references/figure-legends.md`: figure captions, panel logic, labels, statistics, and self-contained legends.
- `references/paper-structure.md`: whole-manuscript flow, central contribution, titles/headings, paragraph order, and sentence-level style choices.
- `references/thesis-writing.md`: thesis/dissertation chapters and institution-sensitive structure.
- `references/authorship-and-contributions.md`: contribution statements, acknowledgements, and authorship-sensitive wording.
- `references/handbook-access.md`: optional fuller explanation or worked examples.
- `checklists/abstract-checklist.md`: focused abstract completeness and searchability check.
- `checklists/figure-legend-checklist.md`: self-contained figure-legend audit.
- `checklists/manuscript-readiness.md`: whole-manuscript structural and claim-calibration readiness check.
- `examples/section-rewrite-examples.md`: before/after section and paragraph rewrites.
- `examples/claim-calibration-examples.md`: calibrating overstated claims to supplied evidence.
- `examples/credit-and-disclosure-examples.md`: contribution-statement and acknowledgement examples.

## Guardrails

- Fix argument and section-job problems before polishing sentences; do not apply abstract or introduction templates to every section.
- Never replace accurate uncertainty with confident overstatement, fabricate missing controls, or cut searchable method/system/result terms during compression.
- Do not treat acknowledgements as hidden authorship credit or contribution statements as praise.
