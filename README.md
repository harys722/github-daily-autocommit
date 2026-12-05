# GitHub Daily Auto-Commit

Automatically maintain your GitHub contribution streak with at least one commit every UTC day.

## Why Use This?

Life gets busy, and you may not always have time to contribute to GitHub. This repository automates daily commits so you can stay consistent, even when you're away or on vacation.

Track your current and longest streak using [GitHub Readme Streak Stats](https://streak-stats.demolab.com/).

## How It Works

- GitHub Actions runs 8 times daily.
- The first successful run makes the daily commit.
- Duplicate runs automatically exit.
- `commits.json` stores commit history.
- `streaks.json` tracks daily streaks.
- Supports PKT, IST, and UTC time display.

## Reliability

To reduce missed days, the repository includes:
- 8 daily triggers to handle scheduling delays.
- Duplicate protection to prevent extra commits.
- Up to 5 push retries.
- Concurrency control to prevent overlapping runs.

### Manual Run

Go to **Actions → Daily Auto Commit → Run workflow**. Enable `force` to commit even if today's commit already exists.

### Optional Backup

For extra reliability, use [cron-job.org](https://cron-job.org) to trigger the workflow through the GitHub API every 2–3 hours.
