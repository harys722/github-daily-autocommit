# GitHub Daily Auto-Commit Repository

This repository automatically makes **at least one commit every UTC day** using GitHub Actions. It is built so that a late, skipped or dropped GitHub cron run can't break your streak (see [Reliability](#reliability-why-it-doesnt-miss-a-day)).

## Why Use This?

On GitHub, many developers contribute their code and work every day. Many of users has the highest days streaks. A streak is a feature that tracks the number of consecutive days a developer contributes at least one commit. Streaks can be a powerful motivator, encouraging developrs to practice regularly and avoid breaking their streak. However, sometimes due to family reasons or other busy works, a user may forget or be unable to contribute. For this, you can use this auto-commit repository to ensure that you will not lose your streaks in any way. 

This repository can automatically make daily commits for you and you can enjoy your days and vacations without any worries.

By using the service below, you can track your total contributions, current streak,and longest streak and display them on your GitHub profile README.

- [GitHub Readme Streak Stats](https://streak-stats.demolab.com/)
 


## How it works?

- A GitHub Action is triggered 8 times a day by cron (spread out on purpose)
- The first run of each UTC day commits; later runs notice and exit in seconds
- Python script updates commit and streak logs
- All commits are permanently stored in `commits.json`
- Daily streak progress is tracked in `streaks.json`
- Time is displayed in your configured timezone (PKT/IST/UTC)

## Data Files

- **`commits.json`**

Stores all commits with timestamps, no deletion after any number of commits.

- **`streaks.json`**  

Tracks daily streak progress with format: "Day X: [TIME]"

## Timezone Configuration

Change the timezone in `update_activity.py`:
```python
TIMEZONE = 'Asia/Karachi'  # For PKT
TIMEZONE = 'UTC'           # For UTC
```

`TIMEZONE` only changes how times are *displayed* in the JSON files. Which
day a commit belongs to is decided by GitHub, in UTC (see below).

## Reliability: why it doesn't miss a day

GitHub's cron scheduler is **best effort**. According to GitHub's docs, scheduled runs can be delayed during busy periods (the start of every hour is
the busiest), and if load is high enough some queued runs can be dropped.
A single trigger a day (especially at `:00`) can therefore start hours late or
not at all, and one missed UTC day ends a streak.

To make that practically impossible, this repo uses three layers:

1. **8 triggers a day** in `.github/workflows/auto-comit.yml`, at odd minutes
   (`00:37, 03:19, 06:53, 09:27, 12:41, 15:13, 18:47, 21:29` UTC). If some are late or
   dropped, the others still land inside the same UTC day.
2. **A "did we already commit today?" guard.** The first run of the UTC day
   makes the commit; every later run checks the latest commit's UTC date and
   exits within a few seconds. You still get exactly one entry per day in
   `commits.json` / `streaks.json`.
3. **Push retries** (up to 5 attempts, with a rebase in between) in case the
   push races with something else.

Runs are also serialized (`concurrency`) so a burst of late runs can't overlap.

### Manual run

Actions tab -> **Daily Auto Commit** -> **Run workflow**. Because of the guard,
a manual run does nothing if today (UTC) already has a commit. Tick **force**
to commit anyway.

### Optional: bulletproof backup trigger (outside GitHub's scheduler)

GitHub's own scheduler is still the single point of failure. To remove even
that, let a free external cron service poke the workflow through the API. It is
safe to combine with the built-in triggers because of the guard.

1. Create a **fine-grained personal access token**: GitHub -> Settings ->
   Developer settings -> Personal access tokens -> Fine-grained tokens.
   Repository access: *only this repo*. Permission: **Actions -> Read and write**.
2. At [cron-job.org](https://cron-job.org) (free) create a job that runs every
   2-3 hours:
   - URL: `https://api.github.com/repos/harys722/YOUR_REPO/actions/workflows/auto-comit.yml/dispatches`
   - Method: `POST`
   - Headers: `Accept: application/vnd.github+json`,
     `Authorization: Bearer YOUR_TOKEN`, `X-GitHub-Api-Version: 2022-11-28`
   - Body: `{"ref":"main"}`
3. A successful call returns HTTP `204`.

Replace `YOUR_REPO` with this repository's name and `main` with your default branch if different.

---

*This repository maintains consistent GitHub activity through automated commits.*
