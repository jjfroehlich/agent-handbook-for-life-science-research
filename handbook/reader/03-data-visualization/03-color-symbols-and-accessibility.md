<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="color-chapter"></a>

# Color, symbols and accessibility

Color is great at three things: telling groups apart, tracking how a quantity changes, or pulling the reader’s eye to one key result. Before you reach for a palette, though, ask whether you even need color—labels, position, and separate panels often do the job more cleanly on their own [[3]](#ref-color-wongavoid2011). When color genuinely earns its place, pick its role and visual strength on purpose [[1]](#ref-color-wilke2019).

<a id="color-purpose"></a>

## Decide what color should show

A single dark color is usually all you need for a one-series plot, and several groups can happily share one neutral tone when labeled positions already keep them apart. Distinct treatment colors earn their keep when they help readers track the same condition within or across panels—and once you assign a color to a treatment, stick with it throughout the figure [[8]](#ref-color-muth2018). Giving every bar or dot a different rainbow hue when its axis label already names it just adds visual noise [[9]](#ref-color-rougier2014).

When one group is the focus of the story, give it a crisp accent color with a clear label and let the other observations sit quietly in a muted tone. On the flip side, if readers are supposed to weigh all groups equally, no single hue should scream louder or brighter than the rest, or it’ll hijack attention for reasons that have nothing to do with the data [[2]](#ref-color-wongcolor2010).

Color shines when you’re scanning a big matrix for patterns, yet human eyes are notoriously poor at reading fine numerical differences off a color bar. Even the exact same colored square looks lighter or darker depending on the shades next to it. Whenever readers need to compare a handful of values accurately, put them on a shared axis or print the numbers directly instead of asking people to squint back and forth at a legend [[3]](#ref-color-wongavoid2011); [[5]](#ref-color-gehlenborgcolor2012).

<a id="color-scales"></a>

## Match the scale to the data

<a id="color-scale-types"></a>

### Groups, magnitudes and deviations

When color labels unordered groups like cell types or treatments, you want a **categorical palette** whose hues look clearly distinct without hinting at a ranking. A light-to-dark ramp does the opposite—it implies order, so save it for numerical quantities like dose. Well-tested palettes such as Okabe–Ito are solid starting points, not mandatory uniforms [[4]](#ref-color-wongblind2011). A quieter, less saturated palette often works better for large shaded areas or calm figures, as long as the key distinctions and contrast hold up in the actual plot—accessibility doesn’t require neon colors [[1]](#ref-color-wilke2019).

For quantities running from low to high, a **sequential scale** works best when lightness marches steadily in one direction so the order stays obvious. A perceptually uniform scale goes a step further, aiming to make equal numerical steps look like equal visual steps (monotonic lightness alone doesn’t guarantee that). Either a single-hue gradient or a multihue map like cividis or viridis does this well [[7]](#ref-color-crameri2024). Just pay attention to which end should pop against your background: dark shades stand out on a white page, whereas pale shades jump out on a dark slide.

When your data split above and below a meaningful reference—like no change or a target value—switch to a **diverging scale** with a neutral midpoint and two contrasting hues on either side. No change is zero for a log fold change, and one for a ratio. Set that midpoint explicitly rather than letting software center on the middle of your observed range, which is often something else entirely [[5]](#ref-color-gehlenborgcolor2012).

Don’t let the plus or minus signs in your spreadsheet dictate the palette. Ratios of 0.5 and 2 are both positive numbers, yet they sit on opposite sides of no change. Those exact same numbers, if they represent absolute concentrations, simply run from low to high. For ratios, you also need to decide whether equal additive steps or equal fold changes should carry the same visual weight: on a log₂ ratio scale, 0.5 and 2 become −1 and +1, so label that transformation clearly for the reader [[1]](#ref-color-wilke2019).

<a id="color-reference-example"></a>**The quantity determines the reference**

![Two stacked two-by-three heatmaps contain values 0.5, 1, 2, 0.75, 1.5 and 4. A uses a subdued diverging scale with log2 spacing and neutral ratio one. B uses cividis from zero to four micromolar. Both have labeled colorbars and identical printed cell values.](../../assets/images/color-reference-meaning.png)

Identical invented numbers represent ratios in A and concentrations in B. The ratio scale centers on one and gives twofold increases and decreases equal color strength. The concentration scale runs from low to high without implying a target concentration. Cell labels retain the original values.

<a id="color-scale-guide"></a>**Three common color encodings**

![Three labeled rows: Control, Treatment and Recovery have distinct blue, vermilion and green swatches; a sequential scale runs from dark low to light high; a diverging scale runs from blue negative through pale zero to red positive.](../../assets/images/color-scales.png)

Categories use separate colors; magnitudes follow an ordered gradient; deviations use two directions from a reference. Shown here: three Okabe–Ito colors, cividis and RdBu.

Skip rainbow colormaps for ordinary quantitative data. Because their hue and brightness jump unevenly, they conjure up fake boundaries inside smooth gradients while washing out real differences elsewhere. Grabbing a vetted scientific colormap is both faster and safer than trying to eyeball your own [[2]](#ref-color-wongcolor2010).

Two niche scales are worth keeping in your back pocket. A **cyclic scale** wraps seamlessly so its ends match, which is ideal for angles near 0° and 360° or phases right across a cycle boundary. A **discrete ordered scale** bins values into labeled bands—handy when the thresholds themselves matter, whereas a continuous gradient is better when variation inside each band counts. Whenever you bin a scale, show the band boundaries right on the key [[7]](#ref-color-crameri2024).

<a id="color-limits"></a>

### Set the reference and limits

Any panels that readers are meant to compare side by side need identical color limits—otherwise a shade that means a modest blip in Panel A could mean a huge response in Panel B [[5]](#ref-color-gehlenborgcolor2012). For a standalone panel, you can span the full possible range or zoom into a tighter local window to bring out subtle differences, as long as the colorbar states the chosen limits clearly.

<a id="color-range-example"></a>**Full possible range or local range?**

The same invented percentages appear twice. On the full 0–100% scale, the 42–58% values barely separate visually. On the stated 40–60% local scale, those differences jump out—though because the tight window spends its strongest colors on values hovering near 50%, readers rely on the colorbar to judge how big the shift really is. If you ever need to compare these values against other panels, stick to shared limits.

![Two stacked heatmaps show the same twelve reporter-positive percentages from 42 to 58. The upper panel has a 0 to 100 percent cividis colorbar and subtle color differences. The lower has a 40 to 60 percent colorbar and larger visible differences. Every cell contains the same numerical label in both panels.](../../assets/images/color-range-limits.png)

Two identical heatmaps of reporter-positive percentages. The upper colorbar spans zero to one hundred percent and the lower spans forty to sixty percent; all cells retain their printed values.

With a diverging scale, equal distances from the reference should look equally strong. If your data run from −1 to +3 and you let software stretch both ends to full saturation, a small drop of −1 looks just as dramatic as a +3 jump. Setting a symmetric −3 to +3 range fixes that distortion, even if part of the negative end sits unused [[7]](#ref-color-crameri2024).

<a id="color-midpoint-example"></a>**Center the scale on the biological reference**

These invented log₂ fold changes range from −1 to +3, where zero means no change. Both panels show the exact same values.

![Two heatmaps show identical labeled values for three genes and four conditions. The upper colorbar runs from minus one to plus three, so plus one is pale and zero appears blue. The lower colorbar runs from minus three to plus three, so zero is pale, negative values are blue and positive values are red.](../../assets/images/color-midpoint.png)

Automatic minimum-to-maximum scaling puts the pale color at +1. Centering the scale on zero correctly distinguishes decreases from increases and gives equal-sized changes comparable emphasis.

Always label what the colorbar actually measures, including units and transformations such as “log₂ fold change” or “row-standardized expression.” If extreme values past a cutoff all get clamped to the endpoint color, flag that clipping on the key. Missing values deserve their own clearly labeled appearance too, so nobody mistakes an empty cell for zero or the lowest reading [[5]](#ref-color-gehlenborgcolor2012).

<a id="color-symbols"></a>

## Keep series identifiable without unnecessary variation

For a few straightforward trajectories, solid lines—with circles where it helps to mark the actual measurement points—are a clean default. Putting direct labels near the ends of the lines saves readers from bouncing back and forth to a legend. Once direct labels and clean paths make every series easy to follow, piling on a different dash pattern and symbol shape for each curve just clutters the plot. On dense, smooth curves, markers often add ink without adding information. Treat these as starting points and judge them in the real figure [[6]](#ref-color-symbols2013).

Bring in extra encodings only when they have a real job: dashed lines can separate a model prediction from observed data, and distinct shapes can encode a second factor or help overlapping series stay legible in black and white. Explain every encoding in the labels or key. When several curves cross repeatedly, endpoint labels alone can leave readers guessing—try splitting the data into separate panels before inventing a tangle of dash-dot-triangle combinations. And in your caption, refer to groups by name rather than just saying “the red line” [[6]](#ref-color-symbols2013); [[7]](#ref-color-crameri2024).

Pick symbol shapes that still look distinct when shrunk to journal size—circles and squares hold up much better than a lineup of pentagons, hexagons, and diamonds. You may also need to tweak marker sizes slightly by eye, since identical nominal sizes don’t always carry the same visual weight. Open circles let overlapping edges peek through, whereas heavy filled symbols quickly blur into a solid blob. When overlap gets truly severe, swapping shapes won’t rescue the plot: break groups into separate panels or switch to a distribution view [[6]](#ref-color-symbols2013).

Sometimes color and shape carry the same treatment redundantly to make reading easier; other times they encode two different variables, such as treatment and genotype, so each combination is its own group. Splitting genotypes into separate panels often untangles those combinations while keeping treatment colors consistent across the figure. In the faceted layout below, panel titles take over the job of genotype-specific markers and dashes [[1]](#ref-color-wilke2019).

<a id="color-facets-example"></a>**Separate panels for each genotype**

Putting WT and KO in separate panels makes the treatment response much easier to trace within each genotype. The combined plot lets you compare genotypes directly, at the cost of making readers decode colors and symbols at the same time. Both arrangements show the same invented values.

![At top, one line graph contains four reporter-signal trajectories. Blue and vermilion identify control and stimulated treatment; circle solid and square dashed styles identify WT and KO. Below, separate WT and KO panels show the same values with blue control and vermilion stimulated trajectories.](../../assets/images/color-facets.png)

A line plot with four series uses color for treatment and marker and line style for genotype. Below it, two panels labelled WT and KO show the same treatment trajectories with consistent blue and vermilion colors.

<a id="color-identification-example"></a>**Keep series identifiable without hue**

![Two stacked plots show the same Pulse and Sustained reporter signals from zero to six hours. Both use circles and solid lines with dark endpoint labels. The upper plot uses subdued blue and brown, and the lower preserves their different luminances in grayscale.](../../assets/images/color-identification.png)

The same invented reporter trajectories in subdued color and grayscale. Both use solid lines and circles; direct labels and distinct gray levels identify the two simple paths.

<a id="color-contrast"></a>

## Make marks readable on their background

A palette that looks crisp in big legend swatches can vanish completely on thin lines or tiny scatter points. Always check the plot at its real print size—if pale marks fade out, darken them, thicken the strokes, or switch to a bolder shape. Large shaded areas usually need the opposite treatment: dialing back saturation keeps them from shouting over nearby labels and grid lines [[2]](#ref-color-wongcolor2010).

Context matters just as much as the color itself. Yellow pops against a dark background yet nearly disappears on white paper, and semi-transparent points shift hue wherever they stack on top of each other—so inspect dense overlaps as well as isolated dots. Essential text labels should stay dark and legible; they don’t have to match the exact color of the series they name [[8]](#ref-color-muth2018).

For choosing fluorescence channel colors and building readable merges, see [Biological images](04-biological-images.md#bioimage-chapter) [[4]](#ref-color-wongblind2011).

<a id="color-check"></a>

## Check accessibility and consistency

Before you call a figure finished, run the exported image—not just the palette swatches—through simulations of common red–green and blue–yellow color-vision deficiencies [[4]](#ref-color-wongblind2011). Ask three quick questions: can you still tell the groups apart, does any quantitative gradient keep a clear low-to-high direction, and do thin marks and labels stay easy to spot? If a key distinction collapses, adjust the palette or back it up with direct labels, shapes, or separate panels.

A quick grayscale view catches a different set of problems, exposing weak contrast and any spot where hue is doing all the work alone. Notice that a symmetric diverging scale often maps positive and negative values to similar shades of gray, preserving distance from zero while losing the sign. Whenever direction has to survive black-and-white printing, add signed numbers, explicit labels, or separate views [[7]](#ref-color-crameri2024).

It helps to run both checks separately rather than treating one as a shortcut for the other. A figure can look fine in grayscale yet lose a distinction under a specific color-vision deficiency, or separate hues nicely while leaving thin lines too faint against the page. Simulations are great at catching blind spots, even though they can’t guarantee universal legibility on their own—you still have to judge the real comparisons in the finished layout, labels and all [[8]](#ref-color-muth2018).

Finally, step back and look at the figure alongside the rest of your manuscript. Recurring groups should keep the same colors and symbols from Figure 1 to the supplement, comparable panels should share scales and references, and keys, direct labels, and captions should agree on every detail—including missing values and highlighted points [[8]](#ref-color-muth2018).

<a id="color-checklist"></a>**Before finalizing the colors and symbols**

- Does each encoding identify a group, show a quantity or mark a deliberate highlight?

- Would fewer hues, shapes or dash patterns make the figure easier to follow without losing a needed distinction?

- Do the palette type, reference and limits match the quantity being shown?

- Can readers distinguish the important groups without relying on hue alone?

- Are marks and labels readable at final size, including in grayscale and color-vision simulations?

- Do recurring colors and symbols mean the same thing across panels?

The teaching graphics use invented values or schematic encodings.

<a id="color-references"></a>

## References

1. <a id="ref-color-wilke2019"></a>[Wilke, C. O. (2019). **Fundamentals of Data Visualization.** O’Reilly Media.](https://clauswilke.com/dataviz/)

2. <a id="ref-color-wongcolor2010"></a>[Wong, B. (2010). **Color coding.** *Nature Methods*, 7, 573.](https://doi.org/10.1038/nmeth0810-573)

3. <a id="ref-color-wongavoid2011"></a>[Wong, B. (2011a). **Avoiding color.** *Nature Methods*, 8, 525.](https://doi.org/10.1038/nmeth.1642)

4. <a id="ref-color-wongblind2011"></a>[Wong, B. (2011b). **Color blindness.** *Nature Methods*, 8, 441.](https://doi.org/10.1038/nmeth.1618)

5. <a id="ref-color-gehlenborgcolor2012"></a>[Gehlenborg, N., & Wong, B. (2012). **Mapping quantitative data to color.** *Nature Methods*, 9, 769.](https://doi.org/10.1038/nmeth.2134)

6. <a id="ref-color-symbols2013"></a>[Krzywinski, M., & Wong, B. (2013). **Plotting symbols.** *Nature Methods*, 10, 451.](https://doi.org/10.1038/nmeth.2490)

7. <a id="ref-color-crameri2024"></a>[Crameri, F., Shephard, G. E., & Heron, P. J. (2024). **Choosing Suitable Color Palettes for Accessible and Accurate Science Figures.** *Current Protocols*, 4, e1126.](https://doi.org/10.1002/cpz1.1126)

8. <a id="ref-color-muth2018"></a>[Muth, L. C. (2018, May 29). **What to consider when choosing colors for data visualization.** Datawrapper Blog. Accessed September 18, 2026.](https://www.datawrapper.de/blog/colors)

9. <a id="ref-color-rougier2014"></a>[Rougier, N. P., Droettboom, M., & Bourne, P. E. (2014). **Ten Simple Rules for Better Figures.** *PLOS Computational Biology*, 10(9), e1003833.](https://doi.org/10.1371/journal.pcbi.1003833)
