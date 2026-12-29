---
name: lead-assignment-rules
description: "Sets clear rules for who owns each new lead, contact and account in a small sales team: ordered routing rules (existing owner first, then territory, specialist and round robin), weighted rotation, out-of-office cover, a speed-to-lead target, reclaim of neglected leads and leaver handover. Use when someone asks \"how should we assign leads\", \"round robin lead routing\", \"lead routing rules\", \"who owns this account\", \"two reps fighting over a lead\", \"leads are not followed up fast enough\", or is setting up routing in a CRM."
license: MIT
---

# Lead Assignment and Round Robin Routing Rules

In a small team, unclear ownership causes two opposite failures: two people contact the same buyer, or nobody does because each thinks the other will. Clear rules fix both, and they matter more for morale than for software. This skill writes the ownership rules in plain words first, then turns them into CRM routing the team can check.

## Find out

- How many people take leads, and whether they differ in skills, languages, regions or deal size they handle.
- Where leads come from: web forms, chat, phone, events, referrals, outbound research.
- How many new leads arrive in a typical week, and how fast they are contacted now. Ask the user to measure it from the CRM if they can.
- Whether existing customers come in through the same forms. A current customer asking about an upgrade should reach their account owner, not a new rep.
- Any past disputes about ownership. These point at the rule that is missing.

## Rules in priority order

Assignment works best as an ordered list where the first matching rule wins. A common, sensible order:

1. **Existing relationship.** If the email domain or company matches an account that already has an owner, assign to that owner.
2. **Open deal.** If the company has an open deal, assign to the deal owner and notify them.
3. **Named account or territory.** If the company is on a named account list, or in a region or segment someone owns, assign there.
4. **Specialist need.** Language, product line or deal size above a set threshold.
5. **Everything else.** Round robin among available reps.

Write each rule as a sentence before building it: "A new lead whose email domain matches an existing customer goes to that customer's account owner." Rules that cannot be written plainly will not be understood when they misfire.

## Round robin details

- Rotate among people who are available. Mark people out of office in a shared place the routing reads, or the queue sends leads to an empty desk.
- Decide whether rotation is by count or weighted (a part-time rep gets fewer). Write the weights down.
- Decide what happens when a lead turns out to be junk. Most teams do not give the rep a replacement, but it should be agreed, not argued.
- Free mail addresses cannot be matched to a company by domain. They go through the remaining rules.

## Response time and reclaim

Speed of first response matters to inbound leads. Measure the current time to first contact from the CRM before setting a target, because a guess is usually kinder than the data. Agree a target for first contact in working hours, set by the team for its market, and measure it monthly from the CRM.

Pair it with a reclaim rule: if a lead has no logged contact attempt within the agreed time, it goes back to the queue or to a manager. Without reclaim, routing only moves the neglect to someone else.

## Ownership changes

Write rules for:

- A rep leaving: who reviews their open deals and accounts, and by when.
- Accounts that go quiet: after how long an account with no activity and no open deal becomes free to work.
- Splitting credit, if the team pays commission. Settle it in writing before a dispute, not during one. Commission rules are a pay matter; the user should confirm them with whoever runs payroll and any employment rules that apply.

## Build and test

Most CRMs offer assignment rules, workflows or an integration for routing. Keep the build matching the written rules one to one. Before switching on:

- Run ten past leads through the rules on paper and check each landed with the right person.
- Test each rule with a dummy lead the user creates, then delete the test records.
- Add a fallback owner for leads no rule catches, and a daily check for unassigned leads.

Turning on routing changes who owns live records and sends notifications to people. The agent drafts the rules and the test cases, and makes no change to routing, owners or workflows until the user approves. When reassigning existing records in bulk, it shares the list first.

## Output

A one-page ownership policy: the ordered rules, round robin details, response target, reclaim rule, and leaver process, with the date it starts.
