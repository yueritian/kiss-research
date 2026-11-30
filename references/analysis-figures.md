# Data analysis, figures, and project engineering

**English** | [简体中文](analysis-figures.zh-CN.md)

## 1. Does the data support the study?

Actually read workspace data and the relevant questionnaire, dictionary, coding, and sampling documentation. Check official information when needed for public datasets. Inspect years/versions, meaning and direction, routing and eligibility, missing codes, duplicates, units, comparison groups, and inference conditions relevant to the method.

Distinguish raw records, included participants, valid responses for each item, and model-complete samples. Do not count repeated observations as additional independent people, treat nested groups as mutually exclusive, or mix units. Where relevant, check survey weights, clustering, stratification, and cross-period comparability. An effective sample size describing weight variability does not replace design-based variance. Select filters, groups, and methods for the current question and data.

### Methodology readiness

Before analysis programming or statistical execution, complete the [methodology benchmarking and data-fit comparison](research-writing.md#2-methodology-benchmarking-and-data-fit). Establish the source methods, data requirements, project-specific adaptations, and planned steps/QC. Read-only inventory and feasibility inspection may precede that comparison; an established project can reuse valid records. Address material unsupported method requirements before proceeding.

Produce necessary summaries and baseline information. Explain concisely: data source, who is included, what is measured, what can be answered, and key limits. Attach valid denominators to actual numbers; keep detailed logs out of chat. Classify support as sufficient, partial, or insufficient. Return material changes to the goal or comparisons for discussion.

## 2. Four directories and step correspondence

Use four top-level directories for new or authorized reorganized research projects:

```text
paper-project/
├── data/
│   ├── raw/               Source data, questionnaires, dictionaries, documentation
│   └── processed/         Data passed between steps
├── code/
│   ├── main.py
│   ├── step01.py
│   ├── step02.py
│   └── ...                Subdirectories for configuration, helpers, or R scripts
├── qc/
│   ├── step01/
│   ├── step02/
│   └── pipeline/
└── result/
    ├── step01/
    ├── step02/
    └── delivery/          Manuscripts, reviews, bibliography, journal requirements
```

`code/stepNN.py ↔ qc/stepNN/ ↔ result/stepNN/` is the explicit correspondence. Choose program responsibilities and step count for the study; six workflow stages do not imply six scripts. Inventory existing projects without unauthorized moves.

Intermediate data may live in `data/processed/stepNN/`, referenced in the result manifest instead of copied to fill directories. Keep .drawio files, exported figures, tables, and structured estimates under the generating `result/stepNN/`; manuscript versions and submission material belong under `result/delivery/`.

QC logic belongs in code; qc stores records of actual checks. A checking-only step still produces a useful summary or manifest, not empty files or redundant large artifacts. Preserve raw data and historical versions under the entrypoint's constraints.

## 3. main.py, individual steps, and R

Write Python steps for the actual study. Each declares inputs, dependencies, important configuration, outputs, and QC criteria. Dependencies are files or explicit parameters rather than memory left by a previous step.

`code/main.py` is the single pipeline entry and supports all steps or selected step numbers. With no arguments, allow number entry or full execution. Document and verify the actual project's interface; for example:

```text
python code/main.py --all
python code/main.py --steps 2
python code/main.py --steps 2 4
```

Execute selected steps in dependency order. If upstream results are missing or inconsistent with current inputs/configuration, identify the required earlier step instead of silently rerunning everything. Direct execution of stepNN.py should also resolve paths and report missing inputs clearly. main schedules; steps perform analyses; shared definitions stay centralized.

When R is needed, Python invokes Rscript with explicit paths/arguments, checks its return code, and records relevant versions and errors. Keep R scripts under code and return traceable results to Python. All statistical plotting remains in Python. This specification does not itself authorize software installation; follow the task's permissions and disclose missing capabilities.

## 4. QC and results for every step

| Location | Required evidence |
|---|---|
| qc/stepNN/ | Input/configuration identifiers, execution times/state, actual checks, key counts, exceptions |
| result/stepNN/ | Actual artifacts, summary, and manifest tied to inputs/configuration and run version |
| qc/pipeline/ | Selected steps, actual order, success/failure/not-run/reused states, run summary |

Select checks appropriate to the step:
- Reading/cleaning: fields/types, counts, duplicates, missingness, and inclusion/exclusion reasons; reconcile mutually exclusive counts.
- Variables: questionnaire mapping, coding direction, range, eligibility, and valid denominators.
- Baseline/models: groups/reference, sample retention or change, convergence, estimates/intervals, relevant weights/inference, and proportionate tests, multiplicity, and robustness checks.
- Figures/delivery: structured values agree with tables, text, and samples; exports and layouts are actually inspected; unresolved checks remain visible.

Critical QC failure stops dependent steps and preserves the cause. Distinguish warnings, failures, and not-run checks. Do not assign PASS before checking or present an old artifact as this run's successful output. Decide whether a warning blocks progress by its consequence. Reuse unchanged, previously checked outputs with provenance; rerun changed steps and necessary downstream work.

Preserve accepted versions under run/version identifiers and identify the version currently used. Verify actual pipeline, selected-step, missing-dependency, and critical-failure behavior in proportion to changed code. Do not claim to have tested a pipeline that was not written or run.

## 5. Figures and statistical tables

### draw.io inclusion/exclusion and related flow diagrams

Use draw.io and deliver editable .drawio source plus appropriate manuscript exports and previews. Counts come from current filtering results. Show major conditions, exclusion reasons, and final samples; distinguish records, observations, and people.

Check arrows, parallel branches, nested groups, and ordering. Reconcile mutually exclusive counts; overlapping conditions cannot simply be summed. Inspect overlaps, mistaken connections, cropping, and type size. If draw.io or export is unavailable, report the gap and actual state rather than silently substituting another tool and declaring compliance.

### Python statistical plots

Create every statistical plot in Python from current traceable results. Deliver code, necessary underlying values, and plot files. Select suitable forms such as bars or point-and-interval plots so model comparisons are clear; no single plot type is mandatory.

Keep colors, group order, model labels, units, decimals, and difference directions consistent for the same meaning. Apply consistent annotations across comparable plots. Show confidence intervals, reference/zero lines, sample sizes, and comparison directions where meaningful. Choose ranges using actual data and complete intervals. Explain differing scales; do not reuse a previous study's axis range as a rule.

Inspect fonts, legends, annotations, overlaps, clipping, color distinction, and agreement with the text at actual manuscript size. Prefer appropriate SVG/PDF vectors plus PNG previews. Follow acquired journal requirements for formats, dimensions, and resolution rather than generating many redundant versions.

### Tables and placement

Generate statistical tables from structured results. Verify groups, references, denominators, missingness notes, units, decimals, and statistical notes. Tables, plots, and prose use the same result version. Place baseline and essential results/model displays in the manuscript, with expanded detail in supplements.

## 6. Local execution and completion

Before large data/artifact work, assess realistic runtime, peak memory, temporary disk, intermediate scale, and final artifacts. Use chunks, streaming, or a narrower scope so the target machine can finish. Report verifiable progress rather than invented exact deadlines. On cancellation, preserve the actual stopped state and mark unfinished outputs unusable. Cleanup follows the entrypoint's deletion limits.

Complete the stage when data support is clear, relevant steps have real results/QC, delivered figures are traceable and inspected, and the report says which models were rerun, which sources were read, and which checks were not performed. Verify a local task within its scope instead of expanding it into a full-paper audit.
