# Results Sections

Use when revising Results text, figure callouts, finding-first paragraphs, subsection order, or text drifting into Discussion. Report what was found and how evidence supports it—keeping broad implications in Discussion (separate-section formats) while retaining needed local explanation and inference limits beside the result; in combined Results/Discussion, mark observation-to-interpretation transitions clearly.

## Default workflow

1. **Name the unit's job**: identify the result, hypothesis, prediction, or figure each paragraph conveys.
2. **Lead with finding or question**, supplying core evidence when available (comparison, direction, magnitude/pattern, system, evidence type, sample/replicate context, figure/table callout).
3. **Keep structure flexible**: include context, minimal approach, result, supporting detail, and local conclusion only as needed (skip established context; 1 figure ≠ 1 paragraph).
4. **Limit methods to interpretation**: keep only detail needed to understand the result; put reproducibility detail in Methods.
5. **Report null, negative, conflicting, and inconclusive findings fairly**: keep contrary evidence; distinguish uncertain estimates from negligible change.
6. **Bound interpretation**: move broad implications, speculation, and future work to Discussion when interrupting reporting, keeping constraining measurement/comparison/uncertainty limits.
7. **Place figure callouts** near the relevant claim in useful order.

## Decision rules

- **Irrelevant method chronology at opening** -> orient to question/finding; keep setup only for complex/inconclusive comparisons.
- **Vague result** -> add direction, comparator, effect size, sample context, or qualitative pattern from supplied material.
- **Broad implication in Results** -> place per section job; keep supported local explanation or constraining limits rather than stripping all interpretation mechanically.
- **Unexplained figure citation** -> add panel-specific orientation before or alongside the callout.
- **Competing results in one paragraph** -> split by finding or unify under a stronger topic sentence.
- **Chronology obscures logic** -> reorder around the question; keep chronology only for real dependencies.
- **Statistical result lacks direction/comparator** -> supply from source material or flag as missing.
- **Technique-name list only** -> recover tested question and finding each technique supports.
- **Hypothesis/prediction tested** -> state the link explicitly before reporting evidence.
- **Values without takeaway** -> add a local conclusion without drifting into broad Discussion.

## Variants and edge cases

- **Exploratory results**: report patterns without causal language.
- **Negative/null results**: state tested comparison and interpretation boundary.
- **Complex multi-panel figures**: add a brief orientation sentence before the finding.
- **Methods-heavy papers**: include enough local explanation to assess findings; integrate development/results where permitted while keeping reproducibility accessible.
- **Reporting-only Results rules**: relocate supported interpretation as required (moving an unsupported mechanism/calibration claim to Discussion doesn't make it supported).

## Anti-patterns

- Repeating `"We next performed..."` as default opener; burying findings behind method setup; statistical significance without biological direction/meaning; causal verbs for associational designs; repeating generic limits in every paragraph or deleting a local limit that changes what the result supports.

## Diagnostic questions

- Finding, and which question/hypothesis/prediction it answers? Comparison/condition? Supporting figure/table?
- Direction, magnitude/pattern, uncertainty, and sample context clear? Method detail sufficient without overloading?
- Necessary local explanation vs. broader claims belonging elsewhere?

## Output patterns / mini-templates

- **Results paragraph**: `To test/ask [question], we [minimal method]. [Finding] was [direction/pattern] in [condition], supported by [evidence/figure], indicating [local interpretation if needed].`
- **Hypothesis-linked**: `If [hypothesis], we expected [prediction]. In [comparison], [direction/pattern] was observed ([evidence/figure]), supporting/refining/not supporting [local claim].`
- **Figure-linked**: `[Finding]. In Fig. [panel], [visual/evidence] shows [comparison/pattern]. [Robustness/control] supports [local conclusion].`
- **Inconclusive result**: `We tested whether [question]. The estimate was [effect] ([uncertainty]) under [conditions], leaving [relevant possibilities] unresolved.` *(Claim negligible change only when supported.)*
- **Edit note**: `Move [broad implication] to Discussion; keep [finding + evidence] in Results.`
- **Numeric-support prompt**: `Add direction, comparator, estimate/magnitude, uncertainty/statistical support, and figure/table reference if supplied.`

## Examples

*Fictional supplied facts; without them, keep known actions/results and flag missing details.*

- **Imaging** *(marker increased after treatment, largest in late-stage cells, Fig. 2B)*:
  `We performed imaging and then quantified marker expression.` -> `Marker expression increased after treatment, with the largest change in late-stage cells (Fig. 2B).`
- **RNA-seq** *(treated samples show increased cytokine-response genes vs. controls; enrichment highlights interferon programs; no numeric estimates)*:
  `RNA-seq was performed, and several genes were differentially expressed. Pathway analysis was then conducted.` -> `Treatment shifted transcription toward inflammatory signaling: treated samples showed increased cytokine-response genes, with pathway enrichment in interferon-associated programs.` *(Without supplied facts: `RNA-seq identified differentially expressed genes, which we then examined by pathway analysis.` Flag direction, comparator, and enrichment outcome as missing.)*

## When not to apply

For broader conclusions, study-wide limitations, or field implications, consult `discussions.md`; keep measurement/inference limits needed to interpret the finding alongside it.
