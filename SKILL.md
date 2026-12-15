---
name: track-jobs
description: Add, update and review jobs in the user's application tracker. Use when the user wants to log a job, change a status (applied, interview, rejected, offer), see their pipeline, or asks what to follow up on.
---

# track-jobs: the application tracker

The tracker is a CSV file at `~/job-ops-data/tracker.csv`. Create it with this header if it does not exist:

```
id,date_added,company,role,location,link,status,fit_score,date_applied,next_step,follow_up_date,report,notes
```

## Statuses

`Evaluating`, `Skipped`, `Closed`, `Ready to apply`, `Applied`, `Interview`, `Offer`, `Rejected`, `Withdrawn`

Use `Ready to apply` only when a tailored application exists. Use `Applied` only when the user says they have submitted it. Never mark something `Applied` on your own.

## Operations

**Add a job.** Append a row. `id` is the next integer. Fill `date_added` with today's date (YYYY-MM-DD), `fit_score` from the score report if one exists, and `report` with the report filename. Before adding, check for an existing row with the same company, role and link, and update it instead of creating a duplicate.

**Update a job.** Find the row by company and role (ask if more than one matches). Change only the fields the user mentioned. When status becomes `Applied`, set `date_applied` and suggest a follow-up date about 7 to 10 days later.

**Review the pipeline.** Read the CSV and show a short summary:
- Counts by status.
- Jobs with a follow-up date today or overdue.
- Jobs stuck in `Applied` for more than 14 days with no update.
- Highest fit scores still in `Evaluating` or `Ready to apply`.

Keep it to a compact table plus two or three suggested next actions.

## Care with the file

- Quote any field that contains a comma or newline so the CSV stays valid.
- Never delete rows. To remove a job from view, set its status to `Skipped` or `Withdrawn`.
- Before rewriting the whole file, read it first and preserve every existing row exactly.
- Tell the user what you changed in one line after each edit.
