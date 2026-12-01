<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="slide-chapter"></a>

# Designing a presentation

It’s tempting to open slide software and start tweaking fonts and layouts right away, especially when a talk deadline is close. You’ll save yourself hours—and end up with a much clearer talk—if you first map out the sequence of questions and results so listeners always know what they need before the next experiment appears.

<a id="slide-sequence"></a>

## Plan the sequence

A good deck starts as an outline, not a set of slides. Jotting down one short sentence for each main point, with the supporting results grouped underneath, lets you arrange the talk so every experiment answers a question the room already understands—with just enough background and design detail to interpret it. Most research talks move from the biological puzzle through two or three linked questions to the answer and what it means, whereas a lab meeting on a proposed experiment might compare competing designs and end with a concrete decision for the group [[1]](#ref-slide-nsestructure); [[2]](#ref-slide-broadslides).

Before you spend time on layout, try sketching each slide on paper, a whiteboard, or an unformatted outline: a working title, the figure or diagram it needs, and a quick note on what you’ll say. Then read just the titles in order. Whenever one finding doesn’t naturally prompt the next question, you’ve spotted a gap or a sequencing problem that’s ten times easier to fix now than after the slides are built [[4]](#ref-slide-duarte2008).

The four-slide storyboard below uses the Brake study to show how an unfamiliar pathway can be introduced before asking listeners to interpret the decisive controls.

<a id="slide-sequence-example"></a>**Example: a connected four-slide storyboard**

**Slide 1: Brake restricts phage propagation although no effector gene is annotated**

**On screen:** A compact locus diagram labels the reverse transcriptase and RNA template; the missing conventional effector is marked as the puzzle.

**Spoken transition:** “If there is no ordinary effector gene, how does this system restrict phage propagation?”

**Slide 2: The RNA template is copied into DNA that encodes a protein**

**On screen:** Introduce the RNA template, then add the single-stranded DNA detected before infection, followed by the double-stranded DNA and protein detected during infection. Keep earlier elements visible and label when each product was observed.

**Spoken transition:** “This gives us a possible route to defence. Does defence depend on the enzyme that makes this DNA?”

**Slide 3: Brake reduces infectious phage yield, and reverse transcription is required**

**On screen:** Show the three-condition culture plot at readable size: empty vector, intact Brake and inactive reverse transcriptase, with matched days retained.

**Spoken transition:** “Reverse transcription is necessary. Next, we need to test the protein’s role while leaving DNA production intact.”

**Slide 4: The encoded protein is required for defence**

**On screen:** Show that disrupting translation leaves DNA production intact but loses defence, and that expressing the protein separately restores defence. Conclude that the protein is required for defence; its molecular target remains unknown.

**Spoken transition:** “So Brake uses an RNA template to make the gene for a defence protein. The genetic tests establish the protein’s role, but we still do not know its molecular target.”

The third slide can use the quantitative plot below. The fourth needs the translation-disruption and restoration results, since the three-condition culture plot alone cannot establish the protein’s role.

Early on, it also pays to separate what belongs in the main deck from what can wait in backup slides. Any control that distinguishes two competing explanations belongs right beside the result it supports, while an extended protocol can usually sit in reserve unless the method itself is what you’re there to discuss. At the end, come back to the opening question with your supported answer or current status and why it matters. Leaving a clear conclusion slide up during Q&A (with acknowledgments just before or right alongside it) gives people something useful to look at while they frame questions, though other endings work fine as long as credit and key limitations don’t get dropped [[1]](#ref-slide-nsestructure); [[3]](#ref-slide-naegle2021).

Be careful with the old “one slide per minute” rule of thumb. It falls apart as soon as one slide builds a schematic in three steps while another carries a dense quantitative comparison. Unfamiliar experiments simply take longer to explain than quick transitions, so the only reliable way to judge your length is by [rehearsing the explanation aloud](03-delivering-a-talk-and-answering-questions.md#delivery-rehearse) [[5]](#ref-slide-reynolds2012).

<a id="slide-message"></a>

## Give each slide a clear message

When a slide presents a result, a title that states the actual finding immediately tells the room what to look for. “Brake reduces the yield of infectious phage A” does far more work than “Phage restriction assay.” A question works well when you’re introducing a test or an open choice, and a brief topic label is fine for a technical view whose purpose is already obvious. Whatever you choose, make sure the headline never outruns the data beneath it—an association shouldn’t get upgraded into a causal claim just to sound punchier [[3]](#ref-slide-naegle2021); [[2]](#ref-slide-broadslides).

How much belongs on one slide depends on what the slide is doing. A findings slide can comfortably support one main claim with two paired plots, a microscopy image next to its quantification, or a small schematic alongside the data. An overview or progress slide might deliberately list several open questions together when seeing them side by side helps the discussion. If two independent points start crowding each other or shrinking the evidence, split them across slides. On the other hand, if listeners have to compare two plots directly, keep them on the same slide so they aren’t forced to rely on memory [[3]](#ref-slide-naegle2021).

Most people put far too much prose on their slides because they’re using the screen as a teleprompter. Your fuller spoken explanation belongs in presenter notes, leaving the slide with just the labels, identifiers, and brief callouts that help listeners read the visual. When you catch yourself writing a paragraph to describe an experimental workflow, a simple diagram is almost always faster to follow. Short text still earns its keep for a key definition, a central question, or a compact list of alternatives—just remember that people need a moment to read any text you put up, and decorative clip art rarely helps [[3]](#ref-slide-naegle2021); [[4]](#ref-slide-duarte2008).

<a id="slide-evidence"></a>

## Adapt figures for live viewing

Manuscript figures are built to be studied at arm’s length on a page, not decoded in thirty seconds from the back of a seminar room. Make a dedicated presentation version: pull out only the panels you’re actually going to discuss, enlarge the axis labels, and put short callouts right next to the features that matter. You still need the units, controls, individual observations, and uncertainty that make the claim interpretable. If all of that won’t fit legibly on one slide, spread the figure across two slides rather than shrinking the whole publication panel to fit [[2]](#ref-slide-broadslides); [[4]](#ref-slide-duarte2008).

If your audience hasn’t seen an assay or plot type before, spend a few seconds orienting them to the comparison and how to read it before jumping to the punchline. A small schematic or a sketch of what different outcomes would look like can do wonders—just keep predicted patterns visually distinct from actual measurements. For a plot everyone in the room already knows, a quick spoken walkthrough of the conditions and axes is plenty [[2]](#ref-slide-broadslides).

The example below continues the Brake study, inspired by Tang and colleagues (2024) [[6]](#ref-slide-tang2024). Here, the experiment compares the infectious yield of phage A from cultures carrying an empty vector, intact Brake, or Brake with an inactive reverse transcriptase.

<a id="slide-figure-example"></a>**Example: turning a manuscript result into a slide**

![Draft slide titled Phage restriction assay. A small graph shows six matched culture titres in each of three conditions; a paragraph on the right explains the design and the lower titres with intact Brake.](../../assets/images/slide-draft.png)

A draft slide with a method-based title, a small three-condition graph and a manuscript-style explanation beside it.

![Revised slide titled Brake reduces the yield of infectious phage A. A larger logarithmic plot retains all eighteen culture titres and lines joining each experimental day. Text reports a 79-fold reduction, 95 percent confidence interval 55 to 116 fold, versus empty vector.](../../assets/images/slide-revised.png)

The revised slide enlarges the same observations and states the finding in the title. The annotation reports a 79-fold reduction in infectious phage A yield versus empty vector (95% CI: 55–116 fold).

Both slides keep every observation, the day-by-day matching, and the inactive-enzyme control. The revised slide hands the visual space back to the data and swaps the dense paragraph for direct labels, so the speaker can explain the assay aloud while the room inspects the result. The control stays clearly visible even though the numerical estimate specifically compares intact Brake with the empty vector.

Original teaching figure; all plotted values are illustrative.

When you’re walking through one condition or region of a dense plot, subtle highlighting draws the eye without hiding the rest of the evidence. Across consecutive slides, keeping condition colors, axis limits, and plot positions locked in place lets viewers compare results effortlessly—and if a scale has to change, flag it explicitly so nobody misreads the jump [[4]](#ref-slide-duarte2008).

<a id="slide-readability"></a>

## Make the slide readable

Clean layout is mostly about removing friction. Consistent title placement, generous margins, and neatly aligned elements let listeners focus on the science instead of hunting for where to look next. Labels work best right beside the feature they describe, with whitespace separating unrelated groups, and the main figure should claim most of the canvas rather than getting squeezed between an oversized institutional banner and a three-line caption [[4]](#ref-slide-duarte2008).

The real readability test is the smallest essential label viewed at actual room distance. A plot that looks crisp on a laptop screen twelve inches from your face often turns into illegible fuzz on a dim lecture-hall projector or a compressed video call. When something looks tight, scale the figure and its labels up together—bumping the slide title up to 36 point won’t save an 8-point axis. If the slide still feels cramped, drop a secondary point or split the story across two slides [[3]](#ref-slide-naegle2021).

Strong contrast between text and background and consistent type sizes across titles, labels, and annotations go a long way in poor lighting. Pairing color with direct labels, distinct symbols, or line styles also protects your talk against washed-out projectors and differences in color vision. Text laid straight over a photograph or micrograph is notoriously hard to read, so tuck it onto a solid background whenever the image gets busy. For more on encoding groups without relying on color alone, see [Color, symbols and accessibility](../03-data-visualization/03-color-symbols-and-accessibility.md#color-chapter) [[3]](#ref-slide-naegle2021).

<a id="slide-builds"></a>

## Use builds and prepare the shared version

Stepping through a complex diagram in stages can keep listeners from feeling overwhelmed, as long as earlier pieces stay anchored in place while new ones appear and you narrate any change in state, identity, or time. In practice, three or four duplicate slides with added labels or arrows are often much easier to edit—and far safer to export to PDF—than a fragile chain of click animations. Just double-check every duplicate after last-minute edits so an outdated label or number doesn’t sneak back in. And when viewers need to compare two alternatives directly, show them side by side (a staged build can always finish on the full comparison) [[3]](#ref-slide-naegle2021); [[4]](#ref-slide-duarte2008).

Videos and animations earn their spot when motion, timing, or a transition in state is part of the biology you’re explaining. Decide ahead of time where you’ll pause and what you’ll point out, keep a still frame or short image sequence ready in case playback stalls on the venue machine, and test the exported deck alongside your editable file [[3]](#ref-slide-naegle2021).

Credit published figures, ideas, and collaborators’ contributions right on the slide where they appear. A compact author–year tag can point to full details in your notes or a closing reference slide, while preserving any required image credit—keeping in mind that attribution alone doesn’t grant permission to reuse copyrighted artwork. If you’re showing unpublished work, align with your collaborators beforehand on what can be projected and what can be circulated afterward [[3]](#ref-slide-naegle2021).

If people are going to read the deck on their own later, a minimalist visual slide can turn cryptic without your voiceover. Putting the spoken context into slide notes or a short companion handout fixes that—just verify that your exported file actually includes the notes and that any staged diagrams still make sense as static pages [[5]](#ref-slide-reynolds2012).

Right before you start rehearsing, scan the whole deck in slide-sorter view to check the visual pacing, then flip through it full screen to catch tiny labels or cramped figures while they’re still easy to fix.

<a id="slide-references"></a>

## References

1. <a id="ref-slide-nsestructure"></a>[NSE Communication Lab. (n.d.-a). **Structuring a Slide Presentation.** MIT Communication Lab. Contributors: Steve Jepeal and Charlie Hirst.](https://mitcommlab.mit.edu/nse/commkit/structuring-a-slide-presentation/)

2. <a id="ref-slide-broadslides"></a>[Broad Communication Lab. (n.d.). **Slideshow.** MIT Communication Lab. Contributors: Nav Ranu and Martin Stewart.](https://mitcommlab.mit.edu/broad/commkit/slideshow/)

3. <a id="ref-slide-naegle2021"></a>[Naegle, K. M. (2021). **Ten simple rules for effective presentation slides.** *PLOS Computational Biology*, 17(12), e1009554.](https://doi.org/10.1371/journal.pcbi.1009554)

4. <a id="ref-slide-duarte2008"></a>[Duarte, N. (2008). **slide:ology: The Art and Science of Creating Great Presentations.** O’Reilly Media.](https://www.oreilly.com/library/view/slide-ology/9780596522346/)

5. <a id="ref-slide-reynolds2012"></a>[Reynolds, G. (2012). **Presentation Zen: Simple Ideas on Presentation Design and Delivery.** Second edition. New Riders.](https://ptgmedia.pearsoncmg.com/images/9780321811981/samplepages/0321811984.pdf)

6. <a id="ref-slide-tang2024"></a>[Tang, S., and colleagues (2024). **De novo gene synthesis by an antiviral reverse transcriptase.** *Science*, 386(6717), eadq0876.](https://doi.org/10.1126/science.adq0876)
