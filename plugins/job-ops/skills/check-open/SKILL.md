---
name: check-open
description: Check whether a job posting is still open and accepting applications. Use when the user pastes a job link, asks "is this job still open", or before scoring or tailoring for a posting.
---

# check-open: is this job still live?

Goal: tell the user, with evidence, whether the posting is still open. Be honest about uncertainty.

## Procedure

1. Fetch the posting URL. If the user gave only a description with no link, say the open status cannot be verified from text alone and mark it `Unknown`.
2. Look for closure signals on the page:
   - Phrases like "no longer accepting applications", "position filled", "this job has expired", "job not found", "posting closed".
   - A redirect to a generic careers or search page.
   - An Apply button that is missing or disabled.
   - A 404 or empty page.
3. Look for open signals:
   - A working Apply button or application form link.
   - A recent posting date.
   - The role listed on the company's own careers page.
4. If the posting is on an aggregator, try to find the same role on the company's own careers page with a web search, since that is the more reliable source.
5. Check the posting date. A posting older than about 60 days is a caution flag, not proof of closure.

## Output

Give one of these verdicts, then one or two lines of evidence:

- **Open**: clear signs it is live.
- **Likely open**: no closure signs, but the page gave limited evidence.
- **Closed**: explicit closure sign or the page is gone.
- **Unknown**: could not read the page (login wall, blocked, description only).

Always mention the posting date if one was found. Never claim "Open" without something on the page or the company site to back it up.

If the verdict is **Closed**, offer to log it in the tracker with status `Closed` and stop. If **Unknown**, ask whether to continue anyway.
