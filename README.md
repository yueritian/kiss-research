# Kiss Research

**English** | [简体中文](README.zh-CN.md)

<p align="center">
  <img src="assets/kiss-research-logo.png" alt="Kiss Research — Simplify the process, not the science." width="900">
</p>

A six-stage research workflow for AI assistants, from a focused question to a journal-ready manuscript. Kiss Research connects literature, data, analysis, writing, and revision in one clear process.

The instructions are plain Markdown and independent of any model provider. Use them with an assistant that can read project files and perform the research tasks you need.

## Workflow

| Stage | Focus | Deliverable |
|---|---|---|
| **1. Research goal** | Search related studies, identify open questions, and select methodological references | A focused question and relevant research and methods to benchmark |
| **2. Data support** | Inspect data and method fit, then produce summaries and baseline | What the data can answer and how reference methods will be adapted |
| **3. Outline and writing** | Approve the argument, complete analyses, and write from actual findings | A coherent manuscript with essential figures and tables |
| **4. Review** | Assess the argument, evidence, methods, citations, and presentation | Actionable review comments |
| **5. Revision** | Resolve substantive issues, preserve versions, and recheck affected work | A consistent manuscript ready for journal selection |
| **6. Journal adaptation** | Confirm a target and obtain its official author instructions | A manuscript and supporting files matched to the journal |

```text
Question + literature → Data + method fit → Approved outline → Analysis + writing
                             ↑                                  ↓
                       Refine the question                Review ⇄ Revise
                                                                ↓
                                        Confirm journal → Obtain requirements → Adapt
```

Start from the stage that fits the current project. Outline approval comes before full drafting; journal confirmation comes before target-specific adaptation.

## Research principles

- **Benchmark methods before execution.** Find a few comparable studies or use user-specified references. Examine their methods, map the requirements to the project's data, and turn justified adaptations into analysis steps and QC. [Methodology workflow](references/research-writing.md#2-methodology-benchmarking-and-data-fit).
- **Make the argument visible.** Connect questions, concepts, measurements, methods, findings, and conclusions.
- **Reason from evidence.** Present relevant observations and support before drawing a measured conclusion. Keep abstract and manuscript claims consistent, with meaningful qualifications in the appropriate places.
- **Write naturally and clearly.** Develop orderly points in connected prose, with specific explanations and the technical detail needed to understand the research.
- **Use relevant, verifiable literature.** Prioritize the latest three years while retaining essential foundational, methodological, and directly relevant earlier studies. Track what each source supports.
- **Make the analysis traceable.** Keep sample definitions, model progression, structured results, figures, and prose aligned.
- **Make review useful.** Focus on issues that affect the argument, evidence, or clarity; give their location, basis, impact, and concrete revision. Keep optional stylistic preferences proportionate and close the loop once substantive issues are resolved.

## Figures and analysis code

| Item | Standard |
|---|---|
| Inclusion/exclusion and research flow diagrams | draw.io, with editable .drawio source |
| Statistical plots | Python, using actual structured analysis results |
| R-based methods | Invoked by Python; results return to Python for plotting |
| Execution | main.py for the full pipeline or selected step numbers |
| Step outputs | step01.py, step02.py, etc., each with matching QC and results |

A research project uses four top-level folders:

```text
paper-project/
├── data/                  Source material and processed data
├── code/
│   ├── main.py            Full pipeline or selected steps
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

Program steps follow the study's actual analysis plan. Keep essential baseline and result displays in the manuscript and use supplements for supporting detail.

## Use with your assistant

Add the repository as a skill in your assistant's supported format, or ask it to read [SKILL.md](SKILL.md) from the workspace. The entry links to the reference needed for each stage. Web search, data access, code execution, and document tools come from the environment you use.

Example: start or continue a study

```text
Read Kiss Research's SKILL.md and follow its workflow for this project.
Check related research and benchmark comparable methods, or use the references
I specify. Map those methods to my workspace data, explain the adaptations,
then propose a clear outline for approval before the main analyses and drafting.
```

Example: review a manuscript

```text
Use Kiss Research to review this manuscript objectively. Give specific,
evidence-based revisions. Keep this task within review-only scope.
```

## Skill files

```text
kiss-research/
├── README.md / README.zh-CN.md
├── SKILL.md / SKILL.zh-CN.md
├── assets/
│   └── kiss-research-logo.png
└── references/
    ├── research-writing.md / research-writing.zh-CN.md
    ├── analysis-figures.md / analysis-figures.zh-CN.md
    └── review-journal.md / review-journal.zh-CN.md
```

[Skill entry](SKILL.md) · [Research and writing](references/research-writing.md) · [Analysis and figures](references/analysis-figures.md) · [Review and journals](references/review-journal.md)

English and Chinese files carry the same research rules. Choose the conversation and manuscript language to suit the project.
