# ECMonitor Daily Literature Screening & Audit Logs

This directory is automatically exported from ECMonitor's scheduled daily 08:00 CST literature-screening pipeline. Every logged run records how many candidate papers were discovered, how many did **not** enter full-text review (and why), how many entered extraction and R1–R4 validation, and how many validated records were published.

> **Scope note**: These figures summarize incremental scheduled daily OpenAlex runs; bulk curated releases (such as Supporting Information 2) are versioned separately.

## R1–R4 Validation Gates

| Rule | Gate Criterion |
| --- | --- |
| **R1** | Field monitoring — primary full-text evidence & verified DOI |
| **R2** | Positive finite — explicit finite numeric concentration (excludes ranges & <LOD) |
| **R3** | Aqueous unit — harmonizable aqueous concentration unit (e.g. ng/L) |
| **R4** | Dissolved matrix — surface-water dissolved phase in scope |

## Operational Summary

| Metric | Value |
| --- | --- |
| Logged date range | 2026-04-16 to 2026-11-29 (121 logged days: 86 active discovery days, 35 rate-limited / 0-candidate days) |
| Total candidates found | 7,365 (60.9/logged day; 85.6/active day; 306.9/logged week) |
| Did not enter review — Duplicate DOI | 4,480 |
| Did not enter review — No accessible PDF | 1,888 |
| Total did not enter review | 6,368 |
| Entered full-text review & extraction | 945 |
| Excluded at review (failed R1–R4 / no new water rows) | 938 |
| Ingested (validated papers / records) | 7 papers / 171 records |

_Note: Across the 121 logged days, 7,313 candidates completed a paper-level disposition (`6,368` did not enter review + `945` entered review); the remaining `52` belong to interrupted or partial runs paused mid-queue._

## Reason Breakdown (Non-Ingested Candidates)

| Category | Candidates | Share (%) |
| --- | ---: | ---: |
| Did not enter review: already in database (duplicate DOI) | 4,480 | 61.3% |
| Did not enter review: no accessible PDF / paywall | 1,888 | 25.8% |
| Excluded at review (R4): no dissolved surface-water rows | 656 | 9.0% |
| Excluded at review (R1): provenance / extraction error | 240 | 3.3% |
| Excluded at review: no new non-duplicate records | 42 | 0.6% |

## Weekly Throughput ([weekly_summary.csv](./weekly_summary.csv))

| ISO Week | Logged Days | Active Days | Candidates Found | Not Reviewed (Dup / No PDF) | Entered Review | Excluded at Review | Ingested (Papers / Records) |
| --- | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 2026-W48 | 7 | 6 | 1040 | 1039 (817 / 222) | 1 | 1 | 0 / 0 |
| 2026-W47 | 7 | 6 | 1043 | 1043 (856 / 187) | 0 | 0 | 0 / 0 |
| 2026-W46 | 7 | 7 | 1019 | 1006 (825 / 181) | 9 | 7 | 2 / 159 |
| 2026-W45 | 7 | 7 | 1076 | 1072 (1061 / 11) | 4 | 4 | 0 / 0 |
| 2026-W44 | 7 | 7 | 1082 | 960 (801 / 159) | 93 | 93 | 0 / 0 |
| 2026-W43 | 5 | 1 | 93 | 74 (7 / 67) | 19 | 19 | 0 / 0 |
| 2026-W42 | 3 | 2 | 184 | 132 (13 / 119) | 52 | 51 | 1 / 3 |
| 2026-W40 | 1 | 0 | 0 | 0 (0 / 0) | 0 | 0 | 0 / 0 |
| 2026-W39 | 2 | 0 | 0 | 0 (0 / 0) | 0 | 0 | 0 / 0 |
| 2026-W38 | 4 | 0 | 0 | 0 (0 / 0) | 0 | 0 | 0 / 0 |
| 2026-W37 | 5 | 0 | 0 | 0 (0 / 0) | 0 | 0 | 0 / 0 |
| 2026-W35 | 1 | 1 | 91 | 68 (6 / 62) | 23 | 23 | 0 / 0 |
| 2026-W28 | 3 | 3 | 272 | 193 (18 / 175) | 79 | 79 | 0 / 0 |
| 2026-W27 | 7 | 0 | 0 | 0 (0 / 0) | 0 | 0 | 0 / 0 |
| 2026-W26 | 5 | 2 | 182 | 129 (14 / 115) | 53 | 53 | 0 / 0 |
| 2026-W25 | 6 | 4 | 357 | 43 (28 / 15) | 314 | 314 | 0 / 0 |
| 2026-W24 | 4 | 4 | 347 | 146 (28 / 118) | 201 | 201 | 0 / 0 |
| 2026-W23 | 6 | 6 | 140 | 107 (6 / 101) | 29 | 27 | 2 / 4 |
| 2026-W22 | 7 | 6 | 92 | 81 (0 / 81) | 11 | 11 | 0 / 0 |
| 2026-W21 | 6 | 6 | 90 | 80 (0 / 80) | 10 | 10 | 0 / 0 |
| 2026-W20 | 7 | 6 | 80 | 69 (0 / 69) | 11 | 11 | 0 / 0 |
| 2026-W19 | 7 | 6 | 84 | 68 (0 / 68) | 16 | 16 | 0 / 0 |
| 2026-W18 | 5 | 5 | 73 | 58 (0 / 58) | 15 | 13 | 2 / 5 |
| 2026-W16 | 2 | 1 | 20 | 0 (0 / 0) | 5 | 5 | 0 / 0 |

## Daily Run Ledger ([summary.csv](./summary.csv))

| Date | Status | Found | Not Reviewed | Entered Review | Excluded at Review | Ingested Records | Top Reasons |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| [2026-11-29](./days/2026-11-29.md) | `partial` | 177 | 177 | 0 | 0 | 0 | Already processed (136), No PDF (41) |
| [2026-11-28](./days/2026-11-28.md) | `partial` | 175 | 175 | 0 | 0 | 0 | Already processed (136), No PDF (39) |
| [2026-11-27](./days/2026-11-27.md) | `partial` | 174 | 173 | 1 | 1 | 0 | Already processed (135), No PDF (38), R1 (1) |
| [2026-11-26](./days/2026-11-26.md) | `partial` | 174 | 174 | 0 | 0 | 0 | Already processed (136), No PDF (38) |
| [2026-11-25](./days/2026-11-25.md) | `partial` | 170 | 170 | 0 | 0 | 0 | Already processed (137), No PDF (33) |
| [2026-11-24](./days/2026-11-24.md) | `partial` | 170 | 170 | 0 | 0 | 0 | Already processed (137), No PDF (33) |
| [2026-11-23](./days/2026-11-23.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-11-22](./days/2026-11-22.md) | `partial` | 173 | 173 | 0 | 0 | 0 | Already processed (140), No PDF (33) |
| [2026-11-21](./days/2026-11-21.md) | `partial` | 174 | 174 | 0 | 0 | 0 | Already processed (141), No PDF (33) |
| [2026-11-20](./days/2026-11-20.md) | `partial` | 176 | 176 | 0 | 0 | 0 | Already processed (143), No PDF (33) |
| [2026-11-19](./days/2026-11-19.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-11-18](./days/2026-11-18.md) | `partial` | 173 | 173 | 0 | 0 | 0 | Already processed (144), No PDF (29) |
| [2026-11-17](./days/2026-11-17.md) | `partial` | 173 | 173 | 0 | 0 | 0 | Already processed (144), No PDF (29) |
| [2026-11-16](./days/2026-11-16.md) | `partial` | 174 | 174 | 0 | 0 | 0 | Already processed (144), No PDF (30) |
| [2026-11-15](./days/2026-11-15.md) | `completed` | 174 | 173 | 1 | 0 | 148 | Already processed (143), No PDF (30) |
| [2026-11-14](./days/2026-11-14.md) | `partial` | 173 | 173 | 0 | 0 | 0 | Already processed (143), No PDF (30) |
| [2026-11-13](./days/2026-11-13.md) | `partial` | 172 | 172 | 0 | 0 | 0 | Already processed (144), No PDF (28) |
| [2026-11-12](./days/2026-11-12.md) | `partial` | 173 | 173 | 0 | 0 | 0 | Already processed (145), No PDF (28) |
| [2026-11-11](./days/2026-11-11.md) | `partial` | 176 | 176 | 0 | 0 | 0 | Already processed (150), No PDF (26) |
| [2026-11-10](./days/2026-11-10.md) | `completed` | 110 | 105 | 1 | 0 | 11 | Already processed (100), No PDF (5) |
| [2026-11-09](./days/2026-11-09.md) | `interrupted` | 41 | 34 | 7 | 7 | 0 | No PDF (34), R1 (4), R4 (3) |
| [2026-11-08](./days/2026-11-08.md) | `partial` | 314 | 314 | 0 | 0 | 0 | Already processed (312), No PDF (2) |
| [2026-11-07](./days/2026-11-07.md) | `partial` | 313 | 313 | 0 | 0 | 0 | Already processed (313) |
| [2026-11-06](./days/2026-11-06.md) | `partial` | 75 | 75 | 0 | 0 | 0 | Already processed (73), No PDF (2) |
| [2026-11-05](./days/2026-11-05.md) | `partial` | 4 | 4 | 0 | 0 | 0 | Already processed (4) |
| [2026-11-04](./days/2026-11-04.md) | `partial` | 307 | 305 | 2 | 2 | 0 | Already processed (298), No PDF (7), R4 (1) |
| [2026-11-03](./days/2026-11-03.md) | `partial` | 36 | 34 | 2 | 2 | 0 | Already processed (34), R4 (2) |
| [2026-11-02](./days/2026-11-02.md) | `partial` | 27 | 27 | 0 | 0 | 0 | Already processed (27) |
| [2026-11-01](./days/2026-11-01.md) | `partial` | 28 | 27 | 1 | 1 | 0 | Already processed (24), No PDF (3), R4 (1) |
| [2026-10-31](./days/2026-10-31.md) | `partial` | 80 | 79 | 1 | 1 | 0 | Already processed (79), R1 (1) |
| [2026-10-30](./days/2026-10-30.md) | `partial` | 302 | 299 | 3 | 3 | 0 | Already processed (282), No PDF (17), R4 (3) |
| [2026-10-29](./days/2026-10-29.md) | `partial` | 303 | 252 | 31 | 31 | 0 | Already processed (226), No PDF (26), R4 (24) |
| [2026-10-28](./days/2026-10-28.md) | `partial` | 88 | 88 | 0 | 0 | 0 | Already processed (86), No PDF (2) |
| [2026-10-27](./days/2026-10-27.md) | `partial` | 72 | 70 | 2 | 2 | 0 | Already processed (62), No PDF (8), R4 (2) |
| [2026-10-26](./days/2026-10-26.md) | `partial` | 209 | 145 | 55 | 55 | 0 | No PDF (103), Already processed (42), R4 (39) |
| [2026-10-25](./days/2026-10-25.md) | `interrupted` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-10-23](./days/2026-10-23.md) | `partial` | 93 | 74 | 19 | 19 | 0 | No PDF (67), R1 (18), Already processed (7) |
| [2026-10-21](./days/2026-10-21.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-10-20](./days/2026-10-20.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-10-19](./days/2026-10-19.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-10-15](./days/2026-10-15.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-10-14](./days/2026-10-14.md) | `partial` | 92 | 67 | 25 | 25 | 0 | No PDF (60), R4 (25), Already processed (7) |
| [2026-10-13](./days/2026-10-13.md) | `completed` | 92 | 65 | 27 | 26 | 3 | No PDF (59), R1 (18), R4 (8) |
| [2026-09-28](./days/2026-09-28.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-27](./days/2026-09-27.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-26](./days/2026-09-26.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-17](./days/2026-09-17.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-16](./days/2026-09-16.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-15](./days/2026-09-15.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-14](./days/2026-09-14.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-13](./days/2026-09-13.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-12](./days/2026-09-12.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-11](./days/2026-09-11.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-10](./days/2026-09-10.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-09-08](./days/2026-09-08.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-08-25](./days/2026-08-25.md) | `partial` | 91 | 68 | 23 | 23 | 0 | No PDF (62), R1 (23), Already processed (6) |
| [2026-07-12](./days/2026-07-12.md) | `partial` | 92 | 64 | 28 | 28 | 0 | No PDF (58), R4 (28), Already processed (6) |
| [2026-07-09](./days/2026-07-09.md) | `partial` | 90 | 62 | 28 | 28 | 0 | No PDF (56), R4 (22), R1 (6) |
| [2026-07-08](./days/2026-07-08.md) | `partial` | 90 | 67 | 23 | 23 | 0 | No PDF (61), R1 (21), Already processed (6) |
| [2026-07-05](./days/2026-07-05.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-07-04](./days/2026-07-04.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-07-03](./days/2026-07-03.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-07-02](./days/2026-07-02.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-07-01](./days/2026-07-01.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-30](./days/2026-06-30.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-29](./days/2026-06-29.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-27](./days/2026-06-27.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-26](./days/2026-06-26.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-25](./days/2026-06-25.md) | `partial` | 91 | 64 | 27 | 27 | 0 | No PDF (57), R4 (20), R1 (7) |
| [2026-06-24](./days/2026-06-24.md) | `partial` | 91 | 65 | 26 | 26 | 0 | No PDF (58), R4 (16), R1 (10) |
| [2026-06-23](./days/2026-06-23.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-20](./days/2026-06-20.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-19](./days/2026-06-19.md) | `partial` | 90 | 12 | 78 | 78 | 0 | R4 (77), Already processed (7), No PDF (5) |
| [2026-06-18](./days/2026-06-18.md) | `partial` | 89 | 12 | 77 | 77 | 0 | R4 (71), Already processed (7), R1 (6) |
| [2026-06-17](./days/2026-06-17.md) | `partial` | 89 | 10 | 79 | 79 | 0 | R4 (79), Already processed (7), No PDF (3) |
| [2026-06-16](./days/2026-06-16.md) | `partial` | 89 | 9 | 80 | 80 | 0 | R4 (65), R1 (15), Already processed (7) |
| [2026-06-15](./days/2026-06-15.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-06-14](./days/2026-06-14.md) | `partial` | 90 | 11 | 79 | 79 | 0 | R4 (64), R1 (15), Already processed (7) |
| [2026-06-13](./days/2026-06-13.md) | `partial` | 86 | 18 | 68 | 68 | 0 | R1 (40), R4 (28), No PDF (11) |
| [2026-06-12](./days/2026-06-12.md) | `partial` | 86 | 58 | 28 | 28 | 0 | No PDF (51), R4 (26), Already processed (7) |
| [2026-06-10](./days/2026-06-10.md) | `partial` | 85 | 59 | 26 | 26 | 0 | No PDF (52), R4 (20), Already processed (7) |
| [2026-06-07](./days/2026-06-07.md) | `completed` | 68 | 48 | 20 | 19 | 1 | No PDF (42), R1 (17), Already processed (6) |
| [2026-06-06](./days/2026-06-06.md) | `completed` | 6 | 1 | 1 | 0 | 3 | No PDF (1) |
| [2026-06-04](./days/2026-06-04.md) | `partial` | 17 | 15 | 2 | 2 | 0 | No PDF (15), R4 (1), Already processed (1) |
| [2026-06-03](./days/2026-06-03.md) | `partial` | 17 | 15 | 2 | 2 | 0 | No PDF (15), R4 (1), Already processed (1) |
| [2026-06-02](./days/2026-06-02.md) | `partial` | 16 | 14 | 2 | 2 | 0 | No PDF (14), R4 (1), Already processed (1) |
| [2026-06-01](./days/2026-06-01.md) | `partial` | 16 | 14 | 2 | 2 | 0 | No PDF (14), R4 (1), Already processed (1) |
| [2026-05-31](./days/2026-05-31.md) | `partial` | 16 | 14 | 2 | 2 | 0 | No PDF (14), R4 (1), Already processed (1) |
| [2026-05-30](./days/2026-05-30.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-05-29](./days/2026-05-29.md) | `partial` | 16 | 14 | 2 | 2 | 0 | No PDF (14), R4 (1), Already processed (1) |
| [2026-05-28](./days/2026-05-28.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-27](./days/2026-05-27.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-26](./days/2026-05-26.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-25](./days/2026-05-25.md) | `partial` | 15 | 14 | 1 | 1 | 0 | No PDF (14), Already processed (1) |
| [2026-05-24](./days/2026-05-24.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-23](./days/2026-05-23.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-21](./days/2026-05-21.md) | `partial` | 15 | 14 | 1 | 1 | 0 | No PDF (14), Already processed (1) |
| [2026-05-20](./days/2026-05-20.md) | `partial` | 15 | 14 | 1 | 1 | 0 | No PDF (14), Already processed (1) |
| [2026-05-19](./days/2026-05-19.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-18](./days/2026-05-18.md) | `partial` | 15 | 13 | 2 | 2 | 0 | No PDF (13), R4 (1), Already processed (1) |
| [2026-05-17](./days/2026-05-17.md) | `partial` | 15 | 14 | 1 | 1 | 0 | No PDF (14), Already processed (1) |
| [2026-05-16](./days/2026-05-16.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-05-15](./days/2026-05-15.md) | `partial` | 13 | 11 | 2 | 2 | 0 | No PDF (11), R4 (1), Already processed (1) |
| [2026-05-14](./days/2026-05-14.md) | `partial` | 13 | 11 | 2 | 2 | 0 | No PDF (11), R4 (1), Already processed (1) |
| [2026-05-13](./days/2026-05-13.md) | `partial` | 13 | 11 | 2 | 2 | 0 | No PDF (11), R4 (1), Already processed (1) |
| [2026-05-12](./days/2026-05-12.md) | `partial` | 13 | 11 | 2 | 2 | 0 | No PDF (11), R4 (1), Already processed (1) |
| [2026-05-11](./days/2026-05-11.md) | `partial` | 13 | 11 | 2 | 2 | 0 | No PDF (11), R4 (1), Already processed (1) |
| [2026-05-10](./days/2026-05-10.md) | `partial` | 14 | 12 | 2 | 2 | 0 | No PDF (12), Already processed (2) |
| [2026-05-09](./days/2026-05-09.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-08](./days/2026-05-08.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-07](./days/2026-05-07.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-06](./days/2026-05-06.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-05](./days/2026-05-05.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
| [2026-05-04](./days/2026-05-04.md) | `partial` | 14 | 12 | 2 | 2 | 0 | No PDF (12), Already processed (2) |
| [2026-05-03](./days/2026-05-03.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-02](./days/2026-05-02.md) | `partial` | 14 | 11 | 3 | 3 | 0 | No PDF (11), Already processed (2), R4 (1) |
| [2026-05-01](./days/2026-05-01.md) | `partial` | 15 | 12 | 3 | 3 | 0 | No PDF (12), Already processed (2), R4 (1) |
| [2026-04-30](./days/2026-04-30.md) | `partial` | 15 | 12 | 3 | 3 | 0 | No PDF (12), Already processed (2), R4 (1) |
| [2026-04-29](./days/2026-04-29.md) | `completed` | 15 | 12 | 3 | 1 | 5 | No PDF (12), R4 (1) |
| [2026-04-17](./days/2026-04-17.md) | `partial` | 20 | 0 | 5 | 5 | 0 | R1 (5) |
| [2026-04-16](./days/2026-04-16.md) | `failed` | 0 | 0 | 0 | 0 | 0 | — |
