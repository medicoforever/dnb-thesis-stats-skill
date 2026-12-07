# SPSS v27 & DNB NatBoard Biostatistics Checklist

Apply these rules across every generated script, table, and narrative:

1. **Rounding**: Always use `Decimal(..., ROUND_HALF_UP)` (never Python's built-in banker's rounding `round()`).
2. **Table Hygiene**:
   - Every frequency table has a bold **`Total`** row (`n` and `100.0%`).
   - Every comparison table header and caption lists exact group sizes (`n=...`).
   - All `P`-value tables include `*P <= 0.05 statistically significant` in footnotes.
   - Format `P < 0.001*` cleanly (never `"P = <0.001*"`).
   - When a subgroup has `n = 1`, report `<value> (NA)` instead of `± 0.00` or `(val–val)`.
   - Enable `keep_with_next` on table captions, `w:tblHeader` on header rows, and `w:cantSplit` on table rows in `.docx`.
3. **Normality Justification**:
   - Run Shapiro-Wilk on all continuous variables (`W`, `df`, `P`) before choosing parametric vs. non-parametric tests.
   - If non-normal (`P <= 0.05`), use **Mann-Whitney U** (report **smaller** $U = \min(U_1, n_1 n_2 - U_1)$), **Kruskal-Wallis H** (with **Dunn-Bonferroni** post-hoc if significant), and **Spearman's $\rho$** (never Pearson's $r$ or linear $R^2$ on skewed data).
   - Report **both** `Mean ± SD` and `Median (IQR)` in non-parametric comparison tables.
4. **Contingency Tables**:
   - Check expected cell counts; if $>20\%$ of cells have expected count $<5$, use **Fisher's exact test** ($2\times 2$) or **Fisher-Freeman-Halton exact test** ($R\times C$).
   - When reporting Odds Ratios with zero cells, apply Haldane-Anscombe ($+0.5$) correction and note it in the footnote.
5. **Diagnostic Accuracy & Agreement**:
   - For ROC analysis: report AUC (DeLong 95% CI), AUC $P$-value, SPSS midpoint cutoff (and separation interval), Youden's $J$, Sensitivity, Specificity, PPV, NPV, Accuracy (exact Clopper-Pearson 95% CI). Check for tied AUCs!
   - For Agreement: report unweighted $\kappa$ and quadratic-weighted $\kappa_w$ (95% CI, $P$-value) interpreted via Landis & Koch (1977) in a dedicated summary row.
6. **Prose-vs-Table Consistency Audit**:
   - Verify `"most common"` vs `"majority"` (`majority` strictly requires $>50\%$).
   - Verify no sentence claims `"no significant difference"` when $P \le 0.05$.
   - Verify no sentence claims one parameter is `"highest"` when two parameters tie.
