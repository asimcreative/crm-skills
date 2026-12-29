---
name: crm-automation-rules
description: "Plans CRM workflow automations for a small team (follow-up tasks, stale deal alerts, lead routing, reminders and field updates) with a written trigger, conditions, actions, owner and stop rule for each, then tests for loops, re-enrolment, double emails and silent failures before anything goes live. Use when someone asks \"what should I automate in my CRM\", \"set up a CRM workflow\", \"automatic follow-up tasks\", \"our automations send double emails\", \"audit our workflows\", or wants to clean up automations nobody remembers building."
license: MIT
---

# CRM Workflow Automation Planning and Audit

Automation saves a small team hours, until a workflow nobody remembers emails a customer twice or reassigns every deal at midnight. Good CRM automation is boring: few rules, each with a written purpose, each easy to switch off. This skill plans automations from the team's real repeat tasks, writes them as specs, and tests them before they touch live records.

## Pick the right things to automate

Ask the user to list the tasks people do by hand every week. Good candidates share three traits: they happen often, the rule is clear, and a mistake is cheap to fix. Typical examples:

- Create a follow-up task when a deal enters a stage, due in a set number of days.
- Alert the owner when a deal has had no activity for the agreed limit.
- Assign new leads by the team's routing rules.
- Set a field from another (for example region from country).
- Notify a manager when a deal above a set amount moves to negotiation.
- Create an onboarding task list when a deal is won.

Poor candidates: anything that sends messages to buyers without a person seeing them first, anything that deletes records, and anything whose rule people still argue about.

## Write a spec for each automation

Before building, write one block per automation:

```text
Name: Proposal follow-up task
Purpose: no proposal goes more than 3 working days without a follow-up
Trigger: deal stage changes to Proposal sent
Conditions: deal pipeline = New business; amount is not empty
Actions: create task "Follow up on proposal" for deal owner, due in 3 working days
Does not: send any email; change any field
Owner: sales lead
Stop rule: turn off if tasks pile up unused for 2 weeks
```

The numbers in the example are the team's choice, not a standard. A spec forces the useful questions: what starts it, what stops it, and who to call when it misbehaves.

## Traps to check every time

- **Loops.** Workflow A updates a field that triggers workflow B, which updates the field that triggers A. Map which fields each automation reads and writes, and look for cycles.
- **Re-enrolment.** Decide whether a record can trigger the automation more than once. A deal that moves back to a stage and forward again may create a second task or send a second email.
- **Overlap.** Two workflows that both act on new leads, built at different times by different people. List all active automations by trigger before adding one.
- **Bulk changes.** An import or a mass edit can fire a workflow on thousands of records at once. Pause the relevant automations before large updates, with the user's agreement.
- **Silent failure.** A workflow that depends on a field that is often blank quietly does nothing. Check enrolment counts after the first week.
- **People who left.** Automations that assign to or notify a specific person break when that person leaves. Use roles or queues where the CRM allows.
- **Messages to buyers.** Any automated email or text must respect opt-out and consent status. See the contact-consent-tracking skill.

## Testing

1. Build the automation in a test or inactive state if the CRM allows it.
2. Create a dummy record the team knows is a test, and run it through every branch.
3. Check the outcome on the record and in the automation's history log.
4. Switch it on for new records only, if the CRM gives that choice, rather than for all existing records.
5. Check after one day and after one week: how many records enrolled, how many actions ran, any errors.

## Audit of existing automations

Export or list all active workflows. For each, record trigger, actions, owner, last edited date and how many records it touched recently. Mark ones with no owner, no clear purpose, or overlap with another. Propose to switch these off rather than delete them, so they can be restored, and switch off one at a time.

## Approval

Switching on, editing or turning off an automation changes how the shared CRM behaves for everyone, and may send messages or change many records. The agent writes specs and test plans. It does not create, enable, edit or disable any workflow until the user has approved that specific change.
