---
name: dnb-thesis-stats-skill
description: >-
  Run end-to-end local medical/DNB NatBoard thesis statistical analysis from a
  protocol and master chart (.xlsx/.csv) using a dual-AI Generator + Reviewer
  workflow (via swarm or subagents, with optional model selection for each
  role). Produces a purified master chart, high-DPI charts, and a formatted
  .docx Results section on the local computer without scope creep.
---

# DNB Thesis Statistical Analysis (Dual-AI Anti-Scope-Creep Skill)

## Overview

Orchestrates a **2-AI Generator + Scope-Locked Reviewer** pipeline locally on the user's computer (no Google Colab required) to turn a thesis protocol and raw master chart (`.xlsx`/`.csv`) into:
1. A **purified master chart** (`*_CLEANED.xlsx`) reflecting approved exclusions and standardized categories.
2. Publication-ready charts (`./figures/*.png`).
3. A single formatted **`.docx` Results & Statistical Analysis report** styled after [references/sample_thesis_style.md](./references/sample_thesis_style.md) and compliant with [references/spss_dnb_biostats_checklist.md](./references/spss_dnb_biostats_checklist.md).

## Dependencies

- Local Python packages: `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `openpyxl`, `python-docx`.
- Optional (only if user requests literature review integration from NotebookLM): `notebooklm` skill.

## Inputs Accepted

- **Thesis Protocol** (`.docx`, `.pdf`, `.md`, or pasted text): Title, Aims, Objectives, Inclusion/Exclusion criteria, Reference standard.
- **Master Chart** (`.xlsx` or `.csv`): Raw patient-level dataset.
- **Optional Extras**: Custom exclusion/grouping notes, assembled thesis draft (for Stage 4), or explicit model preferences (`generator_model`, `reviewer_model`).

---

## Model Selection & Dual-AI Setup

Before starting Stage 1, check whether the user specified preferred models for the **Generator** and **Reviewer** roles. If not specified, offer optional model selection (via `ask_question` or `swarm(action="models")` in Swarm mode) using this **Model-Pairing & Thinking-Tier Policy**:

1. **Best (Recommended) — Different Model Families**: Pair two distinct model families (e.g., Gemini + Claude, or Claude + GPT) across Generator and Reviewer to eliminate shared blind spots.
2. **Next Best — Same Family, Different Models**: If staying within one provider/family, pair two distinct models (e.g., **Gemini 4 Neon** and **Gemini 4 Hydrogen**, or `pro` + `flash`).
3. **Same Model (Permitted)**: Using the exact same model for both Generator and Reviewer **MUST be permitted** whenever the user chooses it or only one model is available. In that case:
   - Inform the user briefly that using a different model family (or at least a different model in the same family, such as Gemini 4 Neon + Gemini 4 Hydrogen) produces the best results.
   - Apply **Asymmetric Thinking Tiers**: assign the **highest thinking tier** (e.g., `xhigh` / `high` / `pro`) to the **Reviewer** role, and assign **one thinking tier below** (e.g., `high` / `medium` / `flash`) to the **Generator/Worker** role so the Reviewer catches subtle math/consistency flaws while the Generator stays focused and avoids over-engineering.

- **Execution Mode A — Swarm Mode** (when `/swarm` is active or the user requests swarm agents):
  1. Call `swarm(action="models")` to inspect available models (including thinking tiers where listed) and `swarm(action="title", title="DNB Thesis Statistical Analysis")`.
  2. Spawn `generator` via `swarm(action="add", name="generator", model=<generator_model>, workspace="inherit", brief=...)` using [prompts/01_create_statistical_analysis.md](./prompts/01_create_statistical_analysis.md) (one tier below Reviewer when using the same base model).
  3. After Stage 1 completes, spawn `reviewer` via `swarm(action="add", name="reviewer", model=<reviewer_model>, workspace="inherit", brief=...)` using [prompts/02_statistical_analysis_reviewer.md](./prompts/02_statistical_analysis_reviewer.md) (highest thinking tier available).
  4. Relay only **Tier 1** and approved **Tier 2** feedback to `generator` via the board using [prompts/03_feedback_code_rectifier.md](./prompts/03_feedback_code_rectifier.md) (max **2 review rounds**). Kill/close workers only after final verification.

- **Execution Mode B — Subagent Mode** (default lean mode outside `/swarm`):
  1. Coordinator (or `invoke_subagent` with `TypeName="self"`, `Role="Biostats Generator"`, `Model=<generator_model or 'inherit'>`) runs Stage 0 and Stage 1 locally (one thinking tier below Reviewer if selectable).
  2. Spawn an independent **Reviewer** via `invoke_subagent` (`TypeName="self"` if it needs Python verification against the CSV, or `TypeName="research"`, `Role="DNB Biostatistical Reviewer"`, `Model=<reviewer_model or 'pro'>`) with [prompts/02_statistical_analysis_reviewer.md](./prompts/02_statistical_analysis_reviewer.md) (highest thinking tier available).
  3. Coordinator triages the reviewer report using [prompts/03_feedback_code_rectifier.md](./prompts/03_feedback_code_rectifier.md), applies only verified Tier 1/2 surgical fixes locally, re-runs, and stops after **max 2 review rounds**.

---

## Workflow (Strict 4-Stage Anti-Scope-Creep Pipeline)

### Stage 0: Data Audit & Statistical Analysis Plan (SAP) Lock
1. Read the protocol and inspect the raw `.xlsx`/`.csv` with Python in the active workspace:
   - Check column names, missing values, typos, synonymous labels, zero-variance/un-evaluable columns, and protocol exclusion violations (e.g., excluded categories, size limits, age limits).
2. Read [references/sample_thesis_style.md](./references/sample_thesis_style.md) and [references/spss_dnb_biostats_checklist.md](./references/spss_dnb_biostats_checklist.md).
3. Propose a **Locked SAP** (targeting 12–18 core tables directly answering the stated Objectives) and confirm any data-cleaning, exclusion, or indeterminate-grouping decisions with the user via `ask_question` before generating the `.docx`.

### Stage 1: Local Script Generation & Execution
1. Follow [prompts/01_create_statistical_analysis.md](./prompts/01_create_statistical_analysis.md).
2. Write a clean Python script in the workspace (or scratch) and execute it locally (check/install missing Python packages automatically). Never emit Google Colab download stubs (`google.colab.files.download`).
3. Enforce all rules in [references/spss_dnb_biostats_checklist.md](./references/spss_dnb_biostats_checklist.md):
   - `Decimal` `ROUND_HALF_UP`, Shapiro–Wilk normality test, smaller Mann–Whitney $U$, Kruskal–Wallis + Dunn–Bonferroni when justified, Fisher / Fisher–Freeman–Halton exact test when $>20\%$ expected counts $<5$, `n=1` `(NA)` handling, clean `P < 0.001*` formatting, `keep_with_next` captions, repeating `w:tblHeader`, and `w:cantSplit` rows.
4. Output directly to the active workspace:
   - `<Project>_CLEANED.xlsx`
   - `figures/*.png`
   - `<Project>_Statistical_Analysis_Results.docx`
5. Print all computed table summaries to stdout and run a self-check confirming zero prose-vs-table contradictions.

### Stage 2: Scope-Locked Independent Review (Other AI)
1. Pass ONLY: (a) Protocol Objectives & Eligibility Criteria, (b) Locked SAP, (c) Master Chart file path, and (d) Generated `.docx` + Python script to the **Reviewer** agent using [prompts/02_statistical_analysis_reviewer.md](./prompts/02_statistical_analysis_reviewer.md).
2. Instruct the Reviewer to verify numbers directly against the dataset and classify findings strictly into:
   - **TIER 1 — CRITICAL ERRORS** (math bugs, prose-vs-table contradictions, assumption violations, unanswered objectives)
   - **TIER 2 — MINOR CLARIFICATIONS** (footnotes, labels, formatting — zero new tables)
   - **OUT-OF-SCOPE / OPTIONAL EXTRAS** (must NOT be forced)

### Stage 3: Triage & Surgical Patch (Max 2 Review Rounds)
1. Apply [prompts/03_feedback_code_rectifier.md](./prompts/03_feedback_code_rectifier.md) (or [prompts/04_feedback_docx_rectifier.md](./prompts/04_feedback_docx_rectifier.md) if rectifying `.docx` text).
2. **Verify, never appease**: check each Tier 1 item against the raw data. Reject any extra exploratory table, subgroup, or regression outside the Locked SAP unless fixing a real assumption violation or unanswered Objective.
3. Explicitly report **Accepted & Fixed** vs. **Rejected as Scope Creep**.
4. Re-run the local Python script, verify zero formatting glitches (`P = <`, `± 0.00` on `n=1`, orphaned captions), and **STOP after at most 2 rounds**.

### Stage 4: Optional Pre-Submission & Literature Prompts
- When the user supplies the full assembled thesis for final error checking, run [prompts/05_thesis_error_corrector.md](./prompts/05_thesis_error_corrector.md).
- When the user asks for a NotebookLM-based Review of Literature, use [prompts/06_review_of_literature_notebooklm.md](./prompts/06_review_of_literature_notebooklm.md).

---

## Common Mistakes to Avoid
- **Blindly appeasing a reviewer model**: Never add 10+ exploratory tables or regressions on $<10$ events just to satisfy an open-ended reviewer critique.
- **Skipping Stage 0**: Always lock exclusions and indeterminate groupings before writing `.docx` code.
- **Banker's rounding / larger Mann–Whitney U**: Always use `ROUND_HALF_UP` and `min(U1, n1*n2 - U1)` to match SPSS v27.
- **Repeating bulky sample OCR in repair rounds**: Use the compact style spec in Prompts 03/04 to prevent context dilution.
