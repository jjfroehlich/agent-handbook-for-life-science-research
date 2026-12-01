<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="revision-chapter"></a>

# Drafting, reviewing and revising a paper

Nothing exposes a shaky link in your reasoning faster than trying to write it down. When you notice you haven’t actually explained why an experiment supports a claim, fix that before you spend an hour polishing sentences. The cleanest path through a draft works from the outside in: lock down the evidence, arrange the argument so readers can follow it, and only then tune paragraphs and prose—knowing that fresh data or sharp feedback may pull you back a step along the way.

The examples below continue the [Brake study](01-planning-the-paper.md#brake-case), inspired by Tang and colleagues (2024) [[12]](#ref-revision-tang2024).

<a id="revision-start"></a>

## Starting a draft

The workflow below focuses on an original research paper. If you’re writing a review article instead, pick the structure that fits your goal: an integrative review weaves studies around shared questions, conflicts, and methodological limits, while a descriptive review walks through selected papers one by one. Keep your own synthesis notes clearly separate from copied text, spell out the review’s real scope, and don’t imply an exhaustive or up-to-date literature search if you didn’t run one (see [Comparing and synthesizing papers](../02-reading-the-literature/03-comparing-and-synthesizing-papers.md#synthesis-writing) for those choices). Revising the prose of a finished review doesn’t require redoing the literature search unless a key claim leans on missing or outdated evidence.

<a id="revision-entry"></a>

### Choose a passage you can develop

Where you start depends on what’s already clear in your head. If your question and figures are settled, jumping into a Results section you know cold—and drafting its matching Methods straight from your notes—gets words on the page fast [[1]](#ref-revision-wilke2013); [[2]](#ref-revision-pain2023).

If you have a pile of results but aren’t quite sure how they hang together, try drafting a working title, a two-sentence contribution statement, and a rough sketch of the Introduction’s puzzle. Then look back at your figures and ask whether they actually back up the answer you just wrote [[3]](#ref-revision-carandini2022).

Whichever section you pick, jot down the paragraph’s one-line goal and keep the relevant figures, stats output, and papers open beside you. Whenever a number or detail is missing, drop in a concrete placeholder—like “confirm which samples enter this comparison”—and keep moving so a minor lookup doesn’t derail your momentum [[4]](#ref-revision-mensh2017); [[2]](#ref-revision-pain2023).

<a id="revision-sessions"></a>

### Make writing sessions manageable

Big, vague goals like “work on the paper” invite procrastination. Match the task to the time you actually have: draft one Results paragraph, smooth a transition, or verify a single Discussion claim. If you stall out, shrink the task again—and save longer uninterrupted blocks for reading the whole argument end to end [[5]](#ref-revision-grogan2019); [[2]](#ref-revision-pain2023).

When perfectionism freezes you mid-sentence, talk the finding out loud or type an informal, plain-English version first, then tighten the terminology on the next pass. Fix errors that actually trip up your logic, and leave stylistic coin-flips for later [[5]](#ref-revision-grogan2019); [[6]](#ref-revision-savage2019).

Whenever you get stuck, pause to diagnose why. If a result itself feels fuzzy, go back to the data or talk it through with a collaborator. If only the opening sentence is fighting you, write the evidence first and circle back to the opener. Sometimes you simply need a break—and a co-working session or a hard date to send the draft to a coauthor is often the nudge that gets you back in the chair [[5]](#ref-revision-grogan2019).

<a id="assessment-argument"></a>

## Read for the question and answer

Once you have a full draft, resist the urge to start line-editing on page one. Step away for a day or two if you can so you read what’s actually on the page rather than what’s in your head. Read straight through, jotting down spots where the logic stalls, but keep going to see whether the missing explanation just showed up three paragraphs too late [[8]](#ref-revision-gosling2022); [[14]](#ref-revision-zhang2014).

Next, write down in three or four lines what the draft’s question, answer, decisive evidence, and biggest limitation really are, then compare that summary against your title, abstract, final Introduction paragraph, and Discussion. Those sections vary in depth, but they have to tell the same story. If the abstract promises a mechanism while the Results only show an association, that’s a real mismatch even if every sentence reads like silk [[4]](#ref-revision-mensh2017); [[9]](#ref-revision-huber2025).

It’s also common for the real answer to drift while you’re writing—maybe the experiments nailed down a tighter question, or a surprise result stole the spotlight. When that happens, update the framing to match without pretending a post-hoc discovery was your original prediction. And if the evidence *does* support your answer but readers can’t easily see it, fix the missing bridge in the text before jumping back to the bench [[14]](#ref-revision-zhang2014); [[15]](#ref-revision-makin2019).

Double-check how your contribution stacks up against earlier work, too. Whenever your claim hinges on differing from a published paper, pull up that paper’s actual Results and Methods to verify whether they used the same system, readout, and perturbation. A difference in setup may explain the conflict—or show that you’ve extended their finding to a new setting (see [comparing with previous work](04-discussion-and-conclusions.md#discussion-comparison)) [[9]](#ref-revision-huber2025).

Finally, hand the draft to a colleague who hasn’t lived inside the project and ask them to play back the question and answer. Anywhere their summary diverges from yours tells you to look closely at whether the problem is the writing or the evidence [[4]](#ref-revision-mensh2017).

<a id="assessment-claims"></a>

## Checking claims against the evidence

<a id="fig-claim-traceability"></a>

![Four-step horizontal audit chain: 1. Claim (title, abstract, Discussion headline), 2. Figure panel (Results and legend controls and CI), 3. Methods and unit (independent unit, exclusions, statistics), and 4. Boundary (caveats, alternative models, untested steps).](../../assets/images/diagram-claim-traceability.png)

<a id="fig-claim-traceability-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: Auditing a complete manuscript means tracing every major claim through four links: headline claim, figure panel, Methods/experimental unit, and stated boundaries. Original schematic diagram.

Work through the claims that carry your central conclusion first. Trace each one from the prose through its cited panels and legend all the way back to Methods, supplements, and analysis outputs, asking what was actually measured, what was compared, and why that comparison supports the claim. Be extra skeptical wherever a conclusion stitches together multiple experiments or jumps from a measurement to a biological mechanism [[14]](#ref-revision-zhang2014); [[9]](#ref-revision-huber2025).

Sometimes a legend simply forgets to define *n* even though the underlying stats used the right independent units. Checking the actual analysis before revising tells you whether you have a writing slip or a pseudoreplication problem [[15]](#ref-revision-makin2019); [[16]](#ref-revision-lord2020).

<a id="assessment-comparisons"></a>

### Reconstruct the comparison

For every quantitative claim, check that the analysis treats the right independent experimental unit as *n*—not repeated measurements from the same culture—and that sample counts, exclusions, denominators, and fold-change directions agree across figures, legends, and Methods (see [independent units and uncertainty](../03-data-visualization/02-showing-observations-and-uncertainty.md#uncertainty-units) and [reporting quantitative findings](03-methods-results-and-figure-legends.md#reporting-results-quantification)) [[16]](#ref-revision-lord2020); [[17]](#ref-revision-weissgerber2019).

Make sure the statistical test actually matches the comparison in your prose: a significant change in one condition paired with a non-significant change in another doesn’t prove the two conditions differ, and a non-significant test by itself doesn’t prove there’s no effect (see [estimates and intervals](../03-data-visualization/02-showing-observations-and-uncertainty.md#uncertainty-estimates)) [[15]](#ref-revision-makin2019).

<a id="assessment-alternatives"></a>

### Test the interpretation against an alternative

It helps to put on your toughest reviewer hat and pick a plausible rival explanation that would overturn a key claim. You’ll want to ask what else your perturbation might have changed and which control actually separates the two stories. If both explanations predict the exact same result, that experiment can’t decide between them [[15]](#ref-revision-makin2019); [[9]](#ref-revision-huber2025).

Findings that complicate your preferred story belong in plain sight. Before revising, look into whether a discrepancy comes from assay conditions, sample handling, or analysis choices—and if it holds up, fold that limit into your conclusion. You also need to keep preplanned tests separate from patterns you noticed after inspecting the data: picking a subset because it shows an effect and then testing that same subset for significance is circular [[15]](#ref-revision-makin2019).

Know which open questions you can live with and which ones break your claim. Showing a protein is required for a phenotype without knowing its molecular target is completely fine. If your perturbation also wipes out an upstream product, though, you can’t tell which loss caused the phenotype without another control. Update your [claim inventory](01-planning-the-paper.md#planning-claims) so it reflects what you can genuinely defend [[9]](#ref-revision-huber2025); [[4]](#ref-revision-mensh2017).

<a id="assessment-displays"></a>

### Figures and legends

Try reading your figures and legends completely on their own, then check whether the takeaway they suggest matches the analysis you actually ran. Visual grouping can hint at a comparison nobody tested, and lines connecting points can imply pairing that wasn’t there. Check whether the plot shows enough spread for readers to judge the summary and whether exclusions or stacked points are hiding important data [[17]](#ref-revision-weissgerber2019).

For schematics, trace the material or pathway from start to finish so symbols, colors, and labels stay consistent and line up with Methods [[18]](#ref-revision-wong2011review1).

For microscopy figures, check that each representative image honestly reflects the full range of observations, that readers can see the specimen, channels, and scale bar, and that image-processing steps connect cleanly to the reported numbers. Inspecting raw input alongside processed output often exposes segmentation glitches that a polished panel hides. The applicable Schmied and colleagues (2024) [[19]](#ref-revision-schmied2024) checklist is great for catching missing reporting details, though of course a complete checklist doesn’t by itself guarantee a sound experimental design.

Finally, look at the assembled figures at their actual printed reading size—tiny labels and drifting color palettes are easy to miss when you’re zoomed in at 200% on a monitor [[9]](#ref-revision-huber2025).

<a id="assessment-diagnosis"></a>

## Deciding what to revise

Vague revision notes produce vague rewrites. For every issue you find, pinpoint the exact passage, name what’s wrong, and spell out what needs checking—turning “Strengthen the Discussion” into something actionable like “The abstract infers survival from growth arrest; check whether recovery was measured and revise the claim accordingly” [[14]](#ref-revision-zhang2014).

Match the fix to the actual problem. If the evidence is solid but the explanation is murky, clarify the comparison, spell out what a control rules out, or move missing background ahead of the result that needs it. If the analysis itself has a bug, fix the stats and re-evaluate the claim before touching the prose. If essential evidence is missing, you either need to collect it or narrow the claim—while interesting side questions that don’t affect your main conclusion can happily stay future work [[4]](#ref-revision-mensh2017); [[15]](#ref-revision-makin2019).

<a id="assessment-case"></a>**Example: assessing the complete Brake draft**

An early draft of the [Brake study](01-planning-the-paper.md#brake-case), inspired by Tang and colleagues (2024) [[12]](#ref-revision-tang2024), reports RNA-templated gene assembly, growth arrest, and phage restriction—but its abstract also claims bacterial survival, even though recovery was never measured. The numbers use the handbook’s illustrative dataset.

**Draft packet**

The title is *An RNA-templated gene arrests bacterial growth and restricts phage propagation*. The Introduction asks what the reverse transcriptase produces and how that product contributes to defence. Figures 1–4 respectively establish phage restriction, identify the protein-coding DNA product, test the protein’s function and examine activity across the tested phages.

**Abstract, final sentence**

By arresting growth during infection, Brake enables infected bacteria to survive phage attack.

**Figure 1B, display and legend excerpt**

The plot shows endpoint infectious phage A titres for empty vector, intact Brake and inactive reverse transcriptase. Lines join observations across the three genotypes. The Results report a 79-fold reduction for intact Brake relative to empty vector, with a 95% confidence interval of 55–116-fold.

Endpoint infectious titres for the three genotypes. Six replicates were measured in duplicate; lines connect matched measurements.

**Figure 3, Results excerpt**

We next disrupted translation of the Brake protein. DNA production was retained (Figure 3A), but growth arrest and phage restriction were lost (Figure 3B). Expressing the protein separately restored both phenotypes (Figure 3C).

Only in the Discussion does the draft explain that retaining DNA production is necessary to distinguish the protein’s contribution from an effect of losing the upstream DNA product.

**Checks against the full manuscript and records**

The author checks the cell-tracking records and Methods behind Figure 4B: growth arrest was observed, but subsequent recovery was not measured. The phage assays establish restriction of A and B; C remains productive. None of these findings measures whether an individual infected cell survives.

For Figure 1B, the culture log records one independently started culture per genotype on each of six experimental days. Technical duplicate plaque counts were combined into one titre per culture. The analysis already compares intact Brake with empty vector within each day, using six log10 titre ratios to estimate the mean and a two-sided Student *t* confidence interval with five degrees of freedom. Converting back to a ratio and taking the reciprocal reproduces the reported fold reduction and interval. The Methods give this analysis; the legend fails to identify its units clearly.

For Figure 3, the author checks the construct description and product measurements against the panels. The translation-disrupting change preserves the RNA and DNA products, and separate protein expression restores arrest and restriction. The control needed for the protein inference is present. Its purpose becomes apparent too late in the written explanation.

**Author’s assessment**

The checked evidence supports an RNA-templated route to a protein effector of growth arrest and phage restriction. The repairs are specific: remove the unsupported survival claim, clarify the six day-matched cultures and comparison in Figure 1B, and move the protein-versus-DNA rationale before the Figure 3 results. These repairs require no repeat experiment on the records checked here. The protein’s molecular target and recovery of arrested cells remain unresolved.

**Prioritized revision plan**

<table>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Work and responsibility</th>
<th>Completion criterion</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>1. Settle the claim.</strong> The lead author and coauthors retain gene assembly, growth arrest and phage restriction as the contribution. Remove the survival inference throughout the manuscript.</td>
<td>Title, abstract and Discussion agree; none infers survival or irreversible death from growth arrest. Recovery remains an explicit unresolved question.</td>
</tr>
<tr>
<td><strong>2. Clarify Figure 1B.</strong> The analyst verifies the culture log, plotted values and analysis; the figure author clarifies cultures, technical duplicates and day matching. Proceed alongside task 1.</td>
<td>Figure, legend, Methods and Results agree: six cultures per genotype; six day-matched contrasts; 79-fold reduction (95% confidence interval, 55–116-fold).</td>
</tr>
<tr>
<td><strong>3. Explain the Figure 3 test.</strong> The Results author introduces the protein-versus-DNA question before the perturbation results. The contributing experimentalist checks the explanation against panels 3A–C.</td>
<td>Readers can explain why retained DNA production matters and how complementation supports the protein’s role. The wording does not identify an unmeasured molecular target.</td>
</tr>
<tr>
<td><strong>4. Review the assembled revision.</strong> After the changes are integrated, the lead author circulates one version with the revised figures and supporting material. Technical contributors check their results; a colleague less familiar with the project reconstructs the argument.</td>
<td>The scientific concerns are resolved in the manuscript itself, and no stale claim, inconsistent legend or broken transition remains elsewhere. Any new substantive concern returns to the plan.</td>
</tr>
</tbody>
</table>

**Two targeted repairs**

Replace the abstract’s survival sentence with a conclusion consistent with the paper’s discovery:

These findings reveal a defence pathway whose effector gene is assembled from an RNA template.

Replace the Figure 3 paragraph’s first sentence with the question its controls answer:

We next asked whether the protein encoded by the RNA-derived DNA mediates defence. We disrupted translation while preserving the RNA and DNA products, allowing us to test the protein’s contribution without removing the upstream products.

The existing Figure 3 results then provide the answer. Had the translation-disrupting change also prevented DNA production, moving this explanation would not resolve the concern: the evidence would no longer distinguish the protein’s contribution from loss of the upstream product.

<a id="revision-organization"></a>

## Revise the argument and organization

<a id="revision-sequence"></a>

### From the argument to the paragraphs

Once you’re confident about which claims your data support, tackle the big-picture flow before polishing sentences that might end up cut or moved. And if shuffling paragraphs exposes a claim you can’t actually defend from the evidence, pause and investigate that gap before going any further [[7]](#ref-revision-lafferty2016); [[4]](#ref-revision-mensh2017).

<a id="revision-outline"></a>

### Reviewing the paragraph order

One of the fastest diagnostic tools in writing is a reverse outline: jot down a single sentence summarizing each paragraph’s real point, then read that list from top to bottom. Repeated arguments, overcrowded paragraphs, and missing logical steps jump right off the page, letting you fix the architecture before tuning individual sentences [[3]](#ref-revision-carandini2022); [[4]](#ref-revision-mensh2017).

<a id="revision-case-outline"></a>**Example: reorganizing a Results draft**

<a id="revision-imaging-outline"></a>The Brake draft follows the order in which experiments were completed, so protein expression shows up before readers know why anyone cared about that protein. The reverse outline below makes it obvious where the explanation arrives too late.

**Paragraphs in the draft**

1. Expressing the Brake protein arrests growth.

2. Details of expression-vector construction.

3. Intact Brake restricts phage output.

4. DNA sequencing identifies a coding sequence across repeat junctions.

5. Phage activity differs among the three tested phages.

6. Infection is accompanied by double-stranded DNA and protein production.

7. Blocking translation preserves DNA production but removes defence; separate protein expression restores it.

**Revised paragraph plan**

1. Establish the defence phenotype and the reverse-transcriptase control (Figure 1).

2. Identify the RNA-derived DNA product and the coding sequence across its repeat junctions (Figure 2A, D).

3. Describe the DNA products and protein expression before and during infection (Figure 2B–C).

4. Test the protein’s role using the translation-disrupted construct and separate expression (Figure 3).

5. Define the tested phage range and describe infected-cell growth (Figure 4).

Now protein expression answers a question raised directly by product identification, and vector construction moves to Methods where it belongs. The transition into Figure 3 simply asks whether the protein drives the defence already established.

With the sequence right, look inside each paragraph. Keep every explanation or caveat next to the finding it belongs to, push detailed bench steps into Methods, and cut background you’ve already covered. When a paragraph has been patched so many times that its core point has vanished, it’s usually faster to list the facts and caveats you need, rewrite it cleanly from scratch, and check that you didn’t accidentally shift the meaning [[9]](#ref-revision-huber2025).

If you’re trimming to hit a word limit, go after structural fat first—repeated explanations, tangential background, and details already obvious from figures or Methods—and only then tighten individual sentences. Always read across every cut so you don’t accidentally delete a definition or premise that a later paragraph leans on [[9]](#ref-revision-huber2025); [[4]](#ref-revision-mensh2017).

<a id="revision-budget-example"></a>**Rough word and figure budget**

For a 3,000-word body, a good starting split is roughly 500 words for the Introduction, 1,700 for Results, and 800 for Discussion (or 600, 2,400, and 1,000 for a 4,000-word manuscript). Shift space between sections as your story requires—these targets exclude Methods, so check your journal’s counting rules. Most papers land comfortably around 4–6 main figures and tables combined [[13]](#ref-revision-jjfroehlich2026budget).

<a id="revision-paragraphs"></a>

### Make each paragraph advance the explanation

When a comparison is already familiar, opening straight with the finding makes the paragraph punchy; when the assay is new, lead with the question and key design first. Back that point with the observations and logic it needs, and only add a closing interpretation if it ties several results together or sets up the next experiment—otherwise just move on [[3]](#ref-revision-carandini2022); [[7]](#ref-revision-lafferty2016).

<a id="revision-case-paragraph"></a>**Example: giving a Results paragraph a clear point**

Both passages use the illustrative titres from the [reporting chapter](03-methods-results-and-figure-legends.md#reporting-results-example).

**Draft**

<a id="revision-imaging-draft"></a>

We measured phage A titres in empty-vector cultures, intact-Brake cultures and cultures carrying inactive reverse transcriptase on six experimental days. The inactive reverse-transcriptase cultures retained high titres. The matched comparison of intact Brake with empty vector gave a 79-fold reduction in geometric mean titre (95% confidence interval, 55–116-fold; Figure 1B). Brake therefore restricted phage output.

**Revision**

<a id="revision-imaging-result"></a>

Brake reduced infectious phage A output. The geometric mean of the six day-matched titre ratios indicated a 79-fold reduction with intact Brake relative to empty vector (95% confidence interval, 55–116-fold; Figure 1B). Cultures carrying the inactive reverse transcriptase retained high titres, supporting a requirement for reverse-transcriptase activity.

Putting the control right after the main comparison clarifies that it tests whether restriction depends on reverse-transcriptase activity, while keeping the day-matched design intact.

<a id="revision-language"></a>

## Edit sentences for clarity

<a id="revision-sentences"></a>

### Subjects and verbs

Readers parse a sentence fastest when the main clause tells them who did what right away. Concrete verbs beat buried nouns every time—“we measured induction” lands much cleaner than “we performed an assessment of induction.” Keeping the subject close to its verb and placing modifiers right next to what they describe avoids garden-path sentences, and long qualifications usually read better on their own [[9]](#ref-revision-huber2025); [[7]](#ref-revision-lafferty2016).

Watch out for dangling openers that accidentally attach to the wrong subject. In “Using regulatory analysis, the candidate was identified,” the grammar makes it sound like the candidate ran the analysis; “Using regulatory analysis, we identified the candidate” fixes who did the work [[9]](#ref-revision-huber2025).

When a subject is new to the reader, a brief appositive helps anchor it: “Brake, the candidate defence system, was tested in phage infections.” Once it’s familiar, drop the reminder. Longer asides deserve their own sentence, and whenever you move a qualifier, reread to make sure the scientific meaning stayed put [[10]](#ref-revision-tufte2006).

Let the paragraph’s topic guide whether you use active or passive voice. “We measured induction” highlights the investigators’ action, while a passive verb keeps the spotlight on the sample or biological process—read both in context to hear which flows better [[3]](#ref-revision-carandini2022).

<a id="revision-flow"></a>

### Connect sentences and comparisons

Good prose feels effortless because each sentence picks up where the last one left off—once you introduce the RNA-derived DNA, the very next sentence tells readers what that DNA encodes. Parallel structure works wonders for comparisons because lining up interventions and outcomes in matching slots lets differences jump out. Don’t swap in synonyms just for variety, either: changing a label mid-paragraph makes readers wonder if you switched to a different assay or condition [[3]](#ref-revision-carandini2022); [[10]](#ref-revision-tufte2006).

<a id="revision-case-sentences"></a>**Example: choosing the focus of a comparison**

In the Brake study, preventing protein production removes defence and expressing the protein separately restores it. Notice how picking the subject changes which thread continues from the sentence before.

**Continuing a discussion of defence**

<a id="revision-brake-outcome"></a>

Intact Brake restricted phage propagation. Phage restriction was lost when translation of the Brake protein was blocked and restored when the protein was expressed separately.

**Continuing a discussion of the genetic tests**

<a id="revision-brake-interventions"></a>

We used two genetic tests to examine the Brake protein’s role. Blocking its translation removed phage restriction; expressing the protein separately restored restriction.

Signpost words like “however” and “therefore” only work when the sentences themselves actually deliver the contrast or consequence they promise. If you catch yourself leaning on “therefore” across a logical leap, add the missing link [[10]](#ref-revision-tufte2006).

Vary sentence length to match the job. Pairing related observations in one sentence highlights their connection, while splitting an overloaded sentence frees up a buried comparison. A short sentence punches home a takeaway, and a slightly longer one keeps a result paired with its essential caveat [[10]](#ref-revision-tufte2006); [[6]](#ref-revision-savage2019).

Reading a draft aloud is still the best way to catch tongue-twisters and fuzzy pronouns—followed by a quiet, careful read checking every number against your figures and equations [[6]](#ref-revision-savage2019); [[9]](#ref-revision-huber2025).

<a id="revision-precision"></a>

### Keep terminology and notation stable

Sticking to one name for every concept—and getting your coauthors to do the same—prevents a lot of quiet confusion. You also want to keep what you actually measured distinct from what you inferred: RNA abundance isn’t the same thing as regulatory activity [[9]](#ref-revision-huber2025); [[3]](#ref-revision-carandini2022).

In general, past tense fits completed experiments and observations, while present tense fits established interpretations and figure descriptions. Just check that every tense shift reflects a real difference in meaning and matches the journal’s house style [[9]](#ref-revision-huber2025).

Abbreviations need to be defined on first use—and defined again in the abstract and legends, since people read those on their own. If a term only appears once or twice and isn’t universally known, spelling it out is kinder to readers. It also helps to name mathematical quantities before introducing symbols, define variables right next to equations, and state both numerator and denominator for any ratio (including whether they’re raw measurements or means). Before wrapping up, check that every unit, normalization, and symbol matches the figures [[9]](#ref-revision-huber2025).

Empty throat-clearing like “It is important to note that” can go straight to the trash, and vague summaries (“strongly increased”) are much stronger when replaced with direction, comparator, magnitude, and uncertainty [[7]](#ref-revision-lafferty2016); [[3]](#ref-revision-carandini2022).

<a id="revision-concision"></a>

### Cut words without cutting meaning

Trimming redundant hedges makes your writing sharper, as long as you keep every qualification that genuinely bounds the conclusion. After any cut, check that the subject, comparison, scope, and claim strength are still intact [[9]](#ref-revision-huber2025).

Lists of “banned words” work best as yellow flags rather than automatic find-and-replace rules. “Dynamics” can be empty padding, or it can accurately name time-dependent behavior you actually measured; a qualifier can be clutter, or it can separate your sampled cohort from a wider population. You always want to check what work a word is doing before deleting it.

<a id="revision-case-qualification"></a>**Example: replacing vague caution with a specific limit**

The genetic tests establish a role for the Brake protein, but the study has not identified its molecular target.

**Draft**

<a id="revision-brake-caution"></a>

The results suggest that the Brake protein may play a role in phage restriction, although further work is needed to understand the mechanism.

**Revision**

<a id="revision-brake-precise"></a>

The translation and complementation experiments identify the Brake protein as the defence effector. Its molecular target remains unknown.

“May play a role” undersells solid genetic evidence. The real uncertainty is the molecular target, so the revision puts the caveat right where it belongs.

Automated readability scores and word-frequency tools can help flag dense passages worth a second look, but always judge them with your own eyes. Correlations between style metrics and citation counts don’t tell you which edits actually help readers understand the science—what matters is whether the comparison and its limits come through cleanly [[11]](#ref-revision-weinberger2015).

<a id="revision-feedback"></a>

## Use coauthor feedback

<a id="revision-reviewers"></a>

### Ask for the review the draft needs

Tailor your request to the stage of the draft and the person reading it. A close collaborator can pressure-test the methods and stats, while a colleague further from the project is better at spotting missing background. While the core argument is still unsettled, ask specifically about logic and missing evidence rather than inviting copyedits. Once the structure holds together, ask readers to mark any passage they had to read twice and to summarize your contribution in a sentence or two [[2]](#ref-revision-pain2023); [[8]](#ref-revision-gosling2022).

Circulate one clean master file along with those focused questions, a clear deadline, and a quick note flagging any sections that are still rough [[4]](#ref-revision-mensh2017); [[2]](#ref-revision-pain2023).

<a id="revision-comments"></a>

### Working through comments

Read everyone’s comments before clicking “Accept” on anything. Grouping feedback by passage or claim helps you see what actually tripped readers up. Even when a colleague’s suggested rewrite misses the mark, the fact that they stumbled means the passage needs attention [[4]](#ref-revision-mensh2017).

Whenever a suggested edit shifts scientific meaning, talk it through with the coauthors who did that work, pulling up the sentence alongside its figure and asking why they proposed the change before settling on wording. For pure style preferences that mean the exact same thing, just pick whichever phrasing fits the paragraph and agreed terminology best [[2]](#ref-revision-pain2023); [[9]](#ref-revision-huber2025).

Keep one working master document with version history—either designate a single integrator to merge separate files or agree on section ownership if people edit in parallel. After any major edit, check the surrounding transitions and definitions, and send unresolved scientific questions back to the coauthors responsible [[9]](#ref-revision-huber2025); [[2]](#ref-revision-pain2023).

<a id="assessment-plan"></a>

## Resolving substantive disagreements

When coauthors disagree about a central conclusion, hammering out wording won’t fix it—settle what the evidence actually supports first. Track down any suspected analysis errors early and propagate updated numbers into the figures, Results, and abstract, while other coauthors keep moving on unaffected sections [[14]](#ref-revision-zhang2014); [[4]](#ref-revision-mensh2017).

If people are arguing over whether a control is needed, spell out which two explanations it would separate. Often one author wants to publish a tight, solid paper now while another wants to chase a broader mechanism. Agree first on what the current data genuinely prove, then decide whether that bigger question belongs in this paper or the next one—blending both authors’ sentences together won’t resolve a scope disagreement [[15]](#ref-revision-makin2019); [[4]](#ref-revision-mensh2017).

It also helps to check whether two coauthors are talking past each other on different questions: an experiment can work beautifully technically and still leave a mechanistic hypothesis open. If a disagreement lingers, write down the exact assumption or missing experiment that would settle it [[2]](#ref-revision-pain2023).

<a id="assessment-verification"></a>

### Check the revised paper against the original concern

Go back through your list of concerns with the revised text and raw evidence side by side to make sure each fix actually solved the underlying problem. Whenever a claim gets narrower, hunt down every other place it appears; whenever an analysis changes, re-verify every number derived from it [[9]](#ref-revision-huber2025); [[2]](#ref-revision-pain2023).

Targeted patches have a sneaky habit of leaving leftovers behind—an Introduction promising a dropped conclusion, a Discussion referencing an old panel, or a legend describing last month’s stats. A full read-through of the assembled revision catches those ghosts [[14]](#ref-revision-zhang2014); [[4]](#ref-revision-mensh2017).

<a id="revision-final"></a>

## Finish and verify the manuscript

<a id="revision-verification"></a>

### Check the final version as a connected document

Before submission, verify the manuscript against your figures, tables, and analysis outputs one last time—checking numbers, units, group names, citations, and cross-references. Even if you use a reference manager or automated numbering, always inspect the rendered document yourself [[7]](#ref-revision-lafferty2016); [[3]](#ref-revision-carandini2022).

Build in buffer time for repository uploads, metadata fixes, and final coauthor sign-off. Double-check the journal’s formatting rules, and inspect the compiled review PDF and figures at reading size so conversion glitches don’t slip through [[9]](#ref-revision-huber2025); [[8]](#ref-revision-gosling2022).

<a id="revision-stop"></a>

### Decide when to stop revising

Keep revising as long as the core contribution is blurry, key support is missing, or coauthors still disagree on what the data mean. Once those big pieces are locked down, circulate the final version for approval. Treat that pass as an error check—go back to structural edits only if it uncovers a genuine flaw in the argument, and resist endlessly reshuffling words that already work [[2]](#ref-revision-pain2023); [[8]](#ref-revision-gosling2022).

<a id="revision-checklist"></a>**Before sending the final version**

- Can an unfamiliar reader summarize the contribution and follow the evidence supporting it?

- Do paragraph purposes, transitions and figure references form a coherent sequence?

- Have sentence edits preserved comparisons, terminology, scope and uncertainty?

- Are substantive coauthor comments resolved in one agreed version?

- Have numbers, units, citations, cross-references and supporting files been checked together?

- Does the rendered manuscript satisfy the journal’s requirements and have final coauthor approval?

<a id="revision-references"></a>

## References

1. <a id="ref-revision-wilke2013"></a>[Wilke, C. O. (2013, August 29). **Writing a scientific paper in four easy steps.** [Blog post]. *Claus O. Wilke*.](https://clauswilke.com/blog/2013/08/29/writing-a-scientific-paper-in-four-easy-steps/)

2. <a id="ref-revision-pain2023"></a>[Pain, E. (2023, March 31). **How to write a research paper.** *Science Careers*.](https://www.science.org/content/article/how-write-research-paper)

3. <a id="ref-revision-carandini2022"></a>[Carandini, M. (2022). **Some Tips for Writing Science.** *eNeuro, 9(6), ENEURO.0497-22.2022*.](https://doi.org/10.1523/ENEURO.0497-22.2022)

4. <a id="ref-revision-mensh2017"></a>[Mensh, B., & Kording, K. (2017). **Ten simple rules for structuring papers.** *PLOS Computational Biology, 13(9), e1005619*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

5. <a id="ref-revision-grogan2019"></a>[Grogan, K. [@Dr_KatieG1] (2019, July 11). **Yesterday I offered to share some writing advice that has worked for me, & it garnered a lot of interest!** [Twitter thread]. *Twitter (now X)*.](https://twitter.com/Dr_KatieG1/status/1149305568567472131)

6. <a id="ref-revision-savage2019"></a>[Savage, V., & Yeh, P. (2019). **Novelist Cormac McCarthy’s tips on how to write a great science paper.** *Nature*, 574, 441–442.](https://doi.org/10.1038/d41586-019-02918-5)

7. <a id="ref-revision-lafferty2016"></a>[Lafferty, K. D. (2016). **Writing a scientific paper, step by painful step.** [Writing guide]. Parasite Ecology Group, University of California, Santa Barbara.](https://parasitology.msi.ucsb.edu/sites/default/files/docs/publications/Writing%20a%20Scientific%20Paper.doc)

8. <a id="ref-revision-gosling2022"></a>[Gosling, P., & Noordam, B. (2022). **From Data to Manuscript: Writing Scientific Papers That Shine.** In *Mastering Your PhD: Survival and Success in the Doctoral Years and Beyond* (3rd ed., chapter 16). Springer.](https://doi.org/10.1007/978-3-031-11417-5_16)

9. <a id="ref-revision-huber2025"></a>[Huber, W. (2025, August 18). **Scientific writing tips.** *Huber Group @ EMBL*. [Web guide; version consulted: August 18, 2025; live page now dated August 18, 2026]. Retrieved September 7, 2026.](https://www.huber.embl.de/group/posts/writingtips.html)

10. <a id="ref-revision-tufte2006"></a>[Tufte, V. (2006). **Artful Sentences: Syntax as Style.** Graphics Press.](https://www.edwardtufte.com/book/artful-sentences-syntax-as-style/)

11. <a id="ref-revision-weinberger2015"></a>[Weinberger, C. J., Evans, J. A., & Allesina, S. (2015). **Ten Simple (Empirical) Rules for Writing Science.** *PLOS Computational Biology*, 11(4), e1004205.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004205)

12. <a id="ref-revision-tang2024"></a>[Tang, S., and colleagues (2024). **De novo gene synthesis by an antiviral reverse transcriptase.** *Science*, 386(6717), eadq0876.](https://doi.org/10.1126/science.adq0876)

13. <a id="ref-revision-jjfroehlich2026budget"></a>[jjfroehlich (2026). **Research papers: practical length targets.** *Awesome Life Science Resources*.](https://github.com/jjfroehlich/awesome-life-science-resources/blob/main/pages/journal-text-lengths.md)

14. <a id="ref-revision-zhang2014"></a>[Zhang, W. (2014). **Ten Simple Rules for Writing Research Papers.** *PLOS Computational Biology, 10(1), e1003453*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003453)

15. <a id="ref-revision-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

16. <a id="ref-revision-lord2020"></a>[Lord, S. J., Velle, K. B., Mullins, R. D., & Fritz-Laylin, L. K. (2020). **SuperPlots: Communicating reproducibility and variability in cell biology.** *Journal of Cell Biology*, 219(6), e202001064.](https://doi.org/10.1083/jcb.202001064)

17. <a id="ref-revision-weissgerber2019"></a>[Weissgerber, T. L., and colleagues (2019). **Reveal, Don’t Conceal: Transforming Data Visualization to Improve Transparency.** *Circulation*, 140(18), 1506–1518.](https://doi.org/10.1161/CIRCULATIONAHA.118.037777)

18. <a id="ref-revision-wong2011review1"></a>[Wong, B. (2011a). **Points of view: Points of review (part 1).** *Nature Methods*, 8(2), 101.](https://doi.org/10.1038/nmeth0211-101)

19. <a id="ref-revision-schmied2024"></a>[Schmied, C., and colleagues (2024). **Community-developed checklists for publishing images and image analyses.** *Nature Methods*, 21(2), 170–181.](https://doi.org/10.1038/s41592-023-01987-9)
