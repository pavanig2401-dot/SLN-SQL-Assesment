# SQL Assessment v4.1 — Review Report (Pavani)

- **Repository:** https://github.com/pavanig2401-dot/SLN-SQL-Assesment
- **Assessment:** AI Accelerator Hub – SQL Assessment (v4.1) — 32 questions, 100 marks
- **File Reviewed:** `sql assignment.docx`
- **Engine:** MySQL 8.0 (cover page Name / Batch / Date / Engine fields left blank)
- **Reviewed On:** 2026-12-16 (IST)

> **Final Score Status: ON HOLD — Live Walkthrough Required**
> Before final marks are recorded, please complete a brief 10-minute live SQL walkthrough with the trainer to verify independent understanding of your submitted queries and fill in your cover sheet details (Name, Batch, Date, Engine).

## Technical Review Summary (Pending Walkthrough)

| Section | Technical Check | Max Marks | Notes |
| --- | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 7 | 9 | Q1–Q5 correct; Q6 has syntax errors on both `CREATE TABLE` statements |
| Section B — Core SQL (Q7–Q25) | 42 | 42 | All 19 queries pass technical checks (SQLite live + MySQL 8.0 verification) |
| Section C — Big Analytics (Q26–Q32) | 49 | 49 | All 7 queries pass technical checks (SQLite live + MySQL 8.0 verification) |
| **Technical Check Total** | **98** | **100** | **Final Grade ON HOLD pending 10-min trainer viva** |

**Overall Feedback:** The submitted queries pass 31 of 32 technical checks (failing only Q6 due to missing spaces before `VARCHAR`), but your cover sheet is blank, `README.md` lists files not in the repo, and final marks are held pending a brief live SQL walkthrough with the trainer.

## Section-by-Section Review

- **Section A — Foundations (7/9 technical):** All 5 concept MCQs (Q1–Q5) are correct. Q6 has the right table creation order, primary/foreign keys, and constraints conceptually, but both `CREATE TABLE` statements fail to parse due to missing spaces (`Branch_NameVARCHAR(100)` and `Staff_NameVARCHAR(100)`).
- **Section B — Core SQL (42/42 technical):** All 19 queries (Q7–Q25) pass live SQLite execution or MySQL 8.0 verification with accurate columns, filtering, joins, subqueries, window functions, and MySQL string/date functions.
- **Section C — Big Analytics (49/49 technical):** All 7 multi-CTE analytics queries (Q26–Q32) pass live SQLite execution (Q27, Q28) or MySQL 8.0 verification (Q26, Q29–Q32) with exact row outputs, column names, and ordering.

## Top Priority Action Items

1. **Schedule 10-minute live SQL walkthrough with trainer** to unlock and finalize your assessment score (be ready to walk through DDL constraints, `LEFT JOIN` filter placement, correlated subqueries, and window functions).
2. **Fix Q6 DDL syntax errors:** Add the missing spaces in `Branch_Name VARCHAR(100) NOT NULL UNIQUE` and `Staff_Name VARCHAR(100) NOT NULL`, and test both statements in MySQL/SQLite.
3. **Complete cover page & fix `README.md`:** Fill in your Name, Batch, Date, and Engine on the document cover sheet, and update `README.md` so the listed filenames match the actual files in your repository.

## Question-by-Question Technical Review (All 32 Questions)

| Q# | Marks | Status | Verification | One-Line Feedback |
| --- | ---: | --- | --- | --- |
| Q1 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. Predictive: what may happen`). |
| Q2 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`A. clean`). |
| Q3 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`C. JSON`). |
| Q4 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`B` — INSERT rejected with foreign-key error). |
| Q5 | 1 / 1 | ✅ Met | Reasoned vs key | Correct (`D` — junction table `Enrolments`). |
| Q6 | 2 / 4 | ❌ Not met | SQLite 3.37.0 DDL | Missing spaces (`Branch_NameVARCHAR(100)`, `Staff_NameVARCHAR(100)`) cause syntax errors on both tables; constraints and order otherwise sound. |
| Q7 | 1 / 1 | ✅ Met | SQLite 3.37.0 run | Exact 2 rows (`Hyderabad`, `Mumbai`). |
| Q8 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows. |
| Q9 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows. |
| Q10 | 1 / 1 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows using `IS NULL`. |
| Q11 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact values `(10, 7, 4)`. |
| Q12 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact duplicate lead `('Kiran Patel', 'Pune', 2)`. |
| Q13 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 3 rows and columns. |
| Q14 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 10 rows. |
| Q15 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 10 rows including `Jai Mehta (0, 0)`. |
| Q16 | 3 / 3 | ⚠️ Verified (a: SQLite; b: MySQL sim) | SQLite + MySQL UDF sim | Part (a) exact 8 rows in SQLite; part (b) valid MySQL 8.0 `LEFT JOIN UNION ALL RIGHT JOIN WHERE IS NULL` (15 rows in UDF sim). |
| Q17 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 4 customers. |
| Q18 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 2 customers using `EXISTS`. |
| Q19 | 3 / 3 | ✅ Met | SQLite 3.37.0 run | Exact 2 accounts using correlated subquery. |
| Q20 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Both part (a) 7 rows and part (b) `9 rows` correct. |
| Q21 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 12 rows with proper `>=` checks. |
| Q22 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 12 rows including `Account_ID` tie-breaker. |
| Q23 | 2 / 2 | ✅ Met | SQLite 3.37.0 run | Exact 7 rows using CTE + `LAG`/`LEAD`. |
| Q24 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 string functions (`SUBSTRING_INDEX`, `CHAR_LENGTH`, `CONCAT`, `REPLACE`); exact 4 rows in UDF sim. |
| Q25 | 3 / 3 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 date functions matching official key; exact 3 rows in UDF sim. |
| Q26 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with 2-CTE + `LAG` + zero-guard; exact 6 rows in UDF sim. |
| Q27 | 7 / 7 | ✅ Met | SQLite 3.37.0 run | Exact 5 rows using `ROW_NUMBER` and alphabetical tie-breaker. |
| Q28 | 8 / 8 | ✅ Met | SQLite 3.37.0 run | Exact 10 rows using `AVG() OVER ()` and `RANK()`. |
| Q29 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATEDIFF`) with `Transaction_ID DESC` tie-breaker; exact 10 rows in UDF sim. |
| Q30 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with `NOT EXISTS`; exact 3 rows in UDF sim. |
| Q31 | 6 / 6 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`YEAR`) with per-customer CTE; exact 4 rows in UDF sim. |
| Q32 | 7 / 7 | ⚠️ Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with window share, rank, and running total; exact 20 rows in UDF sim. |

## Verification Method

- SQLite-compatible queries (Q6–Q15, Q16a, Q17–Q23, Q27, Q28) were executed live in **SQLite 3.37.0** against the official v4.1 sample database with `PRAGMA foreign_keys = ON`.
- MySQL-specific queries (Q16b, Q24–Q26, Q29–Q32) were verified via MySQL 8.0 syntax inspection and function simulation.

## Verdict

**ON HOLD — Pending 10-minute live SQL walkthrough with trainer (technical check: 98/100; fix Q6 syntax errors and cover sheet details).**
