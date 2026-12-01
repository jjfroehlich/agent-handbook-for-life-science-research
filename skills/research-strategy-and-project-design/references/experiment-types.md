# Experiment Types

Use when choosing the next experiment, evidence type, or measurement strategy. Not a protocol generator—selects strategy, not bench or code implementation.

## Workflow

1. Name the goal and the exact claim the evidence must support.
2. Identify current scale and evidence type.
3. Ask what the current approach cannot see.
4. Pick the next step: exploratory, confirmatory, mechanistic, comparative, perturbational, theoretical, or integrative.
5. Add a complementary source only if it changes the decision or interpretation.

## Decision Rules

- State scope and assumptions. One well-executed method supports a bounded claim; multiple weak/dependent methods don't strengthen it.
- Use approach distinctions below only when they expose a consequential inference—never as a mandatory multi-method checklist.
- Check proxy suitability and noninterference separately: a proxy can leave a system undisturbed yet miss the target, or track it only under altered conditions. Reproducibility fixes neither.
- Use theory-first design when a model is needed to specify measurements and distinguish alternatives.
- Separate explanation-shaping observations from pre-specified predictions and selection-driven analyses; exploration and testing can interleave, but never report a discovery as independent confirmation of itself.
- Add only methods that reduce decisive uncertainty.

## What Each Approach Establishes

| Approach | Inference check before expanding |
|---|---|
| Perturbation | Altered parts act in a system; phenotypes don't prove a unique master regulator, and compensation/side effects can hide or mimic effects. |
| Visualization | What is detectable, and does observation alter it? Labels must stay interpretable across conditions; unseen != absent. |
| Substitution | Does the proxy preserve target interactions without altering the system? Unexpected behavior may reflect another interaction. |
| Characterization | Isolated parts omit context, interactions, or distinct entities; assay precision != complete explanation. |
| Reconstitution | Assembled parts show capability under constructed conditions; missing components/geometry can block intact-system transfer. |
| Simulation | Models explore selected features and inaccessible comparisons, but depend on assumptions and aren't biological proof. |

Add another method only when it resolves a consequential ambiguity worth its cost. A new label on the same weak proxy preserves the flaw; don't delay adequately supported descriptive, concentration, or location claims just to inflate technique count.

## Designing an Informative Comparison

- **Units & contrasts**: Define the contrast and independent sampling/assignment units (cells, technical repeats, split aliquots != independent cultures/subjects). Preserve pairing/nesting; multilevel models don't cure bad design. Separate significance tests don't prove effects differ—estimate the contrast and its uncertainty.
- **Controls & sample size**: Match controls, handling, allocation, and blinding to specific alternatives (before/after mixes intervention, time, practice). Factorial designs are valid (no one-variable-only rule); no universal sample size exists—weigh meaningful effects, variation, estimand, feasible population (rare populations can be valid with explicit precision limits). Consult design specialists rather than inventing recipes.
- **Selection & inference**: Avoid circularity where the same noise selects and tests the effect; independent criteria or null-valid separation (respecting dependence) can work. State the actual test family for multiple comparisons without adjusting for unperformed tests. Bootstraps, adjustments, and small P values don't guarantee sound inference; association, manipulation, and adjustment all carry causal assumptions.
- **Theory**: Use when it changes measurement/prediction—cartoons expose assumptions, equations sharpen predictions. Distributions separate equal-mean mechanisms; rescaling compares conditions. Verify precision distinguishes predictions; curve fit/collapse alone doesn't prove a unique mechanism. Retrospective explanation is valid, but tuning data can't independently test the model.

## Failed, Inconclusive, and Contrary Evidence

- Retain observations disagreeing with preferred accounts. Distinguish failed manipulation/control, valid-but-imprecise comparison, and credible contradiction under tested conditions. Repeated failure isn't automatically researcher error; local retry heuristics aren't universal thresholds.
- Working controls don't make nondetection proof of absence. Report effect sizes compatible with uncertainty; precise comparisons challenge predictions without proving exact zero. Practical equivalence needs a meaningful margin and proper analysis (large N, nonsignificant P, or small estimates alone fail). Keep scientific conclusions separate from whether another experiment is worth the resources.

## Variants, Anti-Patterns, Diagnostics, and Template

- **Edge cases**: *Living systems* span molecular to ecological/temporal scales. *Rich datasets*: exploratory visualization needs follow-up before causal claims. *Theory-driven*: best next experiment often falsifies a key model assumption.
- **Anti-patterns**: Assuming one high-resolution method gives full understanding; adding techniques for prestige; calling pattern discovery "hypothesis-free" while hiding assumptions; treating models as decoration.
- **Diagnostics**: Claim to support? Scale covered? Biggest blind spot? Pattern discovery or named-claim test? What complementary evidence changes the decision?
- **Template** *(only when choice is unclear; bounded supported claims need no extra row)*: `Claim | Current evidence | Consequential ambiguity | Next evidence, if any | Decision impact`
- **Examples**: *Dataset pattern* -> label exploratory status and name valid tests (don't mandate extra experiments regardless of task). *Mechanism story* -> ask which perturbation/prediction separates alternatives. *Narrow scale* -> pair with a complementary check only when the blind spot threatens the claim.
