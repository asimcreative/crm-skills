# CRM Skills: 17 agent skills for setting up and running a CRM in a small sales team: pipeline stages, clean contact data, lead routing, forecasts and sales reports

**CRM Skills is a free, open-source collection of 17 agent skills for setting up and running a CRM in a small sales team: choosing a CRM, designing sales pipeline stages and fields, importing and cleaning contact data, merging duplicates, qualifying and routing leads, reviewing stale deals, and building win rate reports and sales forecasts. Each skill is a SKILL.md file that teaches an agent the order of work, the traps and the checks for one CRM task, and it asks before changing any record. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/crm-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/crm-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/crm-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/crm-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/crm-skills --skill pipeline-stage-design
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/crm-skills
/plugin install crm-skills@crm-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [activity-logging-standards](skills/activity-logging-standards/SKILL.md) | Writes the rules for what a small sales team logs in the CRM after calls, meetings and emails: a five-line call notes template the next person can act on, fixed activity types and call outcomes, next steps with dates, what never belongs in notes, and a monthly note quality check. |
| [contact-consent-tracking](skills/contact-consent-tracking/SKILL.md) | Sets up CRM fields and steps to record marketing consent, opt-outs and unsubscribes, the source and date of each permission, a do-not-contact flag, and requests to see or delete personal data, so an opt-out in one tool is respected in every tool. |
| [contact-data-cleanup](skills/contact-data-cleanup/SKILL.md) | Cleans contact and company records in a CRM export or spreadsheet: trims and lower-cases emails, flags typos and role addresses, puts phone numbers in E.164 international format, fixes name case, standardises country names and links contacts to companies, keeping every original value so changes can be reviewed and undone. |
| [crm-adoption-plan](skills/crm-adoption-plan/SKILL.md) | Plans the rollout of a new or rebuilt CRM so the team actually uses it: the real reasons people avoid it, a small daily ask, views and syncs that save reps time, role-based training, a cut-off date for old spreadsheets and weekly usage checks. |
| [crm-automation-rules](skills/crm-automation-rules/SKILL.md) | Plans CRM workflow automations for a small team (follow-up tasks, stale deal alerts, lead routing, reminders and field updates) with a written trigger, conditions, actions, owner and stop rule for each, then tests for loops, re-enrolment, double emails and silent failures before anything goes live. |
| [crm-data-import](skills/crm-data-import/SKILL.md) | Plans and checks a spreadsheet or CSV import into a CRM, or a migration from one CRM to another: field mapping sheet, import order (companies, contacts, deals, activities), external IDs to keep links, date and dropdown traps, a test batch, and a count reconciliation afterwards. |
| [crm-field-design](skills/crm-field-design/SKILL.md) | Plans the custom fields, dropdown values, required fields and naming for contacts, companies and deals in a small-team CRM, starting from the questions the team needs answered, so every field has an owner, a purpose and a report that uses it; includes a lead source design and a field audit. |
| [crm-selection-checklist](skills/crm-selection-checklist/SKILL.md) | Helps a small team choose a CRM: checks whether a spreadsheet is still enough, writes down how the team sells, turns that into must-have and nice-to-have needs, scores two or three options in a hands-on trial with real data, and checks total cost, contract terms, data export and lock-in before anyone signs up. |
| [crm-user-access-setup](skills/crm-user-access-setup/SKILL.md) | Sets up who can see, edit, export and delete what in a small-team CRM: a few simple roles, record visibility, admin rights kept to one or two people, two-step sign-in, an integrations list, and joiner and leaver checklists that remove access without losing records. |
| [deal-hygiene-review](skills/deal-hygiene-review/SKILL.md) | Runs a weekly check of open deals for the problems that make a sales pipeline lie: close dates in the past, no next step, no activity in weeks, missing or placeholder amounts, deals stuck in one stage, pushed close dates and deals owned by people who left. |
| [duplicate-record-merge](skills/duplicate-record-merge/SKILL.md) | Finds duplicate contacts, companies and deals in a CRM export using normalised email, phone, domain and name keys, scores each match as sure, likely or possible, spots false duplicates, picks the surviving record and field values by agreed rules, and prepares a merge list for the user to approve. |
| [lead-assignment-rules](skills/lead-assignment-rules/SKILL.md) | Sets clear rules for who owns each new lead, contact and account in a small sales team: ordered routing rules (existing owner first, then territory, specialist and round robin), weighted rotation, out-of-office cover, a speed-to-lead target, reclaim of neglected leads and leaver handover. |
| [lead-qualification-criteria](skills/lead-qualification-criteria/SKILL.md) | Writes clear lead statuses and qualification rules for a small sales team: who counts as a lead, what makes it qualified, when it becomes a deal, and when to disqualify, using fit and intent tested against past wins and losses, with BANT used as a checklist and MQL and SQL defined for this team. |
| [lost-deal-analysis](skills/lost-deal-analysis/SKILL.md) | Sets up a closed-lost reason list that people actually fill in, then reviews lost deals by reason, stage, lead source, deal size and competitor to find the few fixable causes, with a short loss interview script for buyers worth asking. |
| [pipeline-stage-design](skills/pipeline-stage-design/SKILL.md) | Designs the stages of a sales pipeline for a small team, each defined by what the buyer has done, with an exit rule for every stage, the fields required at each gate, a test against real past deals, and a mapping plan for moving live deals before anyone changes the CRM. |
| [sales-forecast-report](skills/sales-forecast-report/SKILL.md) | Builds a monthly or quarterly sales forecast from CRM deals three ways (weighted pipeline with stage win rates from the team's own history, rep commit and best case categories, and a run rate check), shows a low, likely and high range, and tracks forecast accuracy against what closed. |
| [weekly-sales-report](skills/weekly-sales-report/SKILL.md) | Builds a one-page weekly or monthly sales report from CRM data for a small team: new pipeline, deals won and lost, win rate, average deal size, median sales cycle, stage conversion and pipeline velocity, each with a fixed definition so the numbers mean the same thing every week, plus checks before it is shared. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Our pipeline stages make no sense and every deal sits in the middle. | [pipeline-stage-design](skills/pipeline-stage-design/SKILL.md) |
| Our contacts are a mess: bad phone numbers and five spellings of every country. | [contact-data-cleanup](skills/contact-data-cleanup/SKILL.md) |
| The same company is in our CRM three times. | [duplicate-record-merge](skills/duplicate-record-merge/SKILL.md) |
| Half our open deals have close dates that already passed. | [deal-hygiene-review](skills/deal-hygiene-review/SKILL.md) |
| How much will we actually close this quarter? | [sales-forecast-report](skills/sales-forecast-report/SKILL.md) |
| My team won't use the CRM we pay for. | [crm-adoption-plan](skills/crm-adoption-plan/SKILL.md) |

## Who it is for

For founders, sales leads and the one person on a small team who ends up owning the CRM, whatever product it is. You get skills that choose and set up a CRM, define stages and fields that mean something, import and clean data without breaking links, review stale deals every week, and produce win rates, forecasts and loss reviews with definitions that stay the same. The agent prepares plans, lists and files; it changes records, automations or users only after you approve.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the pipeline-stage-design skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How many stages should a sales pipeline have?

Most small teams do well with four to seven open stages plus closed won and closed lost. Each stage should describe something the buyer has done, with an exit rule clear enough that two people would put a deal in the same stage.

### How do you calculate win rate in sales?

Divide deals won by deals won plus deals lost, counting only deals that closed in the period. Leave open deals out, and close silent deals as lost first, or the rate will mislead.

### What is a weighted pipeline forecast?

It is the sum of each open deal amount multiplied by the chance of winning at its stage. Take the chance from your own closed deals where possible, because the default stage percentages in a CRM are only placeholders.

### How do I find and merge duplicate contacts in a CRM?

Compare normalised keys such as lower-cased email, phone in international format and website domain, sort matches by confidence, and agree which record and field values survive. Back up first, review the list, and merge a few pairs before the rest, since many CRMs cannot undo a merge.

### Do I need a CRM or is a spreadsheet enough?

For one person with a small number of active conversations a spreadsheet can be enough. Once several people talk to the same customers, follow-ups get missed, or nobody can see the pipeline without asking around, a CRM usually pays for the effort.

### What is the difference between an MQL and an SQL?

An MQL (marketing qualified lead) usually fits your target customer and has shown some interest, while an SQL (sales qualified lead) has been checked by sales against agreed qualification rules. Neither term has a fixed definition, so write down what each means for your team.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/crm-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
