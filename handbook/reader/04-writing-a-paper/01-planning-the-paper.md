<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="planning-paper"></a>

# Planning the paper

Most drafting headaches start long before you open a blank document. When you aren’t sure which finding should lead the paper—or which experiments actually support it—every section turns into a tug-of-war. A working title and a short statement of the contribution give you something concrete to test against your results before you sink time into figures and an outline.

<a id="planning-contribution"></a>

## Define the contribution

<a id="planning-reader"></a>

### Identify the reader and question

Every paper needs a clear question to answer, or a specific problem for a new method to solve. Framing that question starts with picturing your intended readers: what do they already take for granted, and what background will they need so the puzzle makes sense? [[1]](#ref-planning-mensh2017); [[3]](#ref-planning-pain2023). The background literature you pull in should establish what’s already known, where the gap sits, and why closing that gap actually matters [[12]](#ref-planning-huber2025); [[6]](#ref-planning-scitable).

<a id="planning-scope"></a>

### State what the study establishes

Try drafting a working title and a one- or two-sentence contribution statement that spells out your main finding and what it adds to the field. If the conclusion only holds in a particular organism, cell type, or assay condition, name those boundaries right away so the scope doesn’t drift later [[1]](#ref-planning-mensh2017); [[4]](#ref-planning-gewin2018). It also pays to separate what you observed from what you think it means: a measured phenotype can establish a functional role without pinning down the underlying mechanism, and your wording should reflect that difference [[11]](#ref-planning-makin2019).

Sometimes a new computational method and the biological discovery it unlocks belong together in one paper. When two sets of results answer genuinely independent questions, though, splitting them into separate papers usually makes both arguments cleaner [[2]](#ref-planning-zhang2014).

<a id="planning-evidence"></a>

## Build the argument from the evidence

<a id="planning-claims"></a>

### Connect claims to results

Before you start arranging slides or panels, it helps to put every proposed claim into a simple table alongside the result and planned figure that will carry it. Next to each row, jot down the assumptions the claim leans on, any limits to how far you can push the interpretation, results that complicate the story, and questions that stay open [[7]](#ref-planning-capra2022); [[8]](#ref-planning-lafferty2016). Whenever a claim is quantitative, record the effect estimate and its uncertainty rather than just a direction. You should also note whether an analysis tested a prediction you planned ahead of time or emerged as a hypothesis while exploring the data [[11]](#ref-planning-makin2019).

<a id="planning-case-contribution"></a>**Example: defining the contribution**

<a id="brake-case"></a>Brake is a <a id="planning-imaging-inventory"></a>fictional bacterial defence system inspired by the antiviral gene-synthesis discovery of Tang and colleagues (2024) [[15]](#ref-planning-tang2024). Genome annotation turns up a reverse transcriptase and an RNA template, but no recognizable defence-effector gene. The team wants to know what this system actually makes and how it shuts down phage infection.

**Working title:** An RNA-templated gene arrests bacterial growth and restricts phage propagation

**Working contribution:** Brake assembles a protein-coding gene from an RNA template. Its protein product arrests bacterial growth and restricts phage propagation, revealing a route to defence in which the functional gene must first be assembled.

**Claim inventory**

<table>
<colgroup>
<col>
<col>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Proposed claim</th>
<th>Supporting analysis/result</th>
<th>Planned figure/panel</th>
<th>Assumptions</th>
<th>Interpretation limits</th>
</tr>
</thead>
<tbody>
<tr>
<td>Brake restricts phage propagation.</td>
<td>Lower infectious phage yield with intact Brake than with empty vector or inactive reverse transcriptase.</td>
<td>Figure 1B–C</td>
<td>Matched infections and comparable titre measurements.</td>
<td>Establishes restriction in the tested host.</td>
</tr>
<tr>
<td>The RNA template supplies a protein-coding DNA product.</td>
<td>Repeat-junction sequences, DNA measurements and protein detection; template-deletion control.</td>
<td>Figure 2A–D</td>
<td>Product identification distinguishes newly assembled DNA from the construct.</td>
<td>The infection signal that activates the pathway is unknown.</td>
</tr>
<tr>
<td>The protein mediates growth arrest and defence.</td>
<td>Blocking translation preserves DNA production but removes growth arrest and phage restriction; separate protein expression restores both.</td>
<td>Figure 3A–C</td>
<td>The translation change leaves upstream RNA and DNA production intact.</td>
<td>The protein’s molecular target is unknown.</td>
</tr>
<tr>
<td>Activity differs among tested phages.</td>
<td>Restricted output of phages A and B; phage C remains productive.</td>
<td>Figure 4A</td>
<td>Infection conditions permit each phage to replicate in the control.</td>
<td>Three phages do not establish the full host–phage range.</td>
</tr>
<tr>
<td>Recovery after infection remains unresolved.</td>
<td>Infected cells stop growing during observation; subsequent recovery was not measured.</td>
<td>Figure 4B</td>
<td>Tracking captures the infected cells of interest.</td>
<td>Growth arrest does not establish survival or irreversible death.</td>
</tr>
</tbody>
</table>

Notice how the third row spotlights the decisive control. If blocking translation also knocked out DNA production, losing defence wouldn’t tell you whether the protein or the DNA was doing the work.

<a id="planning-gaps"></a>

### Resolve gaps and conflicting findings

When an argument feels shaky, the fix isn’t always another month at the bench—sometimes you just need a clearer explanation or a different analysis. Your claim inventory helps you see which kind of gap you’re facing before you plan new experiments. In the Brake example, confirming that DNA production survives the translation-disrupting mutation is essential if you want to credit the protein with defence. Tracking down the protein’s molecular target, on the other hand, is a great next question rather than a hole in this paper [[1]](#ref-planning-mensh2017); [[4]](#ref-planning-gewin2018).

If two results pull in opposite directions, dig into the conditions, measurements, and analytical choices first. When the disagreement holds up after checking, the honest move is to adjust your interpretation and address the tension right in the main text, even if the detailed breakdowns live in the supplement [[2]](#ref-planning-zhang2014); [[3]](#ref-planning-pain2023).

<a id="planning-gap-decisions"></a>**How to resolve incomplete arguments**

[[1]](#ref-planning-mensh2017); [[4]](#ref-planning-gewin2018); [[11]](#ref-planning-makin2019).

<table>
<thead>
<tr>
<th>Problem</th>
<th>How to recognize it</th>
<th>Next action</th>
</tr>
</thead>
<tbody>
<tr>
<td>Missing explanation</td>
<td>The evidence is present, but a link in the reasoning is unstated.</td>
<td>Explain why the comparison answers the question. Note the missing explanation beside the relevant claim, then include it in the <a href="#planning-paragraphs">manuscript’s paragraph outline</a>.</td>
</tr>
<tr>
<td>Missing essential evidence</td>
<td>The claim depends on an untested assumption or missing control.</td>
<td>Obtain the necessary evidence or narrow the claim.</td>
</tr>
<tr>
<td>Contradictory findings</td>
<td>Results support different answers to the same question.</td>
<td>Check conditions, measurements and analyses. If disagreement remains, include it and revise the interpretation.</td>
</tr>
<tr>
<td>Inconclusive findings</td>
<td>The estimate or assay is too uncertain to answer the question.</td>
<td>State what remains unresolved. If the central claim needs that answer, improve the evidence or narrow the claim.</td>
</tr>
</tbody>
</table>

<a id="planning-figures"></a>

## Arrange the figures

<a id="planning-figure-purpose"></a>

### Give each figure a purpose

Once your claim inventory is solid, group the results around the single question each figure is supposed to answer. Writing a working title for each figure early is a quick sanity check: a finding-based title forces you to ask whether the panels genuinely converge on one takeaway, while a descriptive title fits better when you’re showing a workflow or an unresolved comparison [[7]](#ref-planning-capra2022); [[8]](#ref-planning-lafferty2016).

If the study relies on an unfamiliar assay or compares conditions across multiple stages, a clean schematic saves readers a lot of mental gymnastics. Show the starting material, key steps, and final readout, lining up parallel conditions so the differences jump out. Stick to recognizable schematic symbols and keep them visually distinct from plots or microscopy images that show actual data [[13]](#ref-planning-wong2011).

Think through the comparisons inside each figure before worrying about polish. Put your treatment and reference condition together, and add a separate control panel when you need to prove the perturbation actually worked. Whenever you show a representative image or trace, pair it with a population summary so readers can judge how typical it is. Keeping group names identical across figures prevents avoidable confusion, and rough sketches or draft plots are plenty at this stage—you can finesse the layout once the science is locked in [[5]](#ref-planning-carandini2022); [[7]](#ref-planning-capra2022).

<a id="planning-figure-order"></a>

### Choose the figure sequence

The order in which you ran experiments in the lab is rarely the best order for explaining them. Readers follow a paper much more easily when you establish the core observation or puzzle first, and only then walk through the tests that dissect it. Inside each figure, place panels so the comparisons that belong together sit side by side [[1]](#ref-planning-mensh2017); [[6]](#ref-planning-scitable).

<a id="planning-case-figures"></a>**Example: planning the figures**

<a id="planning-imaging-figures"></a>The experiment log starts with a growth defect during protein expression, followed by phage-yield assays, sequence analysis, DNA measurements and tests of the translation-disrupted construct. The figure plan flips that chronology: establish defence first, then explain how it works.

**Figure 1 — Brake restricts phage propagation**

Does Brake reduce phage output?

- **A:** Introduce the defence region and the control constructs.

- **B:** Compare infectious phage A yield with empty vector, intact Brake and inactive reverse transcriptase.

- **C:** Show host growth during infection alongside uninfected controls.

**Figure 2 — Brake produces a protein-coding DNA intermediate**

What does the reverse transcriptase make?

- **A:** Map the RNA template and the coding sequence created across DNA repeat junctions.

- **B:** Compare DNA products before and during infection.

- **C:** Show expression of the encoded protein during infection.

- **D:** Test the RNA-template deletion.

**Figure 3 — The Brake protein mediates growth arrest and defence**

Which product carries out the defence?

- **A:** Introduce the translation-disrupting change and verify that DNA production remains intact.

- **B:** Show loss of growth arrest and phage restriction.

- **C:** Test restoration by expressing the protein separately.

**Figure 4 — Brake responses across phage challenges**

How do the tested phages differ in restriction and infected-cell growth?

- **A:** Compare phage output for A, B and C.

- **B:** Track growth of infected cells, retaining the observation window in the display.

Opening with protein expression would leave readers wondering why anyone tested that protein in the first place. Moving it after product identification turns it into a direct test of the candidate effector.

<a id="planning-supporting"></a>

### Decide what belongs in supporting material

Any piece of evidence your main argument leans on—including the controls that validate your interpretation—belongs in the main figures, not buried in the supplement. Supporting material is the right home for extended analyses, parameter sweeps, and extra sanity checks. If your central claim depends on generality across systems, though, keep that second-system result in the main paper [[4]](#ref-planning-gewin2018); [[7]](#ref-planning-capra2022).

A great stress test at this stage is to read your figure titles in order and hand the rough figures and provisional legends to a colleague. Can they talk you through the argument? If one figure forces you into two unrelated mini-stories, split it; if two figures keep making the same point, merge them [[5]](#ref-planning-carandini2022).

<a id="planning-outline"></a>

## Develop the outline

<a id="planning-sections"></a>

### Section purposes

<a id="fig-paper-structure"></a>

![Two-column schematic. Left shows an hourglass manuscript structure: broad Introduction narrowing to Methods and Results, then widening into Discussion. Right lists the four moves of a crisp opening: 1. Context, 2. Gap, 3. Approach and Finding, and 4. Implication.](../../assets/images/diagram-paper-structure.png)

<a id="fig-paper-structure-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: An hourglass manuscript narrows from broad field context into exact Methods and Results before widening again in Discussion, while a crisp opening moves through Context, Gap, Approach & Finding, and Implication. Original schematic diagram.

With the figures in order, you can build the manuscript outline around them using the standard section roles below [[6]](#ref-planning-scitable).

<a id="planning-paper-structure"></a>**Section overview**

<table>
<colgroup>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Component</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td>Title and abstract</td>
<td>Identify the contribution and summarize the question, approach, main findings and meaning.</td>
</tr>
<tr>
<td>Introduction</td>
<td>Establish the relevant knowledge, explain the unresolved question and introduce the study.</td>
</tr>
<tr>
<td>Methods</td>
<td>Describe the design, materials, procedures and analyses needed to assess and reproduce the work.</td>
</tr>
<tr>
<td>Results</td>
<td>Present a logical sequence of findings, supported by figures, tables and the controls needed to interpret them.</td>
</tr>
<tr>
<td>Discussion</td>
<td>Answer the research question, relate the findings to prior work, assess alternatives and limitations, and explain the contribution.</td>
</tr>
<tr>
<td>Supporting material</td>
<td>Supply additional methods, data and analyses that support the paper while keeping its main argument easy to follow.</td>
</tr>
</tbody>
</table>

Of course, your target journal’s format may reshuffle this skeleton—Methods often move to the end, Results and Discussion sometimes merge, and some venues ask for a dedicated Conclusions section [[9]](#ref-planning-wilke2013).

A practical way to sketch the outline is to start with your working title and contribution statement, drop the figure findings into Results, and then work outward. From those findings, you can see exactly what background the Introduction needs to set up, which procedures Methods must cover, and which interpretations and caveats belong in the Discussion [[1]](#ref-planning-mensh2017); [[7]](#ref-planning-capra2022).

Before you flesh out the outline, <a id="planning-budget-example"></a>check the journal’s length and display limits and sketch a [rough word and figure budget](05-drafting-reviewing-and-revising-a-paper.md#revision-budget-example) so you don’t write twice as much Introduction as you can afford [[14]](#ref-planning-jjfroehlich2026budget).

<a id="planning-paragraphs"></a>

### Plan paragraph purposes

Next, jot down one line for each planned paragraph: what point it will establish and which results or papers it will draw on. Don’t force a one-to-one rule between figures and paragraphs—a dense figure often reads better across two or three paragraphs when readers need distinct steps in the logic [[1]](#ref-planning-mensh2017); [[8]](#ref-planning-lafferty2016). For Results paragraphs, just pin down the finding and the comparison behind it, leaving sentence craft for drafting (see [building a Results paragraph](03-methods-results-and-figure-legends.md#reporting-results-paragraph)) [[5]](#ref-planning-carandini2022).

When you read those one-line paragraph summaries straight through, gaps and detours jump right out. Ask yourself whether a reader has everything they need before each new comparison. Merge spots where you’re repeating yourself, split any paragraph juggling multiple jobs, and motivate each new experiment with the immediate question it answers rather than re-pitching the whole paper every time [[12]](#ref-planning-huber2025).

<a id="planning-case-outline"></a>**Example: developing the outline**

<a id="planning-imaging-outline"></a>Manuscript outline for the Brake study

**Introduction**

1. Explain why understanding bacterial defence requires identifying the product that inhibits infection.

2. Introduce the puzzle: Brake contains a reverse transcriptase and an RNA template but no recognizable effector gene. Explain why identifying its products could resolve this gap.

3. State the question: what does Brake produce, and how does that product restrict phage infection?

**Results**

1. Intact Brake reduces infectious phage A output relative to the controls; host growth measurements distinguish infection-associated effects from growth without infection (Figure 1).

2. RNA-derived DNA repeat junctions create a coding sequence. Use the sequence analysis and RNA-template deletion control to explain the product’s origin (Figure 2A, D).

3. The DNA product is present before infection; double-stranded DNA and the encoded protein are detected during infection (Figure 2B–C).

4. Preventing translation removes defence despite continued DNA production; separate protein expression restores growth arrest and restriction (Figure 3).

5. Activity varies among the three tested phages, and infected-cell tracking shows growth arrest without establishing recovery (Figure 4).

**Methods**

1. Identify the host, defence constructs, phages and infection conditions.

2. Describe DNA-product identification, sequence analysis and protein measurements.

3. Explain growth measurements and infectious-titre assays, including independent cultures, technical measurements and matching by experimental day.

4. Describe cell tracking and the analyses behind each comparison.

**Discussion**

1. Explain how RNA-templated gene assembly supplies a defence protein, connecting product identification with the genetic tests.

2. Contrast this organization with a defence protein encoded by a conventional genomic gene. Identify the literature needed to support that comparison in an actual manuscript.

3. Explain why growth arrest leaves cell recovery unresolved and why the protein’s molecular target requires further work.

4. Close with the contribution: a functional defence gene can emerge from RNA-templated DNA assembly rather than exist as a conventional coding sequence in the genome.

Here Figure 2 drives two paragraphs: the first identifies the DNA product, and the second ties protein production to infection. Only then does the next paragraph test the protein’s function, because merely detecting a protein wouldn’t prove it causes defence.

It’s worth outlining Methods alongside Results while software versions, parameters, and bench details are still fresh. That way you can make sure every analysis mentioned in Results has a clear home in Methods [[7]](#ref-planning-capra2022); [[2]](#ref-planning-zhang2014).

<a id="planning-drafting-order"></a>

### Choose where to start drafting

You don’t have to draft a paper in the order people will read it. If your comparisons are already nailed down, diving into Results and Methods lets you start on familiar ground. If you’re still fuzzy on what the paper really contributes, drafting the title and Introduction first often clarifies the story. And if you’re staring at a pile of results with no obvious sequence, go back to the figure plan before writing prose. See [Drafting and revising](05-drafting-reviewing-and-revising-a-paper.md#revision-entry) for practical ways to get a passage moving and structure writing sessions [[9]](#ref-planning-wilke2013); [[3]](#ref-planning-pain2023).

<a id="planning-coauthors"></a>

## Plan the writing with coauthors

<a id="planning-responsibilities"></a>

### Agree the plan and responsibilities

Nothing stalls a multi-author paper faster than five people drafting in different directions. Share the contribution statement, rough figures, and manuscript outline before dividing up sections, and actively invite coauthors to poke holes in the claims, flag missing controls, or suggest alternative interpretations [[4]](#ref-planning-gewin2018); [[3]](#ref-planning-pain2023). Getting everyone behind the same core argument up front saves painful rewrites later.

Once the plan is settled, name a writer and a scientific checker for each section, set realistic dates, and pick one person to integrate the full draft. That integrator owns the big-picture consistency—reconciling terminology, smoothing transitions, and trimming overlap across contributions. Keeping a single master file with recoverable history and logging decisions that ripple into other sections prevents version chaos [[10]](#ref-planning-albert2003); [[3]](#ref-planning-pain2023).

Don’t leave data and metadata curation until the week of submission, either. Assigning someone to prepare repository uploads early gives you breathing room for curator questions and metadata fixes while the text is still being written [[12]](#ref-planning-huber2025).

<a id="planning-authorship"></a>

### Agree authorship and credit

Have the authorship conversation before drafting starts, and revisit it openly if people’s roles shift along the way. Ground those decisions in your target journal’s criteria and any relevant institutional or disciplinary norms. Writing down the rationale for the author order—including any shared-first or co-corresponding designations—means later check-ins stay anchored in the actual work each person did [[10]](#ref-planning-albert2003); [[16]](#ref-planning-icmje2026).

If the final order genuinely isn’t settled yet, agree on the criteria and a clear point to revisit it rather than forcing a premature call. When a collaborator moves on to a new lab or job, work out who will finish and verify their pieces, how to reach them for final approval, and whether anything changes with data or material access. Keep a clear record of what they already contributed—leaving the group doesn’t erase earned credit.

Keep in mind that under ICMJE guidelines, doing substantial bench or analytical work isn’t enough on its own to satisfy authorship. Eligible contributors also need to help draft or critically revise the manuscript, approve the final version, and agree to be accountable for questions about the work. That means you must actually send them the draft with enough time to weigh in—never leave someone off by forgetting to loop them in [[16]](#ref-planning-icmje2026).

Draft the contribution statement together with the team. If the journal uses the CRediT taxonomy, remember that those role tags describe what each person did rather than deciding who qualifies as an author or where their name goes. Confirm the final wording with every contributor, agree who will serve as corresponding author, and list non-author help in the Acknowledgments [[17]](#ref-planning-niso2022). For a worked credit decision and advice on handling disputes, see [Contributions, authorship and order](../10-mentoring-and-management/04-collaboration-authorship-and-credit.md#collaboration-credit-decisions).

<a id="planning-feedback"></a>

### Organize feedback

Build two rounds of feedback into your schedule: an early pass on the contribution and rough figures, and a later pass on the written draft. Pairing a domain expert who will pressure-test your inference with a colleague outside the immediate project who will spot missing context gives you the best of both worlds. Agree on those readers and target dates with your coauthors early, then see [Drafting and revising](05-drafting-reviewing-and-revising-a-paper.md#revision-feedback) for how to ask for and work through their comments [[1]](#ref-planning-mensh2017); [[8]](#ref-planning-lafferty2016).

<a id="planning-checklist"></a>**Before drafting**

- Can a reader state the question, contribution and conditions without an oral explanation?

- Can each retained claim be traced to supporting evidence, with important assumptions and limits identified?

- Can readers find the controls needed to interpret each finding, including comparisons that remain inconclusive?

- Do paragraph purposes connect the figures to the section plan, with each reported analysis assigned a method?

- Have coauthors agreed who will write and check each section and how contributions will be credited?

<a id="planning-references"></a>

## References

1. <a id="ref-planning-mensh2017"></a>[Mensh, B., & Kording, K. (2017). **Ten simple rules for structuring papers.** *PLOS Computational Biology, 13(9), e1005619*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

2. <a id="ref-planning-zhang2014"></a>[Zhang, W. (2014). **Ten Simple Rules for Writing Research Papers.** *PLOS Computational Biology, 10(1), e1003453*.](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003453)

3. <a id="ref-planning-pain2023"></a>[Pain, E. (2023, March 31). **How to write a research paper.** *Science Careers*.](https://www.science.org/content/article/how-write-research-paper)

4. <a id="ref-planning-gewin2018"></a>[Gewin, V. (2018). **How to write a first-class paper.** *Nature, 555, 129-130*.](https://www.nature.com/articles/d41586-018-02404-4)

5. <a id="ref-planning-carandini2022"></a>[Carandini, M. (2022). **Some Tips for Writing Science.** *eNeuro, 9(6), ENEURO.0497-22.2022*.](https://doi.org/10.1523/ENEURO.0497-22.2022)

6. <a id="ref-planning-scitable"></a>[Doumont, J.-L. (2010). **Scientific Papers.** In *English Communication for Scientists*. NPG Education, *Scitable*. [Web chapter; course page updated January 17, 2014]. Retrieved September 7, 2026.](https://www.nature.com/scitable/topicpage/scientific-papers-13815490/)

7. <a id="ref-planning-capra2022"></a>[Capra Lab (2022, February). **The Capra Lab manuscript template.** [Manuscript template; formats finalized March 2022]. *GitHub*. Retrieved September 7, 2026.](https://github.com/CapraLab/lab-manuscript-template)

8. <a id="ref-planning-lafferty2016"></a>[Lafferty, K. D. (2016). **Writing a scientific paper, step by painful step.** [Writing guide]. Parasite Ecology Group, University of California, Santa Barbara.](https://parasitology.msi.ucsb.edu/sites/default/files/docs/publications/Writing%20a%20Scientific%20Paper.doc)

9. <a id="ref-planning-wilke2013"></a>[Wilke, C. O. (2013, August 29). **Writing a scientific paper in four easy steps.** [Blog post]. *Claus O. Wilke*.](https://clauswilke.com/blog/2013/08/29/writing-a-scientific-paper-in-four-easy-steps/)

10. <a id="ref-planning-albert2003"></a>[Albert, T., & Wager, E. (2003). **How to handle authorship disputes: a guide for new researchers.** *The COPE Report 2003, 32-34*.](https://publicationethics.org/files/2003pdf12_0.pdf)

11. <a id="ref-planning-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

12. <a id="ref-planning-huber2025"></a>[Huber, W. (2025, August 18). **Scientific writing tips.** *Huber Group @ EMBL*. [Web guide; version consulted: August 18, 2025; live page now dated August 18, 2026]. Retrieved September 7, 2026.](https://www.huber.embl.de/group/posts/writingtips.html)

13. <a id="ref-planning-wong2011"></a>[Wong, B. (2011b). **Points of view: The overview figure.** *Nature Methods*, 8, 365.](https://www.nature.com/articles/nmeth0511-365)

14. <a id="ref-planning-jjfroehlich2026budget"></a>[jjfroehlich (2026). **Research papers: practical length targets.** *Awesome Life Science Resources*.](https://github.com/jjfroehlich/awesome-life-science-resources/blob/main/pages/journal-text-lengths.md)

15. <a id="ref-planning-tang2024"></a>[Tang, S., and colleagues (2024). **De novo gene synthesis by an antiviral reverse transcriptase.** *Science*, 386(6717), eadq0876.](https://doi.org/10.1126/science.adq0876)

16. <a id="ref-planning-icmje2026"></a>[International Committee of Medical Journal Editors. (2026). **Defining the Role of Authors and Contributors.** *Recommendations for the Conduct, Reporting, Editing, and Publication of Scholarly Work in Medical Journals*.](https://www.icmje.org/recommendations/browse/roles-and-responsibilities/defining-the-role-of-authors-and-contributors.html)

17. <a id="ref-planning-niso2022"></a>[National Information Standards Organization. (2022). **ANSI/NISO Z39.104-2022, CRediT, Contributor Roles Taxonomy.**](https://doi.org/10.3789/ansi.niso.z39.104-2022)

<a id="ref-planning-wang2018"></a>⁠
