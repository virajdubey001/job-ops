# job-ops

A personal, open job search assistant for Claude. It checks whether a job is still open, scores how well it fits your CV, drafts a tailored CV and application answers, and keeps a tracker. **It never applies for you.** You review everything and press Submit yourself.

## What it does

| Skill | Purpose |
|---|---|
| `job-ops` | Main entry point and first-time setup |
| `check-open` | Checks if a posting is still live |
| `score-fit` | Scores fit out of 100 with honest gaps |
| `tailor-application` | Tailored CV and answers, using only facts from your CV |
| `track-jobs` | Application tracker in a simple CSV |

## Install (Claude desktop app, Code tab)

1. Put this folder in a GitHub repository (see START-GUIDE.md).
2. In the Claude desktop app open Customize, then Plugins.
3. Select Add, then Add marketplace, and paste `YOUR-GITHUB-USERNAME/job-ops`.
4. Open Discover, find job-ops, and select Add.
5. Open the Code tab, start a new session, and type `/job-ops:job-ops` or paste a job link.

## Install (terminal)

```
/plugin marketplace add YOUR-GITHUB-USERNAME/job-ops
/plugin install job-ops@job-ops
```

## Your data

Your CV, profile, tracker, reports and tailored applications are saved in a folder called `job-ops-data` in your home folder. Updating the plugin never touches them.

## Honesty rules built in

- Only facts from your CV are used. Nothing is invented.
- Gaps are shown as gaps.
- No application is submitted, filled in or emailed for you.
