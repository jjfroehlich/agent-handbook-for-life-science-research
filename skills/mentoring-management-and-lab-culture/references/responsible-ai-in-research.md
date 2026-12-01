# Responsible AI In Research

Use this guide when drafting lab AI guidelines, reviewing AI-assisted research or coding workflows, setting disclosure norms, or triaging confidentiality and agentic-AI risks.

## Evolving-guidelines rule

AI capabilities and governance shift rapidly. Treat general guidance as a baseline, and always verify current **institutional, funder, and target-journal policies** before starting work or submitting outputs—binding legal, institutional, funder, and venue rules take precedence. When a venue policy is silent or ambiguous on a use case, ask the editor or sponsor and disclose transparently.

## Risk-tier triage

| Risk tier | Typical research tasks | Required guardrails |
|---|---|---|
| **Low** | Syntax recall for decisions already made, code documentation, grammar/idiomatic English polishing (including ESL support), outlining to break blank-page inertia, public-data exploration. | Verify against primary docs or execution; check venue copyediting rules; proofread for subtle meaning drift. |
| **Moderate** | Drafting unit tests and input assertions, refactoring/translating code, literature triage/grey-literature discovery, late-stage manuscript cross-section consistency checks, consented meeting summaries. | Require independent verification of every test, bug fix, citation, and summary; exhaust human review before consistency checks; secure consent and strip confidential content for meetings. |
| **High / Prohibited** | Creating or altering primary data or publication figures; delegating statistical test selection or calculations; listing AI as an author; uploading peer-review/grant-review materials or sensitive data to public LLMs; delegating merit judgment; embedding hidden prompts to steer AI review. | **Do not delegate.** Run all data processing, statistics, and figures through deterministic, version-controlled scripts. Keep authorship and peer-review judgment strictly human. |

## Human checkpoints for LLM and agentic workflows

1. **Scope before use:** Define which project stages will use AI and skip AI when it adds little scientific value or erodes core skills.
2. **Defeat the halo effect and sycophancy:** Fluent prose hides subtle directional, numerical, and attribution errors. Verify both the **existence and actual content** of every AI-suggested citation or summary against the primary paper; never cite an AI summary without reading the source.
3. **Audit research code line by line:** Treat LLM code as untrusted input from an anonymous contributor. Run deterministic scripts in version control, test against reconstructed input-output pairs, and check domain edge cases (gene ID conversions, sample-label mismatches, missing metadata, genome versions, batch effects, multiple-testing corrections).
4. **Constrain agentic AI:** Delegation to an autonomous coding or research agent never transfers scientific or legal accountability. Enforce least-privilege filesystem/repository permissions, sandbox execution, explicit human validation checkpoints, and license/IP checks before committing or opening external contributions.
5. **Log for reproducibility:** Because generative models are stochastic and update silently, record platform, model version, dates, and key prompts or logs whenever AI shapes analysis or interpretation.

## Confidentiality tiers and third-party AI tools

Treat every input to an external LLM as potentially persistent and shareable:

- **Protect (never upload to public/third-party LLMs):** Raw sequences, clinical/patient records, personally identifiable data, proprietary/dual-use material, and unpublished peer-review manuscripts or grant proposals—use only locally hosted or explicitly authorized, institutionally governed tools with verified non-training and legal privacy assurances. Legacy confidentiality agreements still apply even if they predate AI.
- **Obtain permissions:** Unpublished drafts, preliminary results, code, or novel ideas require explicit collaborator and institutional consent before external AI use.
- **Use responsibly:** Non-sensitive queries (package discovery, terminology, isolated syntax debugging).
- **Third-party AI note-takers:** Inform participants before enabling AI meeting bots, obtain consent, exclude confidential scientific discussions, disable external bots during sensitive reviews, and have participants verify minutes. Alert collaborators when their third-party AI tools pose confidentiality risks to your shared work.

## Stigma-free lab norms, disclosure, and trainee development

- **Disclosure threshold:** Disclose **substantial AI use**—any use shaping human judgment, results, meaning, or interpretation—naming the platform, version, role, and verification/oversight strategy. Purely technical editorial aid (spellcheck, grammar, formatting) generally does not require disclosure unless venue rules require it; when in doubt, disclose.
- **No-stigma culture:** Stigmatizing honest disclosure drives hidden use. Provide career-stage-appropriate AI training, encourage open discussion of what worked and failed, and supply governed secure tools so lab members are not pushed toward consumer chatbots.
- **Protect trainee competence:** Reject "vibe-coding" (accepting code because it runs or makes nice plots). Require trainees to build independent algorithmic and analytical mastery before incorporating AI-generated code into research outputs, while supporting equitable language polishing where permitted.

## Anti-patterns

- Prompting an LLM to smooth plots, remove outliers, rescale axes, or iteratively test statistical models until significance appears.
- Assuming a real DOI means the AI's summary of that paper is accurate.
- Letting industry coding norms justify unverified AI coding by research trainees.
- Allowing unannounced AI meeting bots to record confidential lab or collaborator discussions.
- Embedding invisible or hidden instructions in proposals or manuscripts to manipulate AI-assisted screening.

## Lab-manual AI policy mini-template

```markdown
## Lab AI Policy (Draft — Review Annually)
- **Precedence:** Current institutional, funder, and target-journal AI policies override this section.
- **Approved tools & data tiers:** Use [institutionally governed tool] for unpublished drafts/code (with co-author consent). Never upload clinical, personal, raw sequence, proprietary, or peer-review material to public LLMs.
- **Analysis & code:** All data processing, statistics, and figures run in deterministic, version-controlled scripts. Researchers must understand and audit every line of AI-assisted code; no vibe-coding.
- **Agentic workflows:** Require least-privilege access and human checkpoints before data writes or external submissions.
- **Meetings:** Obtain participant consent before using AI note-takers; disable bots for confidential discussions.
- **Disclosure & culture:** Disclose substantial AI use (tool, version, role, verification) without stigma. Log versions/prompts when reproducibility depends on them.
```

For deeper background and worked scenarios, see handbook chapter `C44` via `references/handbook-access.md`.
