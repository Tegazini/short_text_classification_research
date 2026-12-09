# Comparative evaluation of density-based, hierarchical, and graph-based clustering for short mortality narratives

Notebooks, derived data and analysis outputs for the paper

> Jarikre, O.S., Fagbuagun, A.O., Obamiyi, S.E., Wahab, B.M., Azeez, M.I., Jarikre, T.A. *Comparative evaluation of density-based, hierarchical, and graph-based clustering for semantic grouping of short mortality narratives.*

The study compares HDBSCAN, Ward-linkage agglomerative clustering and Louvain community detection on 2,075 unique cause-of-death narratives from a Nigerian lethal-violence dataset. It evaluates them on intrinsic quality (cohesion, representative similarity, silhouette, coverage), statistical checks, and alignment with a provisional, blind-coded taxonomy (BNMC). A matched-granularity comparison, size-matched random baselines and sensitivity checks are included.


## 1. What is in this repository

```
README.md
LICENSE
CITATION.cff
requirements.txt
Notebooks/
  01_preprocessing.ipynb         de-duplication of the raw records
  02_generate_embeddings.ipynb   all-MiniLM-L6-v2 embeddings (needs internet once)
  03_tune_and_cluster_v2.ipynb   tuning and final clustering of the three algorithms
  04_intrinsic_evaluation.ipynb  cohesion, representative similarity, silhouette, coverage
  05_statistical_check.ipynb     Spearman, Kruskal-Wallis, Mann-Whitney U, HC3 regression
  06_bnmc_alignment.ipynb        purity, entropy and diversity against BNMC
  07_revision_analyses.ipynb     incident-weighted coverage, BNMC sensitivity, matched
                                 granularity, Louvain seeds, extended HDBSCAN grid, run times
  08_supplementary_tables.ipynb  numbers quoted in the text that scripts 01-07 do not print
  build_coding_workbook.ipynb    builds the blind-coding workbook
  make_figure1.ipynb             workflow figure
archive/
  03_tune_and_cluster.ipynb      first tuning script (initial HDBSCAN sweep, 79.8% noise)
data/                            see section 2
results/                      tuning logs, summary tables and per-cluster files
```

## 2. Data

**Source.** The records come from the Kaggle dataset *Incidents, accidents and violence in Nigeria* (Ogwumike, n.d.; https://www.kaggle.com/datasets/jogwums/incidents-accidents-and-violence-in-nigeria), whose documentation names Nigeria Watch (nigeriawatch.org) as its source. This is a third-party redistribution: the extraction date and filtering are not documented, and completeness could not be verified. The file has exactly 7,500 records (2022: 1,657; 2023: 2,614; 2024: 2,612; 2025: 617).

**Preprocessing.** 7,500 records, then 7,485 after dropping 15 duplicate identifiers, then 2,075 unique `cause_of_death` narratives (exact-match de-duplication). Narratives are 1-6 words long (mean 3.0). Because de-duplication discards frequency, all coverage figures refer to unique narratives unless stated; incident-weighted coverage is computed in script 07.

## 3. Environment

Developed in **Jupyter Notebook** using Python. Install dependencies with `pip install -r requirements.txt`. The main packages are `pandas`, `numpy`, `scipy`, `scikit-learn`, `sentence-transformers`, `hdbscan`, `networkx`, `python-louvain`, `statsmodels`, `openpyxl`, and `matplotlib`.


`02_generate_embeddings.ipynb` downloads `all-MiniLM-L6-v2` from Hugging Face, so it needs internet access once. All other steps run offline. On the authors' machine every clustering configuration runs in seconds (single runs: HDBSCAN 5.2 s, agglomerative 1.3 s, graph construction plus Louvain 1.5 s). Seeds are fixed at 42; Louvain partitions still vary across seeds (see section 6).

## 4. How to reproduce

Run the scripts in order from the repository root, with the data files in the working directory.

| Step | Script | Reads | Writes |
|---|---|---|---|
| 1 | `01_preprocessing.ipynb` | `incidents.csv` | `cleaned_narratives.csv`, `preprocessing_report.txt` |
| 2 | `02_generate_embeddings.ipynb` | `cleaned_narratives.csv` | `narrative_embeddings.npy` |
| 3 | `03_tune_and_cluster_v2.ipynb` | the two files above | `cluster_assignments.csv`, `tuning_report_v2.txt` |
| 4 | `04_intrinsic_evaluation.ipynb` | embeddings, assignments | `intrinsic_comparison_summary.csv`, `per_cluster_*.csv` |
| 5 | `05_statistical_check.ipynb` | `per_cluster_*.csv` | `statistical_check_report.txt`, `statistical_check_summary.csv` |
| 6 | manual coding with `build_coding_workbook.ipynb` | `cleaned_narratives.csv` | coded workbook (see section 5) |
| 7 | `06_bnmc_alignment.ipynb` | assignments, coded workbook | `bnmc_alignment_summary.csv`, `bnmc_per_cluster_*.csv` |
| 8 | `07_revision_analyses.ipynb` | assignments, embeddings, workbook, `incidents.csv` | `A_*.csv` to `G_*.csv`, `revision_analyses_report.txt` |
| 9 | `08_supplementary_tables.ipynb` | assignments, workbook, `incidents.csv`, tuning log | `S1_*.csv` to `S8_*.csv`, `supplementary_tables_report.txt` |

`QUICK=1 Notebook/07_revision_analyses.ipynb` runs a fast smoke test.

## 5. BNMC coding

The Baseline Narrative Mortality Classification has 12 categories (terrorism and insurgency through other or undetermined). It is a provisional, researcher-derived scheme, not expert-validated, and it was derived without reference to any clustering output. All 2,075 narratives were coded by a single researcher in a randomised-order workbook that showed no cluster information. The coder chose a code, rated confidence (High 973, Medium 627, Low 475) and could add a comment. BNMC-12 (other or undetermined) covers 640 narratives (30.8%). There is no second coder, so no inter-coder agreement is available. BNMC is used only as a diagnostic reference.

## 6. Where each paper result comes from

| Paper item | Produced by |
|---|---|
| Section 3.1 records per year; Table 1 counts | `08` (S1, S2) |
| Section 3.3 tuning (HDBSCAN grid, agglomerative sweep, Louvain k sweep) | `03_tune_and_cluster_v2.py`, `tuning_report_v2.txt` |
| Section 3.3 elbow sensitivity to the sweep range | `08` (S3) |
| Tables 2-3 | `03`, `04` |
| Tables 4-5 | `05` |
| Table 6, Section 4.5 entropy example | `06`, `08` (S4) |
| Table 7 (dominance check) | direct comparison of coverage, macro cohesion, macro purity and silhouette from `04` and `06`, using the rule in Section 4.6 |
| Section 4.4 purity of named graph communities | `08` (S7) |
| Table 8 (size-matched random baselines) | `08` (S5) |
| Table 9 (high-purity profile) | `08` (S6) |
| Section 4.1 incident-weighted coverage; Tables 10-12; BNMC sensitivity; Louvain seeds; run times | `07` |
| Figure 1 | `make_figure1.py` (edit the output paths at the bottom of the script before running) |

## 7. Headline numbers to check your run against

| | HDBSCAN | Agglomerative | Graph Community |
|---|---|---|---|
| Clusters | 246 | 100 | 30 |
| Coverage of unique narratives | 55.0% | 100% | 100% |
| Macro cohesion | 0.801 | 0.563 | 0.439 |
| Silhouette (clustered points) | 0.415 | 0.156 | 0.096 |
| Macro purity (BNMC) | 0.909 | 0.744 | 0.660 |

Selected parameters: HDBSCAN `min_cluster_size=3, min_samples=1, epsilon=0`; agglomerative `n_clusters=100` (elbow point); Louvain on a 5-nearest-neighbour cosine graph. Small differences can arise from library versions. Louvain partitions vary across seeds (adjusted Rand index against the seed-42 partition: 0.70 +/- 0.04), although its summary metrics are stable.

## 8. Known limitations

- A single corpus obtained through a third-party redistribution of unknown completeness; one embedding model; no dimensionality reduction.
- The algorithms are compared at one selected configuration each, which differ in granularity. The matched-granularity analysis in `07` shows the agglomerative-over-graph dominance does not survive matching. Tuning effort and criteria differed across algorithms.
- The selected HDBSCAN configuration sits at the edge of the original grid; the extended grid in `07` shows lower noise at `min_cluster_size=2`.
- BNMC is provisional and single-coded.

