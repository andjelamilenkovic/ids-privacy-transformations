# ids-privacy-transformations

Code and experiments for **"Balancing Privacy and Detection Utility in
Flow-Based Intrusion Detection: A Cross-Dataset Study of Progressive
Feature Transformations."**

The repository implements five progressive, privacy-oriented feature
transformations (S0–S4) for flow-based intrusion detection and evaluates them
on CICIDS2017, with cross-dataset validation on CIC-IDS-2018, under two
deployment settings:

* **frozen model** – a pre-trained classifier is applied to transformed test data;
* **retrained model** – a new classifier is trained from scratch on transformed
  training data (five seeds, per-scenario feature scaling).

Further analyses: numerical privacy metrics (entropy, distinct values),
service and OS-inference attacks, reconstruction of suppressed features,
Laplace-noise and DP-condensation baselines, and robustness checks
(train/test duplicates, temporal split, Random Forest, computational cost).

| ID | Transformation |
|---|---|
| S0 | Original feature space (baseline) |
| S1 | Destination-port bucketing |
| S2 | S1 + 10 ms temporal binning |
| S3 | S2 + suppression of OS-fingerprinting features |
| S4 | Strict minimisation (nine aggregate features) |

## Repository structure

```
ids-privacy-transformations/
├── notebooks/
│   ├── ids_complete_experiments.ipynb        # Frozen model: S0–S4, E5 (temporal
│   │                                          # generalisation), E6 (feature-group ablation)
│   └── ids_retraining_privacy_metrics.ipynb  # Retraining, privacy metrics, attacks,
│                                              # baselines, CIC-IDS-2018, robustness, cost
├── models/
│   └── savedmodel/            # Pre-trained (frozen) IDS classifier
├── figures/                   # Figures 1–3 of the paper
├── results/
│   └── paper_source/          # Result files behind the numbers in the paper
├── data/
│   └── README.md              # How to obtain the data
├── requirements.txt
├── SETUP.md                   # Step-by-step setup and troubleshooting
├── LICENSE
└── README.md
```

Retrained models are **not** stored in the repository; the notebooks train
them from the data. Every table and figure produced by a re-run of the
notebooks is written to `results/` (created on first run).

## Requirements

* **Python 3.11.x** (see `SETUP.md`).
* A CPU with AVX/AVX2 support (any standard machine from 2013 onwards).
* **Memory and time.** `ids_complete_experiments.ipynb` needs about 20–30
  minutes. `ids_retraining_privacy_metrics.ipynb` trains several hundred models
  on 2.2 million (CICIDS2017) and 2.5 million (CIC-IDS-2018) flows; plan for
  many hours, **32 GB RAM recommended (16 GB minimum)** and about 15 GB of free
  disk space. Long cells save each finished run and resume automatically.

## Data availability

Preprocessed train/test data are hosted on Zenodo because of their size:

* **CICIDS2017**: https://doi.org/10.5281/zenodo.22339804
* **CIC-IDS-2018**: https://doi.org/10.5281/zenodo.22543338

Place the four `.parquet` files in `data/`. Two robustness analyses
(temporal split and the OS-inference attack) also need the raw CICIDS2017
`TrafficLabelling` CSV files; see `data/README.md` for details and citations.

## Model attribution

The pre-trained (frozen) classifier in `models/savedmodel/` was provided by
Marija S. Milošević, used with permission, and follows the approach of:

> M.S. Milosevic, V.M. Ciric. "Extreme minority class detection in
> imbalanced data for network intrusion." *Computers & Security*
> 2022;123:102940. https://doi.org/10.1016/j.cose.2022.102940

Architecture: feed-forward network with two hidden layers (90 and 50 ReLU
units) and a softmax output over the 15 CICIDS2017 traffic classes. The
retrained models use the same architecture.

## How to run

1. Install Python 3.11 and the packages (`pip install -r requirements.txt`);
   see `SETUP.md` for Windows-specific notes.
2. Download the four `.parquet` files from Zenodo into `data/`.
3. Start Jupyter and open a notebook from `notebooks/`. No path needs to be
   edited: the notebooks find `data/`, `models/` and `results/` automatically.
4. `ids_complete_experiments.ipynb`: **Kernel → Restart & Run All**.
5. `ids_retraining_privacy_metrics.ipynb`: run the cells from the top, one
   section at a time. The first cell lists the sections and the approximate
   run time of each long cell.

## Reproducibility notes

* Seeds `42, 7, 13, 21, 99` are used for all multi-seed experiments; the
  retrained models use a StandardScaler fitted on the transformed training
  data of each scenario.
* CIC-IDS-2018 is evaluated on a class-aware training sample and the full test
  file (see the notebook for the sampling rule).
* Macro F1 is sensitive to classes with very few test flows (for example
  Heartbleed and Infiltration). The paper therefore reports means and standard
  deviations over five seeds, and some analyses also report Macro F1 without
  these classes. Individual runs can differ between machines and TensorFlow
  builds.

## Results

The result files from which the tables and figures of the paper were computed are in
`results/paper_source/` (see the README there). Re-running the notebooks writes new result
files to `results/`; because training is not bit-wise reproducible, the re-run values can
differ from the paper within the reported standard deviations.

## Citation

If you use this code or the data, please cite the paper (citation to be added
upon publication) and the original dataset sources listed in `data/README.md`.

## License

Code is released under the MIT License (see `LICENSE`). Data hosted on
Zenodo is released under CC-BY-4.0.
