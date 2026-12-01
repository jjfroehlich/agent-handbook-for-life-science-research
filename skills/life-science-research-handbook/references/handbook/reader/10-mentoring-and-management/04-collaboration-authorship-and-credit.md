<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="collaboration-chapter"></a>

# Collaboration, authorship and credit

Collaborations usually start over coffee with genuine excitement and fall apart a year later over unspoken assumptions about who owns the analysis or who goes first on the paper. A quick, candid talk up front—about the shared question, what each person wants out of the work, and who’s putting in what—saves months of friction. Just remember that roles evolve as the data come in, so you’ll need to revisit both responsibilities and credit along the way.

<a id="collaboration-question"></a>

## Start from the shared question

Before dividing up tasks, get clear on the scientific question and why combining forces actually makes the answer stronger. Ask what each person brings to the table and what they hope to get out of it. It’s also worth deciding early whether you need a quick consultation, a fee-for-service core run, or a true scientific collaboration. Bringing a statistician or computational biologist in only after the data are collected often leaves them unable to fix a flawed design—if their expertise could reshape the question, sampling, or interpretation, bring them in while you’re still designing the experiment [[6]](#ref-collaboration-way2021).

Enthusiasm is great, but check capacity too. Talk honestly about the time, staff, compute, samples, and instrument access each piece will take. Even “routine” analysis, data cleaning, and code upkeep take real skilled labor. If one group would have to absorb unfunded work to make the project fly, say that out loud and decide together whether the deal still works for everyone [[6]](#ref-collaboration-way2021).

Good collaborations leave room for different goals. One lab might be chasing a biological mechanism while another wants to build a reusable method. Spell out whether method development is actually in scope—and funded—so one side isn’t expecting a quick turnaround while the other expects six months to build and benchmark a new tool.

<a id="collaboration-plan"></a>

## The collaboration agreement

Once you’ve talked things through, put the basics in a short shared document while everyone’s memory is fresh. You’re not trying to write a legal contract that predicts every twist. Team-science guides simply recommend getting goals, roles, resources, communication, data handling, and credit expectations on one page early, then updating it when the project shifts [[2]](#ref-collaboration-bennett2018); [[3]](#ref-collaboration-rightmoves2006).

A practical one-page plan covers:

- the shared question, what’s in scope right now, and what evidence would answer it,

- each person’s piece of the work, dependencies, protected time, and resources,

- which calls one person can make solo and which ones belong to the whole team,

- handoffs, quality checks, and the records needed to inspect the result,

- how often you’ll meet or check in, and how to raise a concern early,

- where data, code, samples, and drafts live, who has access, and who stewards them,

- likely outputs and a provisional plan for credit, plus when you’ll revisit it,

- what changes in scope, roles, timing, or budget should trigger a reset, and

- what happens to unfinished work, records, and review if someone leaves or the collaboration wraps up.

It helps to separate **roles** (who does the work) from **decision rights** (who gets to change it). A computational lead might choose the statistical implementation, while the full team decides whether the numbers support the biological claim. A facility scientist might set image-quality cutoffs, while the project lead juggles the schedule. Naming both keeps anyone from being held accountable for a result when they had no say over the choices that shaped it.

Here’s how one team sets up its opening plan—we’ll see how their credit decision changes later in the chapter once the data come in.

<a id="collaboration-plan-example"></a>**Example: a collaboration plan**

**Question and scope:** Does transient hypoxia change endothelial barrier recovery over 24 hours? This phase covers the exposure experiments, time-course imaging, and a prespecified recovery analysis. Any follow-up mechanism work would be a separate decision.

**Scientific value:** Aisha is testing a biological hypothesis and refining the exposure setup. Leo is building a time-course model he can reuse beyond this dataset. Mei is developing an imaging protocol whose real-world limits will be reported alongside the results. Rao is helping tie the design and interpretation together.

**Work and resources:** Aisha leads cell experiments, biological QC, and the integrated lab record. Leo joins before data collection to help pick sampling times and replicate structure, then leads analysis, code, and quantitative figures. Mei leads acquisition settings, segmentation checks, and image interpretation. Rao holds the budget and contributes to design and interpretation. Leo has two protected days a week and dedicated compute support.

**Decisions and handoffs:** Aisha can reject a culture batch that fails agreed QC. Leo can reject an analysis run that fails diagnostic checks. Mei can require re-imaging when image quality falls outside the protocol. Changing the exposure, sampling schedule, or main claim takes Aisha, Leo, and Mei looking at the evidence together. Rao handles budget snags after hearing what they mean for the science.

**Records and communication:** Data, code, and decisions live in the shared project folder. The team meets every two weeks during data collection and logs actions and owners. Anyone raises a broken handoff at the next meeting—or right away if it’s blocking someone else.

**Outputs and credit review:** At the start, Aisha is the expected first author and Leo the expected second author. Mei’s spot stays open until her imaging-method and writing roles are clearer. Everyone treats these as starting expectations, not guarantees. The team checks their target journal’s authorship rules now, updates contributions after the pilot and again after the full dataset, and double-checks current policies before drafting the manuscript.

**Change and exit:** Adding a mechanistic aim, needing more than one extra experimental round, or losing Leo’s funded time triggers a scope reset. If someone leaves, the group writes down which outputs are still planned, who looks after shared materials, and how the departing collaborator will review work built on their contribution, in line with institutional rules.

<a id="collaboration-expertise"></a>

## Coordinate across expertise

Cross-disciplinary collaborations stumble most often at the handoff. Before passing a dataset over to an analyst, talk through how the measurements were actually taken, which samples were dropped or missing, and what assumptions or transformations the analysis leans on. The analyst needs to know how the data were generated, and the experimentalist needs to know what the model can and can’t distinguish.

Before a meeting, share the protocol tweak, diagnostic plot, weird result, or draft claim that actually needs debate. Afterwards, jot down what you decided, why, who owns the next step, and what they’ll check. Most of all, welcome pushback while there’s still time to fix the design or soften a claim—if a collaborator feels they can’t challenge an interpretation, you’re wasting the very expertise you brought them in for [[2]](#ref-collaboration-bennett2018).

Whenever the science shifts, pull the plan back out. A side analysis can turn into the centerpiece of the paper, a tricky method can become routine, or people can join and leave. Update responsibilities, resources, and credit together rather than letting the original plan go stale.

<a id="collaboration-credit-decisions"></a>

## Contributions, authorship and order

Credit conversations go much smoother when you take them in order: first describe what each person actually did, then apply the journal’s authorship criteria, then agree on author order, and finally decide how to acknowledge everyone else. A contribution record grounds those calls without turning them into a mechanical formula.

**Describe contributions.** Start with concrete actions. The CRediT taxonomy gives 14 standard roles—including conceptualization, investigation, methodology, data curation, software, formal analysis, visualization, supervision, and two separate writing roles. Use it where it fits, without turning roles into a point system or pretending every role carries the same weight [[5]](#ref-collaboration-niso2022).

Pick roles based on the actual work, not someone’s job title or the file type they saved. Designing a new method isn’t the same as running an established analysis. Data curation covers cleaning, annotating, and maintaining data for reuse (including code needed to read them), while software covers writing, implementing, and testing algorithms—and one person can easily do both. Validation means checking replication or reproducibility (though listing “validation” doesn’t by itself prove a result reproduced), while visualization covers building the figures. Keeping original drafting separate from critical review and editing makes the record honest about who actually wrote the paper [[5]](#ref-collaboration-niso2022).

**Decide authorship eligibility and responsibility.** Check your target journal and local institutional rules—CRediT describes work, it doesn’t decide who gets on the byline. For journals following ICMJE guidelines, every author has to meet all four criteria:

1. Made a substantial contribution to the study’s conception or design, or to acquiring, analyzing, or interpreting the data.

2. Helped draft the manuscript or critically revised it for important intellectual content.

3. Approved the final version to be published.

4. Agreed to be accountable for helping investigate and resolve any questions about the accuracy or integrity of the work, including parts done by coauthors [[4]](#ref-collaboration-icmje2026).

Accountability doesn’t mean personally re-running every collaborator’s assay or script. It means knowing who did each part, having confidence in their work, and stepping up to help investigate if someone flags a problem. Check the full ICMJE text when deciding edge cases, and make sure every listed author actually reviews and approves the submitted version [[4]](#ref-collaboration-icmje2026).

Corresponding authorship, by the way, is an administrative role—handling journal correspondence and making sure submission requirements are met—not a badge of bigger scientific contribution [[4]](#ref-collaboration-icmje2026).

**Decide order collectively.** State which convention your field uses and why you landed on this order. Conventions vary widely across disciplines, and shared-first or shared-senior notes depend on what the journal allows. A detailed contribution statement helps explain who did what, even though displayed order can still carry real weight on hiring and grant panels [[6]](#ref-collaboration-way2021).

**Recognize other work.** Credit non-author contributors in the acknowledgments (with their permission, naming what they did) wherever the journal allows. Good recognition also includes speaking slots, software or data citations, and written contribution summaries for career reviews.

One fairness rule under ICMJE is worth flagging explicitly: if someone already meets criterion 1 through a substantial scientific contribution, you can’t shut them out of authorship by withholding the draft or denying them a real chance to review and approve it. Give them genuine access and time to participate—authorship then follows if they complete all four criteria [[4]](#ref-collaboration-icmje2026).

<a id="collaboration-credit-example"></a>**Example: a completed contribution and credit decision**

By the time the full hypoxia dataset is in, the project looks different from day one. Leo’s diagnostics caught a major batch effect, so he redesigned the model and worked with Aisha to run an additional balanced collection—changing the paper’s main claim. Leo also drafted the analysis and results sections and built the main quantitative figures. Aisha continued leading the biology and wrote the first full manuscript draft. Their overall intellectual and practical leadership is now comparable in scope and effort, even though they led different halves of the work.

Mei’s imaging design and interpretation were substantial too. Because their target journal follows ICMJE criteria, the team makes sure she has real time to complete the manuscript steps: she revises the imaging methods and interpretation, critically reviews the full paper, approves the submitted version, and accepts accountability. Rao’s documented role in study conception, interpretation, and substantive manuscript revision also qualifies him—funding and supervision alone wouldn’t have been enough.

<a id="collaboration-credit-record"></a>**Target rule:** The journal permits a shared-first statement and follows ICMJE authorship recommendations. All four authors have critically reviewed or drafted the paper, approved this version, and accepted the stated accountability obligation.

**Contribution record:** Aisha—conceptualization, investigation, validation, and writing the original draft. Leo—methodology, software, formal analysis, visualization, and writing the analysis and findings. Mei—methodology, investigation, validation, and critical review and editing. Rao—conceptualization, supervision, interpretation, and critical review and editing.

**Byline decision:** Aisha and Leo share first authorship. Aisha is listed first because the group agrees her integrated leadership across the study and complete first draft justify that spot, while Leo’s comparable quantitative leadership is spelled out in the equal-contribution note and contribution statement. Mei comes next, and Rao is last under their field’s senior-author convention and his documented contribution.

**Trade-off:** The shared-first note reflects the team’s honest judgment, though everyone recognizes that being listed first can still carry extra weight in evaluations.

**Other credit:** The technician handled routine stock maintenance and trained Aisha on an established assay, without contributing to conception, design, acquisition, analysis, or interpretation. The team records that work accurately and thanks them by name in the acknowledgments with their permission. Aisha and Leo split the biological and quantitative halves of two upcoming talks, and everyone gets a copy of this contribution record for their CV or annual review.

What if the journal didn’t allow shared-first authorship? The contribution record and eligibility wouldn’t change—the group would just have to pick one displayed order, write down why, and note the runner-up option and trade-off. CRediT roles still describe what happened, rather than calculating a byline for you.

<a id="collaboration-disagreement"></a>

## Address a credit disagreement with evidence

When a credit dispute flares up, start by naming the exact disagreement. *“My analysis isn’t in the contribution statement,”* *“I qualify as an author,”* and *“I should be first author”* are three very different claims. Pull together the original plan and the actual record—scope changes, drafts, decisions, and approvals—then check what the target journal’s policy actually says follows from that evidence.

Talk through the record with everyone whose credit would shift, and put the revised decision in writing. Early check-ins prevent most surprises, though an opening agreement isn’t set in stone once people’s real contributions change [[1]](#ref-collaboration-albert2003). Never trade authorship for unrelated favors or future promises. And if a power gap makes direct confrontation risky, look into an independent institutional route first—check its remit and confidentiality rules before naming names, and remember you don’t need your supervisor’s permission to seek advice.

Journal editors rarely have the evidence or authority to referee authorship disputes. Under ICMJE guidelines, unresolved questions about who *qualifies* as an author go to the institution where the work was done, while *author order* is settled collectively by the author group [[4]](#ref-collaboration-icmje2026). Always verify your specific journal’s policy, since fields and publishers differ. If the dispute is tangled up with broader conflict, retaliation, or misconduct, you’ll need more support than an authorship worksheet—see [feedback and conflict](06-feedback-and-conflict.md#conflict-chapter).

<a id="collaboration-ending"></a>

## End or transform the collaboration

A project can wrap up while a collaboration keeps going, and a person can move on while papers, code, or datasets are still live. Say clearly which one is happening. Walk through what outputs are still expected, who’s stewarding shared data and reagents, who keeps access, how much consultation remains, when credit gets finalized, and when obligations officially end. Remember that institutional agreements govern data, confidentiality, IP, and employment—a lab collaboration plan can’t override them.

Close the loop by writing down what you learned, what’s still open, and who can answer questions about each piece. If the same team pivots to a brand-new question, start a fresh scope and contribution record [[2]](#ref-collaboration-bennett2018).

<a id="collaboration-references"></a>

## References

1. <a id="ref-collaboration-albert2003"></a>[Albert, T., & Wager, E. (2003). **How to handle authorship disputes: a guide for new researchers.** *The COPE Report 2003*, 32–34.](https://publicationethics.org/files/2003pdf12_0.pdf)

2. <a id="ref-collaboration-bennett2018"></a>[Bennett, L. M., Gadlin, H., & Marchand, C. (2018). **Collaboration and Team Science Field Guide** (2nd ed.). National Cancer Institute, National Institutes of Health.](https://www.govinfo.gov/content/pkg/GOVPUB-HE20_3150-PURL-gpo114532/pdf/GOVPUB-HE20_3150-PURL-gpo114532.pdf)

3. <a id="ref-collaboration-rightmoves2006"></a>[Burroughs Wellcome Fund and Howard Hughes Medical Institute. (2006). **Making the Right Moves: A Practical Guide to Scientific Management for Postdocs and New Faculty** (2nd ed.).](https://www.hhmi.org/programs/resources-early-career-scientist-development/making-right-moves)

4. <a id="ref-collaboration-icmje2026"></a>[International Committee of Medical Journal Editors. (2026). **Defining the Role of Authors and Contributors.** *Recommendations for the Conduct, Reporting, Editing, and Publication of Scholarly Work in Medical Journals*.](https://www.icmje.org/recommendations/browse/roles-and-responsibilities/defining-the-role-of-authors-and-contributors.html)

5. <a id="ref-collaboration-niso2022"></a>[National Information Standards Organization. (2022). **ANSI/NISO Z39.104-2022, CRediT, Contributor Roles Taxonomy.**](https://doi.org/10.3789/ansi.niso.z39.104-2022)

6. <a id="ref-collaboration-way2021"></a>[Way, G. P., Greene, C. S., Carninci, P., Carvalho, B. S., de Hoon, M., Finley, S. D., Gosline, S. J. C., Cao, K.-A. L., Lee, J. S. H., Marchionni, L., Robine, N., Sindi, S., Theis, F. J., Yang, J. Y. H., Carpenter, A. E., & Fertig, E. J. (2021). **A field guide to cultivating computational biology.** *PLOS Biology*, 19(10), e3001419.](https://doi.org/10.1371/journal.pbio.3001419)
