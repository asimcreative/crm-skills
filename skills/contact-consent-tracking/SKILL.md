---
name: contact-consent-tracking
description: "Sets up CRM fields and steps to record marketing consent, opt-outs and unsubscribes, the source and date of each permission, a do-not-contact flag, and requests to see or delete personal data, so an opt-out in one tool is respected in every tool. It does not give legal advice. Use when someone asks \"how do I track consent in my CRM\", \"GDPR fields in CRM\", \"handle unsubscribes\", \"do not contact list\", \"someone asked us to delete their data\", or plans email marketing to CRM contacts."
license: MIT
---

# CRM Consent, Opt-Out and Unsubscribe Tracking

A CRM is where a small team keeps the people it talks to, so it is also where their choices about being contacted must live. The legal rules differ by country and by channel, and they change. This skill does not decide what the law requires. It sets up a clear record of what each person agreed to, how and when, and makes sure an opt-out in one place is respected everywhere.

## Start with where the user operates

- Ask which countries the team is based in and which countries its contacts are in. Privacy and marketing laws often follow the contact's location, not only the sender's.
- Ask which channels they use: email, phone calls, text messages, messaging apps, post.
- Ask whether they sell to businesses, to consumers, or both. Rules can differ between the two.
- Tell the user plainly that the rules vary (for example the EU and UK data protection and electronic marketing rules, the US CAN-SPAM Act and state laws, Canada's anti-spam law, and others), that they should read the official regulator guidance for their countries, and that a qualified adviser should confirm their approach. Do not quote legal requirements from memory.
- Do not assume consent is the only route. Some laws allow other legal grounds for some processing (the EU GDPR, for example, lists several lawful bases), while electronic marketing rules may still require consent for certain channels. Which ground applies is a question for the user and their adviser; the CRM should record which one was relied on.

## What to record

For each contact, and per channel where the rules differ:

| Field | Type | Purpose |
| --- | --- | --- |
| Marketing email status | Dropdown: opted in, not asked, opted out | Who may get marketing email |
| Consent source | Dropdown: web form, event sign-up, verbal, imported, other | How the permission was given |
| Consent date | Date | When it was given |
| Consent wording or form version | Text or link | What exactly the person agreed to |
| Opt-out date | Date | When they withdrew |
| Opt-out channel | Dropdown | Where they withdrew (link, reply, call) |
| Do not contact | Checkbox | Stops all outreach, sales included |
| Data request log | Notes or a linked record | Requests to see, correct or delete data, with dates and outcome |

Keep "not asked" separate from "opted out". They are different facts, and reports that blur them cause mistakes in both directions.

## Rules that prevent the common failures

- **An opt-out wins.** If any source says the person opted out, the CRM shows opted out. Imports and merges must never overwrite an opt-out with an older opt-in.
- **One source of truth.** If an email tool, a form tool and the CRM each hold a status, decide which one is master and how changes sync. Check the sync both ways with a test contact.
- **Transactional is not marketing.** Invoices, password resets and replies to a person's own question are usually treated differently from promotions. Where the line falls depends on the law; let the user confirm.
- **Bought lists.** Ask how any purchased or scraped list was obtained. Many rules make it hard or unlawful to market to people who never dealt with you. Recommend against emailing such lists until the user has confirmed it is lawful where the contacts are.
- **Sales calls and personal outreach.** One-to-one sales emails may be treated differently from bulk marketing in some places and not in others. Do not assume; ask the user to check.

## Handling a request from a person

When someone asks to see, correct or delete their data, or to stop contact:

1. Log the request with the date and channel.
2. Check who is asking. Do not send personal data to someone who cannot show it is theirs.
3. Find every place the data lives: CRM, email tool, spreadsheets, support desk, files.
4. For an opt-out, update the status at once in all tools.
5. For deletion, note that some records may need to be kept for legal or accounting reasons; the user should confirm what applies. Many teams keep a minimal suppression record (an email address marked do not contact) so the person is not re-imported later; check whether that is allowed where they operate.
6. Reply to the person within the time the law sets for their location, which the user should confirm.

The agent drafts the reply and lists the records found. It deletes or changes nothing and sends nothing until the user approves each step.

## Audit an existing CRM

Export contacts with their consent and opt-out fields. Report: how many have no status at all, how many marketing contacts have no consent source or date, contacts marked opted out in one tool but not another, and contacts imported in bulk with no record of how they were obtained. Give the user the counts and a plan; do not bulk-change statuses without approval.

## Output

A short consent policy for the team (what we record, who may be contacted for what, how opt-outs flow), the field plan, and a test checklist for the sync between tools.
