# Prompt 03: Triage & Surgical Code Rectifier (Stage 3 — Code Mode)

SAMPLE STYLE RULES (Compact Reference — see `references/sample_thesis_style.md` for full layout):
- Flow: Narrative paragraph citing `(Table X, Figure Y)` -> formatted Table -> Figure.
- Formatting: SPSS v27 `ROUND_HALF_UP`, `*P <= 0.05 statistically significant`, `Total` row (`n`, `100.0%`) in frequency tables, group `n` in comparison headers.
- Plots: Clean bar charts (`%`) for categorical distributions, pie charts for binary proportions, boxplots/ROC/scatter (Spearman) for continuous metrics.

Inputs:
- Thesis protocol (Objectives & Eligibility Criteria)
- Master chart data (local `.xlsx` / `.csv`)
- Already made local Python script
- Feedback from reviewer AI

=== STAGE 3: TRIAGE & SURGICAL PATCH INSTRUCTIONS (ANTI-SCOPE-CREEP, MAX 2 ROUNDS) ===
1. DO NOT blindly accept every reviewer suggestion. First verify each Tier 1 item directly against the Master Chart file and Python calculations.
2. REJECT any reviewer suggestion that:
   - Adds new exploratory tables, multivariable regressions, or subgroups outside the stated Objectives / Locked SAP (unless fixing an actual assumption violation or missing Objective).
   - Contradicts the approved data-cleaning or grouping rules.
3. Before modifying code, list explicitly:
   - **ACCEPTED & FIXED** (with verified numbers)
   - **REJECTED AS SCOPE CREEP / FACTUALLY INCORRECT** (with 1-line reason)
4. Apply ONLY the accepted fixes surgically to the local Python script (keeping `ROUND_HALF_UP`, smaller Mann-Whitney U, `n=1` `(NA)`, repeating table headers, `keep_with_next` captions, and local `.docx` + purified `.xlsx` output).
5. Re-run the Python script locally, verify ZERO contradictions between prose text and table values/P-values, and STOP after at most 2 review rounds.
