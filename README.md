# LeaveBy

LeaveBy tells UCSD students when to leave to have a 95% chance of making it to class on time. It learns from how campus shuttles and San Diego buses and trolleys run compared with their schedules.

**DS3 Projects, Winter 2027.** Mentor: Kylan Huynh

**Status:** setup. The pipeline, model and app have not been built yet.

## What we're building

A public web app where you enter your stop, destination and class time, and get:

- a leave-by time
- the live odds of arriving on time
- how accurate past predictions were

We also test our own claim: when LeaveBy says 95%, are riders on time about 95% of the time?

## Tech stack

| Part | Tools |
|---|---|
| Language | Python |
| Analysis and modeling | pandas, scikit-learn |
| Data storage | BigQuery |
| Hosting | Google Cloud Run (data collector, API and web app) |
| Web app framework | To be chosen in the Week 2 design doc |

## Data

| Source | What it has | Key needed? |
|---|---|---|
| [UCSD Triton Transit](https://transportation.ucsd.edu/campus/shuttles/gtfs.html) | Shuttle positions, predicted arrivals, service alerts, timetable | No |
| [San Diego MTS live feed](https://www.sdmts.com/business-center/app-developers/real-time-data) | Bus and trolley positions, predicted arrivals | Yes |
| [San Diego MTS timetable](https://www.sdmts.com/business-center/app-developers) | Scheduled arrivals | No |

- The live data uses the [GTFS Realtime](https://gtfs.org/documentation/realtime/reference/) format, and the timetables use [GTFS Schedule](https://gtfs.org/documentation/schedule/reference/).
- No source gives actual arrival times. We work them out from vehicle positions.
- The feeds only show the present, so history has to be recorded as it happens. The mentor is recording raw snapshots until the team's own collector is running.
- Data files are never committed.
- MTS's [terms](https://www.sdmts.com/business-center/app-developers/terms-and-conditions) don't allow its trademarks alongside its data, so keep the MTS logo out of the app and slides.

## Plan

| Week | Deliverable |
|---|---|
| 2 | Design doc and project repo |
| 3 | Live data in BigQuery and a public app link |
| 4 | Clean arrival-time dataset |
| 5 | Delay analysis and a baseline that assumes everything runs on schedule |
| 6 | First model compared with the baseline |
| 7 | Working API |
| 8 | Working web app |
| 9 | Accuracy report and draft slides |
| 10 | Final app, report and DinoCage presentation (DS3's final pitch event) |

Write the design doc in `docs/LeaveBy-DesignDoc.md`. `docs/DesignDoc.md` explains what each section needs.
## Repository structure

```text
.
├── README.md
├── AGENTS.md         # project context for AI coding tools
├── requirements.txt
├── .env.example      # copy to .env for local settings
├── docs/             # design doc guide and code review checklist
├── notebooks/        # exploration only
├── src/              # reusable code: collection, cleaning, modeling, API
├── tests/
├── frontend/         # web app
├── infra/            # Google Cloud deployment
├── data/             # raw/ and processed/, contents not committed
├── models/           # contents not committed
└── results/          # contents not committed
```

## Quick start

1. Clone the repo, using the link from the green **Code** button on GitHub:
   ```bash
   git clone <repo-url>
   cd LeaveBy
   ```
2. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
   On Windows, use `python -m venv .venv`, then `.venv\Scripts\activate`.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create your local settings file. It stays on your computer and is never committed:
   ```bash
   cp .env.example .env
   ```
5. Check that everything works:
   ```bash
   pytest
   ```

You don't need the MTS key to work on LeaveBy. Get the saved snapshots from the mentor and put them in `data/raw/`. The key belongs in Google Secret Manager for the deployed collector, never in GitHub, Discord or a doc.

## Git and GitHub workflow for DS3 projects

Using Git and GitHub well is just as important as writing good code. A clean workflow makes collaboration easier and helps the project stay organized.

### 1. Use GitHub Issues for tracking work

Create an Issue for each task, bug, experiment, or feature request. Keep each issue focused and include:

- a short title
- a clear description of the work
- acceptance criteria if relevant
- labels such as bug, enhancement, documentation, or blocked

Example workflow:
- one issue for data cleaning
- one issue for model training
- one issue for documentation updates

### 2. Use branches to separate work

Each person or feature should usually work in its own branch. This prevents people from overwriting each other's changes.

Common branch commands:

```bash
git branch
git checkout -b feature/my-task
git checkout main
git branch -d feature/my-task
```

What they mean:
- `git branch` shows existing branches
- `git checkout -b feature/my-task` creates and switches to a new branch
- `git checkout main` switches back to the main branch
- `git branch -d feature/my-task` deletes a branch after it is merged

### 3. Use pull requests to merge code into main

When work is complete, open a Pull Request (PR) from your branch into `main`. A PR is the place to review changes, discuss issues, and confirm everything is ready.

Important rule:
- Only project managers or mentors should approve pull requests.
- Students should contribute code, but approvals should be handled by the designated maintainers.

### 4. Basic Git commands and what they mean

```bash
git clone <repo-url>
git status
git add <file>
git add .
git commit -m "Describe your change"
git push origin <branch-name>
git log
git merge <branch-name>
git rebase <branch-name>
```

What they mean:
- `git clone` copies a repository from GitHub to your local machine
- `git status` shows which files changed and what branch you are on
- `git add` stages files for commit
- `git commit` saves staged changes with a message
- `git push` uploads your local commits to GitHub
- `git log` shows recent commit history
- `git merge` combines another branch into your current branch
- `git rebase` reapplies your commits on top of another branch and can help keep history cleaner

### 5. Recommended team habits

- Pull the latest changes before starting work
- Keep commits small and descriptive
- Avoid committing large data files or secrets
- Open a PR early for feedback, not only at the end
- Resolve merge conflicts carefully and communicate with the team

### 6. Example workflow

```bash
git checkout main
git pull origin main
git checkout -b feature/data-cleaning
git status
git add .
git commit -m "Add initial data cleaning script"
git push origin feature/data-cleaning
```

Then open a Pull Request on GitHub and wait for approval from the appropriate project manager or mentor.
