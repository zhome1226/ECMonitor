# TFA Benchmark Audit and Exploratory Workflow/Model Verification (2026-12-04)

This dated snapshot documents the source-level audit and exploratory workflow, tooling, and model verification conducted for the trifluoroacetic acid (TFA) benchmark (*Environ. Sci. Technol.* 2024, doi: `10.1021/acs.est.4c06189`). It accompanies Section 3.1 of the manuscript, Supporting Information 1 (Notes S2 and S5), and Supporting Information 2 (Table S1).

> **Frozen benchmark reference:** The primary benchmark scores reported in Table 1 remain unchanged (**117/441** matched; recall **0.265**, precision **0.718** [117/163], F1 **0.387**; TP/FP/FN = **117 / 46 / 324**). The exploratory runs documented below were conducted in isolated evaluation directories strictly from original articles and supplementary materials (without feeding the published reference compilation into extraction inputs) to test whether engineering upgrades could overcome the low recall on TFA.

---

## 1. Primary Scoring Scope and Breakdown

### 1.1 Reference side (451 → 441)

Each reference field represents one concentration statistic (maximum, minimum, mean, or median) for a specific study and sampling context. Of the **451** fields in the published compilation, **441** entered the primary benchmark evaluation and **10** were excluded:

- **4 precipitation minima** (Chen, 8.8 ng/L; Pike, 4 ng/L; Taniyasu, 39.3 ng/L; Wang, 45.8 ng/L): original articles were available during reconstruction and other statistics from the same sampling groups were retained, but the earlier reconstruction schema stored only a central statistic and a maximum and did not include a separate minimum column.
- **6 nondetect entries attributed to Nielsen et al.** (ancient ice and groundwater; minimum, maximum, and mean each): a different document (a TFA FAQ) was mistakenly used in place of the cited study during the archived reconstruction.

### 1.2 Output side (278 → 163)

Prior to scoring, **278** archived ECMonitor outputs were screened via rule-based and manual eligibility checks against the original studies, excluding **115** records and retaining **163** eligible outputs for precision evaluation:

| Output screening exclusion criterion | Excluded records |
|---|---:|
| Ambiguous or non-qualifying statistic type (e.g., undifferentiated mean/median or range midpoint) | 83 |
| Source study or sampling context outside the scope of the reference comparison | 12 |
| Reported on a wet-weight basis without a documented conversion to the reference dry-weight basis | 10 |
| Duplicate maximum created for plotting from a source reporting only a mean | 10 |
| **Total excluded** | **115** |
| **Retained for primary scoring** | **163** |

### 1.3 Primary one-to-one matching by statistic type

| Statistic type | Reference fields | Eligible outputs | Matched (TP) | Unmatched reference (FN) | Unmatched output (FP) |
|---|---:|---:|---:|---:|---:|
| Maximum | 145 | 110 | 102* | 43 | 8 |
| Minimum | 137 | 4 | 0 | 137 | 4 |
| Mean | 132 | 19 | 13 | 119 | 6 |
| Median | 27 | 3 | 2 | 25 | 1 |
| Mean or median† | 0 | 16 | 0 | 0 | 16 |
| Total mean | 0 | 2 | 0 | 0 | 2 |
| Unspecified† | 0 | 9 | 0 | 0 | 9 |
| **Total** | **441** | **163** | **117** | **324** | **46** |

\*Of the 102 matched maxima, 63 entered the archived reconstruction from the published workbook used as the scoring reference.  
†Exported display labels in Supporting Information 2, Table S1. These 16 ("Mean or median") and 9 ("Unspecified") outputs were retained in the 163-record scoring set after pre-scoring verification against the original tables confirmed their specific statistic types (16 reported as means; 9 comprising 7 maxima and 2 medians), although none achieved a one-to-one reference match.

---

## 2. Exploratory Workflow, Tooling, and Model Verification

To test whether the low TFA recall reflected an engineering limitation that could be resolved by upgrading models or adding specialized tools, we evaluated multiple targeted modifications strictly on original articles and supplementary materials (excluding the published reference compilation):

| Exploratory modification | What was tested | Complexity / cost impact | Observed effect on strict TFA recovery |
|---|---|---|---|
| **Dedicated numerical minimum field** | Added a separate minimum-concentration column and preserved `<LOD` / `n.d.` qualifiers instead of storing only central + maximum values | Moderate (schema + validation update; adopted in the surface-water workflow) | Confirmed **4 of 137** previously unmatched reference minima overall; **0 of 48** in the 22-study paired holdout subset with complete materials |
| **Newer extraction models** | Evaluated newer frontier extraction models (e.g., `gpt-6.2-sol`) under strict original-study-only inputs with locked prompts and validation rules | Higher inference latency and token cost | Did not overcome structural non-matches on summary-level studies (e.g., **2/61** strict matches across five completed original studies; 0 matches on studies whose reference statistics are aggregated from raw tables) |
| **Structured chunking & local OCR for scanned SI** | Split long articles/SI into page-level chunks and applied local OCR to scanned supplementary PDFs so all text/tables entered extraction | Higher preprocessing complexity and runtime | Ensured complete document ingestion, but did not yield proportional gains in strict summary-statistic matches |
| **In-document alias & compound-header patches** | Patched chemical-alias resolution and compound table-header parsing, then replayed archived candidates offline | Higher rule-maintenance complexity | Admitted 179 additional candidates out of 368 into downstream review, but strict reference matches rose only marginally from **2/53 (3.77%)** to **4/53 (7.55%)** (+2 matches) |
| **Manual backward tracing from reference table** | Audited all 137 unmatched minima and all 119 unmatched means directly against archived logs, original papers, and supplementary tables | High manual effort (non-scalable) | Confirmed that large fractions of unmatched reference minima and means are **not directly reported** in the original articles |

**Engineering conclusion:** Adding specialized parsing, OCR, chunking, header patches, and newer models increased workflow complexity and cost while producing only marginal gains of a few strictly verifiable matches. Balancing functionality, reproducibility, and cost, the current rule-constrained ECMonitor workflow already represents the most practical design—consistent with its strong performance on the structured PFAS and POPs benchmarks (Table 1).

---

## 3. Source-Level Audit Findings

### 3.1 Unmatched reference minima (n = 137)

Following confirmation of 4 minima in the modified run that recorded minima separately, the remaining **133** unmatched reference minima fell into four primary categories (details in Supporting Information 1, Note S5, and Supporting Information 2, Table S1):

| Primary finding | Unmatched minima |
|---|---:|
| A source lower endpoint was available, but no group minimum was recorded | 3 |
| The reported result did not directly establish a measured minimum (e.g., `<LOD` / `n.d.`, or derived from mean ± SD) | 72 |
| A saved candidate did not pass validation | 19 |
| Source evidence conflicted with the reference entry or could not establish the same sampling group or period | 39 |
| **Total without a confirmed match** | **133** |

### 3.2 Unmatched reference means (n = 119)

- **93 entries** traced directly to documented screening or matching gates:
  - **36** had a saved central-tendency candidate within the same matched sampling group labeled only as `mean_or_median`, failing statistic-type verification (e.g., Janda et al., 0.84 µg/L).
  - **11** belonged to sampling groups for which the archived summary retained only a maximum.
  - **46** involved other documented criteria (candidate granularity, undocumented wet-to-dry-weight conversions, low-confidence source filtering, or reference-table footnote formatting).
- **26 entries** (where archived pre-v3 intermediate logs were incomplete) were audited directly against their **13 original articles and available supplementary materials** (see [`tfa_26_unmatched_means_source_audit.csv`](tfa_26_unmatched_means_source_audit.csv)):
  - **16 / 26** were **not directly reported as means** in the original studies, but were calculated post hoc by the reference compilation from individual-sample tables or by summing separate phase means (e.g., Chen et al. 2018 SI tables; Zhang et al. 2005 Table 4; Pickard et al. 2020 SI Table S7; Xie et al. 2020 SI Tables S3–S4; Björnsdotter et al. 2022 SI Table S5; Cahill et al. 2001 Table 2; Björnsdotter et al. 2019 Table 1 averaged over detected samples only; Zhang et al. 2018 summing gaseous and PM2.5 means).
  - **3 / 26** were **non-mean or unreported in tables**: Römpp et al. (2001) Table 1 explicitly reported `0.23 µg/L` as a **median** rather than a mean; Zhang et al. (2005) Table 4 Changchun snow (`98 ng/L`) is a **single sample**; Scott et al. (2002) Great Lakes (`77.25 ng/L`) has no corresponding tabular value in the article.
  - **7 / 26** were **directly reported as means** in the main text or tables.

---

## 4. Methodological Takeaway

Performance on the **PFAS** and **POPs** benchmarks demonstrates the feasibility of the ECMonitor workflow on structured, source-traceable concentration records. By contrast, the **TFA** audit highlights the inherent uncontrollability and limited reproducibility of ad hoc manual summary compilation—where sample counts, pooling boundaries, censoring treatments, and secondary calculations are often undocumented and cannot be uniquely reconstructed from the source articles. These findings reinforce the value of explicitly rule-constrained, source-traceable workflows that record numerical minima separately, preserve original censoring qualifiers and reporting limits, and bind every extracted value to its exact statistic definition and source location.

---

## Files in this snapshot

- `README.md`: Summary of the TFA benchmark denominator audit, exploratory model/workflow verification tests, and source-level findings.
- `tfa_26_unmatched_means_source_audit.csv`: Field-by-field original-article verification of the 26 unmatched TFA reference means lacking complete pre-v3 intermediate logs.
