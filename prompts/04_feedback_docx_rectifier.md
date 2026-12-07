# Prompt 04: Triage & Surgical Document Rectifier (Stage 3 — Report Text Mode)

SAMPLE STYLE RULES (Compact Reference — see `references/sample_thesis_style.md` for full layout):
- Flow: Narrative paragraph citing `(Table X, Figure Y)` -> formatted Table -> Figure.
- Formatting: SPSS v27 `ROUND_HALF_UP`, `*P <= 0.05 statistically significant`, `Total` row (`n`, `100.0%`) in frequency tables, group `n` in comparison headers.
- Plots: Clean bar charts (`%`) for categorical distributions, pie charts for binary proportions, boxplots/ROC/scatter (Spearman) for continuous metrics.

Inputs:
- Thesis protocol (Objectives & Eligibility Criteria)
- Master chart data (local `.xlsx` / `.csv`)
- Already made statistical analysis (`.docx` / text)
- Feedback from reviewer AI

=== STAGE 3: TRIAGE & SURGICAL PATCH INSTRUCTIONS (ANTI-SCOPE-CREEP, MAX 2 ROUNDS) ===
1. DO NOT blindly accept every reviewer suggestion. Verify each Tier 1 claim directly against the Master Chart file.
2. REJECT any reviewer suggestion that adds unapproved exploratory tables/subgroups outside the Objectives/Locked SAP (unless fixing a real test assumption violation or unanswered Objective), or contradicts approved cleaning rules.
3. Explicitly list:
   - **ACCEPTED & FIXED** (with verified numbers)
   - **REJECTED AS SCOPE CREEP / FACTUALLY INCORRECT** (with 1-line reason)
4. Provide a concise surgical rectification plan, then write and execute the local Python script to regenerate the corrected `.docx` (matching the sample order/style) after verifying zero prose-vs-table contradictions. STOP after at most 2 review rounds.
