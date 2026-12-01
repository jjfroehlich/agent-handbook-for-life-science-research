<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="paper-reading-chapter"></a>

# Understanding a research paper

It’s surprisingly easy to understand every sentence in a paper and still walk away unsure why the experiments actually support its conclusion. Getting past that feeling means tracing the link between the figures, captions, and methods yourself, until you can explain both what the study really showed and which questions it left open.

<a id="paper-reading-purpose"></a>

## What do you need from the paper?

Your goal should decide where you spend your time: getting oriented in an unfamiliar field, checking evidence for a specific claim, adopting a method, or prepping for journal club. For orientation, the Introduction gives you the problem and key earlier work. If you’re thinking about adopting a method, the procedure, its validation, and its working conditions matter most. And if you plan to build on a biological conclusion, you’ll need to follow the supporting experiments all the way through the controls and supplementary material [[1]](#ref-paper-reading-carey2020reading).

The article type changes what you’re looking for, too. A review is a handy map to original studies, though its summary of an experiment can’t replace reading the primary paper when your own conclusion rests on it. A methods paper lives or dies on performance benchmarks and limits, whereas an original research article pairs experimental observations with an argument about what they mean. The workflow below focuses on unpacking that argument.

A good way in is to read just enough of the abstract and Introduction to state the question and proposed answer, then move back and forth between the Results, figures, and Methods. If you already know the system well, starting with the figures can be faster; when you’re in less familiar territory, reading each Results paragraph beside its figure gives you the context you need. Neither order is mandatory. When you hit an unfamiliar term or cited method, look it up if it blocks a step that matters—don’t let every unknown acronym send you down a separate literature rabbit hole [[1]](#ref-paper-reading-carey2020reading).

Matching your depth to the job saves hours. For a quick overview, grasping the question, approach, and main finding is plenty. Before adopting a method, you need to check how performance was tested and whether those tests look like your own samples. Before citing a proposed mechanism as settled fact, you need the experiments that rule out competing explanations—and a quick note on anything you still haven’t verified.

<a id="fig-reading-passes"></a>

![Three-step horizontal workflow for reading a research paper: Pass 1 Triage (5 to 10 minutes: title, abstract, headings, main claim and system, decide whether to file, skim, or read deeper), Pass 2 Structure and figures (20 to 40 minutes: decode axes, units, n, check controls and figure-claim links), and Pass 3 Deep verification (when building on the work: methods, statistics, supplement, exclusions, and separating observations from interpretations).](../../assets/images/diagram-reading-passes.png)

<a id="fig-reading-passes-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: Matching reading depth to your goal avoids spending Pass 3 effort on papers that only need triage or a figure check. Original schematic diagram.

<a id="paper-reading-argument"></a>

## Following the argument

Start by putting the research question in your own words and spotting the comparison meant to answer it. What changed between the groups or conditions? What was actually measured, and why would that readout settle the question?

From there, trace the main claim across its supporting experiments. Typically one experiment validates the measurement, another shows a response, and a third tests an alternative explanation. The order of the Results almost always reflects that logical chain rather than the chronological order at the bench, so it helps to ask what each experiment adds and which downstream claim depends on it [[3]](#ref-paper-reading-mensh2017).

One habit pays off immediately: separate the raw observation from the authors’ interpretation before you buy the story. Saying *reporter fluorescence was lower* describes a measurement, while saying *the treatment suppresses a specific pathway* is an explanation of why it dropped. Results subheadings and figure titles routinely bake interpretations right into the header, so always check whether the panels themselves back them up [[1]](#ref-paper-reading-carey2020reading).

<a id="paper-reading-reporter-example"></a>**Example: what a reporter measurement establishes**

Suppose cultured cells are treated with inhibitor Q or vehicle. At six hours, Figure 1A shows lower background-corrected whole-well reporter fluorescence with Q, and the authors propose that Q suppresses the reporter through a specific molecular target. Nothing shown so far reports viable-cell number or fluorescence per cell.

<table>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Part of the argument</th>
<th>What the reader can establish</th>
</tr>
</thead>
<tbody>
<tr>
<td>Question</td>
<td>Does Q suppress reporter activity through the proposed target?</td>
</tr>
<tr>
<td>Observation</td>
<td>Whole-well fluorescence is lower with Q than with vehicle at six hours.</td>
</tr>
<tr>
<td>Unresolved inference</td>
<td>Total signal depends on both how many cells are present and how brightly each cell signals. This measurement alone can’t tell fewer cells apart from lower signal per cell, or prove target specificity.</td>
</tr>
</tbody>
</table>

To evaluate the proposed mechanism, you’d need cell-number and per-cell signal measurements first, followed by experiments testing whether Q actually works through that target. The whole-well readout on its own can’t settle either point.

<a id="paper-reading-figures-methods"></a>

## Figures and methods

Every panel that carries weight in the argument deserves a quick mechanical check. What does each point or bar actually represent—a single cell, a culture, an animal, or an average across several measurements? Check the axes, units, group labels, and legend, and note whether the numbers are totals, proportions, or normalized values. Whenever a paper shows a fold change, find the exact baseline it’s divided by [[1]](#ref-paper-reading-carey2020reading).

The figure caption is your fastest bridge to the Methods. Use it to trace how samples were chosen and measured, and how those raw numbers turned into the plotted values. If a readout is normalized, look up the denominator; if observations were dropped, find the exclusion criteria. Those details often live in the supplementary methods.

In the reporter example above, subtracting background still doesn’t account for how many viable cells are sitting in the well. And because everything was measured at six hours, you only see a single snapshot—not when the response started or how long it lasts.

It’s also worth checking whether the visual format can even carry the claim being made. A representative image can show you what a phenotype looks like, but to know how common it is, you need to see how fields were selected and how the phenotype was quantified. A smooth curve might be a fitted model rather than dense measurements. If you run into an unfamiliar plot type, [specialized displays and explanatory diagrams](../03-data-visualization/05-specialized-displays-and-explanatory-diagrams.md#specialist-chapter) can help you decode it before you head back to the caption and Methods to see how the authors built it.

When a crucial detail is missing, name the exact gap instead of writing off the whole paper. “The caption doesn’t say whether points are independent cultures or repeated measurements from one culture” is a concrete question you can investigate. “The experiment is unreliable” goes well past what the missing detail actually proves.

<a id="paper-reading-inference"></a>

## Assessing the evidence

A good way to read controls is to ask which alternative explanation each one rules out. In a before-and-after setup, for instance, a shift could come from elapsed time or repeated handling rather than the treatment itself—which is why a concurrent control matters. In the reporter example, vehicle gives you a treatment baseline, yet it leaves cell number, assay interference, and target specificity wide open. Reading controls this way shows you both what’s locked down and what’s still unaddressed [[2]](#ref-paper-reading-makin2019).

Replication deserves the same close look. Taking twenty images from one culture gives you a richer picture of that culture, not twenty independently treated cultures. Check what the independent biological units are, how the analysis handles repeated measurements within them, and whether that replication matches the breadth of the claim. And if a paper claims a treatment works differently under two conditions, look for a direct test comparing those two effects. Getting a significant result in one condition and a non-significant result in the other doesn’t establish that the two conditions actually differ [[2]](#ref-paper-reading-makin2019).

Always read an effect estimate alongside its uncertainty. Error bars mean very different things depending on the label: standard deviation shows spread among observations, whereas standard error and confidence intervals reflect the precision of an estimate. When comparing groups, look for a direct analysis of their difference rather than eyeballing whether separate error bars overlap [[4]](#ref-paper-reading-wilke2019) (see [showing observations and uncertainty](../03-data-visualization/02-showing-observations-and-uncertainty.md#uncertainty-effects) for how these intervals behave).

A non-significant result is easy to misread as proof of no effect. What actually matters is the range of values compatible with the estimate and its uncertainty interval. If that interval comfortably spans both zero change and the effect size a mechanism predicts, the data simply don’t settle the question. A tight interval can rule out an effect as large as predicted without proving an exact zero—either way, base your call on the analysis the paper actually reports [[2]](#ref-paper-reading-makin2019).

Keep three levels of evidence distinct in your head: association, intervention, and mechanism. Two things covarying in observational data can have plenty of explanations. Perturbing a system narrows the field, yet a drug or genetic manipulation can still act through off-target or indirect routes. Before treating a mechanism as established, look for the experiment that actually separates the proposed route from those alternatives [[2]](#ref-paper-reading-makin2019).

When a paper leans on an association, look closely at the individual points and subgroups. An overall trend can reverse or disappear inside subgroups because the pooled and within-group comparisons ask different questions. A few extreme points are worth checking for measurement glitches and sensitivity, though genuine extremes shouldn’t be tossed out just because they shift a *p*-value. Switching to a robust or rank-based test isn’t an automatic fix either—it changes the quantity being estimated, and its own assumptions still apply [[2]](#ref-paper-reading-makin2019).

It also helps to check how the reported comparison was chosen. Picking promising hits from a dataset and then testing them on the very same data biases the result when selection and testing aren’t independent. Try to tell planned analyses apart from exploratory ones, and check how multiple comparisons were handled. Papers don’t always make this history transparent—when they don’t, note that uncertainty plainly rather than assuming bad faith or inventing an analysis the authors didn’t run [[2]](#ref-paper-reading-makin2019).

Descriptive studies should be judged on the description they actually promise. A cell atlas doesn’t need to prove a mechanism to be genuinely useful, though its reach depends on which specimens, conditions, and measurements went into it. The right questions are whether the sampling backs up the claimed population and whether the assay could miss the feature being cataloged. A missing mechanism and a weak measurement are two very different limitations [[1]](#ref-paper-reading-carey2020reading).

Finally, hold results you like to the same standard as results you doubt. A quick gut check: would you ask for that extra control if the paper supported your favorite hypothesis? Keep a missing methods detail distinct from proof that the method was done wrong, and remember that a study restricted to one cell line can still answer its stated question cleanly while leaving generalizability open [[1]](#ref-paper-reading-carey2020reading).

<a id="paper-reading-account"></a>

## Taking useful notes

One of the fastest ways to test whether you really followed a paper is to close the PDF and explain the question, main evidence, conclusion, and key limits in a few sentences. Then reopen it to check your memory and drop in the exact figure, table, or Methods locations. If you stumble over a step that carries the argument, reread that section or talk it through with a colleague who knows the technique [[1]](#ref-paper-reading-carey2020reading). You don’t always need multiple full passes—a narrow question often calls for nothing more than a tight, focused evidence note.

Always store the citation or stable link right with your note, and record the experimental system, treatment, and measurement timing whenever they define the finding you plan to use. In the reporter example, that means writing down “whole-well fluorescence in cultured cells at six hours,” not just “Q inhibits the reporter.” Keep what the authors claim clearly separated from what you’ve checked yourself.

<a id="paper-reading-note-example"></a>**Example: a short reading note**

Asks whether inhibitor Q suppresses reporter activity through its proposed target. In cultured cells at 6 h, Q lowers background-corrected whole-well fluorescence relative to vehicle (Fig. 1A). Authors interpret this as target-specific suppression, but I haven’t yet seen viable-cell counts or per-cell fluorescence, and I still need to check replication and precision in the caption and Methods. Need cell-normalized signal and target-specificity tests before citing this as mechanistic evidence.

Now suppose you spot another panel showing fewer viable cells with Q. Your updated note reflects the new evidence without jumping ahead of it:

Update: the viable-cell-count panel shows fewer viable cells with Q, so cell loss may explain at least part of the drop in whole-well fluorescence. Still unclear whether signal per viable cell changes or whether the proposed target drives the effect. Next: check for a per-cell readout, see how it was measured, and check whether specificity experiments separate the proposed target from other effects of Q.

Fewer viable cells tells you cell number is in play, though it doesn’t show how much of the fluorescence drop is simply fewer cells.

If you’re reading a manuscript to write a peer review, [writing the report](../08-publishing/02-reviewing-a-manuscript.md#review-report) covers how to structure your comments.

<a id="paper-reading-references"></a>

## References

1. <a id="ref-paper-reading-carey2020reading"></a>[Carey, M. A., Steiner, K. L., & Petri, W. A., Jr. (2020). **Ten simple rules for reading a scientific paper.** *PLOS Computational Biology*, 16(7), e1008032.](https://doi.org/10.1371/journal.pcbi.1008032)

2. <a id="ref-paper-reading-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

3. <a id="ref-paper-reading-mensh2017"></a>[Mensh, B., & Kording, K. (2017). **Ten simple rules for structuring papers.** *PLOS Computational Biology*, 13(9), e1005619.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

4. <a id="ref-paper-reading-wilke2019"></a>[Wilke, C. O. (2019). **Fundamentals of Data Visualization: A Primer on Making Informative and Compelling Figures.** O’Reilly Media.](https://clauswilke.com/dataviz/)
