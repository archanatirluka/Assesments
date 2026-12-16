> Posted by trainer (yagna247ai-star) on 2026-12-16 — your individual SQL Assessment v4.1 result. Please read the findings and fix the items listed.

# SQL Assessment Review — Archana Tirluka (`archanatirluka`)

- **Repository:** https://github.com/archanatirluka/Assesments
- **Assessment Spec & Key:** AI Accelerator Hub – SQL Assessment v4.1 (32 questions, 100 marks; expanded from the earlier 25-question plan per official trainer key `AIAH_SQL_Assessment_Answer_Key_TRAINER_ONLY_v4_1.docx`)
- **Primary File Reviewed:** `sql/AIAH_SQL_Assesment.docx` (latest commit, 2026-12-14 18:59 IST); also cross-checked against earlier commit `sql/ Output` (2026-12-13 22:59 IST)
- **Engine Used:** MySQL 8.0 syntax in Q24, Q25, Q29 (`SUBSTRING_INDEX`, `CHAR_LENGTH`, `CONCAT`, `DATE_FORMAT`, `YEAR`, `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_ADD`, `IFNULL`) + portable SQL (`SUBSTR`, `COALESCE`); header Engine field left blank
- **Reviewed On:** 2026-12-16 (IST) via read-only GitHub API + SQLite 3.37.0 execution + MySQL 8.0 inspection/UDF simulation (no repo cloned; no pushes, comments, or PRs made)

## Score Summary

| Section | Primary File (`AIAH_SQL_Assesment.docx`) | Earlier File (`sql/ Output`) | Max Marks | Notes |
| --- | ---: | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 8 | 8 | 9 | `DEFAULT 'HYDERABAD'` uppercase mismatch in Q6 |
| Section B — Core SQL (Q7–Q25) | 34 | 39 | 42 | Primary `.docx` has broken syntax in Q7–Q11 & Q20(a); `sql/ Output` fixes those except Q9 and drops Q20(b) |
| Section C — Big Analytics (Q26–Q32) | 49 | 49 | 49 | All 7 pass after normalizing Word non-breaking spaces (`\u00a0`) |
| **Total** | **91** | **96** | **100** | **91% primary (96% in `sql/ Output`) — PASS** |

**Overall One-Line Feedback:** Passes at 91/100 on the latest `.docx` (96/100 in earlier `sql/ Output`), but Q9 is invalid SQL in both files, Q7–Q11 and Q20(a) have severe typos in the `.docx`, and Q13–Q32 contain copy-pasted non-breaking spaces that break raw execution.

## Repository Status (Read-Only GitHub API Check)

- **Visibility / Default Branch:** Public / `main`
- **Created:** `2026-12-11T07:17:50Z` (2026-12-11 12:47:50 IST)
- **Last Push:** `2026-12-14T13:29:34Z` (2026-12-14 18:59:34 IST)
- **Total Commits:** 10
- **Latest Commits:**
  - `88efc0d` — 2026-12-14 18:59:33 IST — `Archana Gorantla` — `Add files via upload` (`sql/AIAH_SQL_Assesment.docx`)
  - `d2539df` — 2026-12-13 22:59:09 IST — `Archana Gorantla` — `Answers for SQL Assesment` (`sql/ Output`)
  - `fa728fd` — 2026-12-13 22:25:51 IST — `Archana Gorantla` — `AIAH_SQL_Sample_Data_v4_1_MySQL.sql and SQLite.sql`
- **Files in Repo:**
  - `README.md` (1,309 B — mentions `AIAH exam.docx` which does not match actual filename)
  - `sql/ Output` (10,904 B, leading space in filename, SHA-256 `c568fa0931b4...`)
  - `sql/AIAH_SQL_Assesment.docx` (57,920 B, SHA-256 `5d69ad7a48e7...`)
  - `sql/AIAH_SQL_Assessment_Student_Paper_v4_1.docx` (14,890 B — actually plain text, not a valid `.docx` zip)
  - `sql/AIAH_SQL_Sample_Data_v4_1_MySQL.sql` (9,436 B — contains both MySQL and SQLite scripts concatenated together)
- **Document Provenance Note:** `sql/AIAH_SQL_Assesment.docx` metadata shows `lastModifiedBy: Archana Gorantla`, `created/modified: 2026-12-14T13:28:00Z`, `TotalTime: 2` min. Note for trainer: sharp split between hand-typed broken Q7–Q11 and cleanly formatted NBSP-encoded (`\u00a0`) Q13–Q32 — worth verifying independent understanding of Q13–Q32.

## Ranked Findings (Most Severe First)

1. **[High] Q9 — Completely invalid SQL in both `.docx` and `sql/ Output` (`sql/AIAH_SQL_Assesment.docx`, Q9; `sql/ Output`, Section B Q3)**
   - **What goes wrong:** `.docx` writes `SELECT transactions (transaction _ id), payment _ method, amount From transactions Where payment _ Method ('UPI' OR 'CARD') Transaction date from (2025-04-01 to 2025-06-30)...`. Even the cleaned `sql/ Output` version references a non-existent column `Payment_Method` (real column: `Channel`), omits `Status = 'Success'`, omits `LIMIT 3`, and sorts by `Transaction_ID ASC` instead of `Amount DESC`.
   - **Concrete failure scenario:** Live execution in SQLite 3.37.0 fails with `near "transaction": syntax error` (`.docx`) and `no such column: Payment_Method` (`sql/ Output`).
2. **[High] Q7, Q8, Q10, Q11 — Broken identifier spacing & wrong NULL syntax in latest `.docx` (`sql/AIAH_SQL_Assesment.docx`, Q7–Q11)**
   - **What goes wrong:** Spaces inside column/alias names (`customer _ Type`, `customer _Name`, `customer Type`, `Customer _ id`, `All _Rows`, `With _Email`); Q10 also omits `FROM Customers` and uses `WHERE Email = NULL` instead of `IS NULL`.
   - **Concrete failure scenario:** Live execution of Q7, Q8, Q10, Q11 from `AIAH_SQL_Assesment.docx` fails immediately with SQLite syntax errors (while `sql/ Output` fixed all four).
3. **[Medium] Q20 — Stray curly apostrophe in `.docx` (a), missing row count in `sql/ Output` (b) (`sql/AIAH_SQL_Assesment.docx`, Q20; `sql/ Output`, Section B Q14)**
   - **What goes wrong:** `.docx` Q20(a) has `FROM Customers'` (smart quote attached to table name), while `sql/ Output` fixes (a) but completely omits part (b) (`9 rows`).
   - **Concrete failure scenario:** `.docx` Q20(a) fails live execution with `no such table: Customers'`.
4. **[Medium] Word Non-Breaking Spaces (`\u00a0`) across Q6 and Q13–Q32 (`sql/AIAH_SQL_Assesment.docx`)**
   - **What goes wrong:** Copy-pasting SQL into Word embedded Unicode `\u00a0` in place of ASCII spaces across 17 queries.
   - **Concrete failure scenario:** Executing the raw `.docx` SQL in SQLite 3.37.0 fails on all 17 queries (e.g., `near "SELECT\xa0Channel": syntax error`); normalizing `\u00a0` to ASCII space resolves the parse error (credit given for underlying SQL logic).
5. **[Low] Q6 — Uppercase default `'HYDERABAD'` instead of `'Hyderabad'` (`sql/AIAH_SQL_Assesment.docx`, Q6)**
   - **What goes wrong:** Spec requests `default "Hyderabad"`, but DDL sets `DEFAULT 'HYDERABAD'`.
   - **Concrete failure scenario:** Live SQLite DDL insert test returned `City = 'HYDERABAD'`, which fails case-sensitive equality checks against `'Hyderabad'`.
6. **[Low] Repo hygiene — Duplicate/conflicting answer files and broken input files**
   - **What goes wrong:** Two conflicting answer files (`sql/ Output` with leading space vs `sql/AIAH_SQL_Assesment.docx`), plus `sql/AIAH_SQL_Sample_Data_v4_1_MySQL.sql` concatenates both MySQL and SQLite scripts.
   - **Concrete failure scenario:** Running `AIAH_SQL_Sample_Data_v4_1_MySQL.sql` fails in MySQL because the appended SQLite script contains `PRAGMA foreign_keys = ON;`.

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
| Q20 | 1 / 2 | ⚠️ Partial | SQLite 3.37.0 run | Part (a) fails in `.docx` due to `Customers'` typo (fixed in `sql/ Output`); part (b) correct (`9 rows`, omitted in `sql/ Output`). |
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

## Verification Scope

- **Checked:** Q6–Q23, Q26–Q28, Q30–Q32 executed live in **SQLite 3.37.0** (both raw and NBSP-normalized) against `AIAH_SQL_Sample_Data_v4_1_SQLite.sql` for both `sql/AIAH_SQL_Assesment.docx` and `sql/ Output`.
- **Not checked on live MySQL 8.0:** MySQL 8.0 is not installed locally; Q24, Q25, and Q29 (MySQL-only functions) were verified by code inspection and SQLite custom-UDF simulation.

## Verdict

**Ready with fixes (Pass — 91/100 primary `.docx`, 96/100 earlier `sql/ Output`; must fix Q9, consolidate duplicate answer files, strip NBSP characters, and confirm independent mastery of Q13–Q32).**
