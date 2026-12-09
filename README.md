# DNB Thesis Statistical Analysis Skill (Dual-AI Anti-Scope-Creep)

A reusable Antigravity skill for generating **SPSS v27 / DNB NatBoard–compliant thesis statistical analyses** locally on your computer using a **2-AI Generator + Scope-Locked Reviewer** workflow (supporting both Swarm and Subagent orchestration with optional model selection).

## What It Produces
1. **Purified Master Chart** (`*_CLEANED.xlsx`) — applies protocol exclusions, removes zero-variance/un-evaluable columns, and standardizes labels.
2. **Publication Figures** (`figures/*.png`) — bar charts, pie charts, boxplots, ROC curves, and Spearman scatter plots.
3. **Complete Results Document** (`*_Statistical_Analysis_Results.docx`) — formatted tables, narrative prose, captions, repeat headers, and statistical footnotes matching standard DNB thesis Results layout.

## Folder Structure
```text
dnb-thesis-stats-skill/
├── SKILL.md
├── README.md
├── references/
│   ├── sample_thesis_style.md          # Anonymized synthetic oral tongue MRI-vs-HPE example style
│   └── spss_dnb_biostats_checklist.md  # SPSS v27 & DNB biostatistical rules
└── prompts/
    ├── 01_create_statistical_analysis.md
    ├── 02_statistical_analysis_reviewer.md
    ├── 03_feedback_code_rectifier.md
    ├── 04_feedback_docx_rectifier.md
    ├── 05_thesis_error_corrector.md
    └── 06_review_of_literature_notebooklm.md
```

## Installation (Antigravity Global Skills)
Clone into `~/.gemini/config/skills/dnb-thesis-stats-skill` (or project-local `.agents/skills/dnb-thesis-stats-skill`):

```bash
git clone https://github.com/medicoforever/dnb-thesis-stats-skill.git ~/.gemini/config/skills/dnb-thesis-stats-skill
```

## Key Safeguards Built Into the Prompts
- **Flexible 2-AI Model & Thinking-Tier Policy**: Recommends cross-family pairing (best) or two distinct same-family models (e.g., Gemini 4 Neon + Gemini 4 Hydrogen), while permitting same-model execution with the highest thinking tier on the Reviewer and one thinking tier below on the Generator.
- **Stage 0 SAP Lock**: Audits raw data and locks exclusions/groupings/table list *before* generating `.docx`.
- **Local Execution**: Runs Python locally in the workspace (no Google Colab dependency).
- **Anti-Scope-Creep Reviewer**: Separates Tier 1 math/assumption errors from out-of-scope extras and forbids regression demands on small event counts.
- **Verify-Don't-Appease Triage**: Caps review loops at max 2 rounds and verifies every claim against the raw master chart.
