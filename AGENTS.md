# AGENTS.md

Context for AI coding tools (Claude Code, Cursor, Codex, Copilot). Keep it short and accurate.

## Project overview

LeaveBy tells UCSD students when to leave to have a 95% chance of making it to class on time, using live and scheduled data from UCSD shuttles and San Diego MTS. It is a DS3 student project for Winter 2027.

**Status:** setup. The pipeline, model and app have not been built yet.
**Stack:** Python, pandas, scikit-learn, BigQuery, Google Cloud Run. The web framework is not chosen yet.

## Repo structure

```text
notebooks/   exploration only; import from src/ instead of redefining logic
src/         reusable code
tests/       pytest tests for src/
frontend/    web app
infra/       Google Cloud deployment
data/raw/    original snapshots; never edit or overwrite
data/processed/, models/, results/   generated files, not committed
docs/        design doc guide and code review checklist
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

## Commands

- Tests: `pytest` from the repo root
- Notebooks: `jupyter lab notebooks/`

There is no pipeline or app to run yet. Add its command here when there is.

## Data facts

- Live feeds are GTFS Realtime (protobuf). Timetables are GTFS Schedule (zipped CSV files).
- No source gives actual arrival times. They have to be worked out from vehicle positions.
- Match live trips to the timetable that was in effect on that date. Timetables change.
- GTFS times can go past 24:00:00 for trips that run after midnight.
- Service days and class times are in San Diego time (`America/Los_Angeles`). Feed timestamps are Unix time (UTC).
- Label data from campus breaks and holidays, because traffic then is not typical.

## Modeling rules

- Split training and test data by date, never randomly. Random splits leak information between trips on the same day.
- Always compare against the baseline that assumes everything runs on schedule.
- Report how often the 95% leave-by times worked on days the model has not seen.

## Code style

- Follow PEP 8.
- Every public function and class in `src/` needs a docstring.
- Use named constants instead of unexplained numbers.
- New logic in `src/` comes with a test.

## Git workflow

- One GitHub Issue per task. Work on a branch such as `feature/my-task`.
- Open a pull request into `main`. Only the mentor or project managers approve and merge.
- Run the review in `docs/codeReviewer.md` before opening a pull request.

## Never

- Commit secrets, `.env`, service account files or data files. Keep Google key files outside the repo.
- Print or log the MTS key. It is part of the request URL, so error messages can contain it.
- Edit or overwrite anything in `data/raw/`.
- Push directly to `main` or merge a pull request.
- Add a dependency without adding it to `requirements.txt` and saying so.
- Use the MTS logo or trademarks.

## Keeping this file current

When a change affects anything above (commands, structure, dependencies, conventions), update this file in the same pull request and mention it in your summary.
