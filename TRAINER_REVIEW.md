> Posted by trainer (yagna247ai-star) on 2026-12-16 — your individual SQL Assessment v4.1 result.
>
> **FINAL TRAINER DECISION (2026-12-16): PASS — 98/100.** The trainer knows you and Asha worked together on this assessment and has accepted the result. The earlier hold is lifted and the marks below are final.

# SQL Assessment Review — Pavani (`pavanig2401-dot`)

- **Repository:** https://github.com/pavanig2401-dot/SLN-SQL-Assesment
- **Assessment Spec & Key:** AI Accelerator Hub – SQL Assessment v4.1 (32 questions, 100 marks; expanded from the earlier 25-question plan per official trainer key `AIAH_SQL_Assessment_Answer_Key_TRAINER_ONLY_v4_1.docx`)
- **Primary File Reviewed:** `sql assignment.docx`
- **Engine Used:** MySQL 8.0 (every SQL answer prefixed `Answer (MySQL 8.0) – Qx`; cover page Name/Batch/Date/Engine left completely blank)
- **Reviewed On:** 2026-12-16 (IST) via read-only GitHub API + SQLite 3.37.0 execution + MySQL 8.0 inspection/UDF simulation

## Score Summary

| Section | Final Score | Max Marks | Notes |
| --- | ---: | ---: | --- |
| Section A — Foundations (Q1–Q6) | 7 | 9 | Q6 has syntax errors on both `CREATE TABLE` statements (missing spaces before `VARCHAR`) |
| Section B — Core SQL (Q7–Q25) | 42 | 42 | All 19 queries pass (SQLite live + MySQL 8.0 inspection/UDF sim) |
| Section C — Big Analytics (Q26–Q32) | 49 | 49 | All 7 queries pass (SQLite live + MySQL 8.0 inspection/UDF sim) |
| **Final Total** | **98** | **100** | **PASS — trainer accepted joint work (2026-12-16)** |

**Overall One-Line Feedback:** Final 98/100 PASS — technically strong across all sections (only Q6 `Branch_NameVARCHAR` / `Staff_NameVARCHAR` typos fail); trainer accepted the joint submission with Asha.

## Repository Status (Read-Only GitHub API Check)

- **Visibility / Default Branch:** Public / `main`
- **Created:** `2026-12-15T04:13:03Z` (2026-12-15 09:43:03 IST)
- **Last Push:** `2026-12-15T04:15:10Z` (2026-12-15 09:45:10 IST)
- **Total Commits:** 3
- **Commits:**
  - `44cc36c` — 2026-12-15 09:45:10 IST — `pavanig2401-dot` — `README.md`
  - `21e5292` — 2026-12-15 09:44:11 IST — `pavanig2401-dot` — `SQL Queries along with details` (`sql assignment.docx`)
  - `231bbc2` — 2026-12-15 09:43:05 IST — `pavanig2401-dot` — `Initial commit`
- **Files in Repo:**
  - `README.md` (602 B, SHA-256 `8090761b9e568af9808a7bfbc11b8fcb4a7e144c8c5917be4e9a27ff08a47390`)
  - `sql assignment.docx` (54,084 B, SHA-256 `d1e94a10ecc9f41b5e1ace533e03fd4773b7fe4dcaa63af6a56758991c4c5b2e`)

## Ranked Findings (Most Severe First)

1. **[Resolved — Integrity] Joint submission with `ashaaravind14` — accepted by trainer (`sql assignment.docx`, `README.md`)**
   - **What was flagged:** Both files were byte-for-byte identical to `ashaaravind14/SLN-Sql-Assignements` (pushed 8 minutes after Asha) with `python-docx` / `Rakesh Sanchula` metadata and a blank student header.
   - **Trainer decision (2026-12-16):** The trainer knows Pavani and Asha worked together, accepts the joint work, and awards the full technical marks. Hold lifted.
2. **[High] Q6 — Syntax errors in both `CREATE TABLE` statements (`sql assignment.docx`, Q6)**
   - **What goes wrong:** Missing space between column name and data type in both tables: `Branch_NameVARCHAR(100) NOT NULL UNIQUE` and `Staff_NameVARCHAR(100) NOT NULL`.
   - **Concrete failure scenario:** Executed live in SQLite 3.37.0 -> fails immediately with `near "(": syntax error`; fails identically in MySQL 8.0 (`You have an error in your SQL syntax near '(100)'`).
3. **[Low] `README.md` lists non-existent files (`README.md`)**
   - **What goes wrong:** Claims repo contains `SQL_Assessment.docx`, `SQL_Queries`, and `SQL_Outputs`, none of which exist; actual file is `sql assignment.docx`.
   - **Concrete failure scenario:** Reviewer or grading automation looking for listed paths finds none of them.

## Question-by-Question Verification (All 32 Questions)

| Q# | Marks | Status | Verification | One-Line Feedback |
| --- | ---: | --- | --- | --- |
| Q1 | 1 / 1 | Met | Reasoned vs key | Correct (`C. Predictive: what may happen`). |
| Q2 | 1 / 1 | Met | Reasoned vs key | Correct (`A. clean`). |
| Q3 | 1 / 1 | Met | Reasoned vs key | Correct (`C. JSON`). |
| Q4 | 1 / 1 | Met | Reasoned vs key | Correct (`B` — INSERT rejected with foreign-key error). |
| Q5 | 1 / 1 | Met | Reasoned vs key | Correct (`D` — junction table `Enrolments`). |
| Q6 | 2 / 4 | Not met | SQLite 3.37.0 DDL | Missing spaces (`Branch_NameVARCHAR(100)`, `Staff_NameVARCHAR(100)`) cause syntax errors on both tables; constraints and order otherwise sound. |
| Q7 | 1 / 1 | Met | SQLite 3.37.0 run | Exact 2 rows (`Hyderabad`, `Mumbai`). |
| Q8 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 3 rows. |
| Q9 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 3 rows. |
| Q10 | 1 / 1 | Met | SQLite 3.37.0 run | Exact 3 rows using `IS NULL`. |
| Q11 | 2 / 2 | Met | SQLite 3.37.0 run | Exact values `(10, 7, 4)`. |
| Q12 | 2 / 2 | Met | SQLite 3.37.0 run | Exact duplicate lead `('Kiran Patel', 'Pune', 2)`. |
| Q13 | 3 / 3 | Met | SQLite 3.37.0 run | Exact 3 rows and columns. |
| Q14 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 10 rows. |
| Q15 | 3 / 3 | Met | SQLite 3.37.0 run | Exact 10 rows including `Jai Mehta (0, 0)`. |
| Q16 | 3 / 3 | Verified (a: SQLite; b: MySQL sim) | SQLite + MySQL UDF sim | Part (a) exact 8 rows in SQLite; part (b) valid MySQL 8.0 `LEFT JOIN UNION ALL RIGHT JOIN WHERE IS NULL` (15 rows in UDF sim). |
| Q17 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 4 customers. |
| Q18 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 2 customers. |
| Q19 | 3 / 3 | Met | SQLite 3.37.0 run | Exact 2 accounts using correlated subquery. |
| Q20 | 2 / 2 | Met | SQLite 3.37.0 run | Both part (a) 7 rows and part (b) `9 rows` correct. |
| Q21 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 12 rows with proper `>=` checks. |
| Q22 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 12 rows including `Account_ID` tie-breaker. |
| Q23 | 2 / 2 | Met | SQLite 3.37.0 run | Exact 7 rows using CTE + `LAG`/`LEAD`. |
| Q24 | 3 / 3 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 string functions (`SUBSTRING_INDEX`, `CHAR_LENGTH`, `CONCAT`, `REPLACE`); exact 4 rows in UDF sim. |
| Q25 | 3 / 3 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 date functions matching official key; exact 3 rows in UDF sim. |
| Q26 | 7 / 7 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with 2-CTE + `LAG` + zero-guard; exact 6 rows in UDF sim. |
| Q27 | 7 / 7 | Met | SQLite 3.37.0 run | Exact 5 rows using `ROW_NUMBER` and alphabetical tie-breaker. |
| Q28 | 8 / 8 | Met | SQLite 3.37.0 run | Exact 10 rows using `AVG() OVER ()` and `RANK()`. |
| Q29 | 7 / 7 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATEDIFF`) with `Transaction_ID DESC` tie-breaker; exact 10 rows in UDF sim. |
| Q30 | 7 / 7 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with `NOT EXISTS`; exact 3 rows in UDF sim. |
| Q31 | 6 / 6 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`YEAR`) with per-customer CTE; exact 4 rows in UDF sim. |
| Q32 | 7 / 7 | Verified (MySQL sim) | MySQL inspection + UDF sim | Valid MySQL 8.0 (`DATE_FORMAT`) with window share, rank, and running total; exact 20 rows in UDF sim. |

## Verification Scope

- **Checked:** Q6–Q15, Q16(a), Q17–Q23, Q27, Q28 executed live in **SQLite 3.37.0** against `AIAH_SQL_Sample_Data_v4_1_SQLite.sql`; SHA-256 hashes and `.docx` XML metadata verified directly from GitHub API bytes.
- **Not checked on live MySQL 8.0:** MySQL 8.0 is not installed locally; Q16(b), Q24–Q26, Q29–Q32 were verified via MySQL 8.0 code inspection and SQLite custom-UDF simulation.

## Verdict

**Ready (PASS — Final 98/100; joint submission accepted by trainer on 2026-12-16).**
