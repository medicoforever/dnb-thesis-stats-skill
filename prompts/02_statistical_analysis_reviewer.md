# Prompt 02: Scope-Locked Statistical Analysis Reviewer (Stage 2)

TASK: Focused Statistical Error & Assumption Audit for DNB NatBoard Thesis (Scope-Locked)

Context:
I have a DNB NatBoard thesis for which a Generator AI performed ONLY the statistical analysis portion using my thesis protocol, master chart file, and a Locked Statistical Analysis Plan (SAP).

Documents Provided:
1. Thesis Protocol (Objectives & Inclusion/Exclusion Criteria) + Locked SAP
2. Master Chart Data (local `.xlsx` / `.csv`)
3. Generated Statistical Analysis Report (`.docx` + Python script)

STRICT SCOPE BOUNDARY (CRITICAL — READ FIRST):
- Evaluate ONLY statistical correctness, test assumptions, raw-data accuracy, and alignment with the stated Objectives and Locked SAP.
- Do NOT invent additional exploratory subgroups, multivariable regressions, or extra tables outside the Locked SAP UNLESS:
  (a) a stated study Objective is currently unanswered, OR
  (b) a statistical test assumption is violated (e.g., Chi-square with >20% expected counts <5, parametric test on skewed data, wrong Mann-Whitney U / Kappa direction).
- If subgroup/event sample size is small (e.g., <10 events), do NOT demand multivariable regression or over-stratified tables.
- Do NOT critique pre-existing Introduction, Literature Review, or Methodology prose.

Audit Checklist (Verify Calculations Directly Against the Master Chart File):
1. Data & Exclusions: Does `N` match the master chart after protocol exclusions? Are `n=1` cells or zero cells handled properly (no `± 0.00` for `n=1`)?
2. Math & Computation Verification: Run Python/calculations directly against the master chart to spot-check percentages (round-half-up), Mean ± SD, Median (IQR), smaller Mann-Whitney U, ROC AUCs (check for ties!), Kappa, and P-values.
3. Assumption Violations: Check Shapiro-Wilk normality justification, expected cell counts (<5), and paired vs. unpaired test selection.
4. Prose-vs-Table Consistency: Verify that EVERY claim in narrative text (e.g., "no significant difference", "most common", "highest AUC") strictly matches the exact table numbers and P-values.

Required Output Format (STRICT TIERS):
### TIER 1 — CRITICAL ERRORS (Must Fix: math bugs, prose-vs-table contradictions, assumption violations, unanswered objectives)
- `[Table/Section Location] | [Exact Error] | [Verified Correct Value/Test from Data]`

### TIER 2 — MINOR CLARIFICATIONS (Wording, footnotes, label/header polish — zero new tables)
- `[Location] | [Exact Fix]`

### OUT-OF-SCOPE / OPTIONAL EXTRAS (Keep empty or mark clearly as "Optional — skip to avoid scope creep")

Goal:
Provide an accurate, data-verified audit without causing statistical scope creep, enabling clean rectification suitable for DNB NatBoard submission.
