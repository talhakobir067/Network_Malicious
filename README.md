# 5G Network Intrusion Detection with Deep Learning

Binary classification of **benign** vs **malicious** 5G network flows using Multilayer Perceptrons (MLP) on the 5G-NIDD dataset. This is a Deep Learning course team project.

## Highlights

- Full dataset used: 1,215,890 flows, no sampling
- Leakage-aware preprocessing: split first, then fit imputer and scaler on training data only
- Four MLP experiments and a seven-configuration ablation study
- Best model: **94.63% test accuracy, 0.9573 F1, 0.9930 ROC-AUC**

## Dataset

[5G-NIDD](https://ieee-dataport.org/node/10203) (`Combined.csv`), captured on the 5G Test Network at the University of Oulu. License: CC BY 4.0.

| Property | Value |
|---|---|
| Flows | 1,215,890 |
| Columns / features used | 52 / 31 numeric |
| Benign / Malicious | 477,737 / 738,153 |
| Split (stratified, seed 7) | 70% train / 15% validation / 15% test |

The CSV is about 275 MB and is **not included** in this repository. Download it from IEEE DataPort (access conditions apply).

## Method

1. Remove `Label`, `Attack Type`, `Attack Tool`, row index and `Seq` from the inputs
2. Keep numeric features; drop columns with more than 50% missing values or a constant value
3. Median imputation and `StandardScaler`
4. Train with Adam (lr = 0.001), binary cross-entropy, batch size 2048, up to 10 epochs

The best model (Experiment 4):

```
Input (31) -> Dense(31, ReLU) -> Dense(30, ReLU) -> Dense(1, Sigmoid)
```

## Results (test set)

| Experiment | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| 1. Baseline (unscaled) | 0.6278 | 0.6204 | 0.9970 | 0.7649 | 0.5274 |
| 2. Standardized | 0.9151 | 0.9286 | 0.9319 | 0.9302 | 0.9856 |
| 3. Smaller network | 0.9141 | 0.9226 | 0.9371 | 0.9298 | 0.9848 |
| 4. Larger network | **0.9463** | 0.9256 | 0.9911 | **0.9573** | **0.9930** |

### Ablation study

| Configuration | Test accuracy |
|---|---|
| Full model (BatchNorm, Dropout, L2, EarlyStopping, scaling) | 91.49% |
| Without EarlyStopping | 91.50% |
| Without weight regularization | 91.46% |
| Without Dropout | 91.43% |
| Without BatchNorm | 91.36% |
| Without data scaling | 76.19% |
| Baseline (no advanced techniques) | 45.28% |

Feature scaling matters most. The other techniques changed accuracy by less than 0.15 percentage points, and the regularized "full model" did not beat the larger plain network.

## How to Run

Tested on Kaggle (GPU) with Python 3.13 and TensorFlow 2.21.0.

```bash
pip install tensorflow==2.21.0 numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook ml-project.ipynb
```

Before running, set `CSV_PATH` in the data-loading cell to your copy of `Combined.csv`, then run all cells in order. The notebook saves:

- `four_experiments_metrics.csv`
- `ablation_results.csv`
- `before_after_comparison.csv`

Results may differ slightly between runs because of GPU non-determinism.

## Limitations

- 12.3% of benign test flows are flagged as malicious (Experiment 4)
- Single random flow-level split and seed, so results may be optimistic
- Data from one testbed; categorical features are not used
- No per-attack-type analysis or comparison with classical ML models

This is an academic prototype, not a production intrusion detection system.

## Team

| Member | Role |
|---|---|
| Md. Talha Bin Kobir (Team Lead) | Data and preprocessing |
| Md. Akibul Hasan | Model development and experiments |
| Plabon Kundu | Evaluation, visualization and documentation |

## Citation

S. Samarakoon et al., "5G-NIDD: A Comprehensive Network Intrusion Detection Dataset Generated over 5G Wireless Network," [arXiv:2212.01298](https://arxiv.org/abs/2212.01298), 2022.
