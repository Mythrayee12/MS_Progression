# MS_Progression

A research project applying **semi-supervised representation learning** to disentangle inflammatory and neurodegenerative signals in Multiple Sclerosis (MS) disease progression using Variational Autoencoders (VAE) and synthetic patient data.

## Project Overview

Multiple Sclerosis progression involves two overlapping biological processes:

- **Inflammatory activity:** Driven by relapse events.
- **Neurodegeneration:** Gradual, cumulative damage to the central nervous system (CNS).

This project investigates whether semi-supervised autoencoders can learn to disentangle these signals from limited labeled clinical data and how their performance compares with traditional supervised approaches when labels are scarce.

## Key Objectives

1. Generate synthetic MS patient data with ground-truth latent inflammatory (`z_inflam`) and neurodegenerative (`z_neurodeg`) factors.
2. Train supervised baseline models using Logistic Regression and Random Forest.
3. Train an unsupervised autoencoder for representation learning.
4. Train a semi-supervised autoencoder combining reconstruction and classification losses.
5. Compare model performance under different label availability settings (5%, 10%, 20%, 50%).
6. Assess biological plausibility through Pearson correlations with known latent factors.

## Features Used

| Category | Features |
|---|---|
| Clinical | EDSS baseline/slope, walking speed, dexterity score, cognitive score |
| MRI | T2 lesion volume, new lesion count, brain volume |

## Methodology

### 1. Synthetic Data Generation

Generate a synthetic dataset of 2,000 patients containing clinical and MRI-related features, along with underlying inflammatory and neurodegenerative latent factors.

The default labeled fraction is 20%.

### 2. Supervised Baselines

- Logistic Regression
- Random Forest

Both models are trained using labeled data.

### 3. Unsupervised Autoencoder

An autoencoder learns representations by minimizing reconstruction error using all available data.

- Reconstruction objective: Mean Squared Error (MSE).

### 4. Semi-Supervised Autoencoder

Combines reconstruction and classification objectives:

\[
L_{total}=L_{recon}(X,\hat X)+\lambda L_{classif}(y,\hat y)
\]

Where:

- `L_recon`: MSE reconstruction loss computed on all data.
- `L_classif`: Binary Cross-Entropy (BCE) computed only on labeled data.
- `λ`: Balances reconstruction and classification objectives.

### 5. Model Evaluation

Models are compared using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Paired t-tests

### 6. Label Sparsity Analysis

Evaluate performance using different labeled fractions:

| Labeled Fraction | Experiment |
|---|---|
| 5% | Limited labeled data |
| 10% | Limited labeled data |
| 20% | Default setting |
| 50% | Higher label availability |

### 7. Biological Plausibility

Evaluate learned representations through Pearson correlations with the ground-truth latent factors `z_inflam` and `z_neurodeg`.

## Reported Results

The original experiments report:

- Competitive ROC-AUC compared with fully supervised baselines.
- Greater robustness to label scarcity compared with Logistic Regression.
- Meaningful latent-space structure correlated with the true inflammatory and neurodegenerative factors.

These results are based on synthetic patient data.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Implementation |
| PyTorch | Autoencoder model training |
| Scikit-learn | Baseline models and evaluation |
| NumPy | Numerical computation |
| Pandas | Data processing |
| SciPy | Statistical analysis |
| Matplotlib | Visualization |
| Seaborn | Visualization |
| Jupyter Notebook | Experiment execution |

## Installation and Setup

### Prerequisites

- Python 3.8+
- pip or conda

### 1. Clone the repository

```bash
git clone https://github.com/Mythrayee12/MS_Progression.git
cd MS_Progression
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Linux/macOS**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook MS_Progression_VAE.ipynb
```

Run the notebook cells sequentially.

## Project Structure

```text
MS_Progression/
│
├── MS_Progression_VAE.ipynb
├── ms_synthetic_dataset.csv
├── requirements.txt
├── README.md
└── LICENSE
```

The synthetic dataset is automatically saved when the relevant notebook cells are executed.

## Authors

- **Mythrayee12** — [GitHub Profile](https://github.com/Mythrayee12)
- **V-Preetha** — [GitHub Profile](https://github.com/V-Preetha)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
