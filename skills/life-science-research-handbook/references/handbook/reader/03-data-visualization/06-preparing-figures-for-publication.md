<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="layout-chapter"></a>

# Preparing figures for publication

Almost everyone has built a figure that looked crisp on a 27-inch monitor and then turned into unreadable microscopic dust once shrunk into a single journal column. The fix is simple: build the canvas at its actual publication width from the start, organize the panels around the comparisons readers need to make, and tune your labels, spacing, and line weights at that real size [[1]](#ref-layout-wilke2019).

<a id="layout-dimensions"></a>

## Set the publication dimensions

Before you start arranging panels, look up your target journal’s single-column and full-width figure limits and set your artboard to that exact width, giving the height enough room for the content to breathe. Working at true scale lets you spot cramped labels and crowded panels immediately instead of discovering them at proof stage [[10]](#ref-layout-froehlichsizing).

Keep in mind that the full figure canvas has to hold panels, axis titles, keys, and margins, so the actual data rectangle inside each plot is often much smaller than you’d guess. A clean three-group comparison with short labels rarely needs a sprawling default plotting canvas. What matters at final size is balance: crisp, readable text should sit beside readable marks rather than towering over a postage-stamp plotting area [[1]](#ref-layout-wilke2019).

A practical way to test how compact a panel can get is to try a smaller data rectangle while keeping your final-size font sizes and stroke weights locked. Always replot from code at the new dimensions rather than shrinking an already-exported graphic, which shrinks all the text along with it. Tighter physical axes don’t mean chopping off numerical ranges or dropping data points—just check whether changing the aspect ratio skews apparent slopes or shapes, and keep geometry matched across panels that readers compare side by side. (This is a practical layout strategy built from the principles in this chapter, not a rigid minimum-size rule.)

In practice, three groups with short names and a dozen points might look great in a compact panel with 6 pt labels, whereas long condition names or dense paired trajectories will need extra width, height, or a different layout at that exact same text size. Stop tightening before points, error bars, or curves start colliding—the fact that two labels technically don’t touch doesn’t mean anyone enjoys reading them.

<a id="layout-order"></a>

## Arrange panels

It’s worth spending five minutes sketching the panel layout on paper before you polish a single plot, leaving real space for axis labels, panel letters, legends, and callouts. Throwing down two or three rough thumbnails makes it obvious whether your story reads better as a clean row, a tidy grid, or one anchor panel flanked by smaller supporting views [[2]](#ref-layout-wongpencil2012); [[3]](#ref-layout-wonglayout2011).

When you compare those drafts using the same data at the same target print size, pay attention to where your eye lands first. Your main scientific comparison should win attention over grids, keys, or decorative borders. Stripping out gratuitous styling variation doesn’t mean stripping out evidence—a clean, restrained figure can still carry rich data as long as its visual hierarchy is deliberate [[9]](#ref-layout-rougier2014).

Let the scientific question drive that hierarchy. When readers need to judge fine numerical differences, put the series on a shared axis; when simultaneous color, size, and shape encodings turn into a decoding puzzle, split them into separate views. In a multi-step schematic, keep each molecule or sample looking identical from step to step. You can often sweep away redundant boxes, repeated labels, and leader lines simply by using a shared heading, clean alignment, and whitespace—just double-check after each cut that every identity, comparison, and sequence still reads effortlessly [[4]](#ref-layout-wonggestalt2010).

<a id="layout-grouping"></a>

### Group comparisons

Panels that readers need to compare belong right next to each other. If you’re comparing treatments across several assays, giving each assay its own row and each condition its own column lets the eye scan cleanly across. If the story is instead about how several readouts behave inside one condition, cluster those readouts together and let shared row and column headings announce the grouping [[4]](#ref-layout-wonggestalt2010).

When a figure walks through a narrative—say, experimental design, primary results, and a quantitative summary—lay the panels out in a steady reading order, usually left to right and top to bottom. You don’t have to mirror the chronological order in which you ran the experiments at the bench. And panels don’t all need to be identical squares: give a dense plot or micrograph the extra room it needs to be legible [[3]](#ref-layout-wonglayout2011).

<a id="layout-grouping-example"></a>**Group the same panels in two ways**

![Two arrangements of four identical miniature line plots. A pairs response and recovery for control, then for treated. B pairs control and treated for response, then for recovery. The traces and axes remain unchanged.](../../assets/images/layout-grouping.png)

The same four schematic plots in two arrangements: A groups measurements within each condition; B places control and treated side by side for each measurement.

Layout B makes it effortless to compare control versus treated on each readout, whereas Layout A keeps response and recovery paired inside each condition.

<a id="layout-space"></a>

### Allocate space

Clean alignment guides and consistent gutters make a multi-panel figure feel immediately organized. Leaving wider whitespace between distinct panel groups than between panels inside a group tells readers what belongs together without boxing everything into heavy frames [[5]](#ref-layout-wongspace2011).

Budget for long axis labels and legends when you divide up column widths. If text starts getting squeezed, rethink the arrangement or widen the figure rather than shrinking the font into illegibility. And never stretch an image or exported plot along one axis to make it fit a gap—non-uniform scaling warps microscopy shapes and distorts the slopes of curves [[1]](#ref-layout-wilke2019).

<a id="layout-align"></a>

## Align axes and annotations

<a id="layout-axes"></a>

### Align plotting areas

Comparable panels should line up by their actual plotting frames—baselines, axis endpoints, and tick positions—not just the outer bounding boxes of the imported files, which shift whenever one plot has wider tick labels than its neighbor. Whenever readers are comparing magnitudes across panels, matching axis lengths, numerical ranges, and tick spacing keeps the visual comparison honest [[6]](#ref-layout-axes2013).

Of course, if two responses differ by an order of magnitude and you’re really comparing curve *shapes*, separate vertical ranges can make sense. Just show the numerical scale clearly on every panel, skip any shared axis title that implies a common range, and never drop observations just to force panels onto the same scale [[1]](#ref-layout-wilke2019).

Axes and grid lines should sit quietly behind the data while still staying crisp. A few subtle horizontal guides help readers trace heights across a wide figure, and a single reference line at zero or no-change often does more work than a full checkerboard grid [[6]](#ref-layout-axes2013).

Keep tick labels short and put the shared unit or multiplier in the axis title rather than repeating strings of zeros on every tick. When aligned panels share an identical scale, one clearly positioned axis can replace redundant labels—though if there’s any chance a reader might wonder which scale belongs to which panel, keep the individual labels [[6]](#ref-layout-axes2013).

<a id="layout-labels"></a>

### Place labels and keys

Panel letters should share one consistent size, weight, and corner position across the whole figure—distinct enough to find instantly without overpowering the data. Short panel titles can identify an assay or condition, and shared row or column headers can replace repetitive wording [[1]](#ref-layout-wilke2019).

On a crowded diagram, tuck labels neatly around the perimeter and use short, clean leader lines wherever a label’s target isn’t obvious, keeping leaders from crossing each other or running over key features [[7]](#ref-layout-labels2013).

Keep group names and their ordering identical from panel to panel, with each color or symbol meaning the exact same thing everywhere it appears. One shared key sitting right next to the panels it explains beats repeating identical legends four times. Put whatever readers need to identify a curve or micrograph right on the figure, and leave the full experimental explanation for the [figure legend](../04-writing-a-paper/03-methods-results-and-figure-legends.md#reporting-legends) [[9]](#ref-layout-rougier2014).

If you embed a small table inside a figure, left-align text columns and right-align numbers (or align them on the decimal point), using consistent decimal places with units tucked into the column headers. Generous column spacing and a clean rule under the header are usually all the structure you need, with optional faint row shading on wider tables [[1]](#ref-layout-wilke2019).

<a id="layout-type"></a>

## Set text and graphic weights

One clean sans-serif typeface and a tight, deliberate size hierarchy will carry almost any figure across both plots and diagrams: keep either one uniform size for all non-panel text, or at most two sizes (one for axis and panel titles, a slightly smaller one for ticks, keys, and dense annotations), paired with bold panel letters. Because manuscript labels sit in a narrow ~5–7 pt window, three or more text sizes—often left behind by plotting-library defaults or rescaled panels—look accidental rather than hierarchical. Reserve bold and italics inside panels for meaningful jobs like gene symbols and math notation, and standardize fonts and sizes across scripts and drawing tools at final scale [[8]](#ref-layout-wongtype2011); [[10]](#ref-layout-froehlichsizing).

Typography, markers, and stroke widths work together as one visual system. Oversized axis titles can dwarf tiny scatter points, overly heavy lines can swallow nearby dots, and hairline strokes often vanish completely on print or PDF downsampling. It’s easy to overlook subscripts, superscripts, error-bar caps, and dashed lines, so inspect them right alongside the main labels [[1]](#ref-layout-wilke2019).

<a id="layout-sizing-defaults"></a>**Practical starting settings**

Think of these as practical manuscript defaults rather than hard legibility rules or journal mandates. While written journal guides often allow up to 7–8 pt, published multi-panel figures usually sit closer to 5.5–6.5 pt. Apply these settings at final publication width, then tune for your typeface, data density, reading medium, and venue rules—a cramped figure still needs more space or less simultaneous detail even if every label clears the minimum [[10]](#ref-layout-froehlichsizing).

<table>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Element</th>
<th>Starting setting</th>
</tr>
</thead>
<tbody>
<tr>
<td>Plot and diagram text</td>
<td>Arial or Helvetica. <strong>1-size default:</strong> 6 pt everywhere (6.5 pt if spacious). <strong>2-size option:</strong> 6.5 pt titles and headers, 5.5 pt ticks, keys and annotations (or 7 and 6 pt if a venue strictly requires ≥ 6 pt). Never go below 5 pt.</td>
</tr>
<tr>
<td>Panel letters</td>
<td>8 pt, bold and upright.</td>
</tr>
<tr>
<td>Plot lines and axes</td>
<td>At least 0.5 pt; avoid hairlines below 0.25 pt. Increase weight where the line must stand out.</td>
</tr>
<tr>
<td>Sequence labels</td>
<td>A monospaced font, such as Courier, when character alignment matters.</td>
</tr>
<tr>
<td>Figure dimensions</td>
<td>Set the canvas to the journal’s single-column or full-width dimensions before arranging panels. Let the content determine height.</td>
</tr>
</tbody>
</table>

<a id="layout-type-example"></a>**Resizing a plot also resizes its text and marks**

![Two identical reporter-response line plots over zero to four hours, with identical zero-to-four vertical scales. The upper plot has small labels, thin lines and small markers; the lower plot has larger labels and proportionately heavier lines and markers.](../../assets/images/layout-type.png)

The same invented reporter trace at the same panel size. The upper plot retains text and marks from a larger graphic reduced by half; the lower plot is set for the displayed size.

Exporting plots at their actual target width—or deliberately scaling up fonts and strokes before reduction—prevents the shrunken-label trap shown above. If readable 6 pt labels leave almost no room for the data, that’s a layout signal: widen the panel, rearrange the grid, or split the figure, judging the fix at true reading size rather than zoomed to 300% [[1]](#ref-layout-wilke2019).

Always check your target journal’s current author guide for exact column widths, font minimums, and stroke limits. And don’t drop a dense manuscript figure straight onto a talk slide—an audience twenty feet away only gets thirty seconds to read it, so slide versions usually need bigger type, heavier lines, and fewer simultaneous panels [[9]](#ref-layout-rougier2014).

<a id="layout-files"></a>

## Export and inspect

Make sure your chosen font actually contains the Greek letters and math symbols you need, and inspect the exported file so nothing gets silently swapped for a fallback glyph or an empty box. Designing in RGB is fine unless a publisher specifically asks for CMYK—if you do have to convert color spaces, check the converted copy before uploading [[10]](#ref-layout-froehlichsizing).

<a id="layout-formats"></a>

### Choose formats and resolution

Line plots, text, and vector diagrams belong in vector formats (PDF, SVG, or EPS) whenever the journal allows them, so they stay razor-sharp at any zoom level and remain easy to revise. Photographs and micrographs stay raster pixels even when embedded inside a PDF or SVG. For a scatterplot with tens of thousands of points, a hybrid setup—rasterized data cloud paired with crisp vector axes and labels—keeps files fast and readable [[1]](#ref-layout-wilke2019).

When you export raster figures containing text, crisp lines, or sharp edges, stick to lossless PNG or TIFF. JPEG compression leaves fuzzy ringing artifacts around letters and thin strokes, and wrapping a low-resolution screenshot inside a PDF won’t magically turn it back into sharp vector artwork [[1]](#ref-layout-wilke2019).

Always keep an editable master layout and export submission files from it. When plots come from scripts, fix typos or data changes in the code and regenerate the plot—use your layout program for alignment and annotations, never for nudging data points by hand. Embed fonts whenever the format allows, then reopen the finished export to catch missing symbols, font substitutions, or shifted text [[9]](#ref-layout-rougier2014).

<a id="layout-resolution"></a>

Raster sharpness comes down to pixel count divided by physical print width:

**Pixels needed = final width in inches × required pixels per inch.**

At a standard 300 pixels per inch, for example, a 4-inch-wide raster figure needs 1,200 pixels across—plug in whatever resolution your destination specifies [[1]](#ref-layout-wilke2019).

Double-check semi-transparent fills, gradients, and embedded raster layers in the final export, where software quirks love to hide. Even when a journal asks for a flattened TIFF or PDF, hang onto the raw images and editable master file for revisions [[9]](#ref-layout-rougier2014).

<a id="layout-check"></a>

### Check the exported file

Open the final exported file at 100% physical print size—ideally dropped right into your compiled manuscript PDF. Zoom in briefly to hunt for clipped labels, vanished strokes, or compression artifacts, then zoom back out to real reading distance. Handing the finished figure to a colleague and asking them to name the main comparison without any verbal hints is still the quickest way to catch a confusing label or panel grouping before submission [[9]](#ref-layout-rougier2014).

<a id="layout-checklist"></a>**Before submission**

- Related panels sit together, with a clear reading order and enough room for labels.

- Comparable plots have aligned axes and consistent scales; any differences are explicit.

- Panel letters, group names, keys and the caption agree.

- Text, symbols and lines remain readable at the final size; color and accessibility have been [checked](03-color-symbols-and-accessibility.md#color-check).

- The exported file has no clipped labels, substituted fonts or degraded images and meets the destination’s specifications.

<a id="layout-references"></a>

## References

Original teaching graphics; the reporter trace is invented.

1. <a id="ref-layout-wilke2019"></a>[Wilke, C. O. (2019). **Fundamentals of Data Visualization.** O’Reilly Media. Chapters 21–24 and 27.](https://clauswilke.com/dataviz/)

2. <a id="ref-layout-wongpencil2012"></a>[Wong, B., & Kjærgaard, R. S. (2012). **Pencil and paper.** *Nature Methods*, 9, 1037.](https://doi.org/10.1038/nmeth.2223)

3. <a id="ref-layout-wonglayout2011"></a>[Wong, B. (2011a). **Layout.** *Nature Methods*, 8, 783.](https://doi.org/10.1038/nmeth.1711)

4. <a id="ref-layout-wonggestalt2010"></a>[Wong, B. (2010). **Gestalt principles (Part 1).** *Nature Methods*, 7, 863.](https://doi.org/10.1038/nmeth1110-863)

5. <a id="ref-layout-wongspace2011"></a>[Wong, B. (2011b). **Negative space.** *Nature Methods*, 8, 5.](https://doi.org/10.1038/nmeth0111-5)

6. <a id="ref-layout-axes2013"></a>[Krzywinski, M. (2013a). **Axes, ticks and grids.** *Nature Methods*, 10, 183.](https://doi.org/10.1038/nmeth.2337)

7. <a id="ref-layout-labels2013"></a>[Krzywinski, M. (2013b). **Labels and callouts.** *Nature Methods*, 10, 275.](https://doi.org/10.1038/nmeth.2405)

8. <a id="ref-layout-wongtype2011"></a>[Wong, B. (2011c). **Typography.** *Nature Methods*, 8, 277.](https://doi.org/10.1038/nmeth0411-277)

9. <a id="ref-layout-rougier2014"></a>[Rougier, N. P., Droettboom, M., & Bourne, P. E. (2014). **Ten Simple Rules for Better Figures.** *PLOS Computational Biology*, 10, e1003833.](https://doi.org/10.1371/journal.pcbi.1003833)

10. <a id="ref-layout-froehlichsizing"></a>[Froehlich, J. (n.d.). **Research figures: practical formatting targets.** *Awesome Life Science Resources*, GitHub. Accessed December 1, 2026.](https://github.com/jjfroehlich/awesome-life-science-resources/blob/main/pages/figure-fonts-sizing.md)
