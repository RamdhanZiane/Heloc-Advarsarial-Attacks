# Adversarial Attacks on Tree-based Models for HELOC Dataset

This repository contains a comprehensive exploration of adversarial attacks on tree-based models, specifically Random Forest and XGBoost classifiers, trained on the Home Equity Line of Credit (HELOC) dataset. The project implements and evaluates various black-box and white-box attack strategies to assess the robustness of these models.

## Overview

The primary goal of this project is to understand the vulnerability of tree-based ensemble models to adversarial examples. It investigates how different attack methodologies can be used to generate malicious inputs that cause the models to make incorrect predictions. The analysis is performed using the HELOC dataset, a real-world financial dataset used for credit risk assessment.

The project is structured around two main Jupyter notebooks:
- `Main_notebook.ipynb`: Covers data preprocessing, model training (Random Forest and XGBoost), and the implementation of several black-box and white-box attacks.
- `ExtraApproaches.ipynb`: Explores more advanced white-box attack techniques, including the Kantchelian and CUBE attacks, which require specialized setups.

## Dataset

The project uses the **HELOC dataset** (`heloc_dataset.csv`), which contains anonymized data about homeowners' credit lines. The task is to predict whether a homeowner will default on their loan (`RiskPerformance`). The dataset is preprocessed to handle missing values and categorical features before being used for training the models.

## Models

Two types of tree-based models are trained and evaluated:

1.  **Random Forest Classifier:** A robust ensemble model trained with hyperparameter tuning to achieve high performance.
2.  **XGBoost Classifier:** A gradient boosting model known for its performance and efficiency, also tuned for the HELOC dataset.

Both models achieve a ROC AUC score of approximately 81% on the test set.

## Implemented Adversarial Attacks

The repository explores a variety of adversarial attacks, categorized as follows:

### Black-Box Attacks

These attacks are performed without knowledge of the target model's internal structure. A substitute model (Logistic Regression) is trained to approximate the target model's decision boundaries, and then used to generate adversarial examples. The implemented attacks include:

-   **Fast Gradient Sign Method (FGSM)**
-   **Projected Gradient Descent (PGD)**
-   **ZOO Attack (Zeroth-Order Optimization)**
-   **Saliency Map Method (JSMA)**

### White-Box Attacks

These attacks assume full knowledge of the target model's architecture and parameters.

-   **Decision Tree Attack:** An iterative attack that generates adversarial samples by exploiting the structure of decision trees.
-   **Kantchelian Attack:** A white-box attack targeting tree ensembles at the leaf-node level.
-   **CUBE Attack:** Another advanced white-box attack method for tree ensembles.

## Getting Started

### Prerequisites

-   Python 3.x
-   A virtual environment manager (e.g., `venv`, `conda`)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows, use `.venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

The project's experiments and analyses are conducted in Jupyter notebooks.

### Main Analysis

For the primary analysis, including data preprocessing, model training, and the main attack implementations, open and run the `Main_notebook.ipynb`:

```bash
jupyter notebook Main_notebook.ipynb
```

This notebook provides a step-by-step guide through the entire process, from data loading to evaluating the success of the attacks.

### Extra Approaches

For the more advanced white-box attacks (Kantchelian and CUBE attacks), use the `ExtraApproaches.ipynb`:

```bash
jupyter notebook ExtraApproaches.ipynb
```

This notebook includes the necessary steps to format the data into the required SVMLight format and execute these specialized attacks. Note that these attacks can be computationally intensive.

## Key Findings

-   **Model Robustness:** Both Random Forest and XGBoost models show a degree of robustness, but they are still vulnerable to adversarial attacks.
-   **Attack Effectiveness:** The iterative Decision Tree Attack proved to be the most effective method for generating adversarial samples on a fixed set of data points, although it may not generalize well.
-   **Black-Box vs. White-Box:** White-box attacks are generally more effective due to their access to the model's internal structure, but black-box attacks still pose a significant threat.
-   **Trade-offs:** There is a trade-off between the success rate of an attack and the perturbation distance (i.e., how much the input data is modified). More successful attacks often require larger, more noticeable changes to the input.

## File Structure

```
.
├─── .env
├─── ExtraApproaches.ipynb      # Notebook for advanced white-box attacks
├─── heloc_dataset.csv          # Main dataset
├─── heloc_test.csv             # Test set split
├─── heloc_train.csv            # Training set split
├─── Main_notebook.ipynb        # Main notebook with core analysis and attacks
├─── requirements.txt           # Python dependencies
├─── RF_attack/                 # Directory for specialized attack code and data
│    ├─── baselines/            # Baseline attack implementations
│    ├─── configs/              # Configuration files for attacks
│    ├─── data/                 # Data in SVMLight format
│    ├─── models/               # Trained models for attacks
│    └─── random_forest/        # Random Forest training scripts
└─── .venv/                     # Virtual environment directory
```
