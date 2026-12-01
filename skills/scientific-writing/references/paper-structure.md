# Paper Structure

Use for whole-manuscript flow, section order, title/heading logic, or paragraph organization before rewriting.

## Default workflow

1. **State one core contribution** (or bridge uniting parts).
2. **Map section jobs to format**: Abstract summarizes, Intro motivates, Methods enable assessment, Results report findings + local explanation, Discussion synthesizes, figures/legends carry evidence (adapt for combined/methods/resource papers).
3. **Build the evidence spine**: each major result answers a subquestion or tests a prediction.
4. **Order by scientific logic** (chronology only when sequence/time matters).
5. **Audit signposts**: align headings, topic sentences, figure titles, and panel order; prefer result-bearing labels where supported.
6. **Shape paragraphs**: topic sentence -> support/detail -> inference/transition when needed; use context-content-conclusion selectively.
7. **Relocate interrupting detail** without hiding claim-essential evidence or contrary findings.
8. **Sequence edits**: fix structure before line editing on unsettled drafts; for local edits, preserve settled structure and repair base clauses, noun stacks, and parallel syntax.

## Decision rules

- **List of analyses** -> group under one question by claim logic.
- **Mixed points/section jobs** -> split or relocate; keep linked question, evidence, and interpretation together.
- **Chronology obscures logic** -> reorder by questions/predictions; never invent dependencies or frame exploratory work as prespecified.
- **Method-label headings** -> result-bearing labels unless overclaiming or against venue norms.
- **Parallel findings, mismatched syntax** -> use parallel grammar.
- **Detailed methods in Intro/Discussion** -> move reproducibility detail to Methods; keep orientation only.
- **Smooth prose, unclear claim** -> prioritize structural revision.
- **Style rule cuts precision** -> keep precision; fix placement, order, or base clause.
- **Topic-only title** -> test a short, accurate, supported result-stating title.
- **Figure/table lacks argument role** -> revise role or move to supplement (descriptive resources/workflows may stay in main text).
- **Drafting bottleneck** -> separate drafting order (e.g., results-first) from reader order.
- **Stitched coauthor sections** -> align via shared outline + paragraph jobs before line editing.

## Sentence choices that preserve meaning

- **Base clause first**: check modifiers, actor, action, referent, quantity, units, comparator, time, negation, and uncertainty before cutting. Keep stable entity names (no synonym drift); never equate a proxy with the biological process.
- **Concrete verbs, not deletion lists**: prefer concrete verbs when action is known, but keep nominalizations, compounds, prepositions, or negatives when needed (e.g., "temporal dynamics"). Never turn "not significantly different" into "equivalent," invent magnitudes, or fabricate actors.
- **Grammar matches focus**: active for agency, passive for measured entity as topic; parallel grammar for parallel comparisons; short sentences for emphasis, controlled longer ones for condition+consequence; tense matches procedure/finding/inference; punctuate for grammar, not pauses.
- **Audience voice**: conversational clarity = organized thought, not rambling. Use humor/metaphor only when helpful; never imply biological intention via anthropomorphism (mark boundaries or keep provisional; don't invent a precise translation to rescue a metaphor).
- **Fluency ≠ evidence**: engaging wording, enthusiasm, or citation correlations don't validate science; separate misunderstanding from scientific disagreement before revising.
- **Quotations/attribution**: never silently rewrite quotes, blur source position with manuscript critique, or drop qualifying scope.

## Methods placement

Open `references/methods-sections.md` for Methods reporting (design, materials, parameters, exclusions, shared procedures, placement, tense).

## Article and drafting variants

- **Reviews**: separate descriptive vs. integrative (integrative needs relationships, disagreements, methodological limits, added perspective). Keep source-linked notes distinct from copied text; treat contrary work fairly; state coverage/time limits (review label ≠ exhaustive search/valid pooling); don't auto-launch searches for prose-only edits.
- **Methods/tool/resource papers**: expose use case and validation early, not only downstream biology.
- **Thesis chapters**: accommodate broader framing and local structure.
- **Multi-author drafts**: shared outline, early permitted data/metadata records, shared version history.
- **Drafting scaffolds**: storyboards, figure-first, provisional abstracts (revised after findings settle), timed drafting, or coauthor checkpoints for real bottlenecks—not quotas; never present hoped-for data as results.
- **Learning goals**: separate tasks the user can evaluate from reasoning they practice; agree on help without permanently labeling novice/expert, blanket AI bans, or overriding authorized/accessibility trainee assistance.

## Anti-patterns

- Chronology obscuring logic; equal weight on all results; key findings buried at paragraph ends.
- Vague openers ("We next examined...") when a result fits; vague verbs (`studied`, `investigated`, `modulated`, `assessed`) when action/direction is known.
- Mechanical style edits stripping nuance; productivity tactics replacing claim/spine/section-job decisions.

## Diagnostic questions

- One-sentence contribution? Each section's job and useful overlap?
- Do headings, topic sentences, and figure titles tell the story? Which figure/table carries each claim?
- Does each paragraph build one coherent point with recoverable inference?
- Main text vs. Methods, supplement, or Discussion? Over/under-explanation or repetition?
- Which edits risk altering uncertainty, comparison, or scope?

## Output patterns / mini-templates

- **Diagnosis**: `Main claim | Reader blockage | Section fix | Sentence fix`
- **Paragraph jobs**: `Context -> gap -> result -> evidence -> interpretation -> limitation -> transition`
- **Results unit**: `Context -> approach -> result -> detail/robustness -> local conclusion`
- **Evidence spine**: `Question -> Figure/table -> finding -> support -> local conclusion -> next question`
- **Hypothesis outline**: `Question -> prediction -> comparison -> result -> figure/table -> boundary`
- **Heading**: `"Analysis of X" -> "X increases under Y"` (if supported)
- **Triage**: `Keep / move to methods / supplement / cut / Discussion`
- **Sentence repair**: `Base clause -> modifiers -> comparison/quantity -> caveat -> rhythm`
- **Coauthor alignment**: `Section job | Claim | Evidence | Details to move`

## Examples

*Supplied facts (1–3): scRNA-seq (treated vs. control) shows expanded inflammatory cells, motivating cytokine-response analysis; assays A/B show increased X under Y (A = direction, B = localization).*

- **Chronology -> finding**: `We performed assay A, then B, then analyzed the data.` -> `Condition Y increased X across two assays (A: direction; B: cell-state localization).`
- **Heading**: `Analysis of cell states` -> `Treatment enriches the inflammatory cell state`
- **Procedure -> question**: `First, samples were collected, then sequenced, then compared.` -> `To test whether treatment shifted cell states, scRNA-seq revealed an expanded inflammatory population, motivating cytokine-response analysis.`
- **Base clause (no proxy overclaim)**: `Measurement of expression differences between treatment and control was carried out for pathway activation analysis.` -> `We compared expression between treatment and control samples.` *(Add activation link only if supported.)*
- **No findings supplied**: `We performed assay A, then B...` -> `We analyzed data from assays A and B.` *(Flag question, assay roles, and findings as missing.)*

## When not to apply

Do not substitute for venue instructions, journal formatting, or statistical review.
