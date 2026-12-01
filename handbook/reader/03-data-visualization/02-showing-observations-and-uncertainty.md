<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="uncertainty-chapter"></a>

# Showing observations and uncertainty

When you plot repeated measurements, you’re usually trying to answer two very different questions at once: how much do the individual observations spread out, and how precisely have we pinned down the mean or treatment effect? Those aren’t the same thing, and readers can’t tell them apart unless your marks, summaries, and error bars are clearly labeled [[1]](#ref-uncertainty-wilke2019).

<a id="uncertainty-observations"></a>

## Identify the observations

<a id="uncertainty-units"></a>

### Choose what the points show

Start by asking what each dot on your plot actually stands for. If your question is about cell-to-cell variability, individual cells belong on the plot. If you’re comparing how independent cultures or experimental runs respond to a treatment, you need a summary for each culture or repeat. Often the cleanest solution is to show both together—small, muted marks for the cells and larger, unmistakable marks for the culture summaries [[2]](#ref-uncertainty-lord2020).

Keeping those two levels visually distinct prevents a classic mistake: the spread of cells inside one dish tells you about variation *within* that dish, not how consistently the treatment works across independent cultures. The same goes for repeated reads on an instrument, which measure technical noise rather than biological replication.

Before you pick a summary, decide what quantity you’re actually estimating. Averaging across every measured cell gives dishes with more cells extra weight, whereas averaging the culture means gives every culture equal weight. When cell counts vary across dishes, those two numbers can pull apart. Don’t pick whichever one makes the plot look cleaner—match the summary to your scientific question and your statistical analysis, and keep the culture structure visible so readers can see what’s driving it. (In complex unbalanced designs, plotting culture means is still helpful context, even though the full model has to handle the imbalance.) [[2]](#ref-uncertainty-lord2020).

<a id="uncertainty-nesting"></a>

### Keep samples distinguishable

Whenever multiple measurements come from the same biological sample, make that grouping easy to see—either with separate panels or by coloring and positioning samples distinctly within a plot. Pooling hundreds of cells into one undifferentiated cloud hides whether an effect showed up in every repeat or was driven by a single outlier culture [[2]](#ref-uncertainty-lord2020).

<a id="uncertainty-culture-example"></a>**Cells within cultures and culture summaries**

Here, each condition has three independently prepared cultures with six measured cells per culture. Small circles show individual cells, and the larger diamonds mark each culture’s mean. All plotted values are invented.

![A plot of reporter intensity shows control and stimulated conditions, each divided into Culture 1, Culture 2 and Culture 3. Six small blue control or vermilion stimulated circles form each culture group. A dark diamond marks the mean of each group. Culture labels and point positions make the nesting visible.](../../assets/images/uncertainty-cultures.png)

Cells form six labeled culture groups within two conditions. Small circles show cell-level reporter intensity and diamonds show the mean of each culture.

Notice the slight horizontal spread—that’s **jitter**, which separates overlapping dots without changing their vertical reporter-intensity values. Because treatment was applied to whole cultures, measuring more cells gives you a sharper read on each culture, not more independently treated replicates. (Cells only count as independent units when the experimental design assigns treatment to cells individually.) [[2]](#ref-uncertainty-lord2020).

<a id="uncertainty-variation"></a>

## Show variation and matching

<a id="uncertainty-distributions"></a>

### Show observations and summaries together

Bar charts of means are notorious in life science because they hide almost everything interesting—the shape of the distribution, outliers, and how much two groups overlap. Raw dots fix that problem, yet a dense scatter can make it hard to compare centers at a glance. Pairing individual points with a clear mean or median gives readers both. (Bars still make complete sense when bar height *is* the quantity itself, like a count or total yield.) [[3]](#ref-uncertainty-weissgerber2019); [[4]](#ref-uncertainty-streit2014).

When you layer summaries, give each layer a clear job: a boxplot highlights medians and quartiles, a violin sketches distribution shape, and points reveal the underlying observations. A quiet violin behind a narrow box and small circles works well when all three matter—just keep the fill light so the median and points stay crisp. If the distribution shape doesn’t add much, a simple box-and-points plot is cleaner [[1]](#ref-uncertainty-wilke2019).

When dots pile up, try gentle horizontal jitter, smaller markers, or partial transparency. Once a group has hundreds or thousands of observations, a histogram, density curve, or cumulative distribution usually communicates more than an ink-blot cloud. If you subsample points for legibility, say so openly and still compute every summary from the full dataset [[3]](#ref-uncertainty-weissgerber2019).

Watch out for small samples, though. A boxplot can hide two distinct clusters, while a violin or histogram can invent phantom peaks depending on bin width or smoothing. Judge each group on its own sample size: for a sparse group of four observations, keep all four dots and a named center, and skip the smooth violin (and often the box, since quartiles on four points mean very little). You don’t have to strip boxes and violins from well-supported groups just because one group is small [[3]](#ref-uncertainty-weissgerber2019).

Always label each group’s exact sample size and what unit you’re counting. If you use violins, state how their widths are scaled: equal maximum widths make shapes easy to compare but hide sample-size differences, whereas count-scaled widths show sample size at the cost of squishing small groups. Check smoothing behavior near hard boundaries or tied values too, since no magic cutoff guarantees a reliable density curve [[1]](#ref-uncertainty-wilke2019).

Choosing between a mean and a median comes down to the question you’re answering. The median marks the middle of the ordered values and shrugs off extremes, while the mean incorporates every value’s magnitude. Pick the one that matches your analysis and stick with it—showing the full distribution makes any gap between mean and median immediately understandable.

Finally, a descriptive center doesn’t automatically call for an inferential error bar. With four observations, plotting the four points and their median honestly describes what you saw without pretending you have enough data for a reliable population interval. Any inferential interval needs a clear estimand, independent unit, and method behind it [[2]](#ref-uncertainty-lord2020).

<a id="uncertainty-layered-example"></a>**Different sample sizes, readable centers**

All observations are invented sample-level measurements. A dark horizontal stroke marks the median in every group. The sparse group keeps its four raw points, while the larger groups add boxes and light violins without burying any individual observation.

![Three groups on a shared response axis contain 4, 24 and 48 invented observations. The sparse group has points and a median at 3.5; Group B has a violin, box, median at 4.9 and points; Group C has the same layers with a median at 6.7. All groups use the same subdued color and circle symbols.](../../assets/images/uncertainty-layered.png)

Points show individual samples; dark strokes show medians. Boxes span the middle 50%, with whiskers reaching observations within 1.5 interquartile ranges. Violins use Scott smoothing, end at the observed extrema and have equal maximum widths, so their widths do not encode sample size. No confidence intervals are shown.

<a id="uncertainty-distribution-example"></a>**Identical boxplots, different distributions**

The two invented datasets below each contain 41 protein-abundance measurements. Their boxplots look identical, even though one dataset is spread evenly and the other splits cleanly into two clusters.

![Two stacked panels compare datasets A and B on the same protein-abundance scale. Their boxplots are identical. With observations added, A is evenly spread from zero to one hundred, while B concentrates around twenty-five and seventy-five, with one observation at fifty and extremes at zero and one hundred.](../../assets/images/uncertainty-distributions.png)

Adding observations reveals the different distributions. Both boxes span 25–75, with a median of 50 and whiskers at 0 and 100. Boxes show the middle 50%; whiskers extend to the most extreme observations within 1.5 interquartile ranges.

Boxplots are great for comparing medians and quartiles, but add the raw observations or a density view whenever clusters or gaps could change the story. And don’t drop points just because they fall past a boxplot’s whiskers—that rule flags extreme values, not experimental errors [[4]](#ref-uncertainty-streit2014); [[6]](#ref-uncertainty-makin2019).

<a id="uncertainty-matching"></a>

### Connect paired measurements

Whenever measurements come in pairs—the same sample before and after treatment, or matched control and treated dishes run on the same day—connect each pair with a line. Those lines let readers see the direction and consistency of the change right away. Just be sure you’re linking true pairs, never separately sorted columns [[2]](#ref-uncertainty-lord2020).

<a id="uncertainty-paired-example"></a>**Example: showing a response across experiments**

In eight independent cell-culture experiments, each culture was split into control and stimulated conditions and scored for reporter-positive cells. Both panels plot the exact same measurements.

![Two plots show identical percentages for control and stimulated cultures on the same scale. The left plot has separate points. In the right plot, lines connect measurements from the same experiment: seven rise and one falls.](../../assets/images/uncertainty-paired.png)

Connecting the pairs reveals an increase in seven experiments and a slight decrease in one.

Because baseline levels vary across days, the two clouds overlap heavily on the left. Once you add the connecting lines on the right, the pattern jumps out: stimulation increased the response in seven of eight experiments.

If you want readers to focus on the size of the shift itself, plot the treated-minus-control difference for each pair (as in the next figure). When dozens of lines turn into spaghetti, split subsets into small panels or plot the distribution of differences directly [[3]](#ref-uncertainty-weissgerber2019).

<a id="uncertainty-estimates"></a>

## Show estimates and uncertainty

<a id="uncertainty-intervals"></a>

### Choose the interval for the question

An **error bar** on a paper figure could mean standard deviation, standard error, or a confidence interval—and readers shouldn’t have to guess which one you picked. Standard deviation (SD) tells you how widely individual observations scatter, while a confidence interval (CI) tells you how precisely you’ve estimated a mean or effect. Always name the interval and the independent units in the caption [[1]](#ref-uncertainty-wilke2019).

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Quantity</th>
<th>What it describes</th>
<th>What to specify</th>
</tr>
</thead>
<tbody>
<tr>
<td>Standard deviation (SD)</td>
<td>Spread of observations around their mean.</td>
<td>Which observations: cells, sample means, or paired differences.</td>
</tr>
<tr>
<td>Standard error (SE)</td>
<td>How much an estimate would vary across repeated samples.</td>
<td>The estimate and the independent units used in the calculation.</td>
</tr>
<tr>
<td>Confidence interval (CI)</td>
<td>Precision of an estimate, using a method with a stated confidence level.</td>
<td>The estimate, confidence level, and calculation method.</td>
</tr>
<tr>
<td>Credible interval</td>
<td>A range containing a stated probability for a parameter under a Bayesian model.</td>
<td>The probability level, model, and prior.</td>
</tr>
</tbody>
</table>

For independent observations, the standard error of the mean is simply \(\text{SD} / \sqrt{n}\). Adding more independent repeats shrinks the SE because your estimate of the mean gets sharper, even though the underlying observations are just as variable. That’s why treating dependent sub-measurements as independent replicates is so dangerous: it artificially inflates \(n\) and makes the error bars look deceptively tight [[2]](#ref-uncertainty-lord2020).

In the culture example earlier, cells from the same dish share the same treatment and environment. To estimate a treatment effect honestly, either analyze the culture summaries or fit a model that accounts for the nesting of cells within cultures. Treating every cell as an independent replicate exaggerates your precision [[6]](#ref-uncertainty-makin2019).

<a id="uncertainty-interval-example"></a>**Example: variation and precision**

Take the eight paired experiments above and subtract control from stimulated in each one. The eight differences span −1 to 12 percentage points, with a mean increase of 6.6 percentage points.

![The first row shows eight changes from minus one to twelve percentage points. Three rows below show their mean of 6.625 with plus or minus one SD, plus or minus one SE, and a 95 percent confidence interval. Diamonds distinguish the means from individual observations.](../../assets/images/uncertainty-intervals.png)

The same eight changes give different intervals: SD describes their spread; SE and the confidence interval describe precision of the mean.

Here, the SD is 4.5 percentage points and the SE is 1.6. Using a Student-t interval with seven degrees of freedom (mean ± 2.365 SE, assuming independent experiments and approximately normally distributed experimental differences), the 95% CI is 2.9–10.4 percentage points. Use the SD when you want to show how much the individual changes varied from day to day, and the CI when you want to show how precisely you’ve estimated the average shift.

The values in the paired and interval figures are invented teaching observations.

One common misconception: “95%” describes the reliability of the *method* over repeated sampling (95% of intervals built this way cover the true mean if the assumptions hold)—it does *not* mean 95% of individual data points sit inside the bar. If you want a direct probability statement about a parameter under a model and prior, that’s a Bayesian credible interval [[1]](#ref-uncertainty-wilke2019).

Match the richness of your uncertainty display to your audience. A labeled interval bar is compact and familiar, while pairing an interval with a density curve can reveal skew or multiple modes. Quantile-dot plots can make probabilities tangible when the denominator is clear. For fitted curves, spell out whether a shaded ribbon shows uncertainty in the mean curve or prediction uncertainty for new points, and whether coverage is pointwise or simultaneous [[1]](#ref-uncertainty-wilke2019).

<a id="uncertainty-effects"></a>

### Plot the effect being compared

Instead of making readers mentally subtract two group means, plot the estimated treatment effect and its confidence interval right next to the observations. Mark the no-effect line cleanly—zero for a difference, one for a ratio—and label both direction and units (for example, *“stimulated − control, percentage points”*) [[5]](#ref-uncertainty-ho2019).

<a id="fig-uncertainty-estimation"></a>

![Two-panel paired estimation plot. Left panel shows eight paired control and stimulated percentages connected by lines. Right panel shows the eight stimulated-minus-control differences as jittered points beside the mean difference (+6.6 percentage points) and 95 percent confidence interval (2.9 to 10.4) with a dashed zero line.](../../assets/images/uncertainty-estimation.png)

<a id="fig-uncertainty-estimation-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 2.1: A paired estimation plot places the raw paired trajectories beside the individual differences, mean effect (+6.6 percentage points), and 95% confidence interval (2.9–10.4), making both the data and the treatment estimate readable at a glance. The values in the paired and interval figures are invented teaching observations.

Compute that interval directly for the comparison you’re claiming. For paired designs, keep the pairing intact; for adjusted models, plot the model’s effect estimate and label it separately from raw measurements. Don’t judge whether two groups differ just by eyeballing whether their separate error bars overlap—that visual heuristic is notoriously unreliable [[1]](#ref-uncertainty-wilke2019).

Then compare the interval against the size of effect that would actually matter biologically. If a 95% CI spans both zero and a large, meaningful increase, your data simply can’t tell them apart yet—calling that result “not significant” hides the real ambiguity. Conversely, a tiny *P* value never guarantees an effect is big enough to care about [[5]](#ref-uncertainty-ho2019); [[6]](#ref-uncertainty-makin2019).

Keep in mind that an interval only captures random variation *under the model’s assumptions*. If all your treated samples were processed on Monday and all controls on Tuesday, even a razor-thin confidence interval can’t separate the drug from the batch effect. Always check the design and controls before reading an estimate as causal [[6]](#ref-uncertainty-makin2019).

<a id="uncertainty-analysis"></a>

## Align the display with the analysis

<a id="uncertainty-scales"></a>

### Keep transformations visible

Put observations, summaries, and intervals on the same clearly labeled scale. Plotting data on a log axis changes visual spacing, not how the underlying mean was calculated. If you analyze differences on a log scale and present them as fold-change ratios, back-transform both the estimate and its interval bounds together [[1]](#ref-uncertainty-wilke2019).

Be careful with normalizing every treated value to its paired control: setting every control to 1 erases how variable the controls actually were. Show the unnormalized values whenever baseline variation matters, or connect paired raw measurements directly as in the [paired-measurement example](#uncertainty-paired-example) [[2]](#ref-uncertainty-lord2020).

Smoothers and trend lines also reshape what readers see. A trailing moving average lags behind real shifts, a centered window clips the ends, and an overly flexible smoother can iron out genuine features or invent bumps. Compare a couple of sensible settings and keep real departures visible. Similarly, fitting on a log scale changes how errors are weighted, so choose it because it fits the biology and noise structure—not just because the curve looks smoother [[1]](#ref-uncertainty-wilke2019).

<a id="uncertainty-exclusions"></a>

### Show which observations enter the comparison

If you exclude an observation from an analysis, keep it visible with a distinct symbol and explain why in the caption. When one extreme outlier squashes the rest of the plot, pair the full-range view with a zoomed inset rather than silently cropping the axis [[3]](#ref-uncertainty-weissgerber2019).

Finally, arrange groups and panels around the comparison you actually tested. If your claim is that a drug works better in genotype A than genotype B, plot the difference between those two effects and its uncertainty. Putting a star over genotype A and “ns” over genotype B does not test whether the two genotypes responded differently [[6]](#ref-uncertainty-makin2019).

<a id="uncertainty-check"></a>

## Check the figure and caption

A good caption tells a reader how to decode every mark without hunting through Methods. Define points, lines, summaries, and intervals—and for boxplots, always specify what the center line, box edges, and whiskers represent [[4]](#ref-uncertainty-streit2014).

Give exact sample sizes at every relevant level (for instance, both cultures and cells per culture, or the number of complete pairs). Vague shorthand like *“biological replicates”* or *“n = 3–8”* leaves readers guessing [[2]](#ref-uncertainty-lord2020).

Note whether summaries use raw, transformed, or normalized values, account for any missing or excluded data with reasons, and mention multiple-testing adjustments where used. Name the statistical test and point to Methods for full details—see [Methods, results and figure legends](../04-writing-a-paper/03-methods-results-and-figure-legends.md#reporting-chapter) for full legend structure [[3]](#ref-uncertainty-weissgerber2019).

<a id="uncertainty-caption"></a>**Caption for the interval comparison**

Changes in reporter-positive cells after stimulation in eight independent experiments. Circles show stimulated-minus-control differences, one per experiment. Diamonds show the mean; bars indicate ±1 SD, ±1 SE, or the two-sided 95% Student-t confidence interval (7 degrees of freedom), as labeled. Each experiment included both conditions; no observations were excluded.

<a id="uncertainty-checklist"></a>**Before finalizing the figure**

- Every mark is defined, and exact sample sizes are given at each relevant level.

- Individual measurements, nesting, and pairing are visible wherever they affect interpretation.

- Every summary and error bar is named along with its confidence level and calculation method.

- Units, comparison direction, transformations, and exclusions match the statistical analysis.

- The figure shows effect size and uncertainty—not just a significance star.

<a id="uncertainty-references"></a>

## References

1. <a id="ref-uncertainty-wilke2019"></a>[Wilke, C. O. (2019). **Fundamentals of Data Visualization.** O’Reilly Media.](https://clauswilke.com/dataviz/)

2. <a id="ref-uncertainty-lord2020"></a>[Lord, S. J., Velle, K. B., Mullins, R. D., & Fritz-Laylin, L. K. (2020). **SuperPlots: Communicating reproducibility and variability in cell biology.** *Journal of Cell Biology*, 219(6), e202001064.](https://doi.org/10.1083/jcb.202001064)

3. <a id="ref-uncertainty-weissgerber2019"></a>[Weissgerber, T. L., Winham, S. J., Heinzen, E. P., Milin-Lazovic, J. S., Garcia-Valencia, O., Bukumiric, Z., Savic, M. D., Garovic, V. D., & Milic, N. M. (2019). **Reveal, Don’t Conceal: Transforming Data Visualization to Improve Transparency.** *Circulation*, 140(18), 1506–1518.](https://doi.org/10.1161/CIRCULATIONAHA.118.037777)

4. <a id="ref-uncertainty-streit2014"></a>[Streit, M., & Gehlenborg, N. (2014). **Bar charts and box plots.** *Nature Methods*, 11, 117.](https://doi.org/10.1038/nmeth.2807)

5. <a id="ref-uncertainty-ho2019"></a>[Ho, J., Tumkaya, T., Aryal, S., Choi, H., & Claridge-Chang, A. (2019). **Moving beyond P values: data analysis with estimation graphics.** *Nature Methods*, 16, 565–566.](https://doi.org/10.1038/s41592-019-0470-3)

6. <a id="ref-uncertainty-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)
