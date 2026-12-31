# Headline–Summary Cosine Alignment for IndoBERT Clickbait Detection in Indonesian News

Official reproducibility repository for our IJIES R3 manuscript.

## Authors
- **Bambang Siswoyo*** (Master of Information Systems, Universitas Komputer Indonesia — `bambang.siswoyo@email.unikom.ac.id`)
- **M. Fatur Maulidan** (Department of Informatics, Universitas Komputer Indonesia)
- **Fadhlan Ridwana M** (Department of Informatics, National Institute of Technology)
- **Farhan Abdan M** (Department of Public Business Administration, Universitas Padjadjaran)

---

## Key Empirical Findings (5 Random Seeds, NVIDIA A100-SXM4-80GB, `N_test = 2,945`)

| Model (5-Seed Mean ± SD) | Accuracy (%) | Macro-F1 | F1 (CB) | ROC-AUC | Brier | 10-bin ECE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| IndoBERT Headline-Only | 82.74 ± 0.58 | 0.8211 ± 0.0054 | 0.7875 ± 0.0049 | 0.8972 ± 0.0025 | 0.1349 ± 0.0078 | 0.0889 ± 0.0235 |
| **Headline-Only + TempScale** | **82.75 ± 0.43** | **0.8214 ± 0.0041** | **0.7882 ± 0.0041** | **0.8972 ± 0.0025** | **0.1252 ± 0.0028** | **0.0312 ± 0.0092** |
| Permuted-Cosine Control | 82.81 ± 0.39 | 0.8216 ± 0.0042 | 0.7876 ± 0.0065 | 0.8972 ± 0.0037 | 0.1296 ± 0.0063 | 0.0613 ± 0.0219 |
| IndoBERT + Lead Cosine | 82.74 ± 0.67 | 0.8212 ± 0.0064 | 0.7880 ± 0.0073 | 0.8972 ± 0.0037 | 0.1296 ± 0.0063 | 0.0613 ± 0.0218 |
| Proposed (IndoBERT + T5 Cos) | 82.84 ± 0.30 | 0.8219 ± 0.0035 | 0.7880 ± 0.0061 | 0.8972 ± 0.0038 | 0.1296 ± 0.0063 | 0.0610 ± 0.0219 |

- **No accuracy gain across seeds:** Paired $t$-test Proposed vs. Headline-Only: $p = 0.786$.
- **Causal control disproves alignment-driven calibration:** Proposed (`ECE = 0.0610 ± 0.0219`) is virtually indistinguishable from a randomly permuted-score control (`0.0613 ± 0.0219`, $p = 0.113$) and Lead-Cosine (`0.0613 ± 0.0218`).
- **Post-hoc Temperature Scaling wins:** Plain Headline-Only IndoBERT + Temperature Scaling (mean $T = 1.76$) cuts 5-seed ECE to **`0.0312 ± 0.0092`** and Brier to **`0.1252 ± 0.0028`** with zero T5 latency.
- **12-Fold LOPO generalization:** Accuracy drops ~6 pp and ECE rises to ~0.19 across all models (`Headline-Only 76.33 ± 9.69%`, `TempScale 76.50 ± 9.74%`, `Proposed 76.61 ± 11.03%`).

---

## Included Reproducibility Artifacts (`IJIES_R3_GitHub_Reproducibility_Pack.zip`)
- `Revisi_IJIES_Clickbait_R3_Complete.ipynb` — Full execution notebook
- `cohort_attrition.csv` & `clickid_eligible_with_cosine.csv` — Deterministic join (`15,000 -> 14,722`) & split assignments (`10,304 / 1,473 / 2,945`)
- `test_predictions_all_models.csv` — Locked per-item test predictions (`N = 2,945`)
- `table4_full_benchmark_seed42.csv`, `mcnemar_and_bootstrap_ci.json`, `calibration_summary.csv`, `calibration_and_cost_thresholds.csv`
- `multiseed_per_run.csv`, `multiseed_summary_mean_std.csv`, `multiseed_calibration_bootstrap_ci.json`
- `t5_error_analysis_summary.json`, `error_analysis_by_cosine_quartile.csv`, `table7_real_examples.csv`
- `test_stratified_by_publisher.csv`, `generalization_lopo_grouped_chrono.csv`, `lopo_summary_mean_std.csv`
- `table10_clustering_multiseed.csv`, `topic_cluster_utility_test.csv`, `experiment_config.json`
- `Blinded_Human_Eval_120_WithBodies.xlsx` — Stratified 120-article blinded evaluation workbook with full bodies
- `fig2_confusion_matrices.png`, `fig3_reliability_calibration.png`, `fig4_tsne_clusters.png` (300 DPI)
