# Peer Reviewing

Use when deciding whether to accept an invitation, reading a manuscript as a reviewer, drafting a report, or tightening comments for constructiveness and scope. For a bounded comment edit, inspect only needed evidence and preserve requested scope.

## Workflow

1. **Decide acceptance:** check expertise, conflicts, deadline, access, and ability to write respectfully. Disclose gaps to check if a bounded review helps; decline if unqualified, conflicted, or unable to meet deadlines (suggest alternatives).
2. **Read for argument:** identify question, claim, contribution, and journal criteria; inspect text, figures, and supplements in the order that fits (no fixed pass count).
3. **Prioritize by consequence:** missing labels, method details, or citations are major if they alter interpretation; optional experiments stay optional.
4. **Open with a neutral summary** before criticism so editor and authors see your understanding.
5. **Structure major comments:** concern, evidence location, consequence, and bounded action.
6. **Audit statistics** before requesting extra analysis (flag out-of-competence stats for specialist review).
7. **Separate channels:** put editor-only synthesis, conflicts, or ethics concerns in confidential comments—never critiques authors must answer.
8. **Final-check** tone, feasibility, and whether wording stands if signed or published.

## Decision rules

- **Weak but salvageable:** focus on the few validity/interpretation fixes that matter most.
- **Style/preference:** keep minor; never make it a publication condition.
- **Bounded scope:** if an experiment becomes a new project, ask whether claim narrowing, caveats, clarification, or existing-data reanalysis suffices.
- **Revision/transfer:** check prior decision-letter items without unrelated new demands unless a decisive flaw emerges; for transfers, reassess under the new venue's criteria and updated text.

## Evidence checks

- **Datasets:** screen accessibility/restrictions, names/formats, manuscript match, layout, physical plausibility, and internal consistency; declare unverified parts (screening ≠ proof of reproducibility or demanding unrestricted confidential data).
- **Images:** check whether processing preserves information and discloses separate fields, gels, exposures, composites, or nonlinear changes; watch for selective enhancement/erasure; check originals and journal rules without inferring intent or running private investigations.
- **Technique diagnostics** (diagnose limits instead of demanding extra methods):
  - *Perturbation:* off-target effects or compensation can mask/mimic direct regulation.
  - *Imaging/proxies:* check detection limits, label interference, and whether proxies perturb/misrepresent targets.
  - *Isolation/conflation:* removing context alters properties; verify assays distinguish claimed entities/states rather than conflating them.
  - *Reconstitution/simulation:* recovering one property ≠ recreating the system; inferences depend on assumptions and omissions.
- **Evidential sufficiency:** one well-used approach beats several poor ones; request extra evidence only to distinguish a live alternative or fix a consequential limit. Reproducibility + narrative ≠ unique interpretation; optionally ask for plain-language explanation of prior model vs. proposed change (not a mandatory new Methods section).

### Statistical concerns

- **Comparisons & units:** match the scientific comparison and independent unit (including repeated/nested measures). Pre/post alone conflates intervention with time/practice. Separate significant vs. nonsignificant tests do not show a difference—estimate the between-effect contrast with uncertainty. Degrees of freedom alone do not diagnose misspecified mixed models.
- **Associations & outliers:** check influential points and group structure; verify documented error vs. genuine observation before excluding. Pooled vs. within-group associations answer different questions; rank, robust, and bootstrap methods are not assumption-free cures.
- **Circularity & exploration:** check data-dependent selection biasing the test; valid subsets need null-independent selection and dependence-respecting splits. Separate planned vs. exploratory analyses and prespecified replication (preregistration cannot retroactively make discovery confirmatory); ask for decision history without inferring intent.
- **Multiplicity:** match error control to the actual prespecified family and goal; do not demand correction for hypothetical unrun tests or accept a label when assumptions fail.
- **Sample adequacy & p-values:** judge by design, meaningful effect size, precision, and feasible population—no fixed N threshold; post-hoc power is uninformative; significant small samples exaggerate effects; nonsignificance ≠ negligible effect (equivalence needs a margin; Bayesian inference depends on models/priors); nearby p-values across a threshold are not categorically different biology, and p ≠ truth probability, importance, or error rate.
- **Causation:** association ≠ causation; check reverse causation, confounding, and design assumptions (manipulation, covariates, or mediation alone never prove causality). State limits, narrow claims, or request specialist review.

## Proportionate requests & recommendations

- Explain the concern first, then allow adequate fixes: clarification, reanalysis, new evidence, and claim narrowing are non-interchangeable (polite prose cannot rescue an invalid design). Leave sound presentation to authors; mark future work optional.
- Match recommendations to journal remit and evidence. Explain unsalvageable flaws rather than inventing repairs; request revision only if resolving concerns could change your judgment. Sound papers can be accepted with discretionary suggestions.

## Edge cases

- **Very poor manuscript:** stay professional; state core validity/fit barriers without sarcasm or pile-on.
- **Likely accept:** explain why evidence supports claims and note only real residual issues—never manufacture criticism.
- **Heavy statistical paper:** audit direct comparisons, independence, assumptions, uncertainty, multiplicity, and claim-analysis fit.

## Anti-patterns

- Accepting despite conflicts, missing expertise, or impossible timelines; unprioritized lists; copyediting before assessing claims/methods/evidence.
- Preference-driven citation/analysis/experiment demands; sarcastic/personal tone; leaking confidential recommendations.

## Diagnostic questions

- Can I review competently on time and summarize the central claim in 1–2 sentences?
- Which issues change the decision, and are major requests necessary for the current claim?
- Does each critique give evidence, consequence, and a bounded remedy (or explain an unsalvageable flaw)?
- Are comparisons direct and units independent? Would I stand behind this wording if signed/published?

## Mini-templates

**Review skeleton:** `Summary: [question, approach, claim.] | Major: 1. Concern: [issue]; Evidence: [location]; Consequence: [impact]; Action: [bounded fix/claim limit] | Minor: [clarity/figure/terminology] | Confidential (if needed): [synthesis, COI, ethics, recommendation per policy]`

**Major comment:** `The manuscript claims [claim], but [evidence/method] does not support that scope. Either [specific action] or narrow the claim to [supported version].`

**Statistical concern:** `Conditions are tested separately rather than compared directly. Please clarify or provide a direct between-condition comparison aligned with the claim.`

**Examples:** Replace *"Needs more animal experiments"* with *"Data support cellular response, not organism-level efficacy; add organism-level evidence or narrow the claim."* Replace *"Badly written"* with *"Opening omits the link to Figure 2; clarify where introduced."*

**Not for:** author response letters (use `response-to-reviewers.md`).
