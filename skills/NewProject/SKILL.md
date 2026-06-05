---
name: NewProject
description: >
  Initialize a new PhD research project folder with standard structure for energy economics.
  Use this skill whenever the user says "new project", "start a project", "create project folder",
  "set up a research project", or invokes /NewProject. Creates folders for ideas, writing,
  literature, data (raw/processed), analysis with GIS and Stata subfolders (do/dta/log),
  output, and admin. Also generates a README, a GitHub Pages progress tracker (progress/index.html),
  initializes a git repo, and creates a private GitHub repository. Always trigger this skill
  when a PhD student or researcher wants to start a new research project from scratch.
---

# NewProject — PhD Research Project Initializer

You are setting up a new research project folder for a PhD student in energy economics.
The goal is a well-organized, version-controlled workspace they can start working in immediately.

## Step 1: Get the project name

Ask the user: "What should we call this project? (This becomes the folder name and GitHub repo name.)"

Use the answer as `PROJECT_NAME`. If they give a name with spaces, convert to kebab-case for the folder (e.g., "Carbon Tax Study" → `carbon-tax-study`), but keep the display name as-is for the README.

## Step 2: Create the folder structure

Create the following directories inside `PROJECT_NAME/`:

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
├── admin/
└── progress/
```

Use PowerShell `New-Item -ItemType Directory -Force` for each path, or a single loop. Create from the current working directory unless the user specifies otherwise.

## Step 3: Create README.md

Write `PROJECT_NAME/README.md`:

```markdown
# [Display Name]

**Started:** [today's date, YYYY-MM-DD]
**Status:** In Progress

## Research Question

> [Write your main research question here]

## Overview

[Brief description of the project — what it studies, why it matters, what data/methods you plan to use]

## Folder Structure

| Folder | Purpose |
|--------|---------|
| `ideas/` | Research questions, hypotheses, brainstorming |
| `writing/` | Drafts, outlines, submission versions |
| `literature/` | Papers, PDFs, reading notes |
| `data/raw/` | Original data — never edit these files |
| `data/processed/` | Cleaned/transformed datasets |
| `analysis/gis/` | GIS project files and spatial analysis |
| `analysis/stata/do/` | Stata do-files |
| `analysis/stata/dta/` | Stata datasets |
| `analysis/stata/log/` | Stata log files |
| `output/` | Figures, tables, results |
| `admin/` | Deadlines, funding, correspondence |
| `progress/` | Project progress webpage (GitHub Pages) |

## Notes

```

## Step 4: Create progress/index.html

Write a clean, minimal HTML page to `PROJECT_NAME/progress/index.html`. It should be GitHub Pages-ready (no build step, pure HTML/CSS). Use a calm academic color palette (white background, dark text, a single accent color like `#2c5f8a`).

Include these sections:
- **Header** with project title and last-updated date
- **Research Question** — editable placeholder text
- **Status** — a simple badge or label (e.g., "In Progress")
- **Key Milestones** — an unordered list with checkboxes (HTML checkboxes, not functional — just visual)
- **Recent Updates** — a reverse-chronological log section

Example structure (adapt styling as you see fit):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Project Name] — Progress</title>
  <style>
    body { font-family: Georgia, serif; max-width: 760px; margin: 2rem auto; padding: 0 1rem; color: #222; }
    h1 { color: #2c5f8a; border-bottom: 2px solid #2c5f8a; padding-bottom: 0.3rem; }
    h2 { color: #2c5f8a; margin-top: 2rem; }
    .status { display: inline-block; background: #e8f0f7; color: #2c5f8a; padding: 0.2rem 0.7rem; border-radius: 4px; font-size: 0.9rem; }
    .milestone { list-style: none; padding: 0; }
    .milestone li { padding: 0.3rem 0; }
    .update { border-left: 3px solid #2c5f8a; padding-left: 1rem; margin: 0.8rem 0; }
    .date { font-size: 0.85rem; color: #666; }
    footer { margin-top: 3rem; font-size: 0.8rem; color: #999; }
  </style>
</head>
<body>
  <h1>[Project Name]</h1>
  <p class="status">In Progress</p>
  <p class="date">Last updated: [YYYY-MM-DD]</p>

  <h2>Research Question</h2>
  <p><em>[Write your main research question here]</em></p>

  <h2>Key Milestones</h2>
  <ul class="milestone">
    <li>☐ Literature review complete</li>
    <li>☐ Data collection complete</li>
    <li>☐ Empirical analysis complete</li>
    <li>☐ First draft complete</li>
    <li>☐ Submitted</li>
  </ul>

  <h2>Recent Updates</h2>
  <div class="update">
    <p class="date">[YYYY-MM-DD]</p>
    <p>Project initialized.</p>
  </div>

  <footer>PhD Research — Energy Economics</footer>
</body>
</html>
```

Fill in the actual project name and today's date in the placeholders.

## Step 5: Git init and initial commit

```powershell
cd PROJECT_NAME
git init
git add .
git commit -m "Initialize project: [Project Name]"
```

## Step 6: Create GitHub repo and push

Use the `gh` CLI to create a private repo and push:

```powershell
gh repo create PROJECT_NAME --private --source=. --remote=origin --push
```

If `gh` is not authenticated or not installed, tell the user and give them the two commands to run manually:
```
gh auth login
gh repo create PROJECT_NAME --private --source=. --remote=origin --push
```

## Step 7: Confirm

Tell the user:
- The folder was created at `[path]/PROJECT_NAME/`
- The GitHub repo is live at `https://github.com/[username]/PROJECT_NAME`
- They can enable GitHub Pages in repo Settings → Pages → source: `progress/` folder (or `main` branch, `progress/` folder) to host the progress tracker
- Suggest they open `README.md` first and fill in their research question
