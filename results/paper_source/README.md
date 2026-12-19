# Result files behind the paper

Per-run result files from which the tables and figures of the paper were computed.
The notebooks in ../../notebooks write files of the same kind to ../ when they are re-run.

| File | Content |
|---|---|
| retrained_2017_S0-S3.csv, retrained_2017_S4.csv | Retrained models, CICIDS2017, 5 seeds (S0-S3 and S4) |
| S0_vs_S3_tests.csv | Welch and TOST tests S0 vs S3, computed from the files in this folder |
| phase3_temporal_*.csv | Temporal split, CICIDS2017 |
| phase3_train_test_duplicates_2017.csv | Test flows with an identical twin in the training set |
| phase4_rf_*.csv | Random Forest compared with the DNN |
| phase4_reconstruction_*.csv | Reconstruction of suppressed features |
| phase4_os_inference_*.csv | OS-inference attack |
| phase4_entropy_2017.csv | Entropy per scenario |
| phase4_recall_fpr_*.csv | Per-class recall and false-positive rate |
| phase4_throughput_*.csv | Computational cost (timings depend on the machine) |
| phase5_common_cutoff_results_2017.csv | Temporal split with a common cutoff |
| phase4_2018_classaware_*.csv | CIC-IDS-2018, class-aware training sample |
| phase4_entropy_2018.csv, phase4_service_attack_2018.csv | CIC-IDS-2018 entropy and service-inference attack |
| phase5_baselines_2018_*.csv | Laplace and DP-condensation baselines, CIC-IDS-2018 |
| phase2_baseline_*.csv | Baselines (Laplace noise and DP condensation), CICIDS2017 |
| phase3_stats*.csv, phase3_perclass_all_2017.csv, phase3_temporal_summary_*.csv | Statistics, per-class results and temporal summaries, CICIDS2017 |
| phase4_corr_packetlength_suppressed_2017.csv | Correlation of suppressed features with the packet-length group |
| phase4_entropy_2018.csv, phase4_service_attack_2018.csv | CIC-IDS-2018 entropy and service-inference attack |
| phase5_baselines_2018_*.csv | Laplace and DP-condensation baselines, CIC-IDS-2018 |
| phase2_baseline_*.csv | Baselines (Laplace noise and DP condensation), CICIDS2017 |
| phase3_stats*.csv, phase3_perclass_all_2017.csv, phase3_temporal_summary_*.csv | Statistics, per-class results and temporal summaries, CICIDS2017 |
| phase4_corr_packetlength_suppressed_2017.csv | Correlation of suppressed features with the packet-length group |

Training is not bit-wise reproducible across runs, machines and TensorFlow builds.
Re-running the notebooks therefore gives values that can differ from these files within the
reported standard deviations (for example, the retrained Macro F1 of S3 on CICIDS2017 was
0.690 and 0.711 in two runs with the same seeds).
