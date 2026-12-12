---
name: kiss-research
description: >-
  Guide data-based paper research, methodology benchmarking, writing, review, revision, and journal adaptation using a structured six-stage workflow. Use for new studies or existing manuscripts, code, and reviewer comments, with draw.io flow diagrams, Python statistical plots, and stepwise QC. Not for ordinary non-paper writing.
---

# Kiss Research

**English** | [简体中文](SKILL.zh-CN.md)

## Resume from the current stage

Identify the goal, available material, current stage, and authorized scope. Start where the current task needs work; do not restart an entire study merely because an existing manuscript is being handed over. Return to earlier stages when a material gap requires it.

```text
1 Goal + literature → 2 Data + method fit → 3 Approved outline, analysis, writing
        ↑                        │                                ↓
        └── unsupported question ┘                         4 Review ⇄ 5 Revise
                                                                  ↓ ready
                                6 Confirm journal → obtain instructions → adapt
```

- Before analysis coding or statistical execution, examine a small set of comparable methodological references, found online or specified by the user. Match their actual methods to the project's data and record what will be adopted or adapted; reuse a valid existing benchmark. See the research-and-writing reference.
- Obtain outline approval before drafting a full manuscript. Existing approval remains valid unless the question or framework changes materially.
- Start target-specific adaptation after the user confirms the journal; actually obtain and save its official requirements.
- Complete necessary, reversible work already authorized without repeated permission requests. Analysis-only or review-only scope stays read-only. An authorized full revision loop can continue through review, changes, and verification until its completion criteria are met.
- Explain reasons and effects before asking the user to decide on major changes to the question, concepts, comparison group, or analysis plan.

## Load the relevant references

| Current task | Required reference |
|---|---|
| Topic, related studies, methodology benchmarking, citations, concepts, measurement, outline, abstract, or prose | [Research and writing](references/research-writing.md) |
| Data, variables, baseline, models, code, R calls, QC, statistical tables, or any paper figure | [Analysis, figures, and engineering](references/analysis-figures.md) |
| Review, revision loops, completion, journals, or author-instruction adaptation | [Review, revision, and journals](references/review-journal.md) |

Load references needed by a cross-cutting task, not every reference for every request. Language-only editing does not require the entire analysis specification. Use the environment's document tools and appropriate layout checks for actual Word/PDF artifacts. Communicate and write the manuscript in the requested language.

## Boundaries and continuity

- Ground research prose in actual data and inspectable sources. Separate facts, inferences, recommendations, unresolved items, and verified scope; expected findings, abstracts, and old checks are not current independent verification.
- Search literature through the available web or database channels and record the sources used. Configure external services or accounts only when the user requests that setup.
- The four-directory layout is for research projects, not for reorganizing this skill. Use data/code/qc/result for new or authorized reorganizations; inventory and reference existing projects in place unless reorganization is authorized.
- Bulk deletion of files or directories is prohibited, including loops used to evade that restriction. A necessary deletion may address only one explicit file at a time. Stop and ask the user to handle bulk or directory deletion manually. Preserve raw data and historical deliverables; do not clean them automatically.
- External sharing, contacting editors, and submission require explicit authorization. Journal selection, downloading requirements, and local adaptation do not confer it.

## Project state and communication

For multi-stage work, maintain the goal, current stage, approvals, active constraints, current data/results/manuscript paths, issue status, and next action in `result/delivery/项目状态.md`. Continue an equivalent existing state file instead of duplicating chat history. In a read-only or unreorganized project, use an authorized delivery location rather than forcing new directories.

Use 3–5 concise points for progress and delivery summaries; answer simple questions briefly. For manuscript prose and academic assessments, follow the writing reference: establish relevant evidence before measured conclusions, using natural, orderly language. Add a short flow diagram for stages, dependencies, or branches. Present only 1–3 decisions that actually need the user, with a recommendation and reason; do not invent decisions. Keep full evidence and checking records in documents and link absolute local paths instead of pasting them repeatedly.

During longer work, report meaningful findings, risks, changes, and next actions without long silence or repetitive updates. Deliver completed work, actual verification scope, unresolved risks, and next steps. Stop at the applicable completion criteria instead of expanding the task without cause.
