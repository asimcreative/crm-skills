---
name: contact-data-cleanup
description: "Cleans contact and company records in a CRM export or spreadsheet: trims and lower-cases emails, flags typos and role addresses, puts phone numbers in E.164 international format, fixes name case, standardises country names and links contacts to companies, keeping every original value so changes can be reviewed and undone. Use when someone says \"our CRM data is a mess\", \"clean up my contact list\", \"standardize phone numbers\", \"fix bad emails\", \"normalize country names\", or is preparing for a campaign, an import or a new CRM."
license: MIT
---

# CRM Contact Data Cleanup: Emails, Phone Numbers, Names and Countries

Messy contact data costs a small team in quiet ways: emails that bounce, two people calling the same buyer, reports that split one country into five spellings. This skill cleans a contact export field by field, keeps the original values, and hands back a file the user reviews before anything is written to the CRM. Duplicates are a separate job; see the duplicate-record-merge skill.

## Before touching any data

- Get an export, not live access, for the first pass. Ask the user to export contacts and companies to CSV with the record ID column included. The ID is what lets clean values go back to the right record.
- Ask which fields matter for their work. Cleaning thirty fields nobody uses is wasted effort.
- Ask where contacts are based. Phone and address rules depend on the country.
- Ask whether any field feeds an automation, an integration or a billing system. Changing those values can break things downstream.
- Treat the file as personal data. Do not paste it into outside tools or services without the user's OK, and keep the work inside their own systems.

## Order of work

1. **Profile the file.** For each column, count blanks, distinct values and the most common values. This shows where the real mess is in a few minutes.
2. **Copy, then clean.** Keep every original column. Write cleaned values into new columns (`email_clean`, `phone_clean`) so any change can be compared and undone.
3. **Clean the fields below** in this order, because later steps depend on earlier ones.
4. **Mark, do not delete.** Rows that look like junk get a `cleanup_flag` with a reason. The user decides what happens to them.
5. **Write a change summary**: how many values changed per field, and a sample of before and after.

## Field rules

**Email**
- Trim spaces, lower-case the whole address. The part before the @ can be case sensitive in theory, but in practice mail providers treat it as case insensitive, and lower case makes matching reliable.
- Flag, do not fix, addresses with obvious typos in the domain. Suggest the likely fix (for example a common provider name missing a letter) and let the user confirm.
- Flag role addresses such as info@, sales@ and admin@. They are valid, but they are not a person, and some teams handle them differently for outreach.
- Flag addresses that fail a basic format check. Do not send test emails to verify them.

**Phone**
- Store one format: the international E.164 form, a plus sign, country code and national number with no spaces or punctuation, at most 15 digits in all (`+14155550123`). Drop the national trunk prefix: a UK number written `020 7946 0018` becomes `+442079460018`, not `+4402079460018`. Keep a display version if the team wants one.
- Use the contact's country, not the user's, to add the country code. If the country is unknown, leave the number as it is and flag it. Guessing a country code makes a wrong number look right.
- Drop extension text into its own field instead of deleting it.

**Names**
- Trim and collapse double spaces. Fix all-capitals or all-lower names to normal case, but leave names that already have mixed case alone: Mc, Mac, de, van, O' and many non-English names have their own rules.
- Do not split a full name into first and last unless the source makes it clear. Many naming systems do not follow "first last" order.
- Move titles and suffixes (Dr, Jr) into their own field if the CRM has one.

**Company and job title**
- Match contacts to company records by email domain first, then by name. Free mail domains do not identify a company.
- Strip legal suffix noise (Ltd, LLC, Inc) only in a matching key, never in the stored company name.
- For job titles, keep the original and add a short `seniority` or `function` value from a list the user approves. Do not invent a list of 40 options.

**Country and region**
- Map every spelling to one standard. ISO 3166 country codes are a good choice because most tools accept them.
- Keep a mapping table of the replacements you made, so the user can check odd ones.

## Traps

- **Over-cleaning.** Turning "Acme Labs (UK)" and "Acme Labs (US)" into one company can be wrong if they are separate customers.
- **Silent loss.** A value that fails a rule is flagged, never blanked.
- **Spreadsheet damage.** Opening a CSV in a spreadsheet program can strip the plus sign and leading zeros from phone numbers, turn long numbers into scientific notation, and change dates. Import columns as text, or work on the CSV with a script.
- **Encoding.** Save as UTF-8 so accented names survive the round trip.

## Writing changes back

Updating records in the CRM changes live data that other people and tools rely on. The agent prepares an import file with the record ID and only the changed fields, and explains what the import will overwrite. It runs nothing until the user says yes. Suggest a small test batch of 20 records first, a fresh full export as a backup right before the import, and a check of a few records afterwards.

## Keep it clean

Finish with three short rules for the team: which fields are required on new contacts, the formats to use, and who owns a monthly look at the flag report. Cleaning once without entry rules means doing it all again in six months.
