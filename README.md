# Kiss Research

**English** | [简体中文](README.zh-CN.md)

A personal skill for paper research, writing, review, and revision. Start from the current stage, keep the argument connected to evidence, and make analysis and figures traceable.

## Workflow

```text
Research goal + related studies
              ↓
Workspace data check + summaries + baseline
              ↓
Outline approval → analysis and writing
                            ↓
                       Review ⇄ Revise
                            ↓ manuscript ready
Journal selection → target approval → official requirements → adaptation
```

If the data cannot answer the question, return to the research goal. Obtain outline approval before drafting a full manuscript. Discuss major changes to the question or design; continue ordinary authorized work without repeated confirmation.

## What it standardizes

- **Clear arguments:** connect questions, concepts, measurements, methods, findings, and conclusions.
- **Natural academic prose:** replace empty transitions, repetitive summaries, and self-praise with specific findings and explanations.
- **Recent, grounded literature:** prioritize the most recent three years; retain necessary foundational theory, original methods, and directly relevant earlier studies. Distinguish metadata checks, abstract/full-text reading, and claim support.
- **Readable figures:** draw.io for inclusion/exclusion and similar flow diagrams; Python for every statistical plot, including results computed in R.
- **Stepwise analysis:** main.py, step01.py, step02.py, and matching QC/results. Python invokes R when needed.
- **Proportionate review:** actionable comments, preserved versions, and explicit completion criteria, without endlessly adding models or checks.
- **Journal adaptation:** obtain and save official instructions after target approval, then adapt and verify the manuscript.

## Repository layout

```text
kiss-research/
├── README.md                         English landing page
├── README.zh-CN.md                   Chinese landing page
├── SKILL.md                          English runtime entry
├── SKILL.zh-CN.md                    Chinese counterpart
├── agents/openai.yaml                Display metadata
└── references/
    ├── research-writing.md           Research and writing
    ├── research-writing.zh-CN.md
    ├── analysis-figures.md           Data, code, QC, and figures
    ├── analysis-figures.zh-CN.md
    ├── review-journal.md             Review, revision, and journals
    └── review-journal.zh-CN.md
```

[Read the skill](SKILL.md) · [Research and writing](references/research-writing.md) · [Analysis and figures](references/analysis-figures.md) · [Review and journals](references/review-journal.md)

SKILL.md is the entry loaded by the host. Chinese counterparts describe the same rules and link to Chinese references; they are not additional skills. Use the requested conversation and manuscript language; an English homepage does not require English papers.

## Use

This is an **instruction-only skill**, not a ready-made statistical pipeline. It guides the assistant in building and checking the actual study's code and outputs. No paper data, completed analyses, example results, or prewritten main.py are bundled.

For local review, ask your assistant to read this repository's SKILL.md by its workspace path. That does not install it.

Once this repository has been published, a Codex environment with the built-in installer can use:

```text
Use $skill-installer to install the skill from https://github.com/yueritian/kiss-research.
```

After installation:

```text
Use $kiss-research to evaluate this research question and the data in my workspace.
First check closely related studies and data support. Present a clear outline
for approval before drafting the full paper.
```

For a review-only task:

```text
Use $kiss-research to review this manuscript objectively. Report actionable
issues and the scope checked; do not edit the manuscript or analysis files.
```

Host support and installation locations can vary. See the [official Codex skills guide](https://learn.chatgpt.com/docs/build-skills) for current setup instructions.

## Research project layout

The four-folder requirement applies to **a paper's project**, not to this skill repository:

```text
paper-project/
├── data/                  Source material and processed data
├── code/
│   ├── main.py            Pipeline and selected-step entry
│   ├── step01.py
│   └── step02.py
├── qc/
│   ├── step01/
│   └── step02/
└── result/
    ├── step01/
    ├── step02/
    └── delivery/          Manuscripts, reviews, references, journal instructions
```

Each code/stepNN.py corresponds to qc/stepNN/ and result/stepNN/. Step count depends on the study, not on the six workflow stages. Report missing dependencies; stop dependent steps on critical QC failures. Preserve source data and accepted versions.

## Scope and boundaries

- Search literature through currently available web channels. External connectors, accounts, API keys, and paid services are not configured by this repository.
- Use methods, software, and document tools appropriate to the task; a skill file does not establish installed or working dependencies.
- Respect authorization: review-only work does not authorize editing; adaptation does not authorize submission or editor contact.
- Bulk file/directory deletion is prohibited, including loops that bypass this limit. Delete only one explicit file at a time when needed; ask the user to handle bulk or directory deletion manually.
- No dataset, field, journal family, plot range, or acceptance probability is prescribed.

## License

A license has not yet been selected for this review draft.
