---
name: crm-data-import
description: "Plans and checks a spreadsheet or CSV import into a CRM, or a migration from one CRM to another: field mapping sheet, import order (companies, contacts, deals, activities), external IDs to keep links, date and dropdown traps, a test batch, and a count reconciliation afterwards. Use when someone asks \"how do I import contacts into my CRM\", \"migrate from spreadsheets to a CRM\", \"move data to a new CRM\", \"import deals with companies\", \"my CRM import created duplicates\", or has a CSV to load."
license: MIT
---

# CRM Data Import and Migration: CSV Mapping, Test Batch and Reconciliation

An import is the fastest way to fill a CRM with good data, and the fastest way to fill it with duplicates and broken links. Most damage comes from importing in the wrong order, mapping a column to the wrong field, or loading everything at once with no way back. This skill plans the import, prepares clean files, tests a small batch and checks the result before the user runs the full load.

## Questions to settle

- What is coming in: contacts, companies, deals, activities, notes, files? From where: spreadsheets, another CRM, an email tool, a form?
- How many rows of each.
- Is the target CRM empty, or does it already hold records the import must match against?
- Which field identifies a record for matching: email for contacts, website domain for companies, an external ID for deals. Ask what the target CRM uses to detect existing records on import; this differs between products.
- What the import tool can do: create only, update only, or both; link records in one file or need separate files; undo an import or not. Ask the user to check their CRM's import help page.
- Whether contacts have consent or unsubscribe status that must come across. Losing an opt-out in a migration can cause real harm.

## Import order

Load parents before children, so links have something to point at:

1. Users and owners (set up in the CRM, not imported).
2. Companies.
3. Contacts, linked to companies.
4. Deals, linked to companies and contacts.
5. Activities and notes, linked to whatever they belong to.

Give every source record a stable external ID column (for example the old system's ID, or a row ID you add) and import it into a custom field. It is the key for linking later files and for fixing mistakes after the load.

## Preparing the files

- Clean first. Run the contact-data-cleanup and duplicate-record-merge skills on the source so you do not import the mess.
- One header row, one record per row, no merged cells, no totals or blank rows in the middle.
- Dates in one unambiguous format, such as `2026-03-14`. A date like 03/04 means March 4 in some countries and April 3 in others; find out which the source used before converting.
- Dropdown values must match the target options exactly. Build a mapping table for each dropdown field and check for values with no match.
- Owners must match users in the target CRM, usually by email.
- Save as UTF-8 CSV. Keep phone numbers and IDs as text so leading zeros and plus signs survive.

## The mapping sheet

Write it before touching the import tool:

```text
source_file, source_column, target_object, target_field, transform, required, notes
companies.csv, Website, Company, Domain, strip protocol and www, yes, match key
contacts.csv, E-mail, Contact, Email, trim and lower-case, yes, match key
contacts.csv, Status, Contact, Lifecycle stage, map via status table, no, see mapping tab
deals.csv, Value, Deal, Amount, strip currency sign and thousands separators, no, all values in USD
```

Keep commas out of the cell text in this sheet (or quote the cells), or it will not open as the columns you wrote. Columns with no target field get a decision: map, put in a note, or leave behind. Write the decision down.

## Test batch

Import 20 to 50 records of each object first. Then open several of them and check: fields landed in the right place, links to companies and contacts work, owners are right, dates are the right day and month, nothing was overwritten that should not be, and no automation fired that should not have (welcome emails, task creation, notifications to reps). Turn off or pause workflows that trigger on record creation before the full load, if the user agrees, and turn them back on after.

## After the full load

Reconcile counts: rows in each file, records created, records updated, rows rejected. Every rejected row needs a reason and a plan. Spot check ten random records against the source. Run a duplicate check on the match keys. Keep the source files, the mapping sheet and the import result files together as the record of what happened.

## Approval

Importing writes to a shared system and can send messages through automations. The agent prepares files, mappings and checks. It runs no import, update or workflow change until the user has seen the test batch result and given a clear go-ahead, and it suggests a full export of the target CRM before the main load.
