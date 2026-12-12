# Research goals, literature, and writing

**English** | [简体中文](research-writing.zh-CN.md)

## 1. Research goals and prior work

Clarify the population, question, relationship or comparison, and practical purpose. Do not prescribe complex models before the question requires them. Actually search the web for directly relevant studies and compare questions, data, samples, measurements, methods, and findings: what is known, what remains unanswered, and what this study could add.

Select available channels for the topic and retain Chinese academic sources for Chinese-language research needs. Record concepts, synonyms, filters, and date boundaries. Do not add databases for appearance or automatically turn background research for an empirical paper into a systematic review. Search completeness depends on channels, dates, and full-text access; not finding an exact match does not prove an absolute gap or priority claim.

Prioritize the most recent three years for current research and empirical evidence. Retain necessary foundational theory, original methods, and directly relevant earlier work, explaining their role rather than imposing a fixed recent-reference percentage. Record the actual search interval, apply source-specific date filters, and check returned publication dates; unresolved years stay flagged.

Keep queries, intervals, search dates, sources, success/failure status, and screening reasons in the current step's QC records. Save a deduplicated bibliography and needed citation exports with its results. Papers without DOIs remain eligible. Absence from Crossref does not establish nonexistence; verify near-title matches and preprint/published-version relationships before merging.

Track discovery, metadata verification, abstract reading, full-text reading, and support for a particular claim separately. Seek the full text of directly relevant studies; abstracts and secondary accounts support only what was actually available. A resolvable DOI does not validate a claim. Map key citations to supported sentences or arguments, retaining URLs and locators such as pages or sections. A failed channel is not a zero-hit search, and an unavailable paper is not a paper read in full.

Complete this stage with a concise goal, a comparison of the closest studies, selected methodological references, and source records. Continue to data checks when the question and rationale are clear; revise the goal if real data cannot support it.

## 2. Methodology benchmarking and data fit

Before writing analysis code or running statistical analyses, select a small set of methodologically comparable studies through web searches, or use references specified by the user. Prioritize comparable study designs, measurement problems, data structures, and analytical goals rather than topic similarity alone. Necessary original methods and foundational guidance can predate the recent-literature window.

Read the relevant methods in the original papers and, where needed, their supplements or available code. Record pages, sections, and versions. Analyze how the approach works rather than listing model names or summarizing findings. User-specified references receive the same assessment of methods and fit; previously documented, still-relevant benchmarking can be reused.

For each approach, examine the relevant elements:

- **Design and sample:** study design, analysis unit, eligibility, comparisons, sampling, clustering, and repeated observations.
- **Measurement and preparation:** concept definitions, item/variable mapping, coding, missingness, transformations, and weights.
- **Analysis logic:** the question or estimand, method assumptions, reference groups, model progression, effect measures, and uncertainty.
- **Verification:** applicable diagnostics, multiplicity, sensitivity/robustness analyses, and the evidence used to support interpretation.
- **Execution:** required inputs, software, computational demands, and reproducible implementation details.

Map these choices to the actual project. Inspect the available data and documentation to determine whether the necessary measurements, sample information, and assumptions are supported. Explain which choices will be adopted, adapted, or omitted and why. Define concepts before mapping indicators and explain item meaning, direction, eligibility, and conceptual coverage. Borrowing a published method must serve the research question rather than replace it. Missing core measurements cannot be repaired simply by adding models.

Save a concise `result/delivery/methodology-benchmark.md`, or extend an equivalent existing record. For every material choice, record the source and locator, its actual method and conditions, the project's matching data/variables, the adoption/adaptation decision with reasons, and the planned analysis step and QC. Give the user the main choices and rationale briefly; keep the full comparison in that record.

Data inventory and read-only inspection can establish feasibility before the benchmark is complete. Begin analysis programming and statistical execution once the relevant source methods have been examined, their data requirements checked, and the project's approach and checks specified. For data, summaries, models, or figures, also read [the analysis specification](analysis-figures.md).

Include benchmarking conclusions in the existing analysis plan and outline approval process rather than adding a separate approval for every paper. Resolve material unsupported assumptions or changes to the question/design before execution. For an established project, update the comparison when a material method changes; language editing, layout work, and local reviews do not require restarting it.

## 3. Outline approval

Present a logical outline that makes the following visible:

- The question and why it is worth answering.
- How concepts are measured, how reference methods are adapted, and how data and methods answer the question.
- Which question each results section answers and which tables/figures it needs.
- How discussion explains findings against prior work and how the conclusion resolves the question.

Distinguish existing findings from analyses still planned. Reuse valid prior approvals. When an outline is unapproved, stop at submitting the outline rather than drafting the full manuscript. After approval, complete the authorized analysis and writing; planned outcomes are not findings.

## 4. Clear academic prose

Use natural, measured academic language throughout the abstract and manuscript. Develop judgments from relevant evidence and reasoning, with an orderly structure and consistent claims.

- **Evidence before conclusions.** Establish the comparison, relevant observations, and supporting data or literature, then explain the inference. Avoid an isolated verdict-like sentence as the opening or substitute for reasoning. Select the evidence that matters rather than preceding each conclusion with a technical inventory.
- **Clear organization.** Structure paragraphs and useful bullet points around the question, with one coherent argument per point. Use connected prose where it improves the reading flow; informative headings guide the reader without replacing the argument.
- **Restrained wording.** An abstract states purpose, essential methods, key evidence, and a proportionate conclusion. Maintain the same measured tone in results, discussion, conclusion, and academic assessments; the strength of the wording follows the evidence.
- **Proportionate technical detail.** Explain comparison groups, base terms, model additions, and cumulative variables clearly. Distinguish survey weighting from adding covariates. Keep details needed to understand and judge the study in methods and relevant tables; place extended diagnostics and execution records in supporting material instead of stacking them in the narrative.
- **Consistent reasoning.** Check that terms, populations, sample denominators, comparisons, numerical results, and the strength of claims agree across sections. Explain apparent differences caused by samples, models, or measurement rather than leaving contradictory statements.
- **Natural expression.** Use specific observations and explanations in place of self-praise, slogans, formulaic AI-style phrasing, empty transitions, and repetitive summaries. Preserve precise terminology and necessary qualifications; edit for meaning rather than mechanically swapping words or shortening every sentence.
- **An answer supported by the study.** Discussion explains findings against prior work and the conclusion answers the question. Distinguish description, association, causation, and practical recommendations. Evaluate an empirical contribution through the knowledge it adds; further methods or data should serve an actual research need.

Place baseline information and tables/figures essential to the main conclusion in the manuscript; supplements hold additional detail. Follow the analysis specification for figures. Language, length, sections, and style follow user and journal needs rather than a default journal family.

## 5. Avoiding defensive writing

Organize the manuscript around the research question and its answer: **relevant evidence and observations → reasoning → measured conclusion → necessary qualification**.

- Present the observations, effect sizes, directions, and necessary uncertainty supporting a judgment before interpreting them. Use the relevant evidence to develop a proportionate conclusion and make its scope clear.
- Use precise qualifications such as “was associated with” for observational evidence. Repeated disclaimers about causation add little when the wording already expresses the correct inference.
- Explain design restrictions, sample definitions, measurement limits, and preregistration status in the appropriate methods or limitations sections. Repeat a restriction near a finding only when it materially changes that finding's interpretation.
- Replace blanket self-dismissal, such as saying a study is “merely exploratory” or that no clear conclusion can be drawn despite informative findings, with the specific finding and the actual source of uncertainty.
- Keep material limitations visible. Every important qualification should explain which inference it affects, why, and how the reader should interpret the result; avoid boilerplate lists of everything the study did not attempt.
- Keep workflow logs, tool availability, and verification status in the research records. The paper communicates the evidence and the methodological details relevant to judging it.

Review the abstract, result headings, opening discussion, and conclusion together. They should express the same evidence-supported answer, with qualifications that refine rather than obscure it.

Complete writing when the outline is approved, the manuscript answers its questions, major claims trace to results or literature, and figures match the text. Record unresolved checks before review. A request for only an outline or local edit ends at that requested scope.
