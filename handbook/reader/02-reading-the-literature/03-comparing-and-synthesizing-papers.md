<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="synthesis-chapter"></a>

# Comparing and synthesizing papers

Before deciding whether two papers agree or contradict each other, look at what each study actually measured and under what conditions. One group seeing an RNA increase and another seeing no detectable protein change can both be right—and you can’t explain what the field knows until you keep that difference in plain view.

<a id="synthesis-question"></a>

## Defining the review question

A synthesis goes off the rails fast when the question is too vague. Asking “Does this pathway matter?” could mean a developmental role, an acute signaling response, or cell survival after drug treatment. Asking “Does inhibiting this pathway reduce cell survival in this model?” immediately tells you which studies belong in the pile. A developmental paper might still suggest a mechanism worth testing later, even though it doesn’t directly answer your survival question.

It helps to settle which systems, interventions, and outcomes count *before* you start cherry-picking papers by their conclusions. Keep a short log of how you searched, when you searched, why you left certain papers out, and any articles you couldn’t access. That way a reader can tell right away whether you’re summarizing a curated handful of studies or trying to capture all the evidence on the question [[3]](#ref-synthesis-pautasso2013).

Review articles are great for getting your bearings and tracking down original studies, yet whenever a point in your synthesis hinges on a specific experiment, go read that primary paper and its supplement yourself. Keep a review’s summary separate from your own reading of the primary data. And before declaring a question “unresolved,” look past the last two years of papers—older work often tackled pieces of the problem that recent discussions forgot [[3]](#ref-synthesis-pautasso2013).

<a id="synthesis-comparison"></a>

## Comparing methods and evidence

<a id="fig-synthesis-matrix"></a>

![Side-by-side comparison showing paper-by-paper summaries on the left (where contradictions stay buried in prose) transforming into a concept-by-study synthesis matrix on the right with rows for papers and columns for system, perturbation, key readout, and limitations.](../../assets/images/diagram-synthesis-matrix.png)

<a id="fig-synthesis-matrix-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: Shifting from paper-by-paper summaries to a concept-by-study synthesis matrix makes contradictions and experimental differences visible at a glance. Original schematic diagram.

Line studies up on the details that could actually change your answer. When you’re juggling several dimensions across five or ten papers, a side-by-side table pays for itself quickly, whereas a two-paper comparison might only need a paragraph. Jot down the exact figure, table, or Methods section where each key detail lives so you can recheck it the moment an apparent conflict pops up.

<table>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Record</th>
<th>What to establish</th>
</tr>
</thead>
<tbody>
<tr>
<td>Question and system</td>
<td>Which biological question, organism, cell type, population or state does the study address?</td>
</tr>
<tr>
<td>Intervention and comparator</td>
<td>What changes, at what dose or intensity, and relative to what control? Is the study observational or experimental?</td>
</tr>
<tr>
<td>Timing</td>
<td>When does the intervention occur, and when is the outcome measured?</td>
</tr>
<tr>
<td>Measurement</td>
<td>What quantity is measured, with what assay, normalization and units?</td>
</tr>
<tr>
<td>Replication</td>
<td>What are the independent biological units? Which measurements repeat within them?</td>
</tr>
<tr>
<td>Finding and uncertainty</td>
<td>What is the effect estimate or observed pattern? How precise is it, and what analysis supports it?</td>
</tr>
<tr>
<td>Inference and limits</td>
<td>What conclusion follows, and what alternative explanation or missing control remains?</td>
</tr>
</tbody>
</table>

When a paper leaves a detail out, don’t fill the blank with a guess. Mark it as unreported or unchecked, and go back to the source if it affects whether two studies are truly comparable. Those fields build directly on the separation of question, approach, observation, and interpretation used by Carey and colleagues [[1]](#ref-synthesis-carey2020reading).

Watch out for identical labels hiding very different experiments. Two papers might both talk about “pathway inhibition,” yet a small-molecule inhibitor can partially block its target while hitting off-target kinases, whereas a gene knockout is a completely different perturbation. Exposure time matters just as much—a 30-minute drug treatment and a 72-hour knockdown aren’t interchangeable.

Normalization is another quiet trap. Total fluorescence per well reflects both how many cells are present and how brightly each cell signals, whereas fluorescence divided by viable cell number accounts for cell loss. Those two readouts can’t be compared directly. With fold changes, always check what baseline each study divided by before comparing effect sizes across papers.

Match the strength of the evidence to the claim you actually want to make. A solid observational association can nail down a relationship while leaving causality open. An intervention narrows the causal options, though its controls and side effects still matter. And twenty technical readouts from a few wells still don’t give you the biological replication of independently initiated cultures [[2]](#ref-synthesis-makin2019).

It’s also worth checking whether multiple papers recycle the same cohort, dataset, or experimental series. Reanalyzing existing data can answer a fresh question, but it doesn’t count as an independent replication in a new sample—so flag which papers share data. When studies tackle genuinely different questions or readouts, group them separately and explain how the groups connect.

Repeating an experiment in independent samples tells you whether a result holds up, while switching to an orthogonal method tests whether the finding was an artifact of the first assay. Pay attention to what actually changed in each follow-up: running the exact same assay twice can just reproduce its bias, and a second method still needs its own validation.

<a id="synthesis-disagreement"></a>

## Explaining differences between studies

The first check for any apparent conflict is simple: are the two studies even measuring the same thing under comparable conditions? An increase in mRNA alongside unchanged protein abundance isn’t a contradiction—both measurements can be completely accurate, and neither by itself tells you how RNA shifts translate into protein levels. Likewise, an acute perturbation and a prolonged depletion often capture different stages of a biological response.

Next, look at the actual effect estimates and their uncertainty intervals instead of sorting papers into “significant” and “non-significant” bins. A significant finding in Study A and a non-significant finding in Study B don’t mean the two effects disagree—Study B’s estimate may simply be too imprecise to tell zero apart from the effect Study A reported. Showing that two studies truly differ takes a direct comparison of their difference, because eyeballing whether separate confidence intervals overlap isn’t a reliable shortcut [[2]](#ref-synthesis-makin2019) (see [showing observations and uncertainty](../03-data-visualization/02-showing-observations-and-uncertainty.md#uncertainty-effects) for why separate intervals and difference estimates diverge).

When two studies measure the same outcome and still disagree, look to the methods that could realistically shift either the biology or the readout. A longer exposure, for instance, might give a slow response time to appear—a concrete hypothesis you could test with a time course. Just remember that spotting a difference in exposure time is a candidate explanation, not proof that it caused the discrepancy.

If more than one explanation stays standing, lay them out plainly and say what experiment would tell them apart. Give findings you like the exact same scrutiny you give findings that annoy you. An unresolved contradiction belongs right in the synthesis—often it’s the most useful thing you can highlight [[4]](#ref-synthesis-yanaicontradictions2021).

<a id="synthesis-comparison-example"></a>**Example: compare the evidence behind different conclusions**

Consider three studies asking whether ligand L changes marker M in cultured epithelial cells. All three use the same cell model, ligand dose, exposure conditions, vehicle control, and two-hour endpoint, with independently initiated cultures as the biological replicates. Fold changes compare L with vehicle, and CI denotes the reported confidence interval.

<table>
<thead>
<tr>
<th>Study</th>
<th>Outcome</th>
<th>Fold change</th>
<th>95% CI</th>
</tr>
</thead>
<tbody>
<tr>
<td>A</td>
<td>M mRNA</td>
<td>1.4</td>
<td>1.2–1.6</td>
</tr>
<tr>
<td>B</td>
<td>M protein abundance</td>
<td>1.0</td>
<td>0.9–1.1</td>
</tr>
<tr>
<td>C</td>
<td>M mRNA</td>
<td>1.3</td>
<td>0.9–1.7</td>
</tr>
</tbody>
</table>

Here a fold change of 1 means no change. Study A points clearly to higher mRNA. Study C lands in the same direction (1.3 vs. 1.4) with a much wider interval that spans both no change and a clear increase—so its interval crossing 1 doesn’t contradict Study A, and neither paper gives a direct test of the difference between them.

Study B measures a different readout altogether. Seeing protein abundance sit near 1.0 at two hours neither refutes Study A’s mRNA rise nor proves protein can’t respond. A lag between transcription and protein accumulation is a plausible explanation, though none of these studies tested a later time point.

What you do next depends on the decision in front of you. If you need to know whether the two-hour RNA bump replicates, repeat the RNA measurement at two hours. If you need to know whether protein catches up later, run a time course past two hours. These three reports can’t choose your priority for you, and they leave the lag hypothesis untested.

<a id="synthesis-writing"></a>

## Writing the synthesis

Match the format to what your reader actually needs. A descriptive inventory works when you just want to map what each study covers, whereas an integrative synthesis explains how the pieces fit together and what they establish as a whole. Either approach is fine as long as you’re upfront about its scope—a selective overview shouldn’t read as if it exhausted the literature. On an interdisciplinary topic, zero in on the exact bridge between the fields rather than trying to summarize both from scratch [[3]](#ref-synthesis-pautasso2013).

A synthesis reads much better when each paragraph is organized around a question rather than walking paper by paper (“Smith found X; Jones found Y”). You might open with whether the outcome changes at all, then move to mechanism, and then ask whether the effect holds in other systems. Inside each paragraph, spell out how the papers speak to one another—one study establishing an observation while another tests whether it survives a different condition [[3]](#ref-synthesis-pautasso2013).

Say plainly what the studies establish together and which data back that up, keeping the key conditions and uncertainty right beside your takeaway. Writing “these results are consistent with a delayed protein response” leaves room for other explanations, whereas writing “the protein response is delayed” claims something nobody has shown yet. Where studies still clash, state what remains open.

Using studies A–C above, a finished synthesis paragraph could read:

<a id="synthesis-worked-output"></a>**Synthesis of studies A–C**

Ligand L increased marker M mRNA after two hours in the epithelial-cell model examined by study A. Study C estimated an increase of similar magnitude, although its uncertainty interval also allowed no change. The mRNA findings therefore do not establish a disagreement between these studies. Study B measured protein abundance and reported an estimate near no change at the same endpoint. Together, the studies support an mRNA response at two hours more clearly than a protein response at that endpoint. Whether the mRNA change produces a later protein increase remains unresolved; measurements of both outcomes over time would help distinguish that possibility from a response confined to mRNA abundance.

Before you sign off on a synthesis, check every conclusion back against the primary papers. In the example above, all three studies looked at one marker in one cell model at two hours—they don’t license a sweeping claim about gene expression in general or about what happens later. For a major review, asking a colleague with complementary expertise to read the draft is a great way to catch missing details or alternative interpretations [[3]](#ref-synthesis-pautasso2013), even though two people agreeing still isn’t proof on its own.

Finally, keep scale in mind: synthesizing an entire field calls for a formal search and appraisal plan built for that job, and pooling numbers quantitatively requires comparable outcomes plus an analysis that accounts for both uncertainty and dependence across studies.

<a id="synthesis-references"></a>

## References

1. <a id="ref-synthesis-carey2020reading"></a>[Carey, M. A., Steiner, K. L., & Petri, W. A., Jr. (2020). **Ten simple rules for reading a scientific paper.** *PLOS Computational Biology*, 16(7), e1008032.](https://doi.org/10.1371/journal.pcbi.1008032)

2. <a id="ref-synthesis-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

3. <a id="ref-synthesis-pautasso2013"></a>[Pautasso, M. (2013). **Ten Simple Rules for Writing a Literature Review.** *PLOS Computational Biology*, 9(7), e1003149.](https://doi.org/10.1371/journal.pcbi.1003149)

4. <a id="ref-synthesis-yanaicontradictions2021"></a>[Yanai, I., & Lercher, M. (2021). **Novel predictions arise from contradictions.** *Genome Biology*, 22, 153.](https://doi.org/10.1186/s13059-021-02371-6)
