<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="reporting-chapter"></a>

# Methods, results and figure legends

Methods, Results, and figure legends are three views of the same evidence. You’ll save yourself a lot of late-night reconciliation if you draft Methods straight from your lab records and analysis scripts, Results from the figures, and each legend right beside its display. Whenever an analysis changes, assume all three need an update so the samples, measurements, and comparisons stay in sync [[1]](#ref-reporting-pain2023); [[2]](#ref-reporting-capra2022).

The examples below continue the [Brake study](01-planning-the-paper.md#brake-case), inspired by Tang and colleagues (2024) [[12]](#ref-reporting-tang2024).

<a id="reporting-readers"></a>

## Plan what readers need

<a id="reporting-placement"></a>

### Where details belong

A common drafting mistake is dumping protocol steps into Results or burying key numbers in a legend. The cleanest rule is to put each detail where it answers the reader’s immediate question [[3]](#ref-reporting-zhang2014); [[4]](#ref-reporting-scitable).

<a id="reporting-component-guide"></a>**Where the information belongs**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Component</th>
<th>Main question</th>
<th>Information to provide</th>
</tr>
</thead>
<tbody>
<tr>
<td>Methods</td>
<td>How was the evidence obtained?</td>
<td>Design, materials, procedures, measurements, processing and analysis choices needed to evaluate and reproduce the work.</td>
</tr>
<tr>
<td>Results</td>
<td>What did the study find?</td>
<td>The question or comparison, principal finding, quantitative support and qualifications that affect its interpretation.</td>
</tr>
<tr>
<td>Figure legend</td>
<td>What am I looking at?</td>
<td>Figure topic, panel descriptions, experimental context, visual encodings and statistical details needed to read the display.</td>
</tr>
</tbody>
</table>

That means the same experimental treatment often shows up three different ways: how you applied it in Methods, what it changed in Results, and which color or symbol represents it in the legend. You want readers to have enough context at each stop without repeating the full protocol three times [[2]](#ref-reporting-capra2022); [[5]](#ref-reporting-bioturing2018).

<a id="reporting-reader-detail"></a>

### Choose how much detail to include

Even specialist readers shouldn’t have to guess which population you sampled or what two groups you’re comparing. Any custom score or metric you invented needs a clear definition, and before you walk through an unfamiliar analysis, tell readers what question it answers so they know why you bothered running it [[3]](#ref-reporting-zhang2014); [[6]](#ref-reporting-huber2025).

Let the format match the information: prose works best for procedures and reasoning, tables handle repeated fields like primer sets or reagent lists cleanly, and a schematic helps when multiple inputs branch into an analysis. Exact settings and parameters belong in Methods [[4]](#ref-reporting-scitable).

Detailed protocols and extended sensitivity checks can live in supporting material, as long as everything essential to the main conclusion stays accessible in the main text with clear pointers to the supporting displays and controls [[3]](#ref-reporting-zhang2014).

<a id="reporting-methods"></a>

## Write reproducible Methods

<a id="reporting-methods-order"></a>

### Organizing Methods

Readers scan Methods to check how an experiment was actually built, so follow the natural flow of the work: design and materials first, then measurement, processing, and analysis. Inside a protocol, stick to chronological order; across protocols, group shared steps so readers only read a common workflow once [[7]](#ref-reporting-lafferty2016); [[8]](#ref-reporting-wilke2013). Opening each subsection with its goal or material—and flagging any unusual choice that affects interpretation before launching into the steps—keeps people from getting lost in the weeds [[4]](#ref-reporting-scitable).

Use past tense for work you completed, and pick whichever sentence subject makes the step clearest. Active voice (“we filtered reads…”) works well when responsibility matters, while passive voice (“cultures were harvested…”) reads naturally when the sample or procedure is the real focus [[6]](#ref-reporting-huber2025). Before you freeze Methods, have each contributing author check their section against their actual lab notes and final scripts, paying special attention to handoff points where data moved between collaborators [[1]](#ref-reporting-pain2023).

<a id="reporting-methods-detail"></a>

### Include the details that determine the outcome

A reproducible Methods section pins down every material, dataset, source, inclusion rule, condition, and control that could shift the result. Readers need the bench settings required to repeat the assay, plus accession numbers (or durable links) and release versions for public datasets. Tables are great for cataloging reagents or accessions, while the prose explains how they were actually used [[2]](#ref-reporting-capra2022); [[7]](#ref-reporting-lafferty2016).

It also pays to check whether your field or target journal has specific reporting checklists, and to get exact ethics approvals and compliance statements directly from the investigators responsible—making sure you state which samples or procedures each approval covers.

Readers also need to know how samples were allocated, when measurements were collected, and how randomization or blinding worked if you used them. If you didn’t blind or randomize, just say so plainly and note how that could affect the conclusion [[9]](#ref-reporting-makin2019).

Whenever you adapt a published protocol, cite the exact version and state what you changed. Writing “with minor modifications” tells nobody what you actually did [[7]](#ref-reporting-lafferty2016). The same logic holds for computational work: report filtering rules, reference annotations, normalization steps, and thresholds because those choices move numbers, whereas routine file-handling steps usually don’t need to be listed [[2]](#ref-reporting-capra2022); [[4]](#ref-reporting-scitable).

<a id="reporting-methods-example"></a>**Example: describing a matched comparison**

The Brake study compares infectious phage output across three bacterial genotypes (the values and design details below are illustrative). This excerpt covers titre calculation and analysis; host strains, constructs, infection conditions, and collection protocols would sit elsewhere in Methods.

<a id="reporting-published-methods"></a>

**Infectious-titre analysis**

We compared empty-vector cultures, cultures carrying intact Brake and cultures carrying Brake with a catalytically inactive reverse transcriptase. On each of six experimental days, one independently started culture of each genotype was infected with phage A and sampled at the same endpoint.

For each culture, we estimated infectious titre in plaque-forming units per millilitre (PFU/mL) from technical duplicate plaque counts, accounting for the plated volumes and dilution factors. We combined the duplicate measurements into one culture-level estimate.

The primary comparison was intact Brake versus empty vector, matched by experimental day. We divided the intact-Brake titre by the empty-vector titre within each day and took the log10 of that ratio. We estimated the mean log10 ratio and its two-sided 95% confidence interval using a Student t distribution with five degrees of freedom. We exponentiated the estimate and interval limits to obtain a geometric mean titre ratio. Fold reduction was its reciprocal, with the interval limits inverted accordingly. The inactive reverse-transcriptase measurements were displayed as a mechanistic control.

**What to notice.** Each day contributes one matched contrast. Duplicate plates tighten the estimate for a single culture rather than doubling the sample size. And the analysis directly targets the between-genotype contrast instead of asking readers to eyeball separate error bars on each group.

<a id="reporting-analysis"></a>

### Describe the analysis from input to inference

Readers should be able to trace how raw inputs became your reported numbers right in Methods without having to reverse-engineer your GitHub repo. That means identifying the input data and version, walking through processing in order, naming the software versions and settings that actually affect outputs, giving the reference assembly for genomic work, and stating what the final model or comparison estimates [[2]](#ref-reporting-capra2022); [[6]](#ref-reporting-huber2025).

Being transparent about selection and exclusions before you present results from filtered data prevents misinterpretation. Readers need to see how samples, genes, cells, or regions entered the pipeline—and how many survived whenever those counts affect the takeaway. It’s equally important to keep prespecified choices distinct from decisions made after peeking at the data. Picking a subset because it shows a strong effect and then running a significance test on that same subset is circular, so label exploratory analyses honestly and describe any independent data used to confirm them [[9]](#ref-reporting-makin2019).

Dropping a bare function name like “analyzed with `lm()`” isn’t enough—readers need the actual statistical comparison. That includes the outcome, explanatory variables, pairing or grouping structure, how uncertainty was estimated, and how you handled multiple testing when running many comparisons. If different panels use different tests, make sure readers can tell which test goes with which panel [[7]](#ref-reporting-lafferty2016); [[9]](#ref-reporting-makin2019).

Finally, deposit your data and code in durable repositories early (respecting any access restrictions), and record exact software versions or retrieval dates for databases that update over time [[6]](#ref-reporting-huber2025).

<a id="reporting-replicates"></a>

### Make the sampling and replication clear

One of the fastest ways to lose a reviewer’s trust is blurring technical replicates with independent samples. Spell out which units were independently treated or collected and which measurements came from each. Measuring hundreds of cells from a single flask tells you a lot about that flask, not whether the effect holds across independent cultures. Single cells only count as independent treatment units when the experimental design actually assigns treatments to them independently [[10]](#ref-reporting-lord2020).

Every sample size needs its unit attached—independent cultures, animals, repeated plate readings, or analysis runs. In nested designs, report the counts at each level and how they relate, including any exclusions. In the Brake example, there are six independent cultures per genotype, each measured on duplicate plates, and the primary fold reduction comes from six day-matched contrasts [[10]](#ref-reporting-lord2020); [[9]](#ref-reporting-makin2019).

Make sure your statistical model and your prose reflect that exact hierarchy. Say whether you analyzed culture-level summaries or fit a hierarchical model for nested observations, and flag pairing whenever treatment and control were run together in the same batch or day. Showing both individual observations and sample summaries on the same plot is great practice, as long as the legend distinguishes them and names the unit entering the statistical test [[10]](#ref-reporting-lord2020).

<a id="reporting-results"></a>

## Present results as an argument

<a id="reporting-results-order"></a>

### Order findings by what they establish

Results should read like a logical chain, not a lab notebook. Introduce each finding before you build on it: in the Brake study, identifying the protein-coding DNA product first sets up the experiment that tests whether the protein drives defence. Leading with the protein test would leave readers wondering where that protein came from [[3]](#ref-reporting-zhang2014); [[6]](#ref-reporting-huber2025).

Whenever a single conclusion covers a subsection, use a finding-based subheading—“The Brake protein mediates phage restriction” tells readers far more than “Protein experiments.” Save descriptive headings for resources, workflows, or genuinely unresolved comparisons, and check each subheading beside its figure title to make sure text and display answer the same question [[2]](#ref-reporting-capra2022).

Figures and paragraphs don’t need a rigid one-to-one mapping: one figure can anchor two or three paragraphs, and a single claim can pull from multiple figures. Just point to the exact panels backing each claim and supply the numbers readers need to follow your reasoning [[2]](#ref-reporting-capra2022).

<a id="reporting-results-paragraph"></a>

### Build a paragraph around a finding

Each Results paragraph should center on one finding and pull together the observations that support it. If the experiment is unfamiliar, open with a brief sentence on the question and approach; if the comparison is already clear, lead straight with the finding. Name the treatment, the comparison, and the outcome, then give the supporting numbers, panel callout, and any caveat that affects how to read it—leaving the step-by-step protocol in Methods [[8]](#ref-reporting-wilke2013); [[2]](#ref-reporting-capra2022).

When moving to the next experiment, motivate it with the immediate gap left by the previous result instead of re-explaining the whole paper [[4]](#ref-reporting-scitable). Give a short local interpretation whenever readers need that bridge to understand why you ran the next test, while saving broader literature comparisons and big-picture implications for the Discussion. Even in journals that combine Results and Discussion, keep what you observed clearly separated from what you propose it means [[3]](#ref-reporting-zhang2014).

A closing sentence works well when it ties several observations together or tees up the next experiment. If the paragraph has already landed its point, though, just move on without summarizing what you just said [[6]](#ref-reporting-huber2025).

<a id="reporting-results-quantification"></a>

### Report magnitude, comparison and uncertainty

Readers shouldn’t have to squint at a bar chart to learn how big an effect was. Tell them what changed, compared to what, and by how much, including the units and scale—putting the headline difference or ratio right in the text while letting the figure or source data carry the rest [[6]](#ref-reporting-huber2025); [[3]](#ref-reporting-zhang2014).

Every key estimate belongs alongside its uncertainty and, where relevant, the test statistic. A tiny *p*-value says nothing about effect size, and calling a change “significant” leaves out both direction and biological importance. Readers also need to know whether an interval reflects spread across observations or uncertainty in an estimate, and whether it belongs to a single group mean or a between-group contrast [[7]](#ref-reporting-lafferty2016); [[9]](#ref-reporting-makin2019).

If you want to claim that two effects differ from each other, test that difference directly. Seeing a significant response in one condition and a non-significant response in another happens all the time even when the two effects are nearly identical, simply because one estimate is noisier than the other. Separate tests against baseline don’t answer the comparative question [[9]](#ref-reporting-makin2019).

It also helps to name the actual quantity you measured before translating it into biology. In the Brake excerpt below, the measurement is endpoint infectious titre, and phage restriction is the biological interpretation [[6]](#ref-reporting-huber2025).

<a id="reporting-results-example"></a>**Example: reporting a quantitative finding**

Endpoint infectious titres were compared within each experimental day, as described in the Methods above.

<a id="reporting-published-results"></a>

Brake reduced infectious phage A output. Across six experimental days, the geometric mean of the day-matched titre ratios indicated a 79-fold reduction with intact Brake relative to the empty-vector control (95% confidence interval, 55–116-fold; Figure 1B). Cultures carrying the inactive reverse transcriptase retained high phage titres. These results support a requirement for reverse-transcriptase activity in phage restriction.

**What to notice.** The confidence interval belongs directly to the fold reduction. The final sentence offers a tight local interpretation of the control without jumping ahead to which downstream product does the work—that’s what sets up Figures 2 and 3.

Notice also that a lower endpoint titre doesn’t automatically mean a smaller burst size per infected cell, so the text stays anchored to the quantity actually measured.

If your target journal forbids any interpretation in Results, you can move that closing sentence to the Discussion while keeping the endpoint, matched contrast, and confidence interval intact here.

<a id="reporting-results-limits"></a>

### Negative and inconclusive findings

Don’t sweep inconvenient results under the rug. When data cut against your prediction, report them and say clearly whether they argue against the hypothesis or are simply too noisy to tell. The same goes for controls that fail to rule out an alternative explanation [[9]](#ref-reporting-makin2019); [[3]](#ref-reporting-zhang2014).

Even when a test comes back non-significant, report the effect estimate and its confidence interval. If you want to argue that any real difference is too small to matter biologically, define what “too small” means and show that your design can actually rule out larger effects. An inconclusive control leaves its alternative explanation on the table [[9]](#ref-reporting-makin2019).

And when a surprise result sends you down an exploratory path, tell readers how that analysis came up and label it as exploratory. Spell out what it shows and what still needs confirmation so it never masquerades as a preplanned test [[9]](#ref-reporting-makin2019).

<a id="reporting-legends"></a>

## Figure captions and legends

In life-science papers, the text beneath or beside a figure is usually called a figure legend (rather than the color key inside the plot). A good legend gives readers the conditions, label definitions, and statistical details they need to read the figure without flipping back through the main text [[5]](#ref-reporting-bioturing2018); [[2]](#ref-reporting-capra2022).

<a id="reporting-legends-structure"></a>

### Identify what each panel shows

Writing the legend while staring directly at the figure catches mismatches immediately. A clean legend opens with a concise title stating the figure’s subject or main finding, then walks through the panels in lettered order. Readers need to know what they’re looking at before you interpret it: schematics need their arrows and relationships explained, microscopy images need the specimen, channel, and scale bar, and quantitative plots need the measured variable and comparison. You can add a brief takeaway sentence if the journal allows it and the title hasn’t already said it [[5]](#ref-reporting-bioturing2018); [[11]](#ref-reporting-strack2020).

Labeling plots directly whenever space allows cuts down on eye-bouncing, leaving the legend to define any remaining symbols, abbreviations, and encodings. You’ll save space by stating shared conditions once up front, calling out panel-specific exceptions, and making sure every group name matches the figure labels word for word [[5]](#ref-reporting-bioturing2018); [[2]](#ref-reporting-capra2022).

<a id="reporting-legend-statistics"></a>

### Make the statistical display interpretable

Every quantitative panel needs its statistical basics right in the legend: sample sizes, what each plotted point represents, which summary statistic is shown, and what the error bars or intervals mean—always keeping individual observations distinct from summaries of independent samples [[2]](#ref-reporting-capra2022); [[10]](#ref-reporting-lord2020).

Readers should also be able to tell which comparison each test or asterisk refers to, along with the test name, sidedness, pairing, and multiple-testing correction where applicable. For box plots, define the box bounds, center line, whiskers, and any plotted outliers; for normalized values, state the reference baseline whenever it’s needed to read the scale [[2]](#ref-reporting-capra2022).

The full statistical recipe belongs in Methods, but readers shouldn’t have to hunt there just to decode sample counts or error bars. Describing shared conditions once keeps a legend crisp—and if panels demand completely unrelated explanations, that’s a sign they probably belong in separate figures [[5]](#ref-reporting-bioturing2018).

<a id="reporting-legend-example"></a>**Example: a panel and its legend**

This is the quantitative panel from Figure 1 in the [Brake figure plan](01-planning-the-paper.md#planning-case-figures), using the same illustrative data as the Methods and Results passages above.

Original teaching figure; all plotted values are illustrative.

![Illustrative Figure 1B. Endpoint infectious phage A titres on a logarithmic axis for empty vector, intact Brake and inactive reverse transcriptase. Six connected sets of points represent matched experimental days. Intact Brake has lower titres on every day.](../../assets/images/reporting-example.png)

<a id="reporting-published-legend"></a>

**Figure 1B. Brake reduces infectious phage A yield.** Endpoint titres from cultures carrying empty vector, intact Brake or Brake with a catalytically inactive reverse transcriptase (inactive RT). Each point represents one independently started culture; lines connect the three cultures assayed on the same day. Six days were measured, with technical duplicate plaque counts combined for each culture. The vertical axis is logarithmic. The geometric mean titre was 79-fold lower for intact Brake than for empty vector (95% confidence interval, 55–116-fold), calculated from the six day-matched log10 titre ratios.

A full legend for Figure 1 would also describe the construct schematic in panel A and the growth curves in panel C.

<a id="reporting-legend-style"></a>

### Adapt the explanation to the publication stage

During initial submission, a slightly fuller legend that spells out the figure’s takeaway often helps busy reviewers follow along. Some journals keep that style in print, while others ask you to trim legends down for publication [[11]](#ref-reporting-strack2020). Use a finding-based title when it fits the evidence and journal style, or a descriptive title otherwise. If you have to shorten a legend later, move any necessary procedural or interpretive context into Methods or Results while keeping everything needed to decode the plot right beside it [[5]](#ref-reporting-bioturing2018); [[11]](#ref-reporting-strack2020).

Whenever the submission portal allows it, place each figure and its legend together in the review PDF. One surprisingly effective test is to hand a colleague *only* the legend—without the figure—and ask them to sketch the panels they expect to see. Anything missing or fuzzy in their sketch tells you what to clarify, and a quick side-by-side pass afterward catches mismatched labels or statistical details [[11]](#ref-reporting-strack2020).

<a id="reporting-check"></a>

## Check reporting across text and figures

Before you consider reporting finished, trace every headline result across its figure, legend, Methods, and analysis output to be sure the exact same samples, comparisons, and numbers show up everywhere [[2]](#ref-reporting-capra2022); [[3]](#ref-reporting-zhang2014). Contributing authors are best at verifying technical details, while a fresh reader will quickly spot missing context or cryptic figure labels that the team has gone blind to [[1]](#ref-reporting-pain2023).

Do one final pass on the assembled manuscript and supporting files to catch drifted panel letters, mismatched units, or broken terminology. Click every data and code link yourself, and whenever you fix a number in one place, propagate that fix across every file it touches [[1]](#ref-reporting-pain2023); [[6]](#ref-reporting-huber2025).

<a id="reporting-checklist"></a>**Reporting checklist**

- Each result states a clear comparison and points to its supporting evidence.

- Methods identify the materials, design, procedures and analysis choices needed to follow the work.

- Selection, exclusions and exploratory decisions are reported where they affect inference.

- Sample counts distinguish independent units from measurements within them.

- Quantitative claims include the relevant magnitude and uncertainty, with suitable statistical support.

- Findings that limit the conclusion remain visible; inconclusive evidence retains its uncertainty.

- Legends identify the panels, conditions, encodings, summaries and statistical comparisons.

- Text, figures, legends, Methods and supporting files agree, and data/code access has been checked.

<a id="reporting-references"></a>

## References

1. <a id="ref-reporting-pain2023"></a>[Pain, E. (2023, March 31). **How to write a research paper.** *Science Careers*.](https://www.science.org/content/article/how-write-research-paper)

2. <a id="ref-reporting-capra2022"></a>[Capra Lab (2022, February). **The Capra Lab manuscript template.** [Manuscript template; formats finalized March 2022]. *GitHub*. Retrieved September 7, 2026.](https://github.com/CapraLab/lab-manuscript-template)

3. <a id="ref-reporting-zhang2014"></a>[Zhang, W. (2014). **Ten Simple Rules for Writing Research Papers.** *PLOS Computational Biology, 10(1), e1003453*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003453)

4. <a id="ref-reporting-scitable"></a>[Doumont, J.-L. (2010). **Scientific Papers.** In *English Communication for Scientists*. NPG Education, *Scitable*. [Web chapter; course page updated January 17, 2014]. Retrieved September 7, 2026.](https://www.nature.com/scitable/topicpage/scientific-papers-13815490/)

5. <a id="ref-reporting-bioturing2018"></a>[BioTuring Team (2018, May 11). **How to craft a figure legend for scientific papers.** [Blog post; originally published at BioTuring Blog]. *Medium*.](https://bioturing.medium.com/how-to-craft-a-figure-legend-for-scientific-papers-b26a77fa890)

6. <a id="ref-reporting-huber2025"></a>[Huber, W. (2025, August 18). **Scientific writing tips.** *Huber Group @ EMBL*. [Web guide; version consulted: August 18, 2025; live page now dated August 18, 2026]. Retrieved September 7, 2026.](https://www.huber.embl.de/group/posts/writingtips.html)

7. <a id="ref-reporting-lafferty2016"></a>[Lafferty, K. D. (2016). **Writing a scientific paper, step by painful step.** [Writing guide]. Parasite Ecology Group, University of California, Santa Barbara.](https://parasitology.msi.ucsb.edu/sites/default/files/docs/publications/Writing%20a%20Scientific%20Paper.doc)

8. <a id="ref-reporting-wilke2013"></a>[Wilke, C. O. (2013, August 29). **Writing a scientific paper in four easy steps.** [Blog post]. *Claus O. Wilke*.](https://clauswilke.com/blog/2013/08/29/writing-a-scientific-paper-in-four-easy-steps/)

9. <a id="ref-reporting-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

10. <a id="ref-reporting-lord2020"></a>[Lord, S. J., Velle, K. B., Mullins, R. D., & Fritz-Laylin, L. K. (2020). **SuperPlots: Communicating reproducibility and variability in cell biology.** *Journal of Cell Biology*, 219(6), e202001064.](https://doi.org/10.1083/jcb.202001064)

11. <a id="ref-reporting-strack2020"></a>[Strack, R. [@rita_strack] (2020, May 28). **Here is a #ritaunsolicited very long thread on writing good figure legends.** [Twitter thread]. *Twitter (now X)*.](https://x.com/rita_strack/status/1266029631876018176)

12. <a id="ref-reporting-tang2024"></a>[Tang, S., and colleagues (2024). **De novo gene synthesis by an antiviral reverse transcriptase.** *Science*, 386(6717), eadq0876.](https://doi.org/10.1126/science.adq0876)

<a id="ref-reporting-wang2018"></a>⁠

<a id="ref-reporting-wang2018correction"></a>⁠
