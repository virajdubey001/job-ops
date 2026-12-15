---
name: tailor-application
description: Draft a tailored CV and answers to application questions for a specific job, using only facts from the user's CV. Use after score-fit when the user wants to apply, or when they ask to tailor their CV or write application answers.
---

# tailor-application: truthful, targeted drafts

Read `~/job-ops-data/cv.md` and `~/job-ops-data/profile.md`. The master CV is the only source of facts.

## Hard rules

- Do not add any employer, title, date, degree, certification, tool, metric or achievement that is not in `cv.md` or stated by the user in this conversation.
- Do not exaggerate scope or results. Rephrase, reorder and emphasize; do not invent.
- If the job asks for something the CV does not show, leave it out of the CV and list it under "Not covered" so the user can decide what to do. Do not fill it with vague filler.
- Never edit `cv.md`. Write tailored versions to a new file.

## Procedure

1. List the top 6 to 8 requirements and keywords from the posting.
2. Map each one to evidence in the CV. Note which have none.
3. Draft the tailored CV in Markdown:
   - A 2 to 3 line summary written for this role, using only supported claims.
   - Reorder and trim bullets so the most relevant evidence comes first.
   - Mirror the posting's wording where it is accurate (for example, "stakeholder management" instead of a loose synonym) so keyword filters read it correctly.
   - Keep it to the length the user's CV already runs, usually one to two pages.
4. If the application has questions (why this company, why this role, a short cover note, specific screening questions), ask the user to paste them. Draft each answer in the user's voice:
   - Short, specific, first person, no cliches.
   - Back each claim with a concrete example from the CV.
   - Keep to any stated word limit.
5. For things only the user can answer (notice period, salary expectation, work authorization, personal preferences), do not guess. Mark them `[YOU: fill in]`.

## Output

Save to `~/job-ops-data/applications/YYYY-MM-DD_company_role/`:
- `cv_tailored.md`
- `answers.md` (if there were questions)
- `notes.md` with the "Not covered" list and anything needing the user's input

Show the user the tailored summary, the key changes made, and the "Not covered" list. Ask them to review everything line by line. Remind them: they submit the application themselves.
