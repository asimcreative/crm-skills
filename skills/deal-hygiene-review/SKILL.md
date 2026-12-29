---
name: deal-hygiene-review
description: "Runs a weekly check of open deals for the problems that make a sales pipeline lie: close dates in the past, no next step, no activity in weeks, missing or placeholder amounts, deals stuck in one stage, pushed close dates and deals owned by people who left. Produces a short fix list per owner. Use when someone asks \"clean up my pipeline\", \"which deals are stale\", \"pipeline review checklist\", \"our forecast is full of dead deals\", \"close dates in the past\", or wants a weekly pipeline hygiene routine."
license: MIT
---

# Weekly Deal Hygiene Review: Find Stale Deals in Your Sales Pipeline

A pipeline decays every week nobody looks at it. Deals keep close dates that passed a month ago, amounts nobody believes, and no next step. The forecast built on top of them is then wrong in a way nobody can see. This skill runs the same checks every week, ranks the problems, and gives each deal owner a short list to fix. It flags problems; it does not close or edit deals on its own.

## What to gather

- An export of all open deals with: deal ID, name, owner, stage, amount, close date, created date, date entered current stage, last activity date, next step or next task date, and company.
- The stage list in order, and the team's exit rules if they exist.
- The date of the review. Every age check counts from it.
- If the team has history, the typical days spent in each stage for won deals. Without history, agree rough limits with the user and mark them as a starting guess.

## The checks

Run these in order. Each deal can fail more than one.

| Check | Rule | Why it matters |
| --- | --- | --- |
| Past close date | Close date is before today and the deal is open | The single most common lie in a pipeline |
| No next step | No future task, meeting or written next step | A deal with no next action is not being worked |
| Gone quiet | No logged activity for longer than the agreed limit (say 14 or 30 days, set by the user) | Silent deals are usually lost already |
| Stuck in stage | Days in current stage is well above the typical time for won deals, for example twice the median | Shows a stalled deal even when someone logs a call now and then |
| Missing amount | Amount blank or zero past the stage where it is required | Breaks the forecast |
| Placeholder amount | Round or repeated amounts that look like defaults | Worth a question, not an accusation |
| Orphan owner | Owner is inactive or has left | Nobody will ever update it |
| Close date pushed again | Close date moved out more than twice | A sign the buyer is not committed |
| Wrong pipeline | A renewal sitting in the new business pipeline, or the reverse | Distorts both reports |

The close date push check needs field history. If the CRM does not export it, skip the check and say so.

## Turning checks into a fix list

1. Group failed deals by owner.
2. Within each owner, sort by amount times the stage win rate (or simply by amount and stage order if there is no history), so the deals that move the forecast most come first.
3. For each deal, write one line: the problem and the question to answer. "Close date was 3 weeks ago. Is this still live? If yes, what date did the buyer give?"
4. Cap each owner's list at the ten most important deals. A list of sixty items gets ignored.
5. Add a summary at the top: open deal count, how many fail at least one check, and the value of the pipeline that is clean.

Example line, with hypothetical data:

```text
Owner: Sara | 7 of 22 open deals need attention | clean pipeline value 41,000 of 63,000
1. Northfield Clinic, Proposal sent, 12,000: close date passed 18 days ago, no activity in 25 days. Live or lost?
2. Bayline Ltd, Negotiation, 9,500: no next step. What is the next meeting?
```

## Language that works

Hygiene reviews go badly when they feel like blame. Write the questions as questions, name the rule rather than the person, and let owners mark a deal "still live, here is why". A rep who closes three dead deals has made the pipeline more accurate, and the summary should count that as progress, not as lost value.

## What the agent may change

Closing deals as lost, moving close dates or reassigning owners changes live records and the team's numbers. The agent prepares the list and, if asked, a suggested update file. It applies nothing until the deal owner or manager has approved each change. For deals owned by people who left, propose a new owner and let the manager decide.

## Make it a habit

Suggest the same day each week, the same export, and a short trend line: deals failing checks this week compared with last week. Two or three weeks in, the number should drop. If it does not, the stage exit rules or the required fields are probably the real problem, and the pipeline-stage-design skill is the next step.
