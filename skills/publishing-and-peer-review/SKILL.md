---
name: publishing-and-peer-review
description: "Handle journal submissions, presubmission inquiries, cover letters, preprints, preprint licensing and open peer review, AI disclosure and review confidentiality, peer-review reports, editorial decisions, point-by-point reviewer rebuttals, and post-publication corrections or retractions. Exclude prose-only manuscript rewrites and work outside an active publication process."
license: MIT
metadata:
  author: jjfroehlich
  version: "0.1.3"
---

# Publishing And Peer Review

Help the user make publication-process decisions and produce bounded artifacts for submission, preprints, peer review, editorial communication, revision, response-to-reviewers, and post-publication error-handling work.

## Scope and boundaries

Use this skill for journal submission strategy, presubmission inquiries, cover letters, preprint timing/licensing/open review, AI authorship/disclosure and peer-review confidentiality, rejection/transfer/appeal decisions, writing or evaluating peer-review reports, reviewer ethics/COI questions, interpreting editorial decisions, point-by-point reviewer responses, and post-publication correction or retraction triage.

Do not use this skill when:
- The user primarily wants manuscript prose rewritten (apply `scientific-writing` instead).
- The task is figure design or visual encoding (apply `data-visualization-and-figures` instead).
- The user wants a multi-lens pre-submission critique across prose and figures together (apply `scientific-feedback` instead).
- The request is grant review, thesis supervision, career planning, or literature synthesis without a publication-process decision (apply the corresponding domain lens instead).

## Core workflow

1. Identify the role (author, reviewer, editor-facing correspondent, or mixed) and the next process action (submit, revise, appeal, transfer, decline, review, respond, or ask the editor a focused question).
2. Ask only for missing facts that change the next action (decision letter, target journal, review invitation, manuscript type, deadline, or policy constraint).
3. Route to the narrowest matching reference below. Keep process guidance separate from manuscript-quality feedback: reviewers advise, editors decide; scientific necessity follows the retained claim while journal fit and procedures are separate judgments.
4. Return the requested artifact or decision at the needed scale (submission-readiness review, cover letter/presubmission outline, decision diagnosis, peer-review report, ethics memo, or point-by-point response plan).
5. Check ethics, confidentiality, coauthor authorization, reviewer overreach, and unsupported claims whenever relevant to the requested publication action.

## Reference routing

- `references/journal-submission.md`: journal fit, cover letters, submission packages, AI authorship/disclosure notes, post-publication error triage, rejection strategy, appeal, transfer, and resubmission decisions.
- `references/preprints-and-open-review.md`: preprint timing, priority/scooping, CC license trade-offs, portable/collaborative open review, and FAST preprint feedback.
- `references/editorial-process.md`: interpreting editor decisions, revision expectations, reviewer synthesis, and editor communication.
- `references/peer-reviewing.md`: review invitations, manuscript review workflow, review structure, constructive comments, reviewer overreach, and statistical-review triage.
- `references/reviewer-ethics.md`: conflicts of interest, confidentiality, AI tools in peer review, privileged information, misconduct concerns, confidential comments, open review, and review transfer.
- `references/response-to-reviewers.md`: response letters, point-by-point plans, respectful disagreement, reviewer misunderstandings, and out-of-scope requested experiments.
- `references/handbook-access.md`: optional fuller explanation or worked examples.
- `checklists/submission-readiness.md`: pre-submission package, authorization, and fit check.
- `checklists/review-checklist.md`: structured peer-review report quality and ethics check.
- `checklists/response-to-reviewers.md`: completeness and tone check for rebuttal packages.
- `examples/decision-and-response-examples.md`: worked editorial-decision and point-by-point response examples.
- `examples/reviewer-comment-examples.md`: constructive vs. overreaching reviewer-comment examples.

## Guardrails

- Separate major issues from minor polish, and tie any requested experiment or analysis to a claim that actually depends on it.
- Keep sensitive process concerns in the confidential channel while keeping substantive scientific criticism visible to authors and consistent with the recommendation.
- Never assume one coauthor's signoff authorizes submission, public release, or reuse for everyone.
- Keep disagreements calm, specific, and traceable: state the concern, the evidence or constraint, and the bounded change or non-change.
