# SQL Assessment v4.1 — Review Report (Archana Tirluka)

- **Repository:** https://github.com/archanatirluka/Assesments
- **Assessment:** AI Accelerator Hub – SQL Assessment (v4.1) — 32 questions, 100 marks
- **File Reviewed:** `sql/AIAH_SQL_Assesment.docx (primary latest file; also cross-checked sql/ Output)`
- **Engine:** MySQL 8.0 / Portable SQL (header Engine field left blank)
- **Reviewed On:** 2026-12-16 (IST)

## Score Summary

| Section | Primary File (`AIAH_SQL_Assesment.docx`) | Earlier File (`sql/ Output`) | Max Marks | Notes |
| --- | ---: | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 8 | 8 | 9 | `DEFAULT 'HYDERABAD'` uppercase mismatch in Q6 |
| Section B — Core SQL (Q7–Q25) | 34 | 39 | 42 | Latest `.docx` has syntax errors in Q7–Q11 & Q20(a); Q9 fails in both files |
| Section C — Big Analytics (Q26–Q32) | 49 | 49 | 49 | All 7 pass after normalizing Word non-breaking spaces (`\u00a0`) |
| **Total** | **91** | **96** | **100** | **91% — PASS with fixes** (pass mark: 40%) |

**Overall Feedback:** Passes at 91/100 on the latest `.docx` (96/100 in earlier `sql/ Output`), with strong Section C queries; fix Q9 completely, clean syntax typos in Q7–Q11 & Q20(a), remove non-breaking spaces, and consolidate into one clean answer file.

## Section-by-Section Review

- **Section A — Foundations (8/9):** All 5 concept MCQs (Q1–Q5) are correct. Q6 has valid table order, PKs, `NOT NULL`, `UNIQUE`, and FK, but uses uppercase `DEFAULT 'HYDERABAD'` instead of `'Hyderabad'` (exact case required) and contains Word non-breaking spaces (`\u00a0`) in the `.docx`.
- **Section B — Core SQL (34/42 on latest `.docx`; 39/42 in earlier `sql/ Output`):** Strong queries from Q12–Q25 (aggregates, joins, FULL JOIN workaround, subqueries, `CASE`, window functions, and MySQL string/date functions). However, the latest `.docx` regressed on Q7, Q8, Q10, Q11 (spaces inside column/alias names like `customer _ Type`, `All _Rows`, plus missing `FROM Customers` and `Email = NULL` in Q10) and Q20(a) (stray curly apostrophe `Customers’`). Q9 is completely invalid in both `.docx` and `sql/ Output` (wrong column `Payment_Method`, missing `Status = 'Success'`, missing `LIMIT 3`, wrong sort).
- **Section C — Big Analytics (49/49 after NBSP normalization):** All 7 multi-CTE analytics queries (Q26–Q32) produce exact rows and columns after replacing Word `\u00a0` spaces with regular ASCII spaces (Q29 verified via MySQL `DATEDIFF` inspection/UDF simulation). Consolidate into a single clean plain-text `.sql` or `.md` file and test every query before committing.

## Top Priority Fixes

1. **Q9 (Invalid SQL in both files):** Uses a non-existent column `Payment_Method` (real column is `Channel`), omits `Status = 'Success'` and `LIMIT 3`, and sorts by `Transaction_ID ASC` instead of `Amount DESC`.
2. **Q7, Q8, Q10, Q11 (Identifier spacing & NULL check in `.docx`):** Remove stray spaces inside column/alias names (`customer _ Type`, `All _Rows`, etc.), add `FROM Customers`, and use `Email IS NULL` (never `Email = NULL`).
3. **Q20 (Typo in `.docx` / missing part b in `sql/ Output`):** Fix the stray curly apostrophe in `FROM Customers’` in `.docx` (and ensure part (b)'s answer `9 rows` is kept in your single final file).
4. **Word non-breaking spaces (`\u00a0`):** Q6 and Q13–Q32 in `.docx` contain invisible non-breaking spaces that break SQL parsers when copied directly — always test queries in a plain SQL editor before saving.
5. **Q6 (`DEFAULT` casing):** Use `'Hyderabad'` (not `'HYDERABAD'`).
6. **Repo hygiene:** Keep one clean answer file instead of both `sql/ Output` (leading space) and `sql/AIAH_SQL_Assesment.docx`, and keep MySQL and SQLite sample data scripts in separate files.

## Question-by-Question Verification (All 32 Questions — Primary `sql/AIAH_SQL_Assesment.docx`)

| Q# | Marks | Status | Verification | One-Line Feedback |
| --- | ---: | --- | --- | --- |
| Q1 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. Predictive: what may happen`). |
| Q2 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`clean` / A). |
| Q3 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. JSON`). |
| Q4 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`B` — INSERT rejected with foreign-key error). |
| Q5 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`D` — junction table). |
| Q6 | 3 / 4 | ⚠️ Partial | SQLite 3.37.0 DDL (NBSP cleaned) | PKs, `NOT NULL`, `UNIQUE`, FK, and order pass, but `DEFAULT 'HYDERABAD'` mismatches `'Hyderabad'`. |
| Q7 | 0 / 1 | ❌ Not met | SQLite 3.37.0 run | Syntax error (`customer _ Type` has spaces); fixed to `EXACT_PASS` in earlier `sql/ Output`. |
| Q8 | 0 / 2 | ❌ Not met | SQLite 3.37.0 run | Multiple identifier spacing syntax errors (`customer Type`, `Customer_ Name`); passes in `sql/ Output`. |
| Q9 | 0 / 2 | ❌ Not met | SQLite 3.37.0 run | Invalid pseudo-SQL in `.docx`; even `sql/ Output` uses non-existent `Payment_Method`, misses `Status` & `LIMIT 3`. |
| Q10 | 0 / 1 | ❌ Not met | SQLite 3.37.0 run | Missing `FROM Customers`, uses `Email = NULL` instead of `IS NULL`, plus spaced identifiers; passes in `sql/ Output`. |
| Q11 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Correct 3 aggregate expressions, but broken alias spaces (`All _Rows`, `With _Email`); passes in `sql/ Output`. |
| Q12 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact duplicate lead `('Kiran Patel', 'Pune', 2)`. |
| Q13 | 3 / 3 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 3 rows and columns (raw `.docx` contained `\u00a0` spaces). |
| Q14 | 2 / 2 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 10 rows and columns (raw `.docx` contained `\u00a0` spaces). |
| Q15 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 10 rows using `LEFT JOIN` and `IFNULL`. |
| Q16 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Both (a) 8 rows and (b) 15 rows pass using `LEFT JOIN UNION LEFT JOIN`. |
| Q17 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 4 customers using scalar `AVG` subquery and `DISTINCT`. |
| Q18 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 2 customers using `EXISTS`. |
| Q19 | 3 / 3 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 2 accounts using correlated subquery. |
| Q20 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Part (a) fails in `.docx` due to `Customers’` typo (fixed in `sql/ Output`); part (b) correct (`9 rows`, omitted in `sql/ Output`). |
| Q21 | 2 / 2 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 12 rows with proper `>=` boundaries. |
| Q22 | 2 / 2 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 12 rows including `Account_ID` tie-breaker on `ROW_NUMBER`. |
| Q23 | 2 / 2 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 7 rows with `LAG`, `LEAD`, and `Amount_Change`. |
| Q24 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 string functions (`SUBSTRING_INDEX`, `CHAR_LENGTH`, `CONCAT`, `REPLACE`); exact 4 rows in UDF sim. |
| Q25 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 date functions matching official key; exact 3 rows in UDF sim. |
| Q26 | 7 / 7 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 6 rows using 2-step CTE + `LAG`. |
| Q27 | 7 / 7 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 5 rows using `ROW_NUMBER` with alphabetical tie-breaker. |
| Q28 | 8 / 8 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 10 rows including `Inactive` customers and `RANK()`. |
| Q29 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATEDIFF`) with `Transaction_ID DESC` tie-breaker; exact 10 rows in UDF sim. |
| Q30 | 7 / 7 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 3 quiet customers using `NOT EXISTS` and correlated `MAX`. |
| Q31 | 6 / 6 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 4 cohort rows using per-customer CTE. |
| Q32 | 7 / 7 | ✅ Met | SQLite 3.37.0 (NBSP cleaned) | Exact 20 rows with month share, rank, and running total windows. |

## Verification Method

- SQLite-compatible queries (Q6–Q23, Q26–Q28, Q30–Q32) were executed live in **SQLite 3.37.0** (both raw and with Word non-breaking spaces normalized). MySQL-specific queries (Q24, Q25, Q29) were verified via MySQL 8.0 syntax inspection and function simulation.

## Verdict

**PASS with fixes — 91/100** *(primary `.docx` score; trainer may schedule a brief 5-minute walkthrough on Q9 and Section C.)*
