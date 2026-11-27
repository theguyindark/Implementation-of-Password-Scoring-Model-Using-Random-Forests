# Updated Password Strength Scoring

A machine learning and heuristic analysis pipeline for evaluating password strength, detecting predictable patterns, and auditing label reliability in password datasets.

## Overview

Traditional password strength meters often rely solely on rigid composition rules (e.g., requiring uppercase letters, numbers, and symbols) or opaque heuristic engines. This project builds an end-to-end data science workflow to:
1. **Engineer structural, statistical, and structural-pattern features** from raw passwords.
2. **Train and compare multiple machine learning classifiers** (Logistic Regression, Random Forest, and HistGradientBoosting) to predict password strength.
3. **Audit labeling circularity and dataset quality** by benchmarking custom heuristic rules against external ground truths (`zxcvbn` and original dataset labels).

---

## Key Features & Methodology

### 1. Feature Engineering (`v1` & `v2`)
The pipeline extracts 12 domain-specific features capturing character diversity, predictability, and structural entropy:
* **Length & Character Composition:** Total length (`length`), character class counts (`upper_count`, `lower_count`, `digit_count`, `special_count`), and total active character classes (`char_classes`).
* **Entropy & Repetition:** Shannon entropy (`shannon_entropy`) and maximum consecutive character repeats (`max_repeat`).
* **Pattern & Dictionary Detection:**
  * Sequential character/digit runs (`has_sequence`, e.g., `123`, `abc`, `qwerty`).
  * Common password substring matching (`has_common_word`, e.g., `password`, `admin`, `letmein`).
  * **Enhanced `v2` Lexical & Year Detection:** Word-boundary and leetspeak-aware detection (`has_common_word_v2`, catching substitutions like `@dmin` or `p@ssw0rd`) and standalone year detection (`has_year_v2`, capturing `1990–2029` without false positives on longer digit strings).

### 2. Machine Learning Pipeline
Using an 80/20 stratified train-test split (`random_state=42`), the project evaluates three distinct model architectures across 3 strength classes (`0 = Weak`, `1 = Medium`, `2 = Strong`):
* **Logistic Regression** (with `StandardScaler`) — Linear baseline.
* **Random Forest Classifier** (200 trees, balanced class weights) — Non-linear ensemble.
* **HistGradientBoosting Classifier** — Gradient-boosted decision trees.

### 3. Methodology Audit & Ground-Truth Benchmarking
A dedicated audit module investigates label leakage and evaluates model performance against independent benchmarks:
* **Circularity Check:** Evaluates how models trained on deterministic rule-based scores perform when tested against independent, non-circular targets.
* **`zxcvbn` Integration:** Benchmarks extracted features and models against Dropbox's `zxcvbn` library (mapping `0–1` to Weak, `2` to Medium, and `3–4` to Strong).
* **Original Dataset Labels:** Compares heuristic scoring directly against the raw `strength` labels provided in the source Kaggle dataset.


---

## Getting Started

### Prerequisites
Ensure you have Python 3.8+ installed along with the required data science and security libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn zxcvbn
```

### Dataset Setup
1. Download the **Password Strength Classifier Dataset** (`data.csv`) from Kaggle.
2. Place `data.csv` in your working directory (or update `DATA_PATH` in Cell 2 of the notebook to point to your file location).

### Running the Notebook
Open `Password_Strength_Scoring.ipynb` in Jupyter Notebook, JupyterLab, or VS Code and run the cells sequentially:
1. **Data Loading & Cleaning:** Loads up to 100,000 password records, removes null values, and inspects class distributions.
2. **Feature Extraction & EDA:** Computes feature matrices and visualizes distributions across strength tiers.
3. **Model Training & Evaluation:** Trains classifiers, generates classification reports, and plots confusion matrices and feature importances.
4. **Live Prediction Demo:** Tests trained models on custom example passwords with probability breakdowns.
5. **Audit & `v2` Verification:** Runs unit tests on `v2` regex/leetspeak extractors and compares model accuracy across rule-based, original, and `zxcvbn` targets.

---

## Results Summary

* **Rule-Based Target:** Tree-based ensembles (`RandomForest` and `HistGradientBoosting`) achieve near-100% accuracy (~99.9%) because the target labels are deterministically derived from the exact input features.
* **Non-Circular Benchmarks (`zxcvbn` & Original Labels):** Removing target leakage yields realistic generalization performance (~79%–92% accuracy depending on the target definition), highlighting the importance of structural features like `length`, `shannon_entropy`, and `char_classes`.
* **Feature Impact:** Password length and Shannon entropy consistently rank as the top predictors of password resilience across all non-linear models.