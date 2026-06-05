---
name: NewProject
description: >
  Initialize a new PhD research project folder with standard structure for energy economics.
  Use this skill whenever the user says "new project", "start a project", "create project folder",
  "set up a research project", or invokes /NewProject. Creates folders for ideas, writing,
  literature, data (raw/processed), analysis with GIS and Stata subfolders (do/dta/log),
  output, and admin. Also scaffolds a static HTML progress website (4 pages: Overview, Ideas,
  Literature, Results) with a dark navy sidebar, academic styling, and collapsible Stata code
  blocks next to results — no build tools needed, works directly on GitHub Pages.
  Initializes a git repo and creates a private GitHub repository. Always trigger this skill
  when a PhD student or researcher wants to start a new research project from scratch.
---

# NewProject — PhD Research Project Initializer

You are setting up a new research project folder for a PhD student in energy economics.
The goal is a well-organized, version-controlled workspace they can start working in immediately,
including a static HTML progress website where results, code, and literature are documented as
work unfolds. The site works directly in any browser — no build step, no Quarto needed.

## Step 1: Get the project name

Ask: "What should we call this project? (This becomes the folder name and GitHub repo name.)"

Use the answer as `PROJECT_NAME`. Convert spaces to hyphens for the folder/repo
(e.g., "Carbon Tax Study" → `carbon-tax-study`), but keep the display name for titles.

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
└── progress/          ← static HTML site lives here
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
| `progress/` | Static HTML progress website |

## Progress Site

Open `progress/index.html` directly in any browser, or enable GitHub Pages on the repo
(Settings → Pages → source: main branch, /progress folder) for a public URL.
```

## Step 4: Scaffold the static HTML progress site

Create seven files inside `progress/`: one shared stylesheet and six HTML pages.
All pages share the same dark navy sidebar layout and academic typography.

Use today's date and the project display name wherever placeholders appear below.

---

### `progress/style.css`

```css
/* Academic progress site shared styles */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --sidebar-width: 240px;
  --navy: #1b2d4f;
  --accent: #2e6da4;
  --accent-light: #e8f0f8;
  --text: #1a1a1a;
  --muted: #555;
  --border: #dde3ea;
  --bg: #f7f8fa;
  --white: #ffffff;
  --code-bg: #f0f2f5;
  --green: #2e7d52;
  --amber: #b35c00;
}

body { font-family: Georgia, serif; font-size: 16px; line-height: 1.7;
       color: var(--text); background: var(--bg); display: flex; min-height: 100vh; }

/* Sidebar */
#sidebar { width: var(--sidebar-width); min-height: 100vh; background: var(--navy);
           color: #c8d4e8; display: flex; flex-direction: column;
           position: fixed; top: 0; left: 0; overflow-y: auto; z-index: 100; }
#sidebar .brand { padding: 1.6rem 1.2rem 1rem; border-bottom: 1px solid rgba(255,255,255,0.1); }
#sidebar .brand h1 { font-size: 0.95rem; font-weight: bold; color: #fff;
                     line-height: 1.3; font-family: Georgia, serif; }
#sidebar .brand p { font-size: 0.72rem; color: #8fa8cc; margin-top: 0.3rem;
                    font-family: system-ui, sans-serif; }
#sidebar nav { padding: 1rem 0; flex: 1; }
#sidebar nav .nav-section { font-size: 0.65rem; text-transform: uppercase;
  letter-spacing: 0.1em; color: #6a88b0; padding: 0.8rem 1.2rem 0.3rem;
  font-family: system-ui, sans-serif; }
#sidebar nav a { display: flex; align-items: center; gap: 0.5rem;
  padding: 0.45rem 1.2rem; color: #b0c4de; text-decoration: none;
  font-size: 0.875rem; font-family: system-ui, sans-serif;
  border-left: 3px solid transparent; transition: background 0.15s, color 0.15s; }
#sidebar nav a:hover { background: rgba(255,255,255,0.06); color: #fff; }
#sidebar nav a.active { background: rgba(255,255,255,0.1); color: #fff; border-left-color: #5b9bd5; }
#sidebar nav a .icon { font-size: 0.85rem; width: 1rem; text-align: center; }
#sidebar .sidebar-footer { padding: 1rem 1.2rem; font-size: 0.7rem; color: #4a6888;
  border-top: 1px solid rgba(255,255,255,0.07); font-family: system-ui, sans-serif; }

/* Main content */
#main { margin-left: var(--sidebar-width); flex: 1; padding: 2.5rem 3rem 4rem; max-width: 900px; }

/* Typography */
h1 { font-size: 1.7rem; color: var(--navy); margin-bottom: 0.25rem; line-height: 1.2; }
h2 { font-size: 1.2rem; color: var(--navy); margin: 2rem 0 0.6rem;
     padding-bottom: 0.3rem; border-bottom: 1px solid var(--border); }
h3 { font-size: 1rem; color: var(--accent); margin: 1.4rem 0 0.4rem; }
p  { margin-bottom: 0.9rem; }
a  { color: var(--accent); text-decoration: none; }
a:hover { text-decoration: underline; }
.page-subtitle { font-size: 0.9rem; color: var(--muted); font-family: system-ui, sans-serif; margin-bottom: 1.5rem; }
.page-meta { font-size: 0.8rem; color: var(--muted); font-family: system-ui, sans-serif;
             margin-bottom: 2rem; padding-bottom: 1rem; border-bottom: 1px solid var(--border); }

/* Research question highlight */
.rq { background: var(--navy); color: #e8eef7; border-radius: 8px;
      padding: 1.2rem 1.5rem; margin: 1.5rem 0; font-style: italic;
      font-size: 1.05rem; line-height: 1.6; }

/* Callout boxes */
.callout { border-radius: 6px; padding: 0.9rem 1.1rem; margin: 1.2rem 0;
           font-family: system-ui, sans-serif; font-size: 0.88rem; border-left: 4px solid; }
.callout-note { background: #eaf2fb; border-color: var(--accent); }
.callout-tip  { background: #eaf5ef; border-color: var(--green); }
.callout-warn { background: #fdf3e3; border-color: var(--amber); }
.callout strong { display: block; margin-bottom: 0.2rem; }

/* Tables */
table { width: 100%; border-collapse: collapse; font-size: 0.875rem;
        font-family: system-ui, sans-serif; margin: 1rem 0 1.5rem; }
thead tr { background: var(--navy); color: #fff; }
thead th { padding: 0.55rem 0.8rem; text-align: left; font-weight: 600; }
tbody tr:nth-child(even) { background: #f0f4f9; }
tbody td { padding: 0.45rem 0.8rem; border-bottom: 1px solid var(--border); vertical-align: top; }

/* Status badges */
.badge { display: inline-block; padding: 0.15rem 0.55rem; border-radius: 20px;
         font-size: 0.72rem; font-family: system-ui, sans-serif; font-weight: 600; }
.badge-blue  { background: var(--accent-light); color: var(--accent); }
.badge-green { background: #e2f4eb; color: var(--green); }
.badge-amber { background: #fff0db; color: var(--amber); }
.badge-gray  { background: #eee; color: #666; }

/* Milestones */
.milestones { list-style: none; margin: 0.5rem 0 1.5rem; }
.milestones li { display: flex; align-items: baseline; gap: 0.7rem;
                 padding: 0.4rem 0; border-bottom: 1px solid var(--border);
                 font-family: system-ui, sans-serif; font-size: 0.88rem; }
.milestones li:last-child { border-bottom: none; }
.milestones .ms-icon  { font-size: 1rem; width: 1.2rem; text-align: center; }
.milestones .ms-label { flex: 1; }
.milestones .ms-date  { color: var(--muted); font-size: 0.78rem; }

/* Update log */
.update-log { margin: 0.5rem 0; }
.update-entry { display: flex; gap: 1rem; padding: 0.6rem 0;
                border-bottom: 1px solid var(--border);
                font-size: 0.88rem; font-family: system-ui, sans-serif; }
.update-date { color: var(--accent); font-weight: 600; min-width: 90px; }

/* Collapsible code blocks */
details.code-block { background: var(--code-bg); border: 1px solid var(--border);
                     border-radius: 6px; margin: 0.8rem 0 1.2rem;
                     font-family: system-ui, sans-serif; font-size: 0.8rem; }
details.code-block summary { padding: 0.5rem 0.9rem; cursor: pointer;
                              color: var(--accent); font-weight: 600; user-select: none; }
details.code-block summary:hover { background: rgba(46,109,164,0.06); }
details.code-block pre { padding: 0.8rem 1rem; overflow-x: auto;
                         border-top: 1px solid var(--border);
                         font-family: 'Consolas', 'Courier New', monospace;
                         font-size: 0.8rem; line-height: 1.5; color: #1a1a1a; }

/* Result placeholder */
.result-pending { background: var(--bg); border: 2px dashed var(--border); border-radius: 6px;
                  padding: 1.5rem; text-align: center; color: var(--muted);
                  font-family: system-ui, sans-serif; font-size: 0.85rem; margin: 1rem 0; }

/* Overview cards */
.cards { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin: 1.2rem 0; }
.card { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 1rem 1.2rem; font-family: system-ui, sans-serif; }
.card h4 { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.05em; color: var(--muted); margin-bottom: 0.3rem; }
.card p  { font-size: 0.95rem; font-weight: 600; color: var(--navy); margin: 0; }

@media (max-width: 768px) {
  #sidebar { position: relative; width: 100%; min-height: auto; }
  body { flex-direction: column; }
  #main { margin-left: 0; padding: 1.5rem; }
  .cards { grid-template-columns: 1fr; }
}
```

---

### Sidebar nav snippet (reused in all 6 pages)

Every page has the same `<aside id="sidebar">` block. The only difference is which `<a>` gets `class="active"`. The sidebar has two sections: **Pages** (links to all 6 pages) and **On this page** (anchor links to `<h2>` sections on the current page). Each page also gets a live "Page saved" timestamp via `document.lastModified` in a `<script>` tag before `</body>`.

```html
<aside id="sidebar">
  <div class="brand">
    <h1>[Display Name]</h1>
    <p>PhD Research · Energy Economics</p>
  </div>
  <nav>
    <div class="nav-section">Pages</div>
    <a href="index.html" class="active">🏠 Overview</a>
    <a href="ideas.html">💡 Ideas &amp; Design</a>
    <a href="literature.html">📚 Literature</a>
    <a href="data.html">🗄️ Data</a>
    <a href="results.html">📊 Results</a>
    <a href="notes.html">📝 Notes &amp; Recs</a>
    <div class="nav-section">On this page</div>
    <!-- anchor links to h2 sections on this page -->
  </nav>
  <div class="sidebar-footer">
    Started: [YYYY-MM-DD]<br>
    Status: In Progress<br>
    <span id="last-mod" style="font-size:0.65rem;"></span>
  </div>
</aside>
```

Live timestamp script (place before `</body>` on every page):
```html
<script>
  var d = new Date(document.lastModified);
  document.getElementById('last-mod').textContent = 'Page saved: ' + d.toLocaleDateString('en-GB');
</script>
```

---

### `progress/index.html` — Overview page

Sidebar "On this page" anchors: Milestones, Next Steps, Update Log.

Sections:
- **Research Question** — `.rq` block
- **At a Glance** — `.cards` grid (Method, Treatment, Outcomes, Period)
- **Status callout** — current stage and immediate next action
- **Milestones** — `.milestones` list with ✅/🔄/⬜ icons and dates. Standard PhD stages: Research design → Data downloaded → Literature review → Data cleaned → Spatial merge → Analysis panel → DiD regressions → Robustness → First draft → Submitted
- **Next Steps** — numbered `.milestones` list with priority badges (badge-amber = High, badge-blue = Medium, badge-gray = Later)
- **Update Log** — `.update-log` with reverse-chronological dated entries

---

### `progress/ideas.html` — Ideas & Design page

Sidebar "On this page" anchors: Research Question, Motivation, Identification, Data Sources, Scope, Target Journals, Idea Evolution.

Sections:
- **Research Question** — `.rq` block
- **Motivation** — why the question matters, what gap it fills
- **Identification Strategy** — table (Treatment / Outcome / Variation / Estimator); numbered hypotheses; threats-and-mitigations table
- **Data Sources** — sub-tables for Treatment, Outcome, Controls (with download links)
- **Scope Decisions** — table (Geography, Time, Plant types, Spatial unit)
- **Comparison to Prior Work** — table vs. related papers
- **Target Journals** — table with notes
- **Idea Evolution** — `.update-log` with dated entries

---

### `progress/literature.html` — Literature page

Sidebar "On this page" anchors: Reading List, one per theme, Gaps.

Sections:
- **Reading List** — table: Authors | Year | Title | Journal | Key Takeaway | Status (⬜/🔄/✅/⭐)
- **Theme sections** — prose per theme
- **Gaps Identified** — `.callout callout-warn` + bullet list

---

### `progress/data.html` — Data page

Sidebar "On this page" anchors: Treatment, Outcome, NH3 Supplement, Controls, Merge Strategy, Data Quality.

Sections:
- **Treatment Data** — status callout, field dictionary table, data warnings, Stata code block for loading/filtering
- **Outcome Data** — coverage table, variable table, files table, Stata code block
- **NH3 Supplement** — source and format, emissions-vs-concentration warning, Stata code block
- **Controls** — table of variables still to download (with links and status badges)
- **Merge Strategy** — numbered steps table (spatial join → aggregate → merge → first_treated → controls)
- **Data Quality Notes** — bullet list of known issues (CAMS gap-fill, boundary changes, mixed dataset, scenario choice, falsification variable)

---

### `progress/results.html` — Results page

Sidebar "On this page" anchors: Summary Stats, Maps & Figures, Regression Tables, Robustness.

Each result block:
1. `<h3>` title
2. Rendered output (image) OR `.result-pending` placeholder
3. `<details class="code-block"><summary>Show Stata code</summary><pre>…</pre></details>`

Sections: Summary Statistics, Maps & Figures, Regression Tables, Robustness.

---

### `progress/notes.html` — Notes & Recommendations page

Sidebar "On this page" anchors: Recommendations, Watch Points, Next Steps, Open Questions.

Sections:
- **Recommendations** — `.callout callout-tip` boxes grouped by On Identification, On Data, On the Paper
- **Watch Points** — table: Issue | Risk level | Mitigation
- **Next Steps** — numbered table: Task | Tool | Priority badge
- **Open Questions** — `.update-log` style entries (label as date field, question as body)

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

If `gh` is not installed:
```
# Install: winget install GitHub.cli
# Then: gh auth login
gh repo create PROJECT_NAME --private --source=. --remote=origin --push
```

## Step 7: Confirm and instruct

Tell the user:

- Folder created at `[path]/PROJECT_NAME/`
- GitHub repo: `https://github.com/[username]/PROJECT_NAME`
- **To view the site now:** open `progress/index.html` directly in any browser (no server needed)
- **To publish on GitHub Pages:** go to repo Settings → Pages → source: main branch, `/progress` folder — get a live URL at `https://[username].github.io/PROJECT_NAME`
- **To add a result:** open `progress/results.html`, copy a `<details class="code-block">` block, paste the figure/table and do-file code, save
- Suggest filling in `ideas.html` first with the research question
