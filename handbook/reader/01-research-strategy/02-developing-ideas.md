<a id="quarto-document-content"></a> 

<a id="title-block-header"></a>

<a id="ideas-chapter"></a>

# Developing ideas

Plenty of good research ideas start with a small surprise—an observation that refuses to fit what you expected. From there, you sketch out possible explanations and look for a way to tell them apart, knowing the question itself will probably shift as you learn more.

You don’t have to start with data, either. An idea can just as easily begin with a conceptual puzzle or a model whose consequences you want to work through.

Following François Jacob, Itai Yanai and Martin Lercher call that exploratory, creative mode *night science*, in contrast to the systematic testing of *day science* [[3]](#ref-ideas-yanainight2019). In real projects, you move back and forth between the two as an unexpected result sparks a fresh idea or a loose hunch matures into something testable.

<a id="ideas-exploration"></a>

## Start with an observation

When something catches your eye, jot down what you actually saw and why it surprised you—and keep that observation separate from your first guess about what caused it. Saying “the processed images look brighter near the colony edge” points to something anyone can inspect. Jumping straight to “cells at the edge activate the pathway” smuggles in claims about cells, measurement, and mechanism. Those claims are fine as ideas to test later, but they shouldn’t replace the starting observation.

It’s completely valid to explore a dataset before settling on a hypothesis, as long as you understand what the assay actually measures and how the numbers were generated. Knowing the biology helps you spot when something looks genuinely odd, while knowing the method helps you tell whether the protocol itself could have created it [[7]](#ref-ideas-yanaiconversation2021).

Looking at the same data from several angles often pays off. A full distribution can expose structure that an average hides, and individual trajectories can show whether samples really change the same way over time. It’s also worth checking whether a pattern lines up with how or when samples were prepared and imaged—and if it shows up in processed data, going back to the raw files to make sure processing didn’t invent it. As Shoresh and Wong note, plots meant for exploring data do a different job from plots built to explain a finished finding [[2]](#ref-ideas-shoresh2012). ([Choosing a figure or table](../03-data-visualization/01-choosing-a-figure-or-table.md#display-chapter) walks through what different displays reveal.)

Holding too tightly to one hypothesis can make you miss obvious features right in front of you. On the flip side, slicing a dataset twenty different ways will eventually turn up patterns by pure chance. Weigh any extra exploration against what it could realistically teach you—you don’t need to inspect every possible view before moving on. Just keep a record of the plots, analysis choices, and exclusions that led to an idea, and label it honestly as an exploratory lead: the same pattern that suggested an idea can’t also serve as an independent test of it [[4]](#ref-ideas-yanaihypothesis2020).

<a id="ideas-connections"></a>

## Connections with other fields

Sometimes the clearest explanation for a puzzling pattern comes from outside your own corner of biology. If a reporter signal fades with distance from a colony’s edge, for instance, you might wonder whether an external nutrient is getting depleted before it reaches the center—a question where transport theory gives you a natural way to think about the problem [[5]](#ref-ideas-yanairenaissance2020).

Borrowing a model from another field only works if its assumptions fit your system. In the colony example, you’d need to ask which substance the model describes and whether changes in its supply could actually move the reporter signal. A textbook transport model might assume steady-state equilibrium, whereas your colonies are growing into a shifting nutrient gradient. Before leaning on a borrowed framework, check how it was derived and run it past someone who uses it regularly.

Loose metaphors are surprisingly useful early on. Saying “the colony’s center is being starved” can point you toward a productive idea long before you know which molecule is limiting [[6]](#ref-ideas-yanai2020). Before you design an experiment, though, translate the metaphor into a concrete statement: “A substance supplied from outside the colony reaches the center at a lower concentration, making the reporter dimmer there.” That wording immediately tells you what you still need to figure out—which substance could do this, and how it would affect the reporter.

At the same time, don’t let one neat story crowd out the other possibilities. Lower fluorescence in the center could mean less reporter per cell, a shift in reporter chemistry, fewer cells in the optical slice, or simply how the microscope collects light. The nutrient idea belongs on the table alongside those alternatives, not ahead of them.

<a id="ideas-conversation"></a>

## Discussing unfinished ideas

When you’re stuck or want a fresh angle, talk through the half-formed idea with someone you can think aloud with before you have a polished story [[11]](#ref-ideas-yanaitwo2024). A colleague who knows the assay will often spot a measurement trap in thirty seconds, while someone from another discipline may suggest a mechanism that wasn’t on your radar.

You don’t have to wait for the perfect conversation partner to get started, either. Writing out the argument, sketching it on a whiteboard, or imagining how a skeptical colleague would push back can expose gaps just as effectively—use whichever mode helps most at this stage [[9]](#ref-ideas-yanaiimprov2022).

Give a tentative idea a little breathing room before shooting it down. Ask what would have to be true for it to work, or whether a narrower version could explain what you saw. Once it has some shape, put your critical hat back on: does it clash with established evidence, and what alternatives haven’t you considered? Yanai and Lercher highlight this kind of constructive back-and-forth—building an idea up together without pretending it’s already proven [[9]](#ref-ideas-yanaiimprov2022).

**Developing a spatial question**

Suppose processed fluorescence images of bacterial colonies look brighter near their edges, with no mechanism or quantitative difference established yet.

<a id="ideas-worked-conversation"></a>**Conversation: from a plausible story to alternatives**

**Researcher:** Maybe cells near the edge get more nutrients, so the reporter is brighter there.

**Colleague:** Then we should look at how brightness changes with distance from the edge. Do we see the same pattern across different colonies?

**Researcher:** We could check that. Though the reporter might also behave differently where oxygen is more available—we haven’t checked its chemistry under these conditions.

**Colleague:** And are we sure the pattern actually follows the colony? If illumination is uneven, position in the image could matter. Colony thickness might change the recorded signal too.

**Researcher:** Let’s check the raw images first. Are the bright regions tied to colony edges, or do they sit in the same spot in the microscope’s field of view? If the pattern tracks the colonies and survives acquisition and processing checks, we can look into nutrient access and reporter chemistry.

After a discussion like that, take two minutes to note how the question shifted, where you still disagree, and who suggested what. Make sure you write down the alternatives you *don’t* favor too, so your notes don’t quietly preserve only your pet explanation.

<a id="ideas-reframing"></a>

## Questioning assumptions

When an observation doesn’t fit your expectation, put both on trial. An apparent contradiction might be a technical glitch, a subtle shift in conditions, or a hidden assumption about the biology—and an exciting, attractive finding deserves the exact same scrutiny. Gosling and Noordam warn against both habits: brushing aside data that clash with your hypothesis, and mistaking systematic error or ordinary noise for a discovery [[1]](#ref-ideas-goslingnoordam2022thesis).

It helps to spell out the specific assumption you’re relying on. In the colony example, it’s easy to assume that a brighter region means more reporter per cell. Yet a thicker region may simply pack more cells along the imaging path. Before you interpret brightness as a cellular difference, you have to account for how many cells are contributing to the signal.

When a problem feels stalled, step back and ask whether the facts already in front of you are enough to solve it or whether something is missing. You might need a concept from outside your field, as in the transport example, or you might have boxed yourself in with an unnoticed constraint—like assuming brightness has to reflect an intracellular change. Yanai and Lercher’s puzzle framework lays out these different ways of reframing a problem, even though you rarely know in advance which one will unlock it [[10]](#ref-ideas-yanaipuzzle2022).

One sharp way to surface hidden assumptions is to build the strongest case *against* your favorite idea. What would a careful critic say you missed, and which observation would be hardest to explain under your model? Yanai and Lercher suggest imagining a future paper that challenges your project—use that thought experiment to generate genuine alternatives, then check whether they actually fit the evidence [[8]](#ref-ideas-yanaicontradictions2021).

<a id="ideas-next-check"></a>

## What to check next

Let your biggest uncertainty decide the next step before you design a full experiment. If you don’t yet know how the reporter behaves under your conditions, read up on its chemistry and check it first. If the observation holds up but several explanations still fit, work out what each one predicts. You don’t need a finished theory to move forward, as long as you can say clearly what your next check will tell you.

In the colony example, the conversation leads straight to a short working note.

<a id="ideas-worked-note"></a>**Idea note: does the spatial pattern belong to the sample?**

**Starting observation:** Processed fluorescence images look brighter near colony edges. This is a visual impression from images, not a validated estimate of reporter abundance per cell.

**Developed idea:** A substance supplied from outside the colony may reach the center at a lower concentration and change the reporter signal. We can measure how brightness varies with distance from the edge.

**Alternatives to retain:** Reporter chemistry could vary with local conditions, colony thickness could alter the recorded signal, or uneven illumination and background subtraction could create the pattern. None of these is ruled out yet.

**Next check:** Inspect raw images, acquisition metadata, and processing settings to see whether the pattern exists before processing and tracks colony position rather than field-of-view position. Also check what the reporter actually responds to under these conditions.

**Decision after that check:** If acquisition or processing explains the pattern, sort that out before making any biological interpretation. If the pattern genuinely follows the colonies, compare what the remaining explanations predict—still making sure we know what the reporter measures before picking a biological test.

Once you’re ready for the next experiment, [compare the predictions of the remaining explanations](03-connecting-questions-models-and-experiments.md#models-predictions).

<a id="ideas-references"></a>

## References

1. <a id="ref-ideas-goslingnoordam2022thesis"></a>[Gosling, P., & Noordam, B. (2022). **Mastering Your PhD: Survival and Success in the Doctoral Years and Beyond.** 3rd ed. Springer Nature Switzerland AG. Chapter 4, pp. 23–28.](https://doi.org/10.1007/978-3-031-11417-5)

2. <a id="ref-ideas-shoresh2012"></a>[Shoresh, N., & Wong, B. (2012). **Data exploration.** *Nature Methods*, 9, 5.](https://doi.org/10.1038/nmeth.1829)

3. <a id="ref-ideas-yanainight2019"></a>[Yanai, I., & Lercher, M. (2019). **Night science.** *Genome Biology*, 20, 179.](https://doi.org/10.1186/s13059-019-1800-6)

4. <a id="ref-ideas-yanaihypothesis2020"></a>[Yanai, I., & Lercher, M. (2020a). **A hypothesis is a liability.** *Genome Biology*, 21, 231.](https://doi.org/10.1186/s13059-020-02133-w)

5. <a id="ref-ideas-yanairenaissance2020"></a>[Yanai, I., & Lercher, M. (2020b). **Renaissance minds in 21st century science.** *Genome Biology*, 21, 67.](https://doi.org/10.1186/s13059-020-01985-6)

6. <a id="ref-ideas-yanai2020"></a>[Yanai, I., & Lercher, M. J. (2020c). **The two languages of science.** *Genome Biology*, 21, 147.](https://doi.org/10.1186/s13059-020-02057-5)

7. <a id="ref-ideas-yanaiconversation2021"></a>[Yanai, I., & Lercher, M. (2021a). **The data-hypothesis conversation.** *Genome Biology*, 22, 58.](https://doi.org/10.1186/s13059-021-02277-3)

8. <a id="ref-ideas-yanaicontradictions2021"></a>[Yanai, I., & Lercher, M. (2021b). **Novel predictions arise from contradictions.** *Genome Biology*, 22, 153.](https://doi.org/10.1186/s13059-021-02371-6)

9. <a id="ref-ideas-yanaiimprov2022"></a>[Yanai, I., & Lercher, M. (2022a). **Improvisational science.** *Genome Biology*, 23, 4.](https://doi.org/10.1186/s13059-021-02575-w)

10. <a id="ref-ideas-yanaipuzzle2022"></a>[Yanai, I., & Lercher, M. J. (2022b). **What puzzle are you in?** *Genome Biology*, 23, 179.](https://doi.org/10.1186/s13059-022-02748-1)

11. <a id="ref-ideas-yanaitwo2024"></a>[Yanai, I., & Lercher, M. J. (2024). **It takes two to think.** *Nature Biotechnology*, 42, 18–19.](https://doi.org/10.1038/s41587-023-02074-2)
