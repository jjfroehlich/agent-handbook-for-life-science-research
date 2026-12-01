<p align="center">
  <img src="./images/agent-handbook-for-life-science-research_banner.jpg" width="900" alt="Scientific work header illustration" />
</p>

# Agent Handbook and Skills for Life Science Research

A 48-chapter handbook and 10 portable agent skills for everyday research practice. Synthesized from 348 sources and inspired by [awesome-life-science-resources](https://github.com/jjfroehlich/awesome-life-science-resources). The handbook provides explanations, examples, and references; the skills apply them inside your agent system. 

Read the handbook: [HTML](https://jjfroehlich.github.io/agent-handbook-for-life-science-research/handbook/) · [PDF](handbook/life-science-research-handbook.pdf) · [Install the skills](#install-and-use)

## Skills and handbook coverage

The 10-part handbook and the task skills below cover the same core stages of a research project:

| Skill | Used for |
| --- | --- |
| [`research-strategy-and-project-design`](skills/research-strategy-and-project-design/SKILL.md) | Develop research questions, hypotheses, and experimental designs, and set go/no-go criteria. |
| [`literature-reading-and-synthesis`](skills/literature-reading-and-synthesis/SKILL.md) | Read papers critically, evaluate evidence, and compare findings across studies. |
| [`data-visualization-and-figures`](skills/data-visualization-and-figures/SKILL.md) | Choose plots, show uncertainty, and improve scientific images and multi-panel figures. |
| [`scientific-writing`](skills/scientific-writing/SKILL.md) | Plan, draft, and revise manuscripts, thesis chapters, abstracts, and figure legends. |
| [`scientific-communication`](skills/scientific-communication/SKILL.md) | Prepare talks, slides, posters, chalk talks, and explanations for varied audiences. |
| [`grant-writing`](skills/grant-writing/SKILL.md) | Select funding schemes, draft Specific Aims and budgets, and prepare for interviews. |
| [`publishing-and-peer-review`](skills/publishing-and-peer-review/SKILL.md) | Choose journals, prepare submissions, review papers, and draft reviewer rebuttals. |
| [`career-development`](skills/career-development/SKILL.md) | Compare career paths, advisors, and labs, and refine CVs, applications, and interviews. |
| [`mentoring-management-and-lab-culture`](skills/mentoring-management-and-lab-culture/SKILL.md) | Improve mentoring, delegation, lab policies, feedback, and team collaboration. |
| [`scientific-feedback`](skills/scientific-feedback/SKILL.md) | Get an integrated critique of a manuscript, talk, poster, grant proposal, or lab policy. |
| [`life-science-research-handbook`](skills/life-science-research-handbook/SKILL.md) | Local handbook reference consulted by the task skills (auto-triggering disabled where supported). |

## Install and use

Ask your agent to install the repository directly:

```text
Please install the skills from https://github.com/jjfroehlich/agent-handbook-for-life-science-research
```

Alternatively, copy one or more folders from `skills/` into your agent's skill directory. Once installed, the task skills trigger automatically when you ask for help, for example:

- *"Critique my Specific Aims page before NIH submission and flag weak hypotheses."*
- *"Suggest a clearer plot for these nested mouse-and-cell replicate measurements."*
- *"Help me structure a point-by-point response to Reviewer 2's concern about controls."*

## Limitations

- The handbook and skills are experimental; treat them as a starting point only.
- Might have missing context or overgeneralized advice.
- Cannot replace advice from mentors, collaborators, and domain experts.

## Related work

Other skill collections cover research workflows or scientific writing—including [Imbad0202 academic research skills](https://github.com/Imbad0202/academic-research-skills), [K-Dense-AI science-superpowers](https://github.com/K-Dense-AI/science-superpowers), [John Kitchin research skills](https://github.com/jkitchin/skillz/tree/main/skills/research), and [K-Dense-AI scientific writer](https://github.com/K-Dense-AI/claude-scientific-writer/tree/main). Bioinformatics-focused collections include [GPTomics bioSkills](https://github.com/GPTomics/bioSkills), [ClawBio skills](https://github.com/ClawBio/ClawBio/tree/main/skills), [Google DeepMind science-skills](https://github.com/google-deepmind/science-skills), and [K-Dense-AI scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills).

## Repository layout

Each skill is a self-contained folder with a `SKILL.md` entry point plus supporting references, checklists, and examples.

```text
README.md
LICENSE
images/                               # README illustrations
handbook/                             # Reading edition; can be served online
  index.html
  life-science-research-handbook.pdf
  handbook-index.json                 # Chapter paths and section identifiers
  reader/                             # Agent-readable Markdown chapters
  ...                                 # HTML chapters and supporting assets
skills/
  <task-skill>/                       # Ten task skills
    SKILL.md
    references/
    checklists/
    examples/
  life-science-research-handbook/     # Local reference package for the task skills
    SKILL.md
    agents/openai.yaml                # Disables automatic triggering
    references/handbook/              # Complete local handbook edition
```

## License

MIT. See [LICENSE](./LICENSE).
