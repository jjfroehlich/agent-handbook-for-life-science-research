<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="ai-chapter"></a>

# Responsible use of AI in life-science research

AI tools now sit inside almost every stage of a life-science project—code editors, literature searchers, statistical notebooks, manuscript drafts, and multi-step agents that plan and run analyses. Most researchers aren’t asking *whether* to use these tools anymore; they’re trying to figure out where legitimate help ends and scientific corner-cutting begins.

One reality check up front: specific AI rules are a moving target. Universities, funders, and journals each maintain their own policies, and they update them fast as chat tools evolve into autonomous research agents. What *has* already stabilized across major publishers, funding bodies, and practicing computational biologists is a shared core of principles: human accountability never transfers to a model, outputs must be independently verified, confidential material stays out of unsecured systems, and substantive AI use gets disclosed plainly [[4]](#ref-ai-ec2026genai); [[5]](#ref-ai-helmy2025); [[7]](#ref-ai-natureportfolioai). Treat this chapter as a durable playbook built on those shared principles, and always check the current policy of your institution, funder, or target journal before submitting a paper, grant, or review.

<a id="ai-help-vs-mislead"></a>

## Where AI helps and where it misleads

The cleanest way to judge an AI workflow is to ask a simple question: *are you accelerating a decision you already understand and can verify, or are you outsourcing scientific judgment?* When you already know the biological question, statistical test, or algorithm you want, an LLM saves real hours. When you hand over the reasoning itself, fluent output starts disguising subtle errors as progress [[1]](#ref-ai-auslander2026); [[9]](#ref-ai-smith2024llm).

In day-to-day lab work, LLMs earn their keep on bounded, testable tasks. They are genuinely useful for polishing idiomatic English—a real equity boost for non-native English speakers facing language bias in peer review—and for sketching rough outlines when you’re stuck on a blank page [[9]](#ref-ai-smith2024llm). On the computational side, they excel at syntax lookup across Python, R, and Bash, refactoring messy scripts, and drafting unit tests or input assertions for classic bioinformatics traps like gene-ID conversion errors, swapped sample labels, missing metadata, or mismatched reference genomes [[1]](#ref-ai-auslander2026); [[9]](#ref-ai-smith2024llm). They can also surface grey literature (NGO or government reports missed by standard indices), build quick triage summaries of open-access papers before you read them in full, and run a final cross-section consistency sweep across main text, supplementary methods, figures, and code *after* co-authors finish human review [[1]](#ref-ai-auslander2026); [[9]](#ref-ai-smith2024llm).

Where AI misleads is subtler than obvious nonsense. Four failure modes show up repeatedly:

- **Fluent hallucinations and the halo effect.** Confident prose lulls even domain experts into trusting wrong numbers, inverted trends, and fabricated references [[9]](#ref-ai-smith2024llm). Checking that a DOI resolves isn’t enough anymore: a model can cite a real paper with the exact right title while misstating its findings or confusing biomass with organism counts [[4]](#ref-ai-ec2026genai); [[9]](#ref-ai-smith2024llm). Hard-to-audit tasks like summarizing a long paper or a two-hour meeting carry the highest risk of uncritical trust.

- **Sycophancy and accelerated p-hacking.** Chatbots are tuned to agree. Ask *“how can I smooth these curves?”* or *“which test gives a significant result?”* and a model will happily suggest outlier drops, axis rescalings, or alternative normalizations until *p* crosses 0.05—turning exploratory tinkering into unauditable data manipulation [[1]](#ref-ai-auslander2026).

- **“Vibe-coding” in scientific analysis.** Code that runs without crashing and outputs a clean plot can still hide an indexing bug, wrong normalization, or biological assumption error that breaks the conclusion [[1]](#ref-ai-auslander2026). If you couldn’t derive the underlying algorithmic logic yourself—or test it against a reconstructed input-output case—don’t put AI-generated code in a research pipeline [[1]](#ref-ai-auslander2026).

- **The illusion of understanding in predictive AI.** Teams adopting broader machine-learning or deep-learning models face a parallel trap: chasing a narrow benchmark score while skipping naive and simple baselines (such as random forests or linear models), never testing parameter recovery on synthetic ground-truth data, ignoring physical or biological constraints, and failing to check out-of-distribution generalization or separate statistical (aleatoric) from systematic (epistemic) uncertainty [[2]](#ref-ai-crilly2025).

Autonomous **agentic AI** systems—which chain together planning, search, code execution, and file edits—raise the stakes further. Because an agent acts across multiple steps, it is easy to lose track of *why* a methodological branch was taken or which files changed. Treat any agent as an untrusted tool under least-privilege permissions, never as an independent scientist [[4]](#ref-ai-ec2026genai). Insert explicit human validation checkpoints before major analytical decisions, keep raw data read-only to prevent irreversible deletion, watch for software-license or copyright violations, and never let an agent submit unreviewed pull requests that waste open-source maintainers’ time [[1]](#ref-ai-auslander2026); [[4]](#ref-ai-ec2026genai).

The risk-tier map below adapts Nature Portfolio’s traffic-light model alongside computational-biology and European Research Area guidance so you can triage a task before prompting [[1]](#ref-ai-auslander2026); [[4]](#ref-ai-ec2026genai); [[7]](#ref-ai-natureportfolioai).

<a id="fig-ai-risk-tiers"></a>

![Three-column risk and confidentiality triage for AI in life-science research showing escalating oversight from left to right: Low risk Assistive (language editing, formatting, syntax lookup, unit tests; keep confidential data out and check venue disclosure rules), Moderate risk Substantive (outlining, literature triage, code refactoring, consistency checks; predefine tests, add human checkpoints, and disclose tool, scope, and verification), and High risk Prohibited (uploading peer or grant reviews to public models, listing or citing AI as an author, generating or altering primary data or bioimages; hard stop).](../../assets/images/diagram-ai-risk-tiers.png)

<a id="fig-ai-risk-tiers-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: Triaging AI tasks into low-risk assistive, moderate-risk substantive, and prohibited red-line tiers clarifies when human checkpoints, disclosure, or a hard stop are required. Original schematic diagram.

<table>
<thead>
<tr>
<th>Risk tier</th>
<th>Typical research tasks</th>
<th>Required guardrails</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Low-risk assistive</strong></td>
<td>Spelling, grammar, and clarity edits; formatting; syntax lookup for a method you chose; drafting unit tests</td>
<td>Keep confidential data out of public tools; confirm edits didn’t change scientific meaning; check venue disclosure rules <a href="#ref-ai-auslander2026">[1]</a>; <a href="#ref-ai-natureportfolioai">[7]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Caution (substantive)</strong></td>
<td>Literature triage; outlining; debugging or refactoring analysis scripts; post-review consistency checks; conceptual schematics</td>
<td>Predefine statistical tests yourself; audit every line, claim, and primary source; keep versions/logs when needed; disclose tool, scope, and verification <a href="#ref-ai-auslander2026">[1]</a>; <a href="#ref-ai-ec2026genai">[4]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Not permitted (red line)</strong></td>
<td>Listing or citing AI as an author; generating or altering primary data or biological images; delegating test selection or peer/grant review judgment; uploading sensitive or unpublished work to unsecured models</td>
<td>Hard stop—use deterministic version-controlled scripts, human expert judgment, and governed secure tools instead <a href="#ref-ai-auslander2026">[1]</a>; <a href="#ref-ai-dfg2026ai">[3]</a>; <a href="#ref-ai-icmjeai">[6]</a>; <a href="#ref-ai-natureportfolioai">[7]</a></td>
</tr>
</tbody>
</table>

<a id="ai-hard-boundaries"></a>

## Hard boundaries

Policies differ on edge cases like translation tools, but four hard boundaries hold across virtually every major publisher, funder, and research-integrity code.

<a id="no-ai-authorshipand-no-citing-ai-as-an-author"></a>

### No AI authorship—and no citing AI as an author

Under ICMJE recommendations, authorship requires meeting all four criteria together: substantial intellectual contribution, drafting or critical revision, final approval, and public accountability for accuracy and integrity [[6]](#ref-ai-icmjeai). An AI system cannot give consent, investigate an error, or answer for a retraction. Neither chatbots nor agents can be listed as authors or co-authors, and you shouldn’t cite a chatbot as an author in a reference list [[4]](#ref-ai-ec2026genai); [[6]](#ref-ai-icmjeai). Human authors own every hypothesis, interpretation, limitation, citation, and check against plagiarism [[6]](#ref-ai-icmjeai); [[8]](#ref-ai-plosai).

<a id="primary-data-statistics-and-biological-image-integrity"></a>

### Primary data, statistics, and biological image integrity

Never use generative AI to create, alter, denoise, fill in, or cosmetically enhance raw experimental data, primary analytical outputs, blots, or microscopy images [[1]](#ref-ai-auslander2026); [[7]](#ref-ai-natureportfolioai); [[8]](#ref-ai-plosai). Photorealistic AI-generated images (deepfakes) of specimens or gels are prohibited, and all quantitative processing and publication plots should run through deterministic, version-controlled scripts (R or Python in Git with pinned Conda or Docker environments) rather than direct chatbot outputs [[1]](#ref-ai-auslander2026); [[2]](#ref-ai-crilly2025); [[7]](#ref-ai-natureportfolioai). Predefine statistical tests before looking at outcomes and compute all results in deterministic software [[1]](#ref-ai-auslander2026). Archive raw data and unmodified images so you can supply them if integrity questions arise [[8]](#ref-ai-plosai).

Note the boundary between primary data and conceptual artwork: some publishers (such as PLOS) allow AI-assisted illustrative or summary schematics—if they never misrepresent primary data, expose sensitive inputs, or violate copyright licenses, and are disclosed in the figure legend—while others restrict AI imagery more tightly [[7]](#ref-ai-natureportfolioai); [[8]](#ref-ai-plosai). Check the target journal’s figure policy before generating even a schematic.

<a id="confidentiality-of-sensitive-and-unpublished-data"></a>

### Confidentiality of sensitive and unpublished data

Treat anything pasted into a public consumer chatbot as potentially logged, retained, or used for model training [[1]](#ref-ai-auslander2026); [[4]](#ref-ai-ec2026genai). A three-tier data rule keeps daily choices clear [[1]](#ref-ai-auslander2026):

1. **Protect:** Raw sequences, clinical or patient records, identifiable personal data, proprietary materials, and dual-use or research-security data never enter public LLMs without explicit institutional authorization and a verified lawful basis [[1]](#ref-ai-auslander2026); [[4]](#ref-ai-ec2026genai). Legacy confidentiality agreements still bind you even if they predate LLMs [[9]](#ref-ai-smith2024llm).

2. **Obtain permissions:** Unpublished manuscripts, preliminary results, custom algorithms, and collaborator drafts require co-author and institutional consent plus verified non-training privacy controls [[1]](#ref-ai-auslander2026); [[4]](#ref-ai-ec2026genai).

3. **Use responsibly:** Public data, general concepts, package discovery, and de-identified syntax queries carry low confidentiality risk [[1]](#ref-ai-auslander2026).

Watch out for **third-party AI tools** sneaking into meetings. Automated AI note-takers and transcription bots can quietly ingest unpublished data or grant ideas during a video call. Tell collaborators up front if you plan to use an AI summarizer—getting consent and explaining data protection—and disable external meeting bots during confidential discussions [[4]](#ref-ai-ec2026genai); [[9]](#ref-ai-smith2024llm).

<a id="strict-confidentiality-and-human-judgment-in-peer-and-grant-review"></a>

### Strict confidentiality and human judgment in peer and grant review

Peer review and grant evaluation carry the strictest AI boundaries in science. Manuscripts and proposals are entrusted to you in confidence; uploading them, summarizing them, or pasting revealing excerpts into a public AI tool breaches confidentiality, jeopardizes authors’ IP, and risks feeding unpublished discoveries into commercial training data [[3]](#ref-ai-dfg2026ai); [[4]](#ref-ai-ec2026genai); [[8]](#ref-ai-plosai). Never delegate core evaluation of novelty, rigor, evidence sufficiency, or an accept/reject recommendation to AI [[4]](#ref-ai-ec2026genai); [[7]](#ref-ai-natureportfolioai). Beyond confidentiality, models trained on existing discourse exhibit **status quo bias**—rating conventional proposals more favorably than paradigm-shifting ideas—and fluent AI drafts induce automation bias [[3]](#ref-ai-dfg2026ai).

Exact rules vary sharply across organizations, so check the invitation letter first:

- **Strict upload bans:** PLOS bars reviewers and editors from uploading unpublished submissions, summaries, or revealing comments to *any* generative AI tool, allowing only narrow non-confidential support (such as polishing generic phrasing with no manuscript details) with disclosure—and warns that non-compliant AI review can trigger institutional notification, removal from editorial boards, and even post-publication retraction of the article regardless of its scientific merit [[8]](#ref-ai-plosai). Major funders such as the NIH and CIHR similarly restrict or prohibit AI in proposal review [[5]](#ref-ai-helmy2025).

- **Conditional secure support:** DFG Form 4.04 permits strictly supportive AI tasks in proposal review (background literature lookup, expanding your own directional notes, structural editing) *only* if core judgment stays human, substantive use is disclosed in a few explanatory sentences, and the system runs (1) strictly locally on your device, (2) on a trusted university or public-institute server, or (3) under a contractual cloud license with no-training, no-logging, and no-storage actively enabled [[3]](#ref-ai-dfg2026ai). Uploading entrusted proposal content into a training-enabled LLM can constitute formal scientific misconduct under DFG rules [[3]](#ref-ai-dfg2026ai).

On the applicant side, never embed **hidden prompts**—white-on-white text, tiny fonts, or metadata instructions meant to steer an AI reviewer—inside a proposal or manuscript; funders explicitly prohibit hidden prompts as adversarial manipulation [[4]](#ref-ai-ec2026genai).

<a id="ai-disclosure"></a>

## Disclosing AI use in published work

Transparent disclosure lets readers and editors tell responsible assistance apart from hidden fabrication. Disclosure norms are still converging internationally—for example, through the World Conference on Research Integrity’s global reporting standard effort—so exact rules vary by venue [[4]](#ref-ai-ec2026genai); [[8]](#ref-ai-plosai).

One practical boundary bridges most policies: separate **routine technical editing** from **substantive assistance** [[4]](#ref-ai-ec2026genai). Purely mechanical aids—spellchecking, basic grammar fixes, or formatting—generally do not require disclosure under PLOS, DFG, or European Research Area guidance [[3]](#ref-ai-dfg2026ai); [[4]](#ref-ai-ec2026genai); [[8]](#ref-ai-plosai). Any AI use that shapes human judgment, generates or develops analysis scripts or code, assists with literature screening or drafting, or produces illustrative figures *does* require disclosure [[4]](#ref-ai-ec2026genai); [[6]](#ref-ai-icmjeai); [[8]](#ref-ai-plosai). Because ICMJE asks authors to report AI-assisted writing help in both the cover letter and Acknowledgments, and Nature Portfolio encourages declaring even low-risk assistive uses to build trust, err on the side of disclosing whenever a policy is ambiguous [[4]](#ref-ai-ec2026genai); [[6]](#ref-ai-icmjeai); [[7]](#ref-ai-natureportfolioai).

Make every disclosure concrete rather than boilerplate. Follow PLOS’s three-part standard—echoed by European Research Area guidance—by stating: **(1) the tool name and version**, **(2) how it was used and which parts of the paper, code, or figures were affected**, and **(3) how you verified the outputs** [[4]](#ref-ai-ec2026genai); [[5]](#ref-ai-helmy2025); [[8]](#ref-ai-plosai). Because generative and agentic models are non-deterministic, also decide whether to archive prompts, logs, model versions, and parameters whenever they are needed to audit or reproduce a methodological step [[4]](#ref-ai-ec2026genai).

<table>
<thead>
<tr>
<th>Type of AI assistance</th>
<th>Typical disclosure rule</th>
<th>Standard placement</th>
<th>What to state</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Basic spelling, grammar, or formatting</strong></td>
<td>Usually exempt (PLOS, DFG, EC ERA); optional or required at some ICMJE/Nature venues</td>
<td>Acknowledgments (if disclosed) + cover letter where required</td>
<td>Tool/version; confirmation edits stayed strictly editorial <a href="#ref-ai-ec2026genai">[4]</a>; <a href="#ref-ai-icmjeai">[6]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Substantive writing support, translation, or consistency checks</strong></td>
<td>Required (recommended for translation)</td>
<td>Acknowledgments (+ cover letter for ICMJE journals)</td>
<td>Tool/version, exact scope (e.g., post-review consistency check), and human audit <a href="#ref-ai-auslander2026">[1]</a>; <a href="#ref-ai-icmjeai">[6]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Analysis scripts, debugging, or unit tests</strong></td>
<td>Required (PLOS, EC ERA substantial use)</td>
<td>Methods (or Code Availability subsection)</td>
<td>Tool/version, affected scripts/tests, and how code was audited and benchmarked <a href="#ref-ai-auslander2026">[1]</a>; <a href="#ref-ai-ec2026genai">[4]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Illustrative schematics</strong> <em>(never primary data)</em></td>
<td>Required (verify journal allows illustrative AI art)</td>
<td>Relevant figure legend (+ Methods if workflow-relevant)</td>
<td>Tool/version, visual element generated, copyright compliance, accuracy check <a href="#ref-ai-icmjeai">[6]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
<tr>
<td><strong>Permitted supportive use in review</strong></td>
<td>Required for substantive support (where allowed)</td>
<td>Review form or decision letter</td>
<td>Permissible purpose, extent of support, and human ownership of merit judgment <a href="#ref-ai-dfg2026ai">[3]</a>; <a href="#ref-ai-ec2026genai">[4]</a>; <a href="#ref-ai-plosai">[8]</a></td>
</tr>
</tbody>
</table>

**Example: concrete AI-use disclosure notes**

**In Acknowledgments (language and consistency assistance):** During final revision, the authors used ChatGPT (GPT-4o, OpenAI) solely to check grammatical clarity for non-native English phrasing and to flag numerical inconsistencies across the main text, tables, and supplementary methods after co-author review. Every suggested edit was verified against the underlying analysis scripts by the corresponding author; all scientific ideas, interpretations, and conclusions are solely those of the authors.

**In Methods (computational pipeline assistance):** An LLM coding assistant (Claude 3.7 Sonnet, Anthropic) was used to draft unit tests for sample-label matching and to refactor plotting scripts in R (v4.4.1). All statistical tests were predefined by the authors and executed deterministically in R; every line of AI-assisted code was audited manually and verified against synthetic datasets with known ground-truth parameters before generating study results.

<a id="ai-lab-norms"></a>

## Setting shared norms in your lab

Silence is the worst lab AI policy. When a PI never brings up AI in lab meeting, trainees are left guessing whether a coding assistant is encouraged, tolerated, or an unspoken offense—and people who fear judgment hide legitimate uses instead of asking how to verify them.

Start with a candid group conversation rather than a top-down memo. Walk through two or three real tasks from your lab’s own work—debugging an expression script, triaging a methods paper, tightening a fellowship abstract—and examine a real failure together, like a hallucinated citation or a plausible script that silently drops missing values. Turn that discussion into short, living norms in your [lab manual](02-lab-manuals-and-shared-expectations.md#manuals-chapter), and record project-specific data or tool permissions in your [collaboration agreement](04-collaboration-authorship-and-credit.md#collaboration-chapter).

Three habits make lab-level norms stick:

- **Protect skill building, not just speed.** Relying on AI too early in a PhD or postdoc can erode the core skills—formulating hypotheses, checking statistical assumptions, debugging code, structuring an argument—needed to catch AI mistakes later [[1]](#ref-ai-auslander2026); [[5]](#ref-ai-helmy2025). Judge assistance by task-specific competence: looking up R syntax for a mixed model you understand differs from letting an LLM choose the model and interpret the biology. A group may adopt a local training norm—like having trainees draft their first Results or Discussion section themselves before using AI to critique clarity—as long as it’s framed as an educational choice for that lab, not a universal publishing ban.

- **Build a stigma-free disclosure culture.** Studies cited in the European Commission’s living guidelines show that disclosing AI writing help can unfairly lower perceived quality scores, pushing honest researchers toward underreporting [[4]](#ref-ai-ec2026genai). Both PLOS and the EC ERA Forum stress that honest disclosure must not be penalized [[4]](#ref-ai-ec2026genai); [[8]](#ref-ai-plosai). Model transparency in your own scripts and drafts, ask *“how did you verify this?”* rather than *“did you use AI?”*, and keep internal norms advisory and revisable outside hard integrity and confidentiality lines.

- **Provide safe tools and revisit the rules.** Telling a lab not to paste unpublished data into consumer chatbots works far better when you point them to your institution’s locally hosted or governed AI environment—and track which model versions the group relies on, since silent updates can shift behavior mid-project [[4]](#ref-ai-ec2026genai); [[5]](#ref-ai-helmy2025). Put a 15-minute AI-norms check on the lab calendar once or twice a year so your written guidance keeps pace with the tools your team actually uses [[5]](#ref-ai-helmy2025).

<a id="ai-checklist"></a>

**

NoteQuick check before you share or submit

- **Current policy checked:** I’ve verified the latest AI rules for our institution, funder, and target journal (or review invitation).

- **Human ownership intact:** Every hypothesis, statistical test choice, interpretation, and conclusion is ours; no AI tool is listed or cited as an author.

- **Outputs verified:** AI-assisted code was audited line by line and tested against deterministic benchmarks or synthetic controls; every cited paper was checked for both existence *and* actual content.

- **Data and images clean:** Primary data, statistical calculations, and biological images were never generated or altered by generative AI; all plots come from version-controlled scripts.

- **Confidentiality protected:** No clinical, identifiable, proprietary, or unpublished review material entered an unsecured public AI tool or an unconsented AI meeting note-taker.

- **Disclosure ready:** Any substantive AI use is documented with tool name/version, exact scope, and verification method in the right section (Methods, Acknowledgments, figure legend, cover letter, or review form).

<a id="ai-references"></a>

## References

1. <a id="ref-ai-auslander2026"></a>[Auslander, N. (2026). **Ten simple rules for responsible use of AI and LLMs in computational biology.** *PLOS Computational Biology*, 22(10), e1014882.](https://doi.org/10.1371/journal.pcbi.1014882)

2. <a id="ref-ai-crilly2025"></a>[Crilly, A., Malivert, A., Jørgensen, A. C. S., Heaney, C. E., Vera Gonzalez, G. I., Ghosh, M., Fernandez Perez, M., Mieskolainen, M. M., Azzouzi, M., & Li, Z. (2025). **Ten simple rules for navigating AI in science.** *PLOS Computational Biology*, 21(7), e1013259.](https://doi.org/10.1371/journal.pcbi.1013259)

3. <a id="ref-ai-dfg2026ai"></a>[Deutsche Forschungsgemeinschaft (DFG). (2026). **Guideline on the Use of Artificial Intelligence in the Review Process.** Form 4.04 (03/26).](https://www.dfg.de/)

4. <a id="ref-ai-ec2026genai"></a>[European Commission, Directorate-General for Research and Innovation, ERA Forum. (2026). **Living guidelines on the responsible use of generative AI in research.** Fourth edition, October 2026.](https://european-research-area.ec.europa.eu/)

5. <a id="ref-ai-helmy2025"></a>[Helmy, M., Jin, L., Alhossary, A., Mansour, T., Pellagrina, D., & Selvarajoo, K. (2025). **Ten simple rules for optimal and careful use of generative AI in science.** *PLOS Computational Biology*, 21(10), e1013588.](https://doi.org/10.1371/journal.pcbi.1013588)

6. <a id="ref-ai-icmjeai"></a>[International Committee of Medical Journal Editors (ICMJE). (n.d.). **Defining the Role of Authors and Contributors.** *ICMJE Recommendations*.](https://www.icmje.org/recommendations/browse/roles-and-responsibilities/defining-the-role-of-authors-and-contributors.html)

7. <a id="ref-ai-natureportfolioai"></a>[Nature Portfolio. (n.d.). **Artificial Intelligence (AI).** *Nature Portfolio Editorial Policies*.](https://www.nature.com/nature-portfolio/editorial-policies/ai)

8. <a id="ref-ai-plosai"></a>[PLOS. (n.d.). **Ethical Publishing Practice: Artificial Intelligence Tools and Technologies.** *PLOS One Editorial and Publishing Policies*.](https://journals.plos.org/plosone/s/ethical-publishing-practice)

9. <a id="ref-ai-smith2024llm"></a>[Smith, G. R., Bello, C., Bialic-Murphy, L., Clark, E., Delavaux, C. S., Fournier de Lauriere, C., van den Hoogen, J., Lauber, T., Ma, H., Maynard, D. S., Mirman, M., Mo, L., Rebindaine, D., Reek, J. E., Werden, L. K., Wu, Z., Yang, G., Zhao, Q., Zohner, C. M., & Crowther, T. W. (2024). **Ten simple rules for using large language models in science, version 1.0.** *PLOS Computational Biology*, 20(1), e1011767.](https://doi.org/10.1371/journal.pcbi.1011767)
