# SQL Assessment 


## Structure
| Section | Topics | Questions | Marks |
|---|---|---|---|
| A - Foundations (Days 1-4) | Analytics types, data cleaning, file formats, keys, CREATE TABLE | Q1-Q6 | 9 |
| B - Core SQL (Days 5-7) | Filtering, aggregates, joins, subqueries, CASE, window, string and date functions | Q7-Q25 | 42 |
| C - Big analytics (Days 5-7) | CTEs, joins, windows and aggregates combined | Q26-Q32 | 49 |

## Database
Four tables: `Customers`, `Accounts`, `Transactions` and `Leads`.
`Leads` has no foreign key on purpose, because it holds dirty marketing data.

## Setup
1. Use MySQL 8.0 or SQLite 3.25 or newer.
2. Load the matching script:
   - `AIAH_SQL_Sample_Data_v4_1_MySQL.sql`
   - `AIAH_SQL_Sample_Data_v4_1_SQLite.sql`
3. SQLite only: run `PRAGMA foreign_keys = ON;` in every new session.

## Rules
- Treat `2025-07-01` as "today". Do not use `CURDATE()` or `NOW()`.
- Status values are `Success` or `Failed`. Account_Type values are `Savings` or `Current`.
- Write percentages as `100.0 *...` and use `ROUND` as the question says.
- Name output columns exactly as asked, in the order asked.
- Write the SQL only. Run it on the sample data to check it.

## Files
- `slna exam.docx` - question paper
- `AIAH_SQL_Sample_Data_v4_1_MySQL.sql`
- `AIAH_SQL_Sample_Data_v4_1_SQLite.sql`
