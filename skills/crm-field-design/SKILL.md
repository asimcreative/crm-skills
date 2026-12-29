---
name: crm-field-design
description: "Plans the custom fields, dropdown values, required fields and naming for contacts, companies and deals in a small-team CRM, starting from the questions the team needs answered, so every field has an owner, a purpose and a report that uses it; includes a lead source design and a field audit. Use when someone asks \"what fields should I add to my CRM\", \"too many fields in our CRM\", \"dropdown or free text\", \"how to set up deal properties\", \"lead source values\", or wants to tidy fields before a new CRM or reporting project."
license: MIT
---

# CRM Custom Field and Dropdown Design

Every field in a CRM is a small tax on the person who has to fill it in. A small team with 120 custom fields ends up with most of them blank and the important ones half-filled. This skill starts from the questions the team needs answered, works back to the few fields that answer them, and sets rules so the values stay usable.

## Start from questions, not fields

Ask the user to list the questions they want the CRM to answer in the next year. Examples: "Which lead sources bring deals that close?", "Which industries buy the larger plan?", "Why do we lose?". Then, for every proposed field, check:

1. Which question or process does it serve? If none, drop it.
2. Who fills it in, and when? A field nobody owns stays blank.
3. Is it already captured somewhere else (an integration, a system field, an activity)?
4. Will it be in a report, a filter, a view or an automation? If not, it is probably a note.

## Choosing the field type

| Need | Type | Reason |
| --- | --- | --- |
| A value you will group or filter by | Dropdown (single select) | Free text splits one value into many spellings |
| Several values at once, such as products of interest | Multi-select | Keep the list short or reports become hard to read |
| A yes or no fact | Checkbox, or a dropdown with yes, no and unknown | A blank checkbox cannot tell "no" from "not asked" |
| Money | Currency field with one stated currency | Text amounts cannot be summed |
| A date something happened | Date | Lets you measure time between events |
| Context a person reads | Long text or a note | Do not report on it |
| A link to another record | Association or lookup | Copying a company name into a text field breaks when it changes |

## Dropdown values

- Between three and about twelve options for most fields. Beyond that, people pick the first one that is close enough.
- Make options mutually exclusive. "Referral" and "Partner" overlap if partners send referrals; define each one.
- Add "Other" only with a required follow-up text field, and review what people type there every quarter to see if a new option is needed.
- Add "Unknown" where the honest answer is often unknown. It is better data than a guess.
- When renaming or merging options later, check which records, reports and automations use the old values. Many CRMs keep the stored value separate from the label; ask the user to check how theirs works.

## Lead source as a worked case

Lead source is the field most teams get wrong. A workable design uses two fields:

- **Source channel** (dropdown): for example inbound web, referral, outbound, event, partner, existing customer. Six or seven options the user defines.
- **Source detail** (text or dropdown): the specific campaign, event name or referrer.

Set it once, when the record is created, and do not let later activity overwrite it. If the team also wants the most recent touch, make that a separate field. Mixing "first source" and "latest source" in one field makes both useless.

## Required fields

Require a field only at the moment the information exists. A deal amount is known at proposal, not at first call. Forcing it earlier fills the CRM with 1s and 1,000s. Tie required fields to stage gates where the CRM supports it, and keep the list short: if creating a contact takes ten required fields, people stop creating contacts, or they create them in a spreadsheet instead.

## Naming rules

- Plain words a new hire understands: "Contract end date", not "CED".
- One name per idea across objects. Do not call it "Industry" on companies and "Sector" on deals.
- Put the unit in the name where it matters: "Seats (count)", "Annual value (USD)".
- Write a one-line help text for every custom field. Most CRMs show it next to the field.

## Field audit

For an existing CRM, export the field list and a sample of records, then for each field record its fill rate, last time it was used in a report and its owner. Propose three groups: keep, fix (rename, convert to dropdown, add help text), and retire. Retire by hiding first and deleting later, after a full export, because deleting a field usually deletes its data.

## Output and approval

Deliver a field plan as a table: object, field name, type, options, required at, owner, help text, and the question it answers. Creating, changing, hiding or deleting fields alters the shared CRM, so the agent waits for the user's approval of the plan before making any change, and suggests trying the new fields with one or two people for a week first.
