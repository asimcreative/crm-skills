---
name: duplicate-record-merge
description: "Finds duplicate contacts, companies and deals in a CRM export using normalised email, phone, domain and name keys, scores each match as sure, likely or possible, spots false duplicates, picks the surviving record and field values by agreed rules, and prepares a merge list for the user to approve. Use when someone asks \"how do I find duplicates in my CRM\", \"merge duplicate contacts\", \"dedupe my contact list\", \"the same company is in the CRM three times\", or sees two reps working the same buyer."
license: MIT
---

# Find and Merge Duplicate Contacts and Companies in a CRM

Most CRMs merge two records in one click, and many cannot undo it. That makes the hard part of deduplication the decision, not the button. This skill finds likely duplicates, sorts them by confidence, picks the surviving record and its field values by rules the user agrees to, and produces a reviewed merge list. The agent never merges on its own.

## Ask before starting

- Which objects: contacts, companies, deals, or all three. Do companies first, because contacts and deals hang off them.
- Whether the CRM has a merge feature, what it keeps (activities, emails, deal links) and what it drops. Ask the user to check their CRM's help page; behaviour differs between products and plans.
- Whether merges can be undone in their CRM. If not, the review step matters even more.
- Who owns each record. Merging changes ownership, and reps care about that.
- Whether any integration (billing, support desk, marketing tool) keeps its own copy keyed to a record ID. A merge can break that link.

## Matching keys

Build a normalised key for each record and compare keys, not raw values.

| Object | Strong key | Medium key | Weak key |
| --- | --- | --- | --- |
| Contact | Same email, lower-cased and trimmed | Same phone in E.164 form | Same first and last name plus same company |
| Company | Same website domain (drop `www.`, protocol and path) | Same registered company number, where the user has it | Same name with legal suffixes and punctuation removed |
| Deal | Same company, same product, open at the same time | Same amount and close date | Similar deal name |

Name keys: lower case, remove punctuation, drop words like Ltd, Inc, LLC, GmbH and "the" for matching only. For people, also try swapping first and last name, and allow common short forms only if the user wants that (it raises false matches).

## Confidence tiers

- **Sure:** a strong key matches. Safe to propose for merge after a spot check.
- **Likely:** a medium key matches, or two weak keys match together. Needs a human look at each pair.
- **Possible:** one weak key matches. List them, but expect many false matches. Two people called Ali Khan at the same large employer are often two people.

Never merge across a free mail domain on email domain alone. Many unrelated people share the same public mail provider.

## Watch for these false duplicates

- A parent company and its branches or subsidiaries, which may need separate records with a parent link.
- One person who changed jobs. The old record holds history with the old company. Often the right fix is to close the old contact and link a new one, not merge.
- Shared inboxes and role addresses used by several people.
- Family businesses where several contacts share a surname and a phone number.
- Deals that look alike but are a renewal and an upsell.

## Choosing the survivor

Agree the rules with the user before building the list. A common, defensible set:

1. The surviving record is the one with the most activity history, or the oldest, so links and reports keep working.
2. For each field, keep the most recently updated non-blank value, unless a field has a trusted source (for example billing address from the billing system wins).
3. Never overwrite a filled value with a blank one.
4. Keep the owner of the surviving record, and list cases where the two owners differ so a manager can decide.
5. Note consent and unsubscribe status from both records. If either says the person opted out, the merged record must keep the opt-out.

## The merge list

Produce a table the user can review and tick:

```text
group_id, confidence, object, survivor_id, duplicate_id, match_reason, owner_conflict, fields_changing, approve
G001, sure, contact, 10422, 11873, same email, no, phone; job_title, 
G002, likely, company, 552, 913, same domain, yes, address, 
```

Leave the approve column blank. Only rows the user marks are acted on.

## Doing the merge

Merging deletes or hides one record and moves its links. It is a change to live data. The agent prepares the list and the steps, then waits for explicit approval. Before the first merge: take a full export as a backup, merge five approved pairs, check that activities, deals and emails moved across, then do the rest in batches. Keep the approved list with dates as a record of what was merged.

## Stop new duplicates

Most duplicates come from imports, web forms and reps creating records without searching first. Suggest turning on the CRM's duplicate warning if it has one, matching on email for form submissions, and running the "sure" check monthly.
