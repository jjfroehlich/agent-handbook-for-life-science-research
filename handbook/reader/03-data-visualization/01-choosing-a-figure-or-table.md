<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="display-chapter"></a>

# Choosing a figure or table

<a id="display-comparison"></a>Pick your display around the comparison you actually want readers to make. It pays to try a few options while you’re still exploring the data, because a pattern buried inside a group average often jumps right out once you plot the individual observations [[4]](#ref-display-shoresh2012).

Before you fuss with styling, decide what readers should notice first, and then pick the layers that bring it forward. A group comparison might need a crisp median sitting over the raw observations, whereas a time course may only need a handful of clearly labeled solid lines. Extra colors, symbols, and layers only earn their keep when they make an essential distinction easier to read. Think of the visual glossary below as a palette of building blocks rather than a menu of mutually exclusive boxes.

<a id="display-design-process"></a>

## Design the comparison

Every strong figure starts with a concrete question a reader should be able to answer on their own: which treatment produced the larger response, how consistently it held up across experiments, or where a protein sits inside a cell. Each question calls for different evidence and a different layout. Even a polished, publication-ready graphic can fail if it makes that core comparison hard to see. As Bang Wong puts it, figure design is about solving a communication problem under real objectives and constraints—not tacking decoration onto a plot at the end [[14]](#ref-display-wongdesign2011).

Next, get clear on what each observation actually represents and which variables have to stay visible. When a treatment is applied to whole cultures, cells inside one dish and independent cultures are two different levels of observation. In a time course, both the order of measurements and the actual elapsed time matter. Whenever you can, put your main comparison on a shared positional scale and let labels, grouping, and color handle the secondary distinctions [[2]](#ref-display-wong2010). The chapter on [observations and uncertainty](02-showing-observations-and-uncertainty.md#uncertainty-units) digs deeper into choosing the right observational unit.

It’s worth comparing two or three rough layouts before you polish a single one. Overlaying curves makes treatment differences at any given time point easy to spot, while aligned small multiples make each trajectory far easier to follow once several lines start crossing [[1]](#ref-display-wilke2019). Neither wins in every situation. Quick sketches or throwaway plots expose that tradeoff in minutes, before you’ve sunk an afternoon into fonts and colors. Just keep the data and intended reading size fixed while you compare candidates [[14]](#ref-display-wongdesign2011).

Once the layout works, build a clear visual hierarchy. Give the main comparison breathing room, put its labels where eyes naturally land, and keep grid lines and secondary annotations quieter than the data. A summary mark can carry more visual weight than the surrounding dots when readers need to compare group centers, as long as the raw observations stay visible enough to show the spread. Look at the draft at its real print size and ask a colleague to answer your question without any verbal hints—their answer is the fastest test of whether the layout works [[6]](#ref-display-rougier2014).

Nancy Duarte suggests a handy way to think about visual roles: background, data, and emphasis [[15]](#ref-display-duarte2008). Background guides orient the eye, data stay legible, and emphasis steers attention to the comparison that matters. A subtle contrast shift is often all you need, and highlighting one feature doesn’t require hiding the surrounding evidence. (Her examples come from slide design, where she explicitly warns against oversimplifying real scientific data—and remember that a standalone paper figure has to carry context that a speaker would normally supply out loud.)

<a id="display-choice"></a>

## Visual glossary

<a id="display-glossary"></a>

**<a id="display-categories"></a>Amounts**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Horizontal bars with a shared baseline." src="../../assets/images/icon-bars.svg"> <span id="display-bars">Bars</span></td>
<td><img alt="Dots aligned on a common numerical axis." src="../../assets/images/icon-aligned-dots.svg"> <span id="display-dots">Dot plot</span></td>
<td><img alt="Pairs of bars grouped by category." src="../../assets/images/icon-grouped-bars.svg"> <span id="display-grouped-bars">Grouped bars</span></td>
</tr>
</tbody>
</table>

**<a id="display-distributions"></a>Distributions**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Individual observations offset to avoid overlap." src="../../assets/images/icon-points.svg"> <span id="display-points">Individual points</span></td>
<td><img alt="Adjacent bars representing counts in numerical intervals." src="../../assets/images/icon-histogram.svg"> <span id="display-histogram">Histogram</span></td>
<td><img alt="Smooth curve representing a distribution." src="../../assets/images/icon-density.svg"> <span id="display-density">Density</span></td>
</tr>
</tbody>
</table>

**Distribution summaries**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Box, median and whiskers summarizing a distribution." src="../../assets/images/icon-boxplot.svg"> <span id="display-boxplot">Boxplot</span></td>
<td><img alt="Mirrored density with width varying along the numerical axis." src="../../assets/images/icon-violin.svg"> <span id="display-violin">Violin</span></td>
<td><img alt="Monotonically rising cumulative step curve." src="../../assets/images/icon-ecdf.svg"> <span id="display-ecdf">Cumulative distribution (ECDF)</span></td>
</tr>
</tbody>
</table>

**<a id="display-matching"></a>Matching**

<table>
<colgroup>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Lines connect corresponding observations in two conditions." src="../../assets/images/icon-connected-points.svg"> <span id="display-connected-points">Connected points</span></td>
</tr>
</tbody>
</table>

**<a id="display-relationships"></a>Relationships**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Points positioned by two numerical variables." src="../../assets/images/icon-scatterplot.svg"> <span id="display-scatter"><span id="display-paired">Scatterplot</span></span></td>
<td><img alt="Hexagonal bins colored by count." src="../../assets/images/icon-hexbin.svg"> <span id="display-hexbin">Hexbin</span></td>
<td><img alt="Scatterplot with circle area encoding another variable." src="../../assets/images/icon-bubble.svg"> <span id="display-bubble">Bubble plot</span></td>
</tr>
</tbody>
</table>

**<a id="display-time"></a>Time or dose**

<table>
<colgroup>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Observed values joined in progression along an axis." src="../../assets/images/icon-line-plot.svg"> <span id="display-lines">Time-course lines</span></td>
<td><img alt="Three vertically aligned line panels." src="../../assets/images/icon-small-multiples.svg"> <span id="display-small-multiples">Small multiples</span></td>
</tr>
</tbody>
</table>

**<a id="display-composition"></a><a id="display-pie"></a>Composition**

<table>
<colgroup>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Segmented bars with unequal totals." src="../../assets/images/icon-stacked-bars.svg"> <span id="display-stacked">Stacked bars</span></td>
<td><img alt="Equal-length bars subdivided into proportions." src="../../assets/images/icon-proportional-stacks.svg"> <span id="display-proportions">Proportional stacked bars</span></td>
</tr>
</tbody>
</table>

**<a id="display-matrix-lookup"></a>Matrices, networks and sets**

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Matrix cells shaded by numerical value." src="../../assets/images/icon-heatmap.svg"> <span id="display-heatmap">Heatmap</span></td>
<td><img alt="Nodes connected by edges." src="../../assets/images/icon-network.svg"> <span id="display-network">Network</span></td>
<td><img alt="Two overlapping circles representing sets." src="../../assets/images/icon-venn.svg"> <span id="display-venn">Venn diagram</span></td>
</tr>
</tbody>
</table>

**Sets and genome positions**

<table>
<colgroup>
<col>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Intersection bars aligned above a set-membership dot matrix, with set-size bars at left." src="../../assets/images/icon-upset.svg"> <span id="display-upset">UpSet</span></td>
<td><img alt="Aligned signal and feature tracks along a shared genomic coordinate." src="../../assets/images/icon-genomic-tracks.svg"> <span id="display-genomic-tracks">Genomic tracks</span></td>
</tr>
</tbody>
</table>

**Exact values**

<table>
<colgroup>
<col>
</colgroup>
<tbody>
<tr>
<td><img alt="Values arranged in labeled rows and columns." src="../../assets/images/icon-table.svg"> <span id="display-table-icon"><span id="display-tables"><span id="display-table-example">Table</span></span></span></td>
</tr>
</tbody>
</table>

<a id="display-decision-table"></a>

## Choose and compare displays

<table>
<thead>
<tr>
<th>Reader’s task</th>
<th>Useful starting choice and qualification</th>
</tr>
</thead>
<tbody>
<tr>
<td>Compare amounts</td>
<td><strong>Dots or bars</strong> make positions or lengths easy to compare. Bars need a zero baseline. If spread across observations matters to the question, show the raw points alongside the group means.</td>
</tr>
<tr>
<td>Inspect distributions</td>
<td><strong>Individual points</strong> keep every observation visible, a <strong>histogram</strong> counts values in bins, and an <strong>ECDF</strong> shows the fraction at or below each value. Boxplots summarize the median and middle half, while density curves and violins smooth the shape—so always check those summaries against the raw data.</td>
</tr>
<tr>
<td><span id="display-conditions-example">Compare matched observations</span></td>
<td><strong>Connected points</strong> reveal consistent shifts within matched samples that separate group summaries hide <a href="#ref-display-weissgerber2015">[3]</a>.</td>
</tr>
<tr>
<td>Examine relationships</td>
<td>A <strong>scatterplot</strong> is the default for two numerical variables. When heavy overlap hides how many points sit in a region, transparency or a <strong>hexbin</strong> plot helps—just remember that hexbinning summarizes counts per bin, so you can no longer pick out individual observations.</td>
</tr>
<tr>
<td>Follow time or dose</td>
<td><strong>Lines with observations</strong> highlight progression. Space points by their actual elapsed time or dose, and switch to aligned small multiples once crossing curves get tangled.</td>
</tr>
<tr>
<td>Show composition</td>
<td><strong>Stacked bars</strong> show totals alongside their parts, while <strong>proportional stacked bars</strong> show each part’s share of the whole. Because middle segments don’t share a baseline, separate dots or bars are usually easier when you want readers to compare one component across samples.</td>
</tr>
<tr>
<td>Inspect matrices or intersections</td>
<td>A <strong>heatmap</strong> brings out patterns across a matrix, though row/column ordering and scaling strongly shape what stands out. For many set intersections, <strong>UpSet</strong> beats tangled circles; simple Venn or Euler diagrams work fine for two or three sets.</td>
</tr>
<tr>
<td>Retrieve exact values</td>
<td>A <strong>table</strong> works best when readers need exact numbers, with units and just enough digits for the comparison—never implying more precision than the assay supports. Plots are faster for spotting trends or rankings, though a compact plot with direct value labels can handle lookup too.</td>
</tr>
</tbody>
</table>

For fuller comparisons and examples, see Wong [[2]](#ref-display-wong2010), Wilke [[1]](#ref-display-wilke2019), Lex and Gehlenborg [[13]](#ref-display-lexgehlenborg2014), and Jambor [[10]](#ref-display-jambortables). The catalogs by Holtz and Healy [[11]](#ref-display-holtzhealy) and Ribecca [[12]](#ref-display-ribecca) cover a wider menu of display options.

<a id="display-explore"></a>

## Explore alternatives

Always look at the raw observations before you commit to a summary. Datasets with nearly identical means and spreads can have completely different shapes—a boxplot, for instance, can conceal two distinct clusters [[5]](#ref-display-matejka2017). When your data span multiple treatments or sample types, look at them both broken out and pooled together [[4]](#ref-display-shoresh2012).

With histograms and density plots, tweak bin widths and smoothing bandwidths to see whether an eye-catching bump is real or an artifact. Coarse bins blur nearby features together, whereas tiny bins turn random noise into false spikes. Checking a violin’s silhouette against the actual dots quickly catches smoothing artifacts [[1]](#ref-display-wilke2019).

When your scientific question shifts, your display should shift with it. A density curve helps pinpoint modes, while an ECDF lets readers read off the fraction below any threshold without arbitrary binning. A Q–Q plot serves a different job, comparing your sample’s quantiles against a theoretical distribution or another dataset—spell out the reference line convention, and treat a straight line as a diagnostic check rather than proof of the underlying model. Because each view highlights a different aspect of the data, they work well as complements [[1]](#ref-display-wilke2019).

<a id="display-time-example"></a>**Categories or a time course?**

Both figures below show the exact same fifteen readings: one reporter culture per strain measured at 0, 1, 2, 4, and 8 hours. The grouped bars line the three strains up side by side at each time point, which makes them feel like unordered categories. Switch to the aligned line panels and the dynamics click immediately—Cedar’s early rise and drop, Hazel’s delayed climb, and Willow staying flat. The horizontal axis also respects the actual elapsed time, including the longer four-hour gap between the last two measurements. Keep in mind that connecting lines trace the sequence of recorded points; they don’t invent measurements between them [[7]](#ref-display-streit2015); [[1]](#ref-display-wilke2019).

![Bars for Cedar, Hazel and Willow grouped at 0, 1, 2, 4 and 8 hours, with equal spacing between groups.](../../assets/images/display-time-bars.png)

Grouped bars treat the five observation times as categories.

![Cedar rises early then declines, Hazel rises later, and Willow remains low. Three panels use common zero-to-eight-hour and zero-to-one-hundred-fluorescence axes.](../../assets/images/display-time-lines.png)

Aligned panels show each strain on the same time and fluorescence scales.

All plotted values are illustrative; the glossary icons are schematic.

<a id="display-readability"></a>**Ordering and scales**

<a id="display-order"></a>

Ordering isn’t cosmetic—it guides how fast readers grasp the takeaway. Sorting categories by value makes the largest and smallest amounts jump out immediately, whereas preserving a natural sequence like developmental stages makes sense when that progression is part of the story. Whatever order you pick, put the quantities readers need to compare right next to each other on a shared axis or in aligned panels [[1]](#ref-display-wilke2019).

<a id="display-scales"></a>

Whenever readers are meant to compare response sizes across panels, those panels need matching axis scales. Giving every panel its own auto-scaled axis makes tiny ripples look just as dramatic as massive shifts [[8]](#ref-display-mcinerny2015). If a subtle response gets squashed on the shared scale, place a clearly labeled zoomed-in view beside the full-range comparison rather than silently rescaling. Linear and logarithmic axes answer different questions too: equal distances mean equal *differences* on a linear axis, but equal *ratios* on a log axis, which is why log scales shine when positive values span orders of magnitude [[1]](#ref-display-wilke2019).

The right baseline depends on how the mark encodes value. Because a bar’s length *is* the number, chopping off the bottom of a bar chart distorts the visual ratio between bars. Points and lines work differently—we read them by position—so a tighter, clearly labeled range can reveal small shifts without faking a length comparison (just keep the full range available if it changes the biological takeaway). On a log axis, zero can’t be plotted at all: put a zero-dose control in a clearly separated control panel or pick another justified scale, rather than nudging zero to some arbitrary tiny positive number that misrepresents the experiment [[1]](#ref-display-wilke2019).

<a id="display-dimensions"></a>

Once color encodes treatment and symbol shape encodes genotype, a crowded plot gets exhausting to decode. Splitting genotypes into separate panels lets you keep treatment colors and axes consistent while giving every curve room to breathe [[1]](#ref-display-wilke2019). Three-dimensional views are occasionally essential for true spatial structures, though it’s smart to check them against 2D projections whenever perspective and overlap start obscuring the relationship [[9]](#ref-display-gehlenborg2012).

<a id="display-check"></a>

Before you call the figure done, hand it—with its caption—to a colleague and ask them to answer your main question. If they walk away with a different answer, you’ve just caught an ambiguous grouping or scale before a reviewer does [[6]](#ref-display-rougier2014).

<a id="display-checklist"></a>**Before settling on a display**

- Can readers find the groups being compared and see which observations are matched?

- Does the caption or legend identify what each mark and summary represents, including units and any denominator?

- Do the order and axis scales make the intended differences visible without exaggerating them?

- Does a view of the individual observations reveal anything hidden by aggregation, smoothing or overlap?

<a id="display-references"></a>

## References

1. <a id="ref-display-wilke2019"></a>[Wilke, C. O. (2019). **Fundamentals of Data Visualization.** O’Reilly Media.](https://clauswilke.com/dataviz/)

2. <a id="ref-display-wong2010"></a>[Wong, B. (2010). **Design of data figures.** *Nature Methods*, 7, 665.](https://doi.org/10.1038/nmeth0910-665)

3. <a id="ref-display-weissgerber2015"></a>[Weissgerber, T. L., Milic, N. M., Winham, S. J., & Garovic, V. D. (2015). **Beyond Bar and Line Graphs: Time for a New Data Presentation Paradigm.** *PLOS Biology*, 13(4), e1002128.](https://doi.org/10.1371/journal.pbio.1002128)

4. <a id="ref-display-shoresh2012"></a>[Shoresh, N., & Wong, B. (2012). **Data exploration.** *Nature Methods*, 9, 5.](https://doi.org/10.1038/nmeth.1829)

5. <a id="ref-display-matejka2017"></a>[Matejka, J., & Fitzmaurice, G. (2017). **Same Stats, Different Graphs: Generating Datasets with Varied Appearance and Identical Statistics through Simulated Annealing.** *Proceedings of CHI 2017*. ACM.](https://doi.org/10.1145/3025453.3025912)

6. <a id="ref-display-rougier2014"></a>[Rougier, N. P., Droettboom, M., & Bourne, P. E. (2014). **Ten Simple Rules for Better Figures.** *PLOS Computational Biology*, 10(9), e1003833.](https://doi.org/10.1371/journal.pcbi.1003833)

7. <a id="ref-display-streit2015"></a>[Streit, M., & Gehlenborg, N. (2015). **Temporal data.** *Nature Methods*, 12, 97.](https://doi.org/10.1038/nmeth.3262)

8. <a id="ref-display-mcinerny2015"></a>[McInerny, G., & Krzywinski, M. (2015). **Unentangling complex plots.** *Nature Methods*, 12, 591.](https://doi.org/10.1038/nmeth.3451)

9. <a id="ref-display-gehlenborg2012"></a>[Gehlenborg, N., & Wong, B. (2012). **Into the third dimension.** *Nature Methods*, 9, 851.](https://doi.org/10.1038/nmeth.2151)

10. <a id="ref-display-jambortables"></a>[Jambor, H. (n.d.). **How to… Tables.** *HelenaJamborWrites*. [Web guide; publication date not stated; archived version accessed May 3, 2026].](https://helenajamborwrites.netlify.app/posts/tables/tabledesign)

11. <a id="ref-display-holtzhealy"></a>[Holtz, Y., & Healy, C. (n.d.). **From Data to Viz.** [Website; accessed 17 September 2026].](https://www.data-to-viz.com/)

12. <a id="ref-display-ribecca"></a>[Ribecca, S. (n.d.). **The Data Visualisation Catalogue.** [Website; accessed 17 September 2026].](https://datavizcatalogue.com/)

13. <a id="ref-display-lexgehlenborg2014"></a>[Lex, A., & Gehlenborg, N. (2014). **Sets and intersections.** *Nature Methods*, 11, 779.](https://doi.org/10.1038/nmeth.3033)

14. <a id="ref-display-wongdesign2011"></a>[Wong, B. (2011). **The design process.** *Nature Methods*, 8, 987.](https://doi.org/10.1038/nmeth.1783)

15. <a id="ref-display-duarte2008"></a>[Duarte, N. (2008). **slide:ology: The Art and Science of Creating Great Presentations.** O’Reilly Media.](https://www.oreilly.com/library/view/slide-ology/9780596522346/)
