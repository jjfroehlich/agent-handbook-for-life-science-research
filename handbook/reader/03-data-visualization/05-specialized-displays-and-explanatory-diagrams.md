<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="specialist-chapter"></a>

# Specialized displays and explanatory diagrams

Specialized plots and schematics pack a lot of biology into a small space, which means they fail fast if readers aren’t told how to decode them. In a heatmap, people need to know what the color actually measures and how the rows and columns were ordered. In a pathway diagram, they need clear labels on the molecules or steps and an unambiguous key for every arrow style.

<a id="specialist-data"></a>

## Data displays

<a id="specialist-heatmaps"></a>

### Heatmaps

Heatmaps earn their keep when you’re scanning for patterns across dozens of genes, samples, or conditions at once. Before you plot a single cell, decide whether color should show raw abundance, a ratio against a control, or a standardized score. When you row-standardize (z-score) each gene separately, the colors show which samples run high or low for *that* gene—they can’t tell a reader which gene is more abundant overall. Putting the exact quantity right on the color key prevents that misreading [[1]](#ref-specialist-heatmaps2012).

Row and column order often makes or breaks a heatmap. Time points belong in chronological order and doses in concentration order, never scrambled by clustering. For samples, grouping by known experimental conditions works best when those conditions are the story, whereas clustering makes sense when you want to see which samples naturally share similar profiles. Whatever order you pick, carry it over to every accompanying annotation strip and linked panel—a sample-group bar running beside a clustered heatmap immediately shows whether an eye-catching cluster tracks treatment, batch, or another recorded covariate [[2]](#ref-specialist-ligraphs).

One quirk of hierarchical clustering catches people off guard: dendrogram branches can spin freely around their joints without changing the tree at all, so two rows sitting next to each other on the page aren’t necessarily close relatives. Whenever those tree relationships matter, keep the dendrogram visible, and document the data transformation, distance metric, and clustering method in the caption or Methods [[1]](#ref-specialist-heatmaps2012).

<a id="specialist-heatmap-example"></a>**Ordering rows while preserving time**

![Two heatmaps contain identical values. Reordering genes A C E B D F groups early-peaking genes above late-peaking genes; time columns remain 0, 1, 2 and 4 hours.](../../assets/images/specialist-heatmaps.png)

The same six invented gene profiles in alphabetical order and grouped by the time of their maximum. Both heatmaps retain columns at 0, 1, 2 and 4 hours and an identical zero-to-three color scale.

Notice that equal column widths don’t reflect equal elapsed time here—there’s a two-hour jump between the last two columns. If readers need to compare rates of change, aligned line plots with proportional time axes work far better.

Always glance at the distribution of values before locking down color limits. A handful of extreme outliers can compress almost every other cell into the same flat shade. Transforming the values often opens up contrast across the bulk of the matrix, or you can cap the scale at a chosen limit so values beyond it share the endpoint color—just flag that saturation on the colorbar and keep the extreme values accessible. See the [color-scale guidance](03-color-symbols-and-accessibility.md#color-scales) for picking sequential versus diverging palettes. And if you’re only comparing a few gene profiles closely, aligned line plots beat squinting at subtle shade differences [[2]](#ref-specialist-ligraphs).

<a id="specialist-genome"></a>

### Genomic tracks and rearrangements

Aligned tracks are the natural choice when readers need to compare multiple signals across the same genomic locus. Give them their bearings with the genomic interval, coordinate scale, and reference assembly, with gene models lined up directly beneath the signal tracks. Any tracks being compared for signal height need compatible units and identical vertical limits—auto-scaling a track to its own peak reveals its shape, at the cost of making its height impossible to compare against its neighbors [[3]](#ref-specialist-genome2012); [[4]](#ref-specialist-browser2012).

<a id="specialist-tracks-example"></a>**Shared and separate track ranges**

![Two invented signal tracks across 100 to 110 kb. Shared axes run from 0 to 8. In the separate-range view A runs from 0 to 8 and B from 0 to 2, making identical shapes appear equally tall.](../../assets/images/specialist-tracks.png)

Track B has one quarter of A’s signal at every position. Shared ranges show that difference; separate ranges give the peaks the same apparent height. Both columns contain the same invented values and genomic positions.

Zooming out to an entire chromosome averages thousands of bases into each bin, which can completely flatten a sharp local peak. A tight locus view brings that detail back, paired with a chromosome ideogram if readers need to see where the locus sits, and explicit break marks wherever intervening sequence has been cut out. When you’re comparing many loci around a landmark like a transcription start site, align them on that feature in a consistent strand orientation so the horizontal axis measures distance from the landmark rather than raw genomic coordinates [[3]](#ref-specialist-genome2012).

Once you have dozens of samples, stacked tracks quickly turn unreadable. Packing them into a heatmap saves vertical space while still giving every sample its own row, though exact peak heights become harder to read from color alone. Averaging tracks or plotting an inferred chromatin state also cuts clutter, yet both hide sample-to-sample variation—so keep individual tracks available whenever that variation could change the interpretation. Overlaying a few profiles on one axis can work too, as long as filled curves and blended colors don’t bury one another [[4]](#ref-specialist-browser2012).

For structural variation, your layout depends on whether readers need to spot breakpoints or follow the rearranged sequence. Connecting arcs—linear or wrapped around a circle—make long-range joins easy to trace, though dense circles turn into hairballs fast. When inversions or new segment orders are the main story, oriented sequence blocks or a reference-versus-variant dot plot (where diagonal direction reveals segment orientation) communicate the rearrangement much more cleanly [[5]](#ref-specialist-variation2012).

<a id="specialist-networks"></a>

### Networks

A node-link diagram works well when readers need to trace a path across steps or spot a node’s immediate neighbors. Spell out what an edge actually means—physical binding, coexpression, transcriptional regulation, and sequence adjacency are very different claims—and only put arrowheads on edges when direction is truly in the data. Try a couple of layout algorithms and pick one that keeps key paths and clusters legible, remembering that unless coordinates carry a biological meaning, two nodes sitting close together on the page is just a layout artifact [[6]](#ref-specialist-networks2012).

Once a network gets dense, hairball node-link plots hide more than they show, and an adjacency matrix becomes a much cleaner alternative. Listing the same nodes along both rows and columns lets each marked cell record a connection without a single crossing edge, and reordering related nodes together makes tightly connected modules pop right out. If readers need to trace multi-step chains, though, a node-link view is still easier to read. Whenever you display only a filtered subnetwork, explain the selection rule [[6]](#ref-specialist-networks2012).

For directed networks, an adjacency matrix needs explicit axis labels showing which side is the source and which is the target, since A→B isn’t the same as B→A. Clarify what an empty cell means too—an observed non-interaction, an untested pair, or simply no recorded link—and keep missing or untested entries visually distinct whenever your dataset tracks them. A compact matrix only helps if readers can recover the exact relationship behind every cell.

<a id="specialist-network-example"></a>**Two views of the same connections**

![Nodes A B C form one triangle and D E F another, connected by C D. The symmetric matrix shows exactly these seven undirected edges, with the two C D cells highlighted.](../../assets/images/specialist-network.png)

An undirected six-node network beside its adjacency matrix. The C–D bridge is blue in both views; other recorded edges are dark gray.

In the node-link view, your eye naturally traces the path from A through C and D to F; in the matrix, scanning across row C immediately lists all of C’s direct neighbors. Light cells mean no connection is recorded in this invented dataset.

When you overlay expression or activity measurements onto a network across conditions, freeze the node coordinates across every panel and let color carry the measured quantity. Side-by-side small multiples beat animations here because readers can compare states directly instead of trying to hold earlier frames in memory [[7]](#ref-specialist-integrating2012).

<a id="specialist-sets"></a>

### Set intersections

For two or three sets, a cleanly labeled Venn or Euler diagram gets the point across. Once you have four or more sets—or whenever readers need to compare intersection sizes accurately—switch to an UpSet plot. Its vertical bars put every intersection count on a common baseline, while the dot matrix underneath spells out exactly which combination of sets each bar represents. Adding set-size bars on the side supplies useful context, and sorting intersections either by size or by the combinations central to your question makes the takeaway easy to scan [[8]](#ref-specialist-lexgehlenborg2014).

Be crystal clear about exclusive versus inclusive counts. “A and B only” leaves out anything also in C, whereas “A and B” includes the three-way overlap. In an exclusive UpSet plot, filled dots mark the included sets and muted dots mark the excluded ones. A pairwise-overlap heatmap can summarize two-way counts quickly, yet it can’t tell readers which items sit inside a three-way intersection. Always state your counting rule and note any empty or small intersections you filtered out [[8]](#ref-specialist-lexgehlenborg2014).

<a id="specialist-intersections-example"></a>**Reading an exclusive intersection**

![An UpSet display of invented sets A, B and C, with totals 7, 6 and 4. Exclusive counts are A only 3; AB only 2; ABC 2; C only 1; B only 1; BC only 1; AC only 0. Active dots indicate included sets, pale dots excluded sets.](../../assets/images/specialist-intersections.png)

Each upper bar counts the combination marked directly below it. The blue bar counts two members in A and B but not C; the next bar counts two members in all three sets. Thus the inclusive overlap of A and B is four. Side bars show each set’s total membership.

<a id="specialist-multivariate"></a>

### Multivariable displays

In a multifactor experiment, let row and column layout carry your primary comparisons before piling on color, size, and shape. A small-multiple grid can put cell types in rows and treatments in columns, repeating a miniature signaling diagram inside each cell with measured values mapped onto the pathway nodes. That pays off when the pathway topology actually explains the responses—when readers just need to compare magnitudes, a conventional plot is simpler and sharper [[9]](#ref-specialist-multidimensional2013).

For exploring pairwise correlations across several numerical variables, a scatterplot matrix gives a quick overview. When you care more about tracking individual samples across multiple variables, parallel coordinates turn each sample into a continuous line crossing a row of vertical axes. Because axis order and scaling strongly shape what patterns appear, keep comparable measurements on matched scales and label any separately scaled axes. Once too many lines overlap—or many observations share identical categorical values—individual profiles get lost in the tangle [[10]](#ref-specialist-plane2012).

<a id="specialist-temporal"></a>

### Cycles and trajectories

Comparing repeated cycles is easiest when corresponding time windows sit aligned on the same horizontal axis, letting readers check onset, peak timing, and duration at a glance. Keep real elapsed-time units whenever cycle duration matters—stretching cycles onto a shared 0–100% phase axis highlights wave shape while erasing differences in period length. Straight aligned panels also beat circular radial plots for reading off precise differences. When both axes already encode other variables, connecting consecutive time points with ordered markers or arrows traces the system’s trajectory, and pulling out key time points into separate panels helps readers compare snapshots directly [[11]](#ref-specialist-streit2015).

When trajectories span wildly different amplitudes, splitting them into small multiples keeps subtle curves from getting crushed. Stick to shared scales for magnitude comparisons; if individual scales are unavoidable, make the axis limits unmistakable and consider keeping a small common-scale overview right beside the expanded panels [[12]](#ref-specialist-mcinerny2015).

<a id="specialist-explanations"></a>

## Explanatory diagrams

<a id="specialist-design"></a>

### Show the experimental design

A good experimental schematic walks readers smoothly from starting material through the key interventions to the final readout. Keep each biological object visually recognizable from step to step, and label the action that transforms it. Whenever a sample splits into control and treated arms, align matching steps vertically or horizontally so the exact point of divergence jumps out. Put collection points on a proportional timeline when spacing matters; otherwise a clean sequence of labeled steps is plenty [[13]](#ref-specialist-wong2011).

Draw anatomical or cellular context—like a membrane or compartment boundary—whenever it helps explain where a reaction happens. If there’s any chance a reader won’t recognize an icon, pair it with a plain text label. A miniature schematic heatmap can stand in for a downstream analysis step, as long as you explicitly mark it as a schematic so nobody mistakes it for real data [[14]](#ref-specialist-natureconcept).

<a id="specialist-schematic-example"></a>**Experimental sequence and biological explanation**

![The design splits one culture into vehicle and inhibitor branches with matched ligand-pulse and nuclear-reporter steps. In the separate proposed mechanism, the inhibitor has a blunt-ended connection to kinase; the kinase-to-nuclear-response arrow is dashed and labelled proposed.](../../assets/images/specialist-schematic.png)

A hypothetical split-culture experiment and a separate signaling diagram. Experimental arrows connect culture, intervention, ligand pulse and reporter measurement. Mechanism arrows connect ligand, receptor, kinase and a proposed nuclear response.

Notice the separation of visual jobs: the experimental arrows trace a sequence of bench steps, whereas the mechanism arrows depict biological effects, with a dashed line flagging the untested step.

<a id="specialist-mechanism"></a>

### Mechanisms and pathways

Every line style in a pathway diagram needs a clear definition in the figure or legend—for instance, a plain line for association, a pointed arrow for activation or flow, and a blunt bar for inhibition. When you run a leader line from a text label to a structure, leave off the arrowhead and keep its stroke visually distinct from biological edges so readers don’t misread a callout as another biochemical reaction [[15]](#ref-specialist-arrows2011).

Lay out the main pathway in one steady reading direction (usually left to right or top to bottom), routing side branches and feedback loops cleanly around it. Snapping nodes onto a light grid and attaching arrows at consistent anchor points cuts down on distracting crossings. Grouping components by compartment or function helps orient the eye, and keeping node shapes uniform looks far cleaner than stretching every box to match the length of its text [[16]](#ref-specialist-pathways2016).

Keep real spatial geometry whenever it’s part of the biology—crossing a plasma membrane, spanning cortical layers, or pinpointing a synaptic contact. When physical position isn’t part of the claim, feel free to move nodes around for cleaner wiring, and resist sketching precise anatomical tracts when your data only establish connectivity. Mark hypothesized or indirect links unmistakably with a defined dashed line or a short label [[17]](#ref-specialist-circuits2016).

Before polishing a diagram, pause and ask what the picture quietly claims beyond its labels. Quick pencil sketches are great for catching unintended implications early [[19]](#ref-specialist-wongpencil2012). Tucking a protein inside a nucleus asserts nuclear localization, not just intracellular presence; drawing one molecule three times larger than its partner hints at higher abundance or importance even if you only enlarged it to fit a long name. If those details aren’t known, choose a more neutral layout or note that size and placement are schematic. By the same token, drawing a solid arrow from a binding assay straight to gene expression claims a causal step that binding alone doesn’t prove.

<a id="specialist-abstract"></a>

### Overviews and graphical abstracts

Match the overall composition to the story: a linear sequence for a process, parallel panels for a comparison, a focused scene for a spatial mechanism, and a circular layout only for genuine biological cycles. Sketching two or three rough thumbnails first makes it easy to pick the clearest structure before you open vector software [[18]](#ref-specialist-jamborabstracts2024).

If a graphical abstract summarizes a biological discovery, lead with the finding rather than a flowchart of your lab protocol. For a methods paper, highlight the distinctive trick and what new capability it unlocks. Only drop a real data plot into an abstract if readers can still decode it at thumbnail size—a workflow overview can use a clean icon for an assay step, whereas a quantitative plot still needs legible axes and group labels [[13]](#ref-specialist-wong2011); [[18]](#ref-specialist-jamborabstracts2024).

Keep the spotlight on the main action and strip back background detail. Consistent line weights, detail levels, and color meanings make a diagram feel coherent. Label unfamiliar structures directly, swap decorative clip art for crisp text, and cut repetitive intermediate steps that don’t move the story forward. If you pull graphics from an icon library, double-check the license and attribution terms before submitting [[14]](#ref-specialist-natureconcept).

Finally, test a rough draft on a colleague before spending hours refining gradients. Ask them what catches their eye first, where they start reading, and what each arrow means. Then check the finished graphic at its true display size: a diagram that looks spacious across a full manuscript page often needs half as many elements to survive as a small online thumbnail [[18]](#ref-specialist-jamborabstracts2024).

<a id="specialist-check"></a>**Final display check**

- Can readers make the intended comparison or follow the main path?

- Are values, ordering, scale changes and omitted data identifiable?

- Do positions, connections and symbols mean what the figure suggests?

- Are proposed relationships distinguishable from established ones?

- Are the essential labels readable at the intended size?

Original illustrations with invented data.

<a id="specialist-references"></a>

## References

1. <a id="ref-specialist-heatmaps2012"></a>[Gehlenborg, N., & Wong, B. (2012a). **Heat maps.** *Nature Methods*, 9, 213.](https://doi.org/10.1038/nmeth.1902)

2. <a id="ref-specialist-ligraphs"></a>[Li, C. (n.d.). **Friends Don’t Let Friends Make Bad Graphs.** GitHub. Accessed September 18, 2026.](https://github.com/cxli233/FriendsDontLetFriends)

3. <a id="ref-specialist-genome2012"></a>[Nielsen, C., & Wong, B. (2012a). **Representing the genome.** *Nature Methods*, 9, 423.](https://doi.org/10.1038/nmeth.1992)

4. <a id="ref-specialist-browser2012"></a>[Nielsen, C., & Wong, B. (2012b). **Managing deep data in genome browsers.** *Nature Methods*, 9, 521.](https://doi.org/10.1038/nmeth.2049)

5. <a id="ref-specialist-variation2012"></a>[Nielsen, C., & Wong, B. (2012c). **Representing genomic structural variation.** *Nature Methods*, 9, 631.](https://doi.org/10.1038/nmeth.2018)

6. <a id="ref-specialist-networks2012"></a>[Gehlenborg, N., & Wong, B. (2012c). **Networks.** *Nature Methods*, 9, 115.](https://doi.org/10.1038/nmeth.1862)

7. <a id="ref-specialist-integrating2012"></a>[Gehlenborg, N., & Wong, B. (2012b). **Integrating data.** *Nature Methods*, 9, 315.](https://doi.org/10.1038/nmeth.1944)

8. <a id="ref-specialist-lexgehlenborg2014"></a>[Lex, A., & Gehlenborg, N. (2014). **Sets and intersections.** *Nature Methods*, 11, 779.](https://doi.org/10.1038/nmeth.3033)

9. <a id="ref-specialist-multidimensional2013"></a>[Krzywinski, M., & Savig, E. (2013). **Multidimensional data.** *Nature Methods*, 10, 595.](https://doi.org/10.1038/nmeth.2531)

10. <a id="ref-specialist-plane2012"></a>[Gehlenborg, N., & Wong, B. (2012d). **Power of the plane.** *Nature Methods*, 9, 935.](https://doi.org/10.1038/nmeth.2186)

11. <a id="ref-specialist-streit2015"></a>[Streit, M., & Gehlenborg, N. (2015). **Temporal data.** *Nature Methods*, 12, 97.](https://doi.org/10.1038/nmeth.3262)

12. <a id="ref-specialist-mcinerny2015"></a>[McInerny, G., & Krzywinski, M. (2015). **Unentangling complex plots.** *Nature Methods*, 12, 591.](https://doi.org/10.1038/nmeth.3451)

13. <a id="ref-specialist-wong2011"></a>[Wong, B. (2011b). **Points of view: The overview figure.** *Nature Methods*, 8, 365.](https://www.nature.com/articles/nmeth0511-365)

14. <a id="ref-specialist-natureconcept"></a>[Nature (n.d.). **Scientific illustration for commissioned content: Our guiding principles for conceptual figures.** Nature. Accessed September 18, 2026.](https://www.nature.com/documents/Nature_scientific_illustration_author_guide.pdf)

15. <a id="ref-specialist-arrows2011"></a>[Wong, B. (2011a). **Arrows.** *Nature Methods*, 8, 701.](https://doi.org/10.1038/nmeth.1676)

16. <a id="ref-specialist-pathways2016"></a>[Hunnicutt, B. J., & Krzywinski, M. (2016b). **Pathways.** *Nature Methods*, 13, 5.](https://doi.org/10.1038/nmeth.3699)

17. <a id="ref-specialist-circuits2016"></a>[Hunnicutt, B. J., & Krzywinski, M. (2016a). **Neural circuit diagrams.** *Nature Methods*, 13, 189.](https://doi.org/10.1038/nmeth.3777)

18. <a id="ref-specialist-jamborabstracts2024"></a>[Jambor, H. K., & Bornhäuser, M. (2024). **Ten simple rules for designing graphical abstracts.** *PLOS Computational Biology*, 20, e1011789.](https://doi.org/10.1371/journal.pcbi.1011789)

19. <a id="ref-specialist-wongpencil2012"></a>[Wong, B., & Kjærgaard, R. S. (2012). **Pencil and paper.** *Nature Methods*, 9, 1037.](https://doi.org/10.1038/nmeth.2223)
