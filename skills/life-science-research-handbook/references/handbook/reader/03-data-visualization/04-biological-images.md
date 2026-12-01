<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="bioimage-chapter"></a>

# Biological images

Good image figures let readers see the biological feature you’re talking about for themselves—ideally sitting right beside the numbers that quantify it. Always build your display panels from working copies so the original images you analyzed stay completely untouched.

Before touching a contrast slider, get clear on what readers are supposed to compare: shape and location, signal intensity, or the output of an automated analysis pipeline. A brightness boost that brings out a faint filament can wipe out a real intensity difference, and a crisp segmentation outline shows where the software drew boundaries without proving those boundaries are right. Your display choices have to serve the specific claim you’re making, backed up by the raw pixels, acquisition metadata, and quantitative analysis needed to verify it [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-select"></a>

## Select and frame images

Your example fields should come straight from the dataset you actually analyzed and genuinely reflect the result you’re reporting. When a phenotype varies widely from cell to cell, showing a small gallery that spans that spread is far more honest—and more convincing—than cherry-picking one textbook cell. Putting those panels right next to the quantitative plot lets readers connect the images to the distribution [[2]](#ref-bioimage-schmied2024).

Often you’re caught between two scales: a wide tissue overview shows how structures sit relative to one another, whereas a tight zoom reveals cell morphology or subcellular localization. Pairing an overview with an enlarged inset gives readers both. Before cramming six fields into one panel, though, check whether the key feature is still legible at the figure’s actual journal size [[1]](#ref-bioimage-jamborimages2021).

<a id="bioimage-crop"></a>

### Crop without losing context

Trimming empty black margins or irrelevant corners is fine, as long as you keep neighboring structures that matter for interpreting the field. Whenever you zoom in, mark the exact cropped box on the overview and place the enlarged view beside it—an inset tucked inside the overview only saves space if it doesn’t cover up useful data. Leave a clean, visible gap between separate fields too, so nobody mistakes stitched panels for one continuous micrograph [[1]](#ref-bioimage-jamborimages2021).

Always lock the aspect ratio when resizing an image. Rotating fields to line up anatomical axes can make comparisons much easier, provided you keep the orientation consistent and label it clearly. Just remember that arbitrary-angle rotation resamples pixels in most editors, so run all your measurements on the unrotated analysis images before making rotated display copies [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-scale"></a>

### Calibrate each view

Every micrograph needs a scale bar with its physical length and unit derived from the image’s spatial calibration—writing “40×” in the caption doesn’t tell readers how big anything is once a figure has been shrunk into a journal column. Put the bar where it contrasts sharply with the background without sitting on top of the feature of interest, or place it just outside the frame if the field is packed [[1]](#ref-bioimage-jamborimages2021).

<a id="bioimage-scale-example"></a>An enlarged crop needs its own scale indication. Keep each scale bar grouped with its image whenever you resize, or regenerate it from the final pixel calibration so the bar never drifts out of sync with the pixels [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-channels"></a>

## Show channels

For a single fluorescence channel, grayscale is almost always the best place to start. Human eyes pick up far more detail in luminance than in dark blue or deep red against a black background, where fine extensions quietly vanish [[3]](#ref-bioimage-plucinska2017a). Inverted grayscale (dark signal on a white background) can make delicate structures even easier to inspect on a bright page—just keep the convention consistent across every comparable panel [[1]](#ref-bioimage-jamborimages2021).

<a id="bioimage-visibility-example"></a>**The same structures under different color mappings**

![A published comparison repeats the same actin-labeled cells in nine color mappings. White on black and inverted grayscale retain fine structures; dark blue and red on black make them harder to see. The right half shows corresponding grayscale visibility previews.](../../assets/images/bioimage-visibility.png)

Actin in Dictyostelium discoideum expressing LifeAct-GFP, shown with several color mappings and corresponding grayscale previews. All views have the same spatial scale; the source’s scale bar is 40 µm.

Figure 6 reproduced unchanged from [Jambor and colleagues (2021)](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3001161), © the authors, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Look closely at the faint extensions around the cells, not just their bright centers.

<a id="bioimage-overlays"></a>

### Combine an overlay with separate channels

A merged image is great for showing where two labeled structures sit relative to each other, yet heavy overlap or mismatched brightness can easily bury one of the signals. Pairing the merge with separate grayscale panels lets readers inspect each channel cleanly on its own. Naturally, every split channel and its merge need the exact same field, crop, and orientation, with consistent labels naming the actual markers or targets rather than just dye colors [[4]](#ref-bioimage-plucinska2017b).

Pick display colors for legibility, not out of loyalty to the fluorophore’s emission wavelength. Cyan and magenta are strong defaults for a two-channel merge, though you should still test the finished composite under color-vision simulations [[1]](#ref-bioimage-jamborimages2021). Even a colorblind-safe palette can hide a dim channel inside a busy merge, which is another reason separate grayscale panels earn their space.

Once you assign a color to a target, keep that mapping fixed across conditions. Resist the temptation to compare how abundant two different targets are from how bright their colors look: staining efficiency, acquisition settings, and lookup tables all shape apparent brightness. Likewise, if you’re claiming two markers colocalize, back it up with an explicit overlap measurement—the color of a merged pixel can’t prove how much two signals actually overlap [[4]](#ref-bioimage-plucinska2017b); [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-range"></a>

## Intensity ranges and processing

When you set the displayed minimum and maximum, watch both the image and its intensity histogram. Stretching the range too wide leaves faint real structures nearly invisible, while squeezing it too tight clips dim pixels to black or bright pixels to white and erases real differences inside those regions. A linear mapping that keeps the relevant features intact is the right starting point [[2]](#ref-bioimage-schmied2024).

Whenever readers are meant to compare signal intensity across conditions, the corresponding channel needs the exact same display range and processing in every panel. Hitting “auto-contrast” on each image independently will happily make a faint background glow look just as bright as a strong signal [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-intensity-example"></a>**Shared and independent intensity ranges**

![A synthetic calibration pattern is shown as two intensity transforms. With a shared 0 to 1 arbitrary-unit range, the panels retain their different displayed brightness. With independent ranges, both panels show similar contrast, so structure is easier to inspect but brightness cannot be compared.](../../assets/images/bioimage-intensity-ranges.png)

Synthetic calibration pattern shown with a shared 0–1 a.u. display range (top) and independently stretched ranges (bottom). The pattern is not microscopy data.

Stretching each panel independently makes both patterns look equally bright even though their underlying intensities differ. That helps when you’re inspecting fine structure, at the cost of wiping out any brightness comparison.

Of course, if your question is purely about morphology and one condition is much dimmer than another, separately adjusted display ranges can reveal structural details a shared scale would bury. Just state those separate adjustments plainly in the caption, keep the intensity scale visible when numerical values matter, and lean on quantitative measurements for any intensity comparison [[2]](#ref-bioimage-schmied2024).

If two images were collected with different—or unknown—acquisition settings, displayed brightness can’t tell you anything about relative abundance. You can still compare morphology if structures are cleanly resolved and the display adjustments are disclosed, whereas an intensity claim demands matched acquisition and proper quantification. Forcing mismatched images onto the same color scale won’t make them comparable.

<a id="bioimage-processing"></a>

### Make transformations visible

Nonlinear tweaks like gamma adjustment alter the visual balance between dim and bright pixels. If you genuinely need one to bring out faint morphology, disclose it openly, show a linearly mapped view alongside it, and add a labeled intensity bar for any pseudocolor or nonlinear display [[2]](#ref-bioimage-schmied2024).

The same transparency applies to filtering, deconvolution, and deep-learning restoration, all of which can reshape fine structures. Call them out in the caption, log their exact parameters in Methods, and hang onto the unprocessed input images so readers can see what the restoration changed. Be explicit about which steps fed into your quantitative measurements and which were applied solely for display [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-quantification"></a>

## Connect images to measurements

Whenever a plot reports numbers extracted from microscopy, show an example input image so readers can judge the raw data behind the graph. If segmentation decides which objects get counted or measured, overlay the outlines or masks—paired with an unobstructed copy whenever dense contours would obscure the underlying pixels. Don’t hide the messy fields either; showing tricky cases like touching nuclei lets readers see whether segmentation errors could sway the counts [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-segmentation-example"></a>**Example: inspect the segmentation before counting**

![Four panels show the S-BIAD634 normal_39 fluorescence source image, the same image with supplied expert instance boundaries, a crop with label 31 outlined, and source-pixel areas for 66 supplied instances. The displayed annotation was not independently revalidated for this handbook.](../../assets/images/bioimage-segmentation.png)

A real fluorescence image, its supplied expert instance boundaries, a labeled boundary crop, and the source-pixel areas of the supplied instances.

In the enlarged crop, two touching nuclei receive separate labels in the supplied expert annotation. The red outline marks the exact nucleus plotted as the red dot in the area distribution (1,260 source pixels²). All 66 areas come directly from the original mask, using the supplied annotation without an independent accuracy audit [[6]](#ref-bioimage-sbiad634).

Adapted from the CC0 S-BIAD634 BioImage Archive dataset, An annotated fluorescence image dataset for training nuclear segmentation methods, by Taschner-Mandl and colleagues (2023); raw image and supplied expert annotation normal_39. [S-BIAD634](https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD634) is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

In the companion plot, keep the grouping of cells or fields within biological samples visible. Hundreds of cells from a single dish still only tell you about that one dish, not how consistently the phenotype holds across independent cultures. See [observations and uncertainty](02-showing-observations-and-uncertainty.md#uncertainty-chapter) for how to show that nesting and choose honest summaries [[5]](#ref-bioimage-lord2020).

<a id="bioimage-labels"></a>

### Labels and annotations

A handful of crisp arrows, outlines, or direct labels can guide the eye right to the feature you’re discussing. Tuck labels next to small structures rather than directly on top of them, and vary marker shape or line style when annotations mean different things—color alone gets lost fast over a busy multicolor micrograph. If heavy annotation starts burying the pixels, supply a clean duplicate alongside it [[1]](#ref-bioimage-jamborimages2021).

For time-lapse series, stamp elapsed time onto each frame and keep framing and scale locked across the sequence. On tissue sections or projections, label the anatomical orientation and specify the projection type so readers immediately know what slice or view of the specimen they’re looking at [[2]](#ref-bioimage-schmied2024).

**In the caption**, spell out the specimen and tissue, markers or stains, channel colors, physical scale, and any annotations, along with insets or projections. Flag any panels with independent intensity adjustments or appearance-altering processing. Move full acquisition and analysis recipes—software versions, parameters, and manual selection criteria—into Methods so someone else could reproduce the pipeline [[1]](#ref-bioimage-jamborimages2021); [[2]](#ref-bioimage-schmied2024).

<a id="bioimage-record"></a>

## Verify the image figure

Keep three layers cleanly separated in your project folder: original raw images with metadata, analysis inputs and outputs, and the assembled figure. Log which source file fed each panel along with its exact crop, channel mapping, and display adjustments. Whenever possible, deposit the underlying figure and quantification images in a public repository alongside the workflow and example files [[2]](#ref-bioimage-schmied2024).

Before you submit, open the exported figure at its real publication size. Make sure crop boxes still line up with their enlarged insets, scale bars stayed welded to their images, faint structures didn’t vanish in compression, and arrows or text aren’t covering the very evidence you want reviewers to see [[1]](#ref-bioimage-jamborimages2021).

<a id="bioimage-checklist"></a>**Final image check**

- The selected fields show the reported phenotype and its variation.

- Crops retain necessary context; enlarged regions and physical scales are clear.

- Each channel is identifiable, and the merge does not hide essential structures.

- Images used for intensity comparisons share display ranges; separate or nonlinear adjustments are disclosed.

- Readers can see the input image and the objects or regions used for image-derived measurements.

- The exported panels can be traced to preserved images and processing records.

<a id="bioimage-references"></a>

## References

1. <a id="ref-bioimage-jamborimages2021"></a>[Jambor, H., and colleagues (2021). **Creating clear and informative image-based figures for scientific publications.** *PLOS Biology*, 19(3), e3001161.](https://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.3001161)

2. <a id="ref-bioimage-schmied2024"></a>[Schmied, C., and colleagues (2024). **Community-developed checklists for publishing images and image analyses.** *Nature Methods*, 21(2), 170–181.](https://doi.org/10.1038/s41592-023-01987-9)

3. <a id="ref-bioimage-plucinska2017a"></a>[Plucinska, G. (2017a, March 1). **Microscopic images [1].** *Data in the spotlight*. Blog post.](https://www.gabrielaplucinska.com/blog/2017/8/15/microscopic-images-1)

4. <a id="ref-bioimage-plucinska2017b"></a>[Plucinska, G. (2017b, March 12). **Microscopic images [2].** *Data in the spotlight*. Blog post.](https://www.gabrielaplucinska.com/blog/2017/8/15/microscopic-images-2)

5. <a id="ref-bioimage-lord2020"></a>[Lord, S. J., Velle, K. B., Mullins, R. D., & Fritz-Laylin, L. K. (2020). **SuperPlots: Communicating reproducibility and variability in cell biology.** *Journal of Cell Biology*, 219(6), e202001064.](https://doi.org/10.1083/jcb.202001064)

6. <a id="ref-bioimage-sbiad634"></a>[Taschner-Mandl, S., and colleagues (2023, March 7). **An annotated fluorescence image dataset for training nuclear segmentation methods.** BioImage Archive, S-BIAD634. Dataset.](https://www.ebi.ac.uk/biostudies/BioImages/studies/S-BIAD634)
