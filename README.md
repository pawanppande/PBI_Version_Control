# Git Version Control for Power BI & Microsoft Fabric
### A free, practical alternative to SharePoint versioning, no Premium licence required

---

## Why Git for Power BI?

If you've ever sent a file called `SalesDashboard_v3_FINAL_revised2.pbix` over email or teams or uplaod it on sharepoint, this guide is for you.

SharePoint gives you timestamped file versions. Git gives you **named, described, diffable, reversible history** — the same system that software engineers use to manage code across teams of hundreds. The good news: you don't need a Premium licence, Azure DevOps, or any paid tool to make this work for Power BI.

| | SharePoint | Git + pbi-tools |
|---|---|---|
| Cost | Included in M365 | Free |
| Version history | Timestamped files only | Full commit history with messages |
| Diffing | Download and compare manually | Line-level text diffs |
| Branching | No | Yes |
| Collaboration | Overwrite risk | Merge / PR workflow |
| Rollback | Download old version | `git checkout` any commit |

---

## How it works

Power BI's `.pbix` is a binary file — Git can store it, but can't diff it meaningfully. The key tool that unlocks everything is **pbi-tools**, which "explodes" a `.pbix` into plain text files:

```
ECI Anamolies/              ← My report name 
  Report/
    Layout                  ← JSON — the visual layout
  DataModel/
    tables/                 ← one file per table (TMDL format)
    relationships.json
    measures.json
  Mashup/
    Package/Formulas/Section1.m   ← your M queries
```
<img width="351" height="312" alt="image" src="https://github.com/user-attachments/assets/9df0a7c7-7632-45ab-855f-c05295b9d47e" />

These text files are fully diffable — you can see exactly which measure changed, which visual moved, which M query was edited. Git tracks the delta between commits, so you only ever commit what's new.
<img width="1617" height="688" alt="image" src="https://github.com/user-attachments/assets/85edcb9d-c235-464c-be4e-7bec44f95bee" />

---

## Prerequisites

All free:

- [Git](https://git-scm.com/) — version control engine
- [VS Code](https://code.visualstudio.com/) — editor with built-in Git GUI (optional but recommended)
- [pbi-tools](https://pbi.tools/) — extracts `.pbix` to text files
- A free repo on [GitHub](https://github.com) or [GitLab](https://gitlab.com)

---

## Setup (one time)

### 1. Install pbi-tools

Download the latest release from [pbi.tools](https://pbi.tools/), extract the zip, and add the folder to your system `PATH`. Verify:
Watch the tutorial for installation here -> https://pbi.tools/tutorials/getting-started-cli.html
```bash
pbi-tools info
```

### 2. Create your Git repo

Create a free repo on GitHub, then clone it locally:

```bash
git clone https://github.com/yourname/my-powerbi-reports.git
cd my-powerbi-reports
```

Add a `.gitignore` at the root:

```
*.pbix.lock
.vs/
Thumbs.db
```

### 3. Set your Git identity (once per machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
```

---

## Day-to-day workflow

### Making and committing changes

After editing in Power BI Desktop, save the `.pbix`, then:

```bash
# 1. Extract the .pbix to text files
pbi-tools extract "ECI_Anamolies.pbix"
Note - If you are getting an error then try to use the full path like '"/d/Pawan/Power BI/pbi-tools/pbi-tools.exe" extract "ECI_Anamolies.pbix"

# 2. Check what changed
git status

# 3. Review the actual line-level diff
git diff --stat

# 4. Stage all changes
git add .

# 5. Commit with a meaningful message
git commit -m "Add YTD revenue measure to Sales table"

# 6. Push to remote
git push origin main
```

Git only commits what has changed since the last commit — unchanged files are automatically skipped.

### To rebuild a .pbix from source

```bash
pbi-tools compile "ECI Anamolies" -outPath "ECI Anamolies-rebuilt.pbix"
```

---

## Essential Git commands

| Command | What it does |
|---|---|
| `git status` | Show modified, staged, and untracked files |
| `git diff` | Line-level diff of unstaged changes |
| `git diff --staged` | Review what's staged before committing |
| `git log --oneline` | Compact commit history |
| `git add .` | Stage all changes |
| `git add <file>` | Stage a specific file only |
| `git commit -m "message"` | Commit staged changes |
| `git push origin main` | Upload commits to remote |
| `git pull origin main` | Download latest from remote |
| `git checkout -b feature/name` | Create and switch to a new branch |
| `git revert <hash>` | Safely undo a commit (preserves history) |
| `git stash` | Shelve uncommitted changes temporarily |
| `git stash pop` | Restore stashed changes |

---

## Team collaboration

### The golden rule: nobody commits to `main` directly

Main holds the clean, working version at all times. Every developer works on their own branch.

### Branch-based workflow

```bash
# Start from the latest main
git checkout main
git pull origin main

# Create your feature branch
git checkout -b feature/anamolies-dashboard

# ... make changes, extract, commit ...

# Push your branch
git push origin feature/anamolies-dashboard

# Raise a Pull Request on GitHub for review
```

When a teammate raises a Pull Request, reviewers see a text diff of exactly what changed in the data model or report layout — no more "I changed something in the PBIX, good luck finding it."

### Sync daily to avoid conflicts

```bash
git checkout main
git pull origin main
git checkout your-branch
git merge main            # bring latest main into your branch
```

### Suggested folder structure for a team

```
my-powerbi-repo/
  reports/
    SalesDashboard/       ← Developer A's report
    ExecReport/           ← Developer B's report
    FinanceModel/         ← Developer C's report
  shared/
    themes/
    datasets/
  .gitignore
  README.md
```

Each developer primarily touches their own subfolder — conflicts are rare without any extra effort.

### Resolving conflicts

When two developers edit the same file, Git flags a conflict. Since everything is plain text, VS Code shows it clearly:

```
<<<<<<< HEAD (your change)
"expression": "SUMX(Sales, Sales[Qty] * Sales[Price])"
=======
"expression": "CALCULATE(SUM(Sales[Revenue]), USERELATIONSHIP(...))"
>>>>>>> main (their change)
```

Pick the correct version (or combine both), save, then:

```bash
git add .
git commit -m "Resolve conflict in Revenue measure"
```

---

## Branch strategy recommendation

```
main (production — always clean)
  └── release (staging / UAT)
        └── dev (integration)
              ├── feature/sales-dashboard
              ├── feature/exec-report
              └── fix/date-filter-bug
```

Each developer works on a `feature/` or `fix/` branch. Changes flow upward through Pull Requests, with reviews at each stage.

---

## What gets tracked in the repo

Every file pbi-tools extracts is plain text and fully diffable:

- Report layout JSON (visuals, pages, filters)
- Data model definitions (tables, columns, measures in TMDL format)
- M queries (Power Query / Mashup)
- Relationships and metadata
- Theme files
- Custom visuals manifest

The `.pbix` binary itself does **not** need to be committed — the extracted folder is your source of truth. The `.pbix` is a build artifact you generate from source when needed.

---

## Resources

- [pbi-tools documentation](https://pbi.tools/tutorials/getting-started-cli.html)
- [Git official documentation](https://git-scm.com/doc)
- [GitHub free plan](https://github.com/pricing)
- [VS Code Source Control](https://code.visualstudio.com/docs/sourcecontrol/overview)

---

*Built without Azure DevOps, without Premium licences, and without SharePoint.*
