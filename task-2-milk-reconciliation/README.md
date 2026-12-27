# Task 2: Milk Collection Reconciliation

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

**Field:** Data Analytics | **Level:** Foundation | **Time:** about 12 hours
**Organisation:** Shwetsar Milk Producers' Cooperative Union (fictional)

---

## The situation

Shwetsar is a farmers' cooperative (fictional) in western Maharashtra. Its 14 village centres collect milk from member farmers twice a day, in the morning (M) and evening (E) shifts. Four vehicle routes (R1 to R4) carry the cans to Shwetsar's chilling plant, where each centre's milk is weighed and tested at the dock.

Farmers are paid on what their centre measured. The plant is paid on what it ships. So the two records have to agree.

For November 2026, the Finance team compared the two monthly totals. The plant received about **1.4% less** than the centres reported, roughly 28,500 litres. Normal handling loss is under 0.5%. Finance wants to know where the gap comes from before the board meeting.

You are the analyst on the Procurement team. The Procurement Head has asked you to reconcile November centre by centre and shift by shift, and to tell her which part of the gap is a data problem, which part is an instrument problem and which part is milk that really went missing.

## What you will produce

1. A **reconciliation table**: one row per centre for November, plus a total row.
2. An **exception log**: every data problem you found and what you did about it.
3. A **memo** of 400 words or fewer for the Procurement Head.

## What is in this kit

| File | What it is |
| --- | --- |
| `centre_shift_summaries_nov2026.csv` | What each centre's milk collection unit (AMCU) uploaded: one row per upload. Columns: `upload_id`, `uploaded_at`, `centre_code`, `collection_date`, `shift` (M or E), `pours` (farmer pours in that shift), `litres`, `fat_pct`, `snf_pct`, `source` (AMCU or MANUAL). |
| `plant_dock_receipts_nov2026.csv` | What the plant weighed and tested: one row per dock receipt. Columns: `receipt_no`, `received_at`, `centre_code`, `route`, `dock_scale` (S1 or S2), `cans`, `weight_kg`, `fat_pct`, `snf_pct`, `temp_c`, `rejected_kg`, `reject_reason`. Covers 1 Nov 00:00 to 1 Dec 06:00. |
| `centres.csv` | The 14 centres: code, name, route, which dock scale weighs their milk, whether they have a bulk milk cooler, members and distance to the plant. |
| `reconciliation_rules.md` | Shwetsar's official rules: unit conversion, how to match receipts to shifts, tolerances and status labels. **Read this first.** |
| `ops_notes_nov2026.md` | The operations diary for November. Some entries explain gaps. Some do not matter. |
| `reconciliation_template.csv` | The exact columns your reconciliation table must have, with one row per centre and a TOTAL row. |

## Tools

Use any free tool you like:

- **Spreadsheet:** Google Sheets or LibreOffice Calc (pivot tables, SUMIFS, lookups).
- **Python:** pandas in Jupyter or Google Colab.
- **SQL:** SQLite (DB Browser for SQLite) or DuckDB.

You do not need paid software.

## Steps

1. **Read the rules and the diary.** Note every rule you will have to apply. Note every diary entry that might touch the numbers.
2. **Profile both files.** Count rows per centre and per shift. A month has 30 days x 2 shifts = 60 shifts per centre. Where do you see more, or fewer, than 60? Look at `source`, `uploaded_at` and `received_at` closely.
3. **Fix the centre side.** Keep one summary per centre, date and shift, as the rules say. Check whether every row is really in litres. Write each fix in your exception log with the number of rows and the litres it changed.
4. **Fix the plant side.** Give every receipt a collection date and shift using the time windows in the rules. Leave out milk that was not collected in November. Combine receipts that belong to the same shift.
5. **Match shift by shift.** Join the two sides on centre, collection date and shift. List any shift that appears on one side only, and explain it.
6. **Reconcile.** Convert litres to kg. Work out kg, fat kg and SNF kg on both sides. Total them per centre and calculate the three variance percentages and the status, exactly as the rules describe.
7. **Look for patterns in what is left.** Compare centres, routes, dock scales, shifts and dates. If an instrument looks wrong, estimate the size of the error from the data. Show the recorded and adjusted figures side by side. If solids (fat and SNF) are missing but the weight is not, find out exactly which shifts are affected.
8. **Write the memo.** Start with the answer. Say how much of Finance's 1.4% gap was data problems, how much was an instrument problem and how much looks like real loss. Name the centres that need action and give a number for each.

## Deliverables

Put everything behind **one public link**. Choose either option.

**Option A: Google Drive folder or Google Sheet (Anyone with the link can view)**
- A sheet with three tabs: `Reconciliation` (the template columns, 14 centres plus TOTAL), `Exception log` and `Shift match` (your shift-level matched table, about 840 rows).
- The memo as a Google Doc in the same folder, or as a fourth tab.

**Option B: Public GitHub repository**
- `reconciliation.csv` (the template columns, 14 centres plus TOTAL)
- `exception_log.csv` or `exception_log.md`
- `memo.md`
- Your notebook, script or SQL that builds the tables from the kit files, and a short `README.md` saying how to run it.

Your exception log needs one row per problem, with these columns: `id`, `what_you_saw`, `rows_affected`, `how_you_found_it`, `what_you_did`, `effect_kg_or_litres`.

## Also part of this project: How sure is the shortfall?

Change the factor between litres and kilograms by 0.002 up and down, and leave out the two centres with the most corrections. Show how the shortfall changes. Add one sentence to the memo that says how sure you are.

- **Hand in:** A table sensitivity with the four results, and the new sentence in the memo
- **Your reviewer checks:** The memo separates what is certain from what depends on an assumption, and still has at most 400 words.

## How to submit

1. Check your link in a private (incognito) browser window. It must open without signing in.
2. Paste the link into the Task 2 box on your Torodo dashboard and submit.
3. A person reviews every submission within 24 hours. If something needs fixing, you will see the reviewer's note on your dashboard and can resubmit.

## Acceptance criteria

The reviewer will check that:

1. The link opens without sign-in and shows the reconciliation table, the exception log and the memo.
2. The reconciliation table uses the template columns and has exactly 14 centre rows plus a TOTAL row.
3. Your corrected November totals for centre kg and plant kg are within 0.3% of the reviewer's figures.
4. Every exception log row gives the number of rows affected and the effect in kg or litres.
5. Fat and SNF are compared as kg totals, not by averaging percentages.
6. Any adjustment to a recorded weight appears next to the recorded figure, with a sentence on how you estimated it.
7. The memo is 400 words or fewer, starts with the answer and names each centre that needs action with a number.

## Self-check before you submit

- Does every centre have 60 shifts on the centre side after your fixes? If not, can you explain each missing or extra shift?
- Did any milk collected on 31 October, or any collected on 30 November but received on 1 December, end up in the wrong month?
- Where a shift has two plant receipts, did you add them rather than drop one?
- Did you convert every figure to kg before comparing, including any rows that were never in litres?
- If you adjusted for a faulty instrument, can you show the numbers before and after the adjustment and say how you estimated its size?
- Can a busy manager get your main finding from the first two sentences of your memo?

## Data notice

All data is synthetic and created for Torodo. Shwetsar, its centres, routes, people and events are fictional. Any resemblance to a real cooperative or village is a coincidence.
