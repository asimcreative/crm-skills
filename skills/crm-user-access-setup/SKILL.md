---
name: crm-user-access-setup
description: "Sets up who can see, edit, export and delete what in a small-team CRM: a few simple roles, record visibility, admin rights kept to one or two people, two-step sign-in, an integrations list, and joiner and leaver checklists that remove access without losing records. Use when someone asks \"CRM user permissions\", \"who should be CRM admin\", \"how do I remove a user from the CRM\", \"an employee left with our contacts\", \"set up roles in our CRM\", or is adding a contractor or new hire."
license: MIT
---

# CRM User Roles, Permissions and Offboarding Checklist

In a small team, everyone often starts as an admin because it is quicker. Then a contractor exports the whole contact list, someone deletes a pipeline stage by accident, or a leaver keeps access for months. This skill sets simple roles, keeps the dangerous rights with few people, and writes the joiner and leaver steps so access always matches who is on the team. It is about protecting the team's own data.

## Inventory first

Ask the user to list, from the CRM's user settings:

- Every user, their role or permission set, and when they last signed in.
- Who has admin or super admin rights.
- Who can export data, delete records, or bulk edit.
- Connected apps and integrations, and which user account each runs under.
- Shared logins, if any. These should be replaced with named accounts, because nobody can tell who did what.

Look for users who left, users who have not signed in for a long time, more than two admins, and integrations running under a personal account.

## Roles for a small team

Most teams need only three or four roles. Adjust names to what the CRM calls them.

| Role | Can do | Cannot do |
| --- | --- | --- |
| Admin (one or two people) | Change settings, fields, pipelines, users, automations | Should not use this account for daily selling if a separate account is possible |
| Manager | See and edit all records, run reports, reassign owners | Change settings or users |
| Rep | Create and edit records, see the records their role allows | Export all data, bulk delete, change settings |
| Limited or contractor | See and edit only assigned records or one pipeline | Export, delete, see other teams' data |

Decide record visibility with the user: everyone sees everything (simple, common in tiny teams), or reps see only their own and their team's records. There is no single right choice; the question is whether reps need to see each other's accounts to avoid double contact.

## Rights that need extra care

- **Export.** The easiest way for a customer list to leave the company. Limit it to admins and managers where the CRM allows.
- **Delete and bulk edit.** Limit to admins. Mistakes here are often hard to undo.
- **Integrations and API keys.** Keep a list of every connected app, who connected it and why. Remove unused ones.
- **Sign-in protection.** Turn on two-step verification for every user if the CRM supports it, and single sign-on if the team uses one for other tools.

## Joiner checklist

```text
[ ] Named account created with the right role (not a copy of an admin)
[ ] Two-step verification set up on first sign-in
[ ] Email and calendar connected, if the team syncs them
[ ] Added to routing rules and round robin, if they take leads
[ ] Shown where the stage guide, field rules and logging rules live
[ ] Role reviewed after the first month
```

## Leaver checklist

Do these on the person's last day, or the same hour if the exit is sudden:

```text
[ ] Export or list their open deals, accounts, tasks and scheduled emails
[ ] Reassign records to a named owner agreed with the manager
[ ] Remove them from routing, round robin and automation notifications
[ ] Move any integration running under their account to a service or admin account
[ ] Deactivate the user (most CRMs keep history when deactivated; check before deleting)
[ ] Check that their email sync and any mobile sessions are disconnected
[ ] Note the date and who did it
```

Ask the user to check in their CRM's help pages whether deleting a user deletes or orphans their records. Deactivating is usually safer.

## Review rhythm

Every quarter, compare the CRM user list with the actual team, look at admin count and export rights, and check recent export or bulk delete activity in the audit log if the CRM has one. Suspicious activity by a current or former team member is a matter for the owner and, if needed, a legal adviser; the agent reports what it sees and does not act against anyone.

## Approval

Changing roles, removing users or reassigning records affects people's work and access. The agent prepares the inventory, the role plan and the checklists, and makes no change to users, roles or records until the user approves each one.
