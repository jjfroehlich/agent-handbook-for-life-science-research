<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="discussion-chapter"></a>

# Discussion and conclusions

If Results tell readers what happened in your experiments, the Discussion is where you step back and tell them what it actually means. You’ll want to open with the paper’s answer, show how it fits against earlier work, be upfront about where uncertainty remains, and close on what changes because of it.

The examples below continue the [Brake study](01-planning-the-paper.md#brake-case), where an RNA-derived gene encodes a protein that arrests bacterial growth and restricts phage propagation.

<a id="discussion-answer"></a>

## Opening and structure

<a id="discussion-opening"></a>

### Start with an answer the evidence supports

Don’t make readers wade through a second summary of your background before getting to the point. Answer the Introduction’s question right in the opening paragraph, bringing in only the few key findings needed to back it up and naming the conditions where it holds. Detailed control-by-control breakdowns can wait for the paragraphs that unpack them [[1]](#ref-discussion-mensh2017); [[2]](#ref-discussion-wilke2013).

When your data only solve part of the puzzle, just say clearly what’s settled and what’s still missing. Showing that a protein mediates phage defence without pinning down its molecular target is a completely solid functional finding—the unknown target simply marks where the mechanistic story stops for now [[5]](#ref-discussion-gewin2018); [[4]](#ref-discussion-huber2025).

<a id="discussion-order"></a>

### Give the argument a clear order

The five-step flow below is a dependable starting point, though you don’t have to quarantine every caveat in a single “Limitations” block—often a limitation lands much better right beside the interpretation or comparison it qualifies [[1]](#ref-discussion-mensh2017); [[6]](#ref-discussion-capra2022).

<a id="discussion-structure"></a>**A working structure for the Discussion**

1. **Answer:** State the central finding and the essential evidence behind it.

2. **Interpretation and comparison:** Explain the major findings alongside the most relevant previous work. Show what agrees, differs or becomes clearer.

3. **Limits and alternatives:** Evaluate the explanations the evidence can distinguish and the conditions under which the answer remains uncertain.

4. **Implications:** Explain what the findings change and which unresolved question is worth pursuing next.

5. **Closing contribution:** Leave the reader with a concise statement of what the study adds.

Mirroring the order of your Results works well when it tracks the same logic. Group experiments that jointly answer one question, and bring an unexpected finding near the front if it reshapes how the rest of the paper should be read. Subheadings help readers navigate a long Discussion, whereas a tight three- or four-paragraph Discussion usually flows better without them [[9]](#ref-discussion-mccombes2022); [[10]](#ref-discussion-labareediscussion).

When a journal uses a combined Results and Discussion format, you can interpret each finding as it arrives and pull the whole picture together at the end. When they’re separate, keep new measurements in Results and their protocols in Methods so the Discussion stays focused on meaning [[7]](#ref-discussion-scitable). A few journals allow a brief preliminary observation inside the Discussion, but it still needs enough methodological detail for readers to judge it—and anything your main conclusion depends on belongs in Results [[6]](#ref-discussion-capra2022).

<a id="discussion-literature"></a>

## Explain findings alongside previous work

<a id="discussion-comparison"></a>

### Comparing findings

Begin with the papers that motivated your question, then fold in studies needed to interpret your results plus any relevant work that came out while you were at the bench. While the Introduction only needed their headline conclusions, here a close comparison often requires going back to their actual Results and Methods—checking their organism, intervention, readout, and conditions before declaring agreement or conflict [[10]](#ref-discussion-labareediscussion); [[4]](#ref-discussion-huber2025).

Be specific about how your work relates to what came before: confirming a result under similar conditions is one thing, while extending it to a new biological setting is another [[5]](#ref-discussion-gewin2018); [[3]](#ref-discussion-carandini2022).

Compare studies through their effect sizes, uncertainty, experimental context, and analysis choices rather than counting asterisks. One study finding *p* < 0.05 and another finding *p* = 0.12 doesn’t mean the two effects disagree (see [comparing effects](03-methods-results-and-figure-legends.md#reporting-results-quantification)). By the same token, two studies pointing in the same direction don’t prove close agreement if their confidence intervals are wide enough to span very different effect sizes [[8]](#ref-discussion-makin2019).

Differences in assay conditions are a reasonable clue when two labs get different answers, not proof of why they disagreed. Name the experiment that would tell the explanations apart, and leave the tension open if nobody has run it yet. Hold supportive papers to the same standard as contrary ones: cite the exact result you’re leaning on, and note methodological quirks whenever they affect the comparison [[5]](#ref-discussion-gewin2018); [[4]](#ref-discussion-huber2025).

<a id="discussion-paragraphs"></a>

### Build paragraphs around an interpretation

Each Discussion paragraph should carry one clear idea. If you’re arguing for a mechanism, anchor it in the evidence; if you’re unpacking a disagreement with prior work, lay out the two findings side by side. Give readers any unfamiliar context before asking them to follow your reasoning, and only add a closing consequence or next question when it genuinely pushes the argument forward [[7]](#ref-discussion-scitable).

Whenever you weave back and forth between your own data and published papers, make sure readers never have to guess whose experiment you’re talking about. Naming the biological subject and keeping terms consistent prevents a vague phrase like “this finding” from blurring two different studies together [[3]](#ref-discussion-carandini2022); [[4]](#ref-discussion-huber2025). Readers want to know what the combined evidence shows, not a parade of disconnected paper summaries [[6]](#ref-discussion-capra2022).

<a id="discussion-limits"></a>

## Evaluate limitations and alternatives

<a id="discussion-alternatives"></a>

### Explain why one interpretation is better supported

Reviewers will immediately test your story against rival explanations, so beat them to it. Walk through plausible alternatives that would actually change your conclusion and compare what each predicts against your data. Point out which control rules out an alternative and be candid where more than one explanation still fits—showing a protein is required for a phenotype, for instance, doesn’t by itself tell you how it acts [[5]](#ref-discussion-gewin2018); [[8]](#ref-discussion-makin2019).

Give unexpected results the same scrutiny: you’ll want to check assay conditions and potential artifacts before building a biological model around a surprise, and clearly label post-hoc explanations as hypotheses generated by the data rather than preplanned tests [[8]](#ref-discussion-makin2019).

<a id="discussion-boundaries"></a>

### Explaining limitations

A good limitations paragraph doesn’t just confess flaws—it tells readers exactly what each limit prevents you from concluding. Working in a single cell line leaves generality open; using an assay that can’t separate two pathways leaves the mechanism unresolved. The goal is to qualify the specific claim that’s affected while reminding readers what your controls *did* establish [[1]](#ref-discussion-mensh2017); [[9]](#ref-discussion-mccombes2022); [[2]](#ref-discussion-wilke2013).

Skip generic boilerplate like “our sample size was small.” Instead, explain whether the resulting uncertainty is wide enough to obscure biologically important effects. For a new method tested under a narrow set of conditions, spell out which real-world use cases haven’t been benchmarked yet [[6]](#ref-discussion-capra2022); [[4]](#ref-discussion-huber2025).

<a id="discussion-inconclusive"></a>

### Inconclusive results

Lean on the effect estimates and intervals from the [reporting chapter](03-methods-results-and-figure-legends.md#reporting-results) to explain what an inconclusive experiment leaves open. When a confidence interval still covers effects large enough to shift your conclusion, carry that uncertainty straight into the takeaway. Showing that an effect is practically negligible takes a design built for that question, such as a justified equivalence test—a non-significant *p*-value alone doesn’t get you there [[8]](#ref-discussion-makin2019).

<a id="discussion-example"></a>**Example: connecting mechanism, limits and implications**

Here RNA-templated defence-gene assembly is a new discovery, as in the main Brake case.

<a id="discussion-imaging-model"></a>

Brake assembles a functional defence gene from an RNA template. Sequence analysis identified a coding sequence spanning DNA repeat junctions. Genetic tests established the encoded protein’s role: blocking translation preserved DNA production but removed defence, and separate protein expression restored it. The effector therefore becomes available through gene assembly rather than expression of a conventional genomic coding sequence.

These experiments establish the protein’s role without identifying its molecular target. Growth arrest could result from interference with a host process needed for both cell growth and phage replication, but the current measurements do not identify that process. Determining the target would help explain how arrest is initiated and why activity differs among the tested phages.

The fate of infected cells is a separate question. They stopped growing during observation, but we did not measure subsequent recovery. Reduced infectious output therefore establishes phage restriction without showing that individual cells survive the infection. Recovery measurements would distinguish reversible arrest from a lasting loss of growth capacity.

These findings show that a functional defence gene can emerge in an RNA-derived DNA product. Searching those products for coding sequences could reveal effectors missed by conventional genome annotation.

Because the molecular target and cell recovery call for completely different follow-up experiments, each gets its own focused paragraph.

<a id="discussion-literature-example"></a>**Example: comparing a follow-up with its precedent**

In a follow-up version of the Brake paper, RNA-templated antiviral gene synthesis is already known, and the study tests the effector’s function in another system. Tang and colleagues (2024) [[11]](#ref-discussion-tang2024) serves as real prior work—the same premise used in the [second cover letter](../08-publishing/01-choosing-a-journal-and-submitting-a-paper.md#submission-followup-letter).

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Question</th>
<th>Published DRT2 study</th>
<th>Fictional Brake study</th>
</tr>
</thead>
<tbody>
<tr>
<td>What connects gene assembly to defence?</td>
<td>RNA-derived DNA encodes Neo, whose expression causes growth arrest.</td>
<td>A translation-disrupting change preserves DNA production but removes defence; separate protein expression restores it.</td>
</tr>
<tr>
<td>What happens to arrested cells?</td>
<td>The study includes viability and recovery measurements.</td>
<td>Recovery after infection was not measured.</td>
</tr>
<tr>
<td>What remains unresolved?</td>
<td>The protein’s molecular function requires further investigation.</td>
<td>The molecular target of the Brake protein is unknown.</td>
</tr>
</tbody>
</table>

<a id="discussion-brake-comparison"></a>

RNA-templated gene synthesis was previously established as a route to bacterial defence in DRT2 systems. [[11]](#ref-discussion-tang2024). Our Brake experiments identify the protein encoded by the assembled gene as an effector of defence in this system. Blocking translation preserves DNA production but removes defence, and separate protein expression restores it. These results distinguish the protein’s contribution from a direct effect of the DNA product alone. Whether Brake-arrested cells recover remains unresolved: recovery was measured in the DRT2 study but was not tested here.

<a id="discussion-implications"></a>

## Develop implications and conclusions

<a id="discussion-consequences"></a>

### Explain what follows from the finding

Good implications grow straight out of your results rather than leaping three steps ahead of the data. Show how your finding shifts an existing model, sharpens a prediction, or opens up a new measurement—for instance, discovering a hidden source of protein-coding genes gives people a concrete reason to look where standard genome annotation comes up empty [[3]](#ref-discussion-carandini2022); [[7]](#ref-discussion-scitable). If you’re presenting a method, be clear whether you’ve enabled something new or improved on an existing benchmark, and only make performance claims backed by a named comparator and stated test conditions [[4]](#ref-discussion-huber2025); [[6]](#ref-discussion-capra2022).

A working-model schematic can tie complex findings together nicely, provided the artwork and legend clearly separate links you’ve established from ones you’re proposing. Back each established arrow with its evidence and pair any hypothetical link with a testable prediction [[6]](#ref-discussion-capra2022).

<a id="discussion-next-question"></a>

### Identify the next question to resolve

Rather than ending with a vague “more research is needed,” spotlight the single most important open question and explain how its answer would shift the field’s understanding [[1]](#ref-discussion-mensh2017); [[9]](#ref-discussion-mccombes2022). Just run a quick gut check first: if your *current* conclusion collapses without that answer, it isn’t future work—you either need to run the experiment now or dial back the claim [[2]](#ref-discussion-wilke2013).

Whenever you float an untested explanation, show how it connects to your results or prior literature and note what observation would knock it down. And if you suggest a translational or practical application, be upfront about the validation step still required before anyone should actually use it [[5]](#ref-discussion-gewin2018); [[4]](#ref-discussion-huber2025).

<a id="discussion-conclusion"></a>

### Finish with what the study changes

Your closing paragraph should leave readers with the core contribution and its sharpest implication, keeping any qualification that’s essential to getting the meaning right. Focus on what changes now that this paper exists instead of rehashing your experiments a third time [[7]](#ref-discussion-scitable); [[3]](#ref-discussion-carandini2022). Add a separate Conclusions heading if the journal asks for one or if a long Discussion needs a clean final landing; a short Discussion usually already ends where it should [[2]](#ref-discussion-wilke2013).

<a id="discussion-check"></a>

## Check the interpretation

Once the Discussion is drafted, read three things back-to-back: the Introduction’s question, the Discussion’s opening paragraph, and its closing paragraph. If the real answer shifted while you were writing, update the framing to match—without rewriting history to make a post-hoc discovery look like your original hypothesis [[3]](#ref-discussion-carandini2022); [[8]](#ref-discussion-makin2019). Then scan paragraph by paragraph, checking each claim against your results or cited papers, making sure key alternatives weren’t dropped, and using paragraph openings to spot repetition or jarring topic jumps [[4]](#ref-discussion-huber2025); [[5]](#ref-discussion-gewin2018).

Before you ask anyone to copyedit sentences, ask a colleague to read the Discussion and tell you in their own words what your main answer, biggest open question, and core contribution are. Anywhere their takeaway diverges from yours points straight to a missing or tangled step in the argument [[1]](#ref-discussion-mensh2017).

<a id="discussion-checklist"></a>**Before finishing the Discussion**

- Does the opening give a supported answer to the question in the Introduction?

- Do the main comparisons explain what the study adds, including relevant disagreement?

- Can readers follow the evidence favoring the interpretation over plausible alternatives?

- Does each important limitation explain what cannot yet be concluded or recommended?

- Can readers distinguish an established mechanism from a proposed one, and see what inconclusive findings leave open?

- Would the proposed future work extend the findings, or is it needed to support a claim the paper already makes?

- Does the ending leave a clear contribution without repeating the experiment summary?

<a id="discussion-references"></a>

## References

1. <a id="ref-discussion-mensh2017"></a>[Mensh, B., & Kording, K. (2017). **Ten simple rules for structuring papers.** *PLOS Computational Biology, 13(9), e1005619*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

2. <a id="ref-discussion-wilke2013"></a>[Wilke, C. O. (2013, August 29). **Writing a scientific paper in four easy steps.** [Blog post]. *Claus O. Wilke*.](https://clauswilke.com/blog/2013/08/29/writing-a-scientific-paper-in-four-easy-steps/)

3. <a id="ref-discussion-carandini2022"></a>[Carandini, M. (2022). **Some Tips for Writing Science.** *eNeuro, 9(6), ENEURO.0497-22.2022*.](https://doi.org/10.1523/ENEURO.0497-22.2022)

4. <a id="ref-discussion-huber2025"></a>[Huber, W. (2025, August 18). **Scientific writing tips.** *Huber Group @ EMBL*. [Web guide; version consulted: August 18, 2025; live page now dated August 18, 2026]. Retrieved September 7, 2026.](https://www.huber.embl.de/group/posts/writingtips.html)

5. <a id="ref-discussion-gewin2018"></a>[Gewin, V. (2018). **How to write a first-class paper.** *Nature, 555, 129-130*.](https://www.nature.com/articles/d41586-018-02404-4)

6. <a id="ref-discussion-capra2022"></a>[Capra Lab (2022, February). **The Capra Lab manuscript template.** [Manuscript template; formats finalized March 2022]. *GitHub*. Retrieved September 7, 2026.](https://github.com/CapraLab/lab-manuscript-template)

7. <a id="ref-discussion-scitable"></a>[Doumont, J.-L. (2010). **Scientific Papers.** In *English Communication for Scientists*. NPG Education, *Scitable*. [Web chapter; course page updated January 17, 2014]. Retrieved September 7, 2026.](https://www.nature.com/scitable/topicpage/scientific-papers-13815490/)

8. <a id="ref-discussion-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

9. <a id="ref-discussion-mccombes2022"></a>[McCombes, S. (2022, August 21). **How to Write a Discussion Section | Tips & Examples.** [Web guide; revised January 14, 2025]. *Scribbr*. Retrieved September 7, 2026.](https://www.scribbr.com/dissertation/discussion/)

10. <a id="ref-discussion-labareediscussion"></a>[Labaree, R. V. (n.d.). **8. The Discussion.** In *Organizing Your Social Sciences Research Paper*. USC Libraries, University of Southern California. [Web guide; consulted version marked updated May 1, 2026]. Retrieved May 3, 2026.](https://libguides.usc.edu/writingguide/discussion)

11. <a id="ref-discussion-tang2024"></a>[Tang, S., and colleagues (2024). **De novo gene synthesis by an antiviral reverse transcriptase.** *Science*, 386(6717), eadq0876.](https://doi.org/10.1126/science.adq0876)

<a id="ref-discussion-wang2018"></a>⁠

<a id="ref-discussion-xia2019"></a>⁠
