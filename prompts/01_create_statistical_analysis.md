# Prompt 01: Create Statistical Analysis (Stage 0 SAP Lock + Stage 1 Local Execution)

Learn the style of thesis statistical analysis from `references/sample_thesis_style.md` (anonymized oral tongue carcinoma MRI-vs-HPE example) and follow `references/spss_dnb_biostats_checklist.md`.

My thesis protocol - {#FULL THESIS PROTOCOL}
My thesis master chart - {#FULL THESIS MASTER CHART PATH OR CSV}

=== STAGE 0: DATA AUDIT & LOCKED STATISTICAL ANALYSIS PLAN (DO NOT WRITE FINAL .DOCX YET) ===
1. First inspect the master chart directly on the computer using Python and audit it against my protocol Inclusion/Exclusion criteria. Flag:
   - Any rows violating exclusion criteria (e.g., excluded TIRADS categories, size thresholds, Bethesda I, age limits).
   - Redundant or zero-variability columns (statistically not evaluable) and synonymous/ambiguous category labels.
   - Any grouping decisions needed for indeterminate categories (e.g., Bethesda III and IV).
2. Propose a LOCKED Statistical Analysis Plan (SAP) targeting core tables and matching figures that directly answer my stated Objectives and follow the exact style/order of `references/sample_thesis_style.md`:
   - Narrative paragraph citing `(Table X, Figure Y)` -> Table -> Figure.
   - Specify statistical tests formally after Shapiro-Wilk normality testing (use smaller Mann-Whitney U = min(U1, n1*n2-U1) + Median [IQR] alongside Mean ± SD for skewed continuous data; Fisher exact / Fisher-Freeman-Halton exact test when >20% expected cell counts <5).
3. Ask me clearly for approval on any data-cleaning or grouping questions before generating the full script and `.docx`.

=== STAGE 1: LOCAL PYTHON EXECUTION & SELF-VERIFICATION (RUN AFTER MY APPROVAL) ===
Once I approve the Stage 0 SAP, keep the scope STRICTLY locked (do not add extra exploratory tables outside the approved SAP) and write + run a complete local Python script on this computer (NOT Google Colab) that:
- Uses `Decimal` `ROUND_HALF_UP` (SPSS v27 convention) and defines `*P <= 0.05 statistically significant`.
- Includes a `Total` row (`n`, `100.0%`) in all frequency tables and group sample sizes (`n=...`) in comparison headers.
- Handles `n=1` cells gracefully as `<value> (NA)` instead of `± 0.00` or fake IQR, and formats `P < 0.001*` cleanly (never `"P = <0.001*"`).
- Saves a purified master chart (`<Thesis>_CLEANED.xlsx`) matching the exact exclusions/cleaning applied, saves publication-quality figures locally, and generates a single formatted `.docx` file (`<Thesis>_Statistical_Analysis_Results.docx`) in the workspace folder (with `keep_with_next` captions, repeating `w:tblHeader` headers, and `w:cantSplit` rows).
- Prints a console verification summary of ALL computed table numbers and verifies internally that every narrative sentence strictly matches its table numbers and P-values.
