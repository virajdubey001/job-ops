---
name: score-fit
description: Score how well a job fits the user's CV and preferences, with honest reasoning and gaps. Use after check-open, or when the user asks "am I a good fit", "score this job", or "should I apply".
---

# score-fit: honest fit scoring

Read `~/job-ops-data/cv.md` and `~/job-ops-data/profile.md` first. Score only from what they contain plus what the user has said in this conversation.

## Scoring (total 100)

| Area | Points | What to judge |
|---|---|---|
| Must-have skills and experience | 40 | How many stated requirements the CV clearly shows |
| Seniority and scope | 15 | Does the level match their experience and target |
| Domain and industry | 10 | Relevant sector or problem area |
| Role match to target roles | 15 | Does the work match what they said they want |
| Location, salary, logistics | 10 | Matches their stated locations and expectation |
| Strong-yes signals | 10 | Matches the signals they listed |

Then apply **deal-breakers**: if any item from "Deal-breakers" in `profile.md` is present in the job, cap the total at 40 and say why.

## Output format

1. **Score: NN/100** and a one-line verdict: Strong fit (75+), Worth a try (50 to 74), Weak fit (under 50).
2. **Why it fits**: 3 to 5 points, each tied to a specific line of the CV.
3. **Gaps**: requirements the CV does not show. Mark each as `Can address in CV wording` (the experience exists but is not shown) or `Real gap` (the experience is missing). Never suggest claiming a skill the user does not have.
4. **Red flags**: anything in the posting worth a second look (vague scope, very broad requirements, unrealistic experience asks, no salary where it is normally stated).
5. **Recommendation**: Apply, Apply with a tailored CV, or Skip, with one sentence of reasoning.

## Save the report

Save a short report to `~/job-ops-data/reports/YYYY-MM-DD_company_role.md` with the score, reasoning, gaps and the job link. Use lowercase, hyphens for spaces, no special characters in the filename.

Pause after presenting the score and ask the user whether to continue to tailoring.
