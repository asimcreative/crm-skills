---
name: weekly-sales-report
description: "Builds a one-page weekly or monthly sales report from CRM data for a small team: new pipeline, deals won and lost, win rate, average deal size, median sales cycle, stage conversion and pipeline velocity, each with a fixed definition so the numbers mean the same thing every week, plus checks before it is shared. Use when someone asks \"what should be in my sales report\", \"sales report template\", \"how to calculate win rate\", \"pipeline velocity formula\", \"conversion rate by stage\", or wants a weekly report for a founder or team meeting."
license: MIT
---

# Weekly Sales Report: Win Rate, Sales Cycle and Pipeline Velocity

Most sales reports fail for one reason: the same word means different things from week to week. "Win rate" is calculated three ways, "new deals" includes some imports, and the chart changes when someone edits a filter. This skill fixes the definitions first, then builds a short report that answers four questions: what came in, what closed, what is stuck, and what changed since last time.

## Agree the definitions first

Write these down with the user and put them at the bottom of every report. Change them only on purpose, and say so when you do.

| Metric | Definition |
| --- | --- |
| New pipeline | Count and value of deals created in the period, excluding imports and deals created then closed the same day by mistake |
| Won | Deals moved to closed won with a close date in the period |
| Lost | Deals moved to closed lost with a close date in the period |
| Win rate | Won count / (won count + lost count), for deals closed in the period |
| Win rate by value | Won value / (won value + lost value) |
| Average deal size | Won value / won count |
| Sales cycle | Median days from created date to close date for deals won in the period |
| Stage conversion | Of deals that entered stage A in a past window, the share that later reached stage B |
| Pipeline velocity | (open qualified deals x win rate x average deal size) / sales cycle in days, giving value per day |

Use the median for cycle length. One deal that took a year makes the average misleading.

Win rate here leaves out open deals. Some teams count deals that went silent; those should be closed as lost first, not counted in a separate way.

Period win rate (deals closed this month) moves with whatever happened to close. For a steadier view, also show a cohort win rate: of deals created in a past month, the share eventually won. Cohorts need time to finish, so only show months old enough that most of their deals have closed.

## Data to export

- All deals created or closed in the period, plus the prior period for comparison, with created date, close date, stage, amount, owner, source and lost reason.
- Stage history (the date each deal entered each stage) if the CRM exports it. Stage conversion and time in stage need it; without it, say these are not available rather than estimating.
- Activities by owner if the team tracks them, but see the warning below.

## Report layout

Keep it to one screen:

1. **Headline:** three sentences on what changed this week and why it matters.
2. **Numbers table:** this period, last period, and the average of the last few periods, for new pipeline, won, lost, win rate, average deal size, and cycle length.
3. **Pipeline by stage:** count and value now, compared with a week ago.
4. **Stuck deals:** the five biggest deals that have not moved stage in longer than normal.
5. **Lost reasons:** counts this period, if there were enough losses to be worth showing.
6. **Definitions:** the table above, short form.

For a team of one to five people, show the numbers per owner only if the team agrees. Small counts per person swing wildly from week to week.

## Small numbers

A team that closes six deals a month cannot read much into one week. If won plus lost is under about ten in the period, show counts rather than percentages, or use a rolling 90-day window and label it. A win rate that moves from 40% to 60% on five deals is one deal of difference.

## Worked velocity example

Hypothetical numbers. 25 open qualified deals, a win rate of 25%, average deal size 4,000, median cycle 50 days. Velocity = 25 x 0.25 x 4,000 / 50 = 500 per day. The useful part is the levers: raising the win rate to 30% gives 25 x 0.30 x 4,000 / 50 = 600 per day (up 20%), and cutting the cycle to 40 days gives 25 x 0.25 x 4,000 / 40 = 625 per day (up 25%). Velocity is a rough planning number, not a forecast: it assumes the open deals look like the ones that closed before.

## Activity metrics with care

Call and email counts are easy to measure and easy to game. Report them only alongside outcomes, and never rank people on activity alone. If the user wants an activity target, suggest tracking meetings held or proposals sent, which are closer to results.

## Checks before sending

- Totals match a simple filtered list in the CRM for the same dates.
- The period boundaries and time zone are stated.
- No deal is counted in both won and lost.
- Currency is stated, and converted amounts show the rate used.
- Any change to a definition since the last report is called out at the top.

The agent prepares the report for the user. Sharing it with the team, a founder or investors is the user's decision, and the agent sends or posts nothing until the user has seen the final version and said to send it.
