<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="models-chapter"></a>

# Connecting questions, models and experiments

Before you try to explain a biological pattern, you often need to pin down what the pattern actually looks like: when the response appears, how much it varies, and whether it repeats reliably. Once you have a few candidate explanations, the real design work starts—picking a comparison where those explanations predict different outcomes, and checking that your assay can actually resolve the difference.

<a id="models-question"></a>

## Defining the question

It helps to keep four pieces straight when you’re framing a study. The *question* names what you want to learn. A *hypothesis* proposes a possible answer, while a *model* spells out how that explanation works and what it assumes. A *prediction* states what you should observe if the model and its assumptions hold [[5]](#ref-models-phillips2015theory). A statistical test can tell you whether two conditions differ, yet that difference can still fit several completely different biological explanations [[4]](#ref-models-makin2019).

Carefully describing a response over time is genuinely valuable even before you have a mechanism in hand. You just need to be clear about which population you’re describing, what you’re measuring, and how you’re sampling it. When an unexpected pattern pops up, understanding how the method itself could create it is just as important as knowing the biology. As Yanai and Lercher argue, strong projects move back and forth between exploration and hypothesis testing as the work matures—neither has to come first, and both rest on assumptions about the system and the readout [[7]](#ref-models-yanaiconversation2021).

Separating what you observed from what you think it means saves a lot of confusion later. Seeing higher reporter fluorescence in dense cultures is an observation. Calling it “cell-to-cell communication” is already an explanation. A broad question like “Do these cells communicate?” hides all the decisions that matter—which cells, which response, under what conditions, and what would actually count as communication. A sharper question asks whether something in medium conditioned by dense cultures boosts a recipient population’s reporter response even after a depleted nutrient is put back.

Informal shorthand like “the cells warn their neighbors” is fine for brainstorming a mechanism [[6]](#ref-models-yanai2020). Once you’re ready to test it, though, translate it into something experimental: does a factor released by one population change the response of another? That immediately forces you to design conditions that separate the factor’s action from everything else that changed in the medium.

It’s just as important to separate your biological model from your measurement assumptions. The biological model describes what drives the response in the organism. Your measurement assumptions explain why your readout tracks that response—whether fluorescence truly reflects promoter activity, whether a fluorescent tag perturbs the protein, or whether your sample represents the population you care about. A razor-sharp measurement of the wrong proxy gives you a reproducible result that still misses the biological question [[2]](#ref-models-jose2020illusions).

<a id="models-predictions"></a>

## Comparing predictions

<a id="fig-strong-inference"></a>

![Decision diagram showing Hypothesis A (predicts X) and Hypothesis B (predicts Y) feeding into a decisive experiment with positive and negative controls, branching into three distinct outcomes: Clean split (X or Y, rules out one model), Imprecise or ambiguous (increase power or refine readout), and Technical failure (troubleshoot rather than treating as biological evidence).](../../assets/images/diagram-strong-inference.png)

<a id="fig-strong-inference-caption-0ceaefa1-69ba-4598-a22c-09a6ac19f8ca"></a>

Figure 1: Strong inference designs an experiment whose outcomes separate competing hypotheses—while keeping technical failures and imprecise estimates distinct from evidence against a biological model. Original schematic diagram.

Put a small set of plausible models on paper, making sure to include at least one serious challenger to your favorite idea. For each model, work out what should happen under your planned intervention and why. Vague predictions like “expression will change” rarely separate competing ideas. Direction, timing, dose dependence, or the shape of a response curve often splits models that predict the exact same endpoint. If your models make overlapping predictions under the current setup, adjust the conditions or measure a different feature before calling the experiment a discriminating test [[8]](#ref-models-yanaicontradictions2021).

A model can start as a plain verbal mechanism or a whiteboard sketch. Math earns its keep when it exposes a hidden assumption or sharpens a prediction that words leave fuzzy—for example, when two mechanisms both predict an increase but disagree on how the response scales with concentration. Before building an elaborate model, though, check whether the predicted gap between models is actually larger than your assay’s noise and resolution. Adding equations won’t rescue an experiment whose competing models stay indistinguishable under the conditions you can measure [[5]](#ref-models-phillips2015theory).

Explaining data you already have is useful work—it often exposes missing pieces and points to the next comparison. Still, a model tuned to fit an existing dataset hasn’t passed an independent predictive test yet. Keep track of which observations shaped the model, and pick a fresh prediction to test on new data or held-out observations. Sometimes theory leads the experiment, and sometimes a surprising result forces a better theory [[5]](#ref-models-phillips2015theory).

<a id="models-medium-example"></a>**Example: a proposed test of conditioned medium**

Consider a bacterial strain carrying a promoter reporter. At a fixed sampling time, background-corrected fluorescence per viable cell is higher after exposure to cell-free medium conditioned by dense cultures than after fresh medium. A nutrient, N, is also lower in the conditioned medium. So far, those observations establish neither a secreted signal nor its mechanism.

Suppose we compare two simple models. In Model A, N depletion alone drives the increase. In Model B, an extracellular factor released by the donor cells drives it, N depletion has no effect on its own, and the factor acts independently of N over the tested range. We can compare four conditions in recipient cultures started at the same density. Here “Baseline” means no increase relative to fresh medium, and the table lists predictions rather than results.

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Proposed condition</th>
<th>Model A: N depletion</th>
<th>Model B: N-independent factor</th>
</tr>
</thead>
<tbody>
<tr>
<td>Fresh medium</td>
<td>Baseline</td>
<td>Baseline</td>
</tr>
<tr>
<td>Untreated conditioned medium</td>
<td>Increased response</td>
<td>Increased response</td>
</tr>
<tr>
<td>Fresh medium with N lowered to the measured conditioned-medium level</td>
<td>Increased response</td>
<td>Baseline</td>
</tr>
<tr>
<td>Conditioned medium with N restored to the fresh-medium level</td>
<td>Baseline</td>
<td>Increased response</td>
</tr>
</tbody>
</table>

Both models predict an increase in untreated conditioned medium, so that comparison on its own can’t tell them apart. They diverge on the two conditions where N is manipulated. Keep in mind that this table only tests these two simple accounts: if the response rises in both N-manipulated conditions, neither model explains the full pattern. Multiple causes or an interaction might be at play, though that outcome alone wouldn’t prove two mechanisms coexist.

<a id="models-assumptions"></a>

## Assumptions and controls

Every experimental perturbation touches more than one thing, so ask what else your intervention might be changing. Deleting a gene can trigger genetic compensation, and adding a small molecule can alter growth, uptake, or the reporter itself. A loss-of-function phenotype supports a role for the gene in the response, without telling you how it acts. Likewise, reconstituting a behavior from purified components shows what those parts *can* do together in a tube—it doesn’t prove the intact organism uses that same mechanism [[2]](#ref-models-jose2020illusions).

Proxies come with a built-in trade-off: a substitute has to act enough like the real target to support your inference without disturbing the system you’re trying to watch. A harmless, well-tolerated proxy may never enter the interactions you care about, whereas a faithful proxy may perturb them. An unexpected result can come from an interaction the proxy itself introduced rather than from the native biology. Studying an isolated part can also strip away interactions that govern how it behaves inside a living cell. Simulations face a parallel limit: they show what follows from a chosen set of assumptions and help you plan comparisons, without showing that the living system actually obeys those assumptions [[2]](#ref-models-jose2020illusions).

In the conditioned-medium example, Model B’s prediction only holds if restoring N leaves the putative extracellular factor intact and active. If adding N destabilizes the factor or blocks its uptake, losing the response after N restoration would fit *both* explanations. On the flip side, depleting a nutrient can shift recipient physiology and reporter synthesis. Dividing fluorescence by viable-cell count corrects for cell number, not for those broader physiological changes, so you’ll want to keep raw fluorescence, viable-cell counts, and growth curves right alongside the ratio.

Good controls each check a specific failure mode. A negative control catches background signal or handling effects, while a positive control confirms that your assay can still respond in the medium you’re testing. Neither one can tell you whether an unidentified factor survived a manipulation. If you have no way to verify that the factor stays active after restoring N, a drop in response will leave its role open.

<a id="models-design"></a>

## Designing the experiment

Before running the experiment, get crystal clear on what’s independently sampled or assigned to each treatment. Measuring thousands of cells from a single culture nails down that one culture’s mean, but it can’t substitute for independent cultures when your question is about variation across cultures. Split samples can give you powerful paired comparisons as long as you keep that pairing in the analysis. Just as important, test the direct contrast that actually answers your question: getting a significant response in one condition and a non-significant response in another doesn’t establish that the two conditions differ from each other [[4]](#ref-models-makin2019).

Try to keep treatment groups matched in handling, timing, and measurement, and calibrate the assay so you know how a systematic error could sneak through repeated runs [[1]](#ref-models-goslingnoordam2022thesis). A second method earns its place when it guards against a *different* source of error—simply re-labeling the same proxy usually carries the same blind spot forward. A single well-executed approach is plenty for a bounded claim, so add a second technique to close a real uncertainty rather than to pad a method count [[2]](#ref-models-jose2020illusions).

Watch out for hidden confounding in your schedule. If you run all treated cultures on Monday and all controls on Tuesday, your treatment effect is permanently tangled with whatever drifted between days—and measuring more cells on each day just gives you a very precise estimate of that tangle. Running both conditions on each day gives you a clean within-day comparison instead. Random allocation protects against systematic assignment bias, while blinding solves a different problem, such as subtly scoring borderline cells more generously when you’re hoping a treatment worked [[4]](#ref-models-makin2019). Of course, neither randomization nor blinding can rescue an assay that measures the wrong quantity.

<a id="models-plan-example"></a>**Experimental plan for the medium comparison**

**Question:** Does N depletion account for the reporter increase, or does activity remain after N restoration?

**Manipulations:** We’ll prepare the four medium conditions from the prediction table and verify N concentration afterward, matching pH, added volume and vehicle, exposure time, and recipient starting density across all four.

**Measurement:** At the fixed sampling time, we’ll record background-corrected reporter fluorescence and viable-cell count separately, then compute fluorescence per viable cell. Tracking growth alongside them will flag physiological shifts that could complicate the ratio.

**Sampling and allocation:** We’ll grow independent donor cultures and split each conditioned-medium batch between untreated and N-restored conditions, using independent recipient cultures and spreading all four conditions across every experimental batch. Donor pairing and recipient identity stay in the analysis—extra aliquots aren’t extra donor cultures.

**Assay checks:** Every medium matrix gets a reporter-free background control and a validated reporter-inducing positive control, plus a recipient viability check. Those checks confirm detection and recipient competence, though they can’t confirm whether an unknown factor survived N restoration.

**Analysis and decision:** The primary analysis estimates three direct contrasts: N-lowered fresh medium vs. fresh medium, N-restored conditioned medium vs. untreated conditioned medium (preserving donor pairing), and N-restored conditioned medium vs. fresh medium. Sample size is set from pilot variation and the smallest difference that separates the predictions. Primary comparisons, sampling time, and exclusion criteria are locked in before the discriminating experiment, and any extra analyses are logged as exploratory.

**Assumption that could defeat the test:** Restoring N might interfere with the extracellular factor. If we can’t rule that out, an A-like result still leaves an N-dependent extracellular mechanism on the table. A B-like result would justify purifying or identifying the active component and testing it with an orthogonal method—it wouldn’t by itself establish direct promoter regulation.

**When you cannot check the key assumption.** Suppose the factor hasn’t been identified yet, so there’s no way to measure its activity independently after restoring N. You have two honest choices: develop that check first, or run the medium comparison now just to see whether restoring N changes the reporter response. If you take the second route and the response disappears, two explanations remain open—either N depletion drove the increase, or restoring N interfered with the factor. Decide up front whether learning about the reporter response alone is worth the run, or whether you need a different design to split the two models. Repeating the same ambiguous experiment with tighter error bars won’t settle which explanation is right.

<a id="models-results"></a>

## Interpreting negative and inconclusive results

A result only challenges your preferred model if the manipulation actually worked and the assay could detect the predicted effect. Check both whether the data agree or disagree with what you hoped to see. As KamounLab emphasizes, a failed control, a failed manipulation, and an imprecise estimate are three different problems that call for three different next steps [[3]](#ref-models-kamounlab2021failed).

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr>
<th>Possible outcome</th>
<th>What it establishes</th>
<th>Next action</th>
</tr>
</thead>
<tbody>
<tr>
<td>The manipulation and assay checks pass; the estimated response is precise enough to exclude the increase predicted by the model</td>
<td>Evidence against that prediction under the tested conditions</td>
<td>Revise the model or its stated domain; develop a new discriminating prediction</td>
</tr>
<tr>
<td>The positive control fails in the experimental matrix</td>
<td>The absent response cannot distinguish biological absence from detection failure</td>
<td>Diagnose the assay or matrix before interpreting the biological comparison</td>
</tr>
<tr>
<td>The manipulation did not achieve its intended change</td>
<td>The proposed intervention was not tested</td>
<td>Repair or replace the manipulation</td>
</tr>
<tr>
<td>The checks pass, but uncertainty allows both little response and the predicted increase</td>
<td>The data do not resolve the relevant difference</td>
<td>Improve precision or choose a contrast with better separated predictions</td>
</tr>
</tbody>
</table>

A non-significant *p*-value by itself can’t tell those four outcomes apart. Start by defining the effect size that actually matters for your prediction, then compare your estimate and its uncertainty interval against that threshold [[4]](#ref-models-makin2019). A tight interval around zero can rule out an effect of that size under your conditions, even though it never proves an exact zero everywhere. If you plan to use an equivalence test or another formal absence test, pick the procedure, its assumptions, and its threshold before looking at the outcome. ([Showing observations and uncertainty](../03-data-visualization/02-showing-observations-and-uncertainty.md#uncertainty-effects) covers estimates and intervals in detail.)

<a id="models-update"></a>

## Revising the explanation

Suppose the conditioned-medium experiment comes back matching Model B. That tells you simple N depletion isn’t enough to explain the response, while leaving the factor’s identity and how it acts on the reporter for the next stage of work.

Often the data surprise you and point toward a model you hadn’t thought of. Write down clearly which explanation emerged *after* seeing the results, then test one of its predictions on fresh observations you didn’t use to build it. When a result contradicts your favorite model, check for technical problems first—and if the measurements hold up, update the model rather than tweaking analyses or dropping data points until they behave [[8]](#ref-models-yanaicontradictions2021).

<a id="models-references"></a>

## References

1. <a id="ref-models-goslingnoordam2022thesis"></a>[Gosling, P., & Noordam, B. (2022). **Mastering Your PhD: Survival and Success in the Doctoral Years and Beyond.** 3rd ed. Springer Nature Switzerland AG. Chapters 4–5.](https://doi.org/10.1007/978-3-031-11417-5)

2. <a id="ref-models-jose2020illusions"></a>[Jose, A. M. (2020). **Philosophy of Biology: The analysis of living systems can generate both knowledge and illusions.** *eLife*, 9, e56354.](https://doi.org/10.7554/eLife.56354)

3. <a id="ref-models-kamounlab2021failed"></a>[KamounLab. (2021). **What’s a failed experiment?** *Medium*, 11 October.](https://kamounlab.medium.com/whats-a-failed-experiment-7ea66fd96f8)

4. <a id="ref-models-makin2019"></a>[Makin, T. R., & Orban de Xivry, J.-J. (2019). **Science Forum: Ten common statistical mistakes to watch out for when writing or reviewing a manuscript.** *eLife*, 8, e48175.](https://elifesciences.org/articles/48175)

5. <a id="ref-models-phillips2015theory"></a>[Phillips, R. (2015). **Theory in Biology: Figure 1 or Figure 7?** *Trends in Cell Biology*, 25(12), 723–729.](https://doi.org/10.1016/j.tcb.2015.10.007)

6. <a id="ref-models-yanai2020"></a>[Yanai, I., & Lercher, M. (2020). **The two languages of science.** *Genome Biology*, 21, 147.](https://doi.org/10.1186/s13059-020-02057-5)

7. <a id="ref-models-yanaiconversation2021"></a>[Yanai, I., & Lercher, M. (2021). **The data-hypothesis conversation.** *Genome Biology*, 22, 58.](https://doi.org/10.1186/s13059-021-02277-3)

8. <a id="ref-models-yanaicontradictions2021"></a>[Yanai, I., & Lercher, M. (2021). **Novel predictions arise from contradictions.** *Genome Biology*, 22, 153.](https://doi.org/10.1186/s13059-021-02371-6)
