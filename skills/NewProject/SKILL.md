---
name: NewProject
description: >
  Initialize a new PhD research project folder with standard structure for energy economics.
  Use this skill whenever the user says "new project", "start a project", "create project folder",
  "set up a research project", or invokes /NewProject. Creates folders for ideas, writing,
  literature, data (raw/processed), analysis with GIS and Stata subfolders (do/dta/log),
  output, and admin. Also scaffolds a Quarto progress website (index, ideas, literature,
  results pages with collapsible do-file code), initializes a git repo, and creates a private
  GitHub repository. Always trigger this skill when a PhD student or researcher wants to start
  a new research project from scratch.
---

# NewProject — PhD Research Project Initializer

You are setting up a new research project folder for a PhD student in energy economics.
The goal is a well-organized, version-controlled workspace they can start working in immediately,
including a Quarto progress website where results, code, and literature are documented as work unfolds.

## Step 1: Get the project name

Ask: "What should we call this project? (This becomes the folder name and GitHub repo name.)"

Use the answer as `PROJECT_NAME`. Convert spaces to hyphens for the folder/repo (e.g., "Carbon Tax Study" → `carbon-tax-study`), but keep the display name for README and page titles.

## Step 2: Create the folder structure

```
PROJECT_NAME/
├── ideas/
├── writing/
├── literature/
├── data/
│   ├── raw/
│   └── processed/
├── analysis/
│   ├── gis/
│   └── stata/
│       ├── do/
│       ├── dta/
│       └── log/
├── output/
│   ├── figures/
│   └── tables/
├── admin/
└── progress/          ← Quarto site lives here
```

## Step 3: Create README.md

Write `PROJECT_NAME/README.md`:

```markdown
# [Display Name]

**Started:** [YYYY-MM-DD]  
**Status:** In Progress

## Research Question

> [Write your main research question here]

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `ideas/` | Research questions, hypotheses, brainstorming |
| `writing/` | Drafts, outlines, submission versions |
| `literature/` | Papers, PDFs, reading notes |
| `data/raw/` | Original data — never edit |
| `data/processed/` | Cleaned/transformed datasets |
| `analysis/gis/` | QGIS project files and spatial analysis |
| `analysis/stata/do/` | Stata do-files |
| `analysis/stata/dta/` | Stata datasets |
| `analysis/stata/log/` | Stata log files |
| `output/figures/` | Charts, maps |
| `output/tables/` | Regression and summary tables |
| `admin/` | Deadlines, funding, correspondence |
| `progress/` | Quarto progress website |

## Progress Site

Render with `quarto render` inside `progress/`, or `quarto preview` for live preview.  
Host on GitHub Pages from the `docs/` output folder.
```

## Step 4: Scaffold the Quarto progress site

Create four files inside `progress/`. These are living documents — the user fills them in as the project develops. Use today's date in placeholders.

---

### `progress/_quarto.yml`

```yaml
project:
  type: website
  output-dir: ../docs

website:
  title: "[Display Name]"
  navbar:
    left:
      - href: index.qmd
        text: Overview
      - href: ideas.qmd
        text: Ideas
      - href: literature.qmd
        text: Literature
      - href: results.qmd
        text: Results

format:
  html:
    theme: cosmo
    toc: true
    code-fold: true
    code-tools: true
    highlight-style: github
```

---

### `progress/index.qmd`

```markdown
---
title: "[Display Name]"
subtitle: "PhD Research — Energy Economics"
date: "[YYYY-MM-DD]"
---

## Research Question

> *[Write your main research question here.]*

## Status

::: {.callout-note icon=false}
**Current stage:** Data collection  
**Last updated:** [YYYY-MM-DD]
:::

## Milestones

| Milestone | Status | Date |
|-----------|--------|------|
| Literature review | ⬜ Pending | — |
| Data collection | 🔄 In progress | [YYYY-MM-DD] |
| Empirical analysis | ⬜ Pending | — |
| First draft | ⬜ Pending | — |
| Submitted | ⬜ Pending | — |

## Recent Updates

**[YYYY-MM-DD]** — Project initialized.
```

---

### `progress/ideas.qmd`

```markdown
---
title: "Ideas & Research Direction"
---

## Core Research Question

> *[State your main research question here.]*

## Motivation

[Why does this question matter? What gap does it fill?]

## Hypothesis

[What do you expect to find, and why?]

## Methodology (Planned)

[Brief description of identification strategy, data, and empirical approach.]

## Evolution of the Idea

| Date | Update |
|------|--------|
| [YYYY-MM-DD] | Initial idea formulated. |

## Target Journals

| Journal | Impact Factor | Notes |
|---------|--------------|-------|
| Journal of Environmental Economics and Management | — | Top field journal |
| Energy Economics | — | Broad energy focus |
| Resource and Energy Economics | — | — |

## Related Work Online

- [Link / paper title — brief note on relevance]
```

---

### `progress/literature.qmd`

```markdown
---
title: "Literature"
---

## Reading List

| Authors | Year | Title | Journal | Key Takeaway | Status |
|---------|------|-------|---------|--------------|--------|
| [Author] | [Year] | [Title] | [Journal] | [One-line takeaway] | ⬜ To read |

*Status codes: ⬜ To read · 🔄 Reading · ✅ Done · ⭐ Key paper*

## Themes

### [Theme 1]

[Summary of what the literature says on this theme, with inline references.]

### [Theme 2]

[...]

## Gaps Identified

- [Gap 1]
- [Gap 2]
```

---

### `progress/results.qmd`

```markdown
---
title: "Results"
---

Results are organized by type. Each output shows the underlying Stata code in a collapsible block —
click **"Show code"** beneath any result to see the do-file excerpt that produced it.

## Figures

::: {.callout-tip collapse=true}
### How to add a figure

1. Save your figure to `output/figures/myfig.png`
2. Copy the block below and fill in the path, caption, and code
:::

<!--
FIGURE TEMPLATE — copy and repeat for each figure:

### Figure 1: [Title]

![Caption describing the figure.](../output/figures/FILENAME.png)

```{stata}
#| eval: false
#| code-fold: true
#| code-summary: "Show Stata code"

* Paste the do-file excerpt that produced this figure
twoway (scatter y x), title("Title") ytitle("Y") xtitle("X")
graph export "output/figures/FILENAME.png", replace
```
-->

*No figures yet — add them as analysis progresses.*

---

## Regression Tables

<!--
TABLE TEMPLATE — copy and repeat:

### Table 1: [Title]

```{=html}
<!-- paste exported HTML table here, or reference a .tex file -->
```

```{stata}
#| eval: false
#| code-fold: true
#| code-summary: "Show Stata code"

* Regression code
reg y x1 x2 x3, robust
esttab using "output/tables/TABLE.tex", replace
```
-->

*No tables yet.*

---

## Summary Statistics

<!--
SUMMARY TEMPLATE:

### [Dataset name]

```{stata}
#| eval: false
#| code-fold: true
#| code-summary: "Show Stata code"

sum y x1 x2
tabstat y x1 x2, stats(mean sd min max n)
```

| Variable | Mean | SD | Min | Max | N |
|----------|------|----|-----|-----|---|
| [var] | — | — | — | — | — |
-->

*No summary statistics yet.*
```

---

## Step 5: Git init and initial commit

```powershell
cd PROJECT_NAME
git init
git add .
git commit -m "Initialize project: [Display Name]"
```

## Step 6: Create GitHub repo and push

```powershell
gh repo create PROJECT_NAME --private --source=. --remote=origin --push
```

If `gh` is not installed or not authenticated:
```
gh auth login
gh repo create PROJECT_NAME --private --source=. --remote=origin --push
```

## Step 7: Confirm and instruct

Tell the user:

- Folder created at `[path]/PROJECT_NAME/`
- GitHub repo: `https://github.com/[username]/PROJECT_NAME`
- **To preview the progress site:** open a terminal in `progress/` and run `quarto preview`
- **To publish:** run `quarto render` (outputs to `docs/`), then in GitHub repo Settings → Pages → set source to `main` branch, `/docs` folder
- **To add a result:** open `progress/results.qmd`, copy the relevant template block, fill in the figure/table path and the Stata code, save, re-render
- Suggest filling in `ideas.qmd` first with the research question before anything else
