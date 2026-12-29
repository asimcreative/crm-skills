---
name: pipeline-stage-design
description: "Designs the stages of a sales pipeline for a small team, each defined by what the buyer has done, with an exit rule for every stage, the fields required at each gate, a test against real past deals, and a mapping plan for moving live deals before anyone changes the CRM. Use when someone asks \"what stages should my sales pipeline have\", \"deal stage definitions\", \"pipeline exit criteria\", \"our pipeline stages make no sense\", \"how do I set up deal stages\", or wants to rebuild a pipeline nobody trusts."
license: MIT
---

# Sales Pipeline Stages: Design Deal Stages With Exit Criteria

A pipeline stage should describe something the buyer has done or agreed to, not how hopeful the seller feels. When stages are defined by seller activity ("sent proposal", "followed up"), deals pile up in the middle and the forecast means nothing. This skill builds a small set of stages with clear exit rules, tests them on real deals, and only then proposes changes to the CRM.

## Find out first

- What the team sells, the usual deal size range, and how long a typical deal takes from first contact to signature. Ask for rough numbers; do not assume.
- Who buys: one person who decides alone, or a group with a budget holder, a user and someone who signs.
- Whether there is more than one kind of sale (new customer, renewal, upsell, a small self-serve plan). Very different motions usually need separate pipelines, not extra stages.
- The current stages, if any, and how many open deals sit in each. A stage with most of the deals in it is usually the broken one.
- What the team will use the pipeline for: daily follow-up, the monthly forecast, or both.

## Build stages from buyer evidence

Write each stage as a sentence about the buyer. Then write the exit rule: the evidence a deal needs before it moves to the next stage. If two people on the team would disagree about whether a deal has met the rule, the rule is too vague.

A starting shape for a business-to-business sale with a short to medium cycle. Rename and cut to fit:

| Stage | What is true | Exit rule (evidence to move on) |
| --- | --- | --- |
| Qualifying | A real person has shown interest and we have spoken | Need, rough budget range and decision timing are known and fit our offer |
| Discovery done | We understand the problem and who decides | The decision maker or their process is named; success criteria are written in the deal |
| Proposal sent | The buyer has a price and scope from us | The buyer has reviewed it with us and said what must change, or accepted it |
| Negotiation | Terms are being settled | Verbal yes from the person who signs; paperwork route is known |
| Closed won | Signed contract or paid order | Not applicable |
| Closed lost | The buyer said no, went silent past our rule, or we disqualified them | Not applicable |

Keep open stages between four and seven for most small teams. Fewer than four hides where deals stall. More than seven means reps skip stages, and stage reports become noise.

## Rules that keep stages honest

- **No "on hold" or "nurture" stage inside the pipeline.** Those deals are not moving toward a close. Close them as lost with a reason, and set a follow-up task or move the contact to a nurture list.
- **One direction of time.** A deal may move backwards when the buyer changes course. Record why in a note; do not delete history.
- **Required fields at the gate, not at creation.** Ask only for what the stage needs. Forcing a close date and amount when a lead first appears produces made-up numbers.
- **Stage probability is a later step.** Default win percentages per stage are guesses until the team has its own history. See the forecast skill for how to set them from closed deals.
- **Lost is a real outcome.** A pipeline where deals never close lost is a pipeline full of dead deals.

## Test before changing the CRM

1. Take 10 to 20 deals closed in the last few months, won and lost.
2. Walk each one through the new stages using its notes and emails. Write down the date each exit rule was met.
3. Look for stages that every deal skipped (merge them) and points where deals sat for a long time with no stage to show it (a missing stage or a vague rule).
4. Show the result to the people who will use it. If a rep cannot tell which stage a live deal is in within a few seconds, rewrite the rule.

## Moving live deals to the new stages

Changing stages in a live CRM alters reports and can trigger automations tied to stage names. Before any change:

- Export the open deals with their current stage as a backup.
- List every automation, report and dashboard that refers to the old stages.
- Write a mapping from each old stage to a new one, and flag deals that need a human decision.
- Agree a cut-over day and tell the team.

The agent drafts the mapping and the change list. It does not rename, delete or move stages, or edit deals, until the user has reviewed the plan and said yes. If the CRM keeps stage history, note that old reports will still show the old names.

## Output

Give the user a one-page stage guide: the stage names, the one-sentence meaning, the exit rule, the fields required at each gate, and what to do with stalled deals. Keep it short enough to pin next to the screen.
