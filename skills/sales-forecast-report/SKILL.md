---
name: sales-forecast-report
description: "Builds a monthly or quarterly sales forecast from CRM deals three ways (weighted pipeline with stage win rates from the team's own history, rep commit and best case categories, and a run rate check), shows a low, likely and high range, and tracks forecast accuracy against what closed. Use when someone asks \"how do I forecast sales from my pipeline\", \"weighted pipeline formula\", \"what will we close this quarter\", \"set stage probabilities\", \"commit vs best case\", or needs a forecast for a founder, board or bank."
license: MIT
---

# Sales Forecast From CRM Pipeline: Weighted, Commit and Run Rate

A forecast is a statement about the future that someone will check later. For a small team, the honest version is a range with its reasons, not one confident number. This skill builds the forecast three ways, compares them, and shows how far past forecasts were from reality. It only works on a pipeline that has been cleaned first, so run the deal-hygiene-review skill before this one.

## Inputs

- Open deals with amount, stage, close date, owner, created date and, if used, a forecast category (for example commit, best case, pipeline).
- Closed deals, won and lost, for at least the last two or three periods, with the stage they reached and the date they closed.
- The forecast period (this month, this quarter) and the currency.
- What the forecast is for. A board update, a hiring decision and a cash plan need different levels of caution.
- Recurring revenue: ask whether amounts are one-off, annual or monthly contract values, and forecast them in the unit the reader expects.

## Method 1: weighted pipeline

```text
weighted value = sum over open deals closing in the period of (amount x stage win rate)
```

The stage win rate must come from the team's own history where possible:

```text
stage win rate = deals that reached this stage and were won / deals that reached this stage and have closed (won + lost)
```

Count only closed deals, or open deals will drag the rate down. If fewer than about 20 closed deals passed through a stage, say the rate is unreliable and show it as a range. For scale: 3 wins out of 10 closed deals is 30%, but a standard 95% interval for that sample (Wilson) runs from about 11% to 60%. Default percentages built into a CRM are placeholders, not facts about this team.

This needs stage history: the date each deal entered each stage. If the CRM only stores the current stage, a deal lost in Negotiation still passed through Proposal, so count it there too by assuming deals moved through stages in order, and say that assumption was made.

## Method 2: rep commit

Ask each owner to put each deal in one category, with a clear meaning agreed in advance:

- **Commit:** the owner would be surprised if it did not close this period. There is a known signer, an agreed price and a paperwork date.
- **Best case:** could close this period if things go well.
- **Pipeline:** real, but not this period.

Forecast low = closed so far + commit. High = low + best case. Track over time how much of each category actually closed, because some people are cautious and some are hopeful.

## Method 3: run rate check

For teams with steady volume, compare with recent history: average won value per period over the last few periods, adjusted for known changes (a new rep, a price change, a seasonal dip the user can point to). This catches a weighted pipeline that is out of line with what the team has ever closed.

If the user has a target, add pipeline coverage: open pipeline value closing in the period divided by the target still to be closed. There is no universal right ratio. Work out the team's own from past periods (the coverage at the start of a period compared with what it then closed), and use that instead of a rule of thumb from elsewhere.

## Putting the range together

| Line | Value |
| --- | --- |
| Already closed won this period | from CRM |
| Low (closed + commit) | method 2 |
| Likely (closed + weighted value of deals closing in period) | method 1 |
| High (closed + commit + best case) | method 2 |
| Run rate cross-check | method 3 |

Then write three to five sentences: the likely number, why the range is as wide as it is, the two or three biggest deals that decide where in the range the period ends, and any risk such as one deal making up half the forecast.

## Worked example

Hypothetical numbers only. Closed won so far: 20,000. Open deals closing this quarter: 30,000 in Proposal sent with a historical win rate of 30%, and 40,000 in Negotiation at 60%. Weighted value = 9,000 + 24,000 = 33,000. Likely = 53,000. Owners commit 25,000 and call 30,000 best case. Low = 45,000, high = 75,000. Now suppose one 35,000 deal makes up most of the Negotiation value. Weighting books it at 21,000 (35,000 x 60%), but in reality it lands at 0 or 35,000. Without it, likely is 20,000 + 9,000 + 3,000 (the other 5,000 in Negotiation at 60%) = 32,000; with it, 67,000. Say that plainly: "about 32,000, or about 67,000 if the big deal signs". That sentence is more useful to the reader than 53,000.

## Check the forecast against reality

At the end of each period, record the forecast made at the start, the middle and the end, next to what closed. Show the gap in money and in percent. After a few periods the team learns which method is closest for them and which owners need their commits challenged. A forecast that is never checked never gets better.

## Traps

- **Close dates as wishes.** Deals with a close date on the last day of the period are often placeholders. Count how many there are.
- **Double counting.** Renewals and upsells on the same account, or a deal split into two records.
- **Sandbagging and padding.** Do not judge people from one period; look at the pattern.
- **Mixing currencies or contract units.** Convert to one currency at a stated rate and date, and never add monthly and annual values.
- **Weighting a few large deals.** Weighted pipeline is an average. It works across many similar deals and misleads when two or three deals carry most of the value; list those deals by name and show the result with and without each.
- **Precision.** Round the forecast. Showing 53,412 suggests an accuracy the method does not have.

The agent builds the report from exported data and shares it with the user. It does not change deal stages, categories or close dates to make the numbers neater, and it does not send the forecast to anyone without the user's OK.
