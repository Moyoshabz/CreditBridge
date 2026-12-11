# CreditBridge: An Explainable and Auditable Framework for Fair Personal Loan Credit Risk Scoring

CreditBridge is an academic data science project that develops and evaluates a framework for personal loan credit-risk scoring. It uses machine learning to rank applicants by default risk, examine influential predictors, and assess whether model outcomes differ across applicant groups.

The project uses two complementary lending datasets, LendingClub and Home Credit. They are analyzed separately and never pooled because they represent different populations, data structures, and outcome definitions.

**Project Status:** CRISP-DM Phases 1–5 completed. Phase 6 completed as a proposed deployment and monitoring plan. No model has been deployed for actual lending decisions.

## Datasets

| | LendingClub | Home Credit |
|---|---|---|
| File | `LC_loans_granting_model_dataset.csv` | `application_train.csv` |
| Source | Zenodo record 11295916 (v0.1, 25 May 2024), derived from the Kaggle LendingClub release | Kaggle: datuman/home-credit-default-risk-train-data-tabular (user-hosted copy of the Home Credit Default Risk competition data) |
| Access date | 2026-09-19 | 2026-09-19 |
| Records x columns (raw) | 1,347,681 x 15 | 307,511 x 122 |
| Target | `Default` (1 = charged off): 19.98% | `TARGET` (1 = payment difficulty): 8.07% |
| Licence | Creative Commons Attribution 4.0 International (CC BY 4.0), as specified in the Zenodo record. | No separate licence was identified for the Kaggle-hosted copy. Users should review the dataset page and applicable original competition terms before reuse or redistribution. |

Raw datasets are not included in this repository because of their size and because redistribution permissions have not been confirmed. They must be obtained from their respective sources and supplied separately with the project files.

Download them from the sources below.
Home Credit Dataset: 

https://www.kaggle.com/datasets/datuman/home-credit-default-risk-train-data-tabular 

LendingClub md5 (from Zenodo): `b019384d6bc65bf2a3e839362e4ff502`.

https://zenodo.org/records/11295916

## Repository structure

The complete project is organized under C:\CS703\ as follows:

| Folder | Contents |
|---|---|
| `Data/` | ` Raw LendingClub and Home Credit datasets `|
| `Notebooks/` | `Data preparation, modeling, and demonstration notebooks` |
| `Outputs/` | ` Prepared datasets, variable-role configuration, model results, predictions, tuning outputs, and processing logs ` |
|`Supporting_Files/` | `Supporting variable-role configuration files` |

The raw datasets and generated output files are provided separately with the course submission because of their file sizes.

## How to reproduce the Project

The project uses C:\CS703\ as its main working directory. **(CreditBridge_Submission.zip) can be downloaded from this repo**.

1. Download and extract **CreditBridge_Submission.zip** to the C:\ drive. This should create the project directory C:\CS703\.

2. Confirm that the project files are in C:\CS703\.

3. Ensure the raw datasets are available in C:\CS703\Data\:

    a. HomeCredit.csv

    b. Lendingclub.csv

4. Open and run 03_preparation_demo.ipynb from C:\CS703\Notebooks\.

5. Confirm that the prepared datasets and configuration files are generated in C:\CS703\Outputs\.

6. Open and run 04_Data_Modeling_demo.ipynb from C:\CS703\Notebooks\. This notebook uses the prepared datasets and configuration generated during data preparation.

Run each notebook from beginning to end. Notebook 4 depends on the outputs produced by Notebook 3.

**Environment:** Python, pandas, numpy, scikit-learn 1.8.0, pyarrow. Random seed: 42.

## Methodology Summary

| Step | Decision |
|---|---|
| Selection | LendingClub: 7 predictors of 15 variables. Home Credit: 12 predictors of 122 columns. Protected and geographic attributes held out for the fairness audit |
| Cleaning | No records dropped. Placeholders recoded, extreme values capped at the 99.9th percentile, flags added |
| Final datasets | LendingClub 1,347,681 x 15 (10 predictors). Home Credit 307,511 x 27 (18 predictors) |
| Split | LendingClub time-aware: train through 2014, validate 2015, test 2016 onward. Home Credit stratified 60/20/20 |
| Models | Logistic regression, decision tree, gradient boosting (class-weighted) |
| Metrics | ROC AUC, PR AUC, paired bootstrap |
| Evaluation | ROC-AUC, PR-AUC, model interpretation, and group-level fairness analysis |

## Phase 4: Predictive Model results (test set)

| Dataset | Model | ROC AUC | PR AUC | No-skill PR |
|---|---|---|---|---|
| LendingClub | Gradient boosting | 0.668 | 0.355 | 0.224 |
| | Logistic regression | 0.666 | 0.352 | |
| | Decision tree | 0.653 | 0.338 | |
| Home Credit | Gradient boosting | 0.744 | 0.228 | 0.081 |
| | Logistic regression | 0.737 | 0.220 | |
| | Decision tree | 0.719 | 0.198 | |

Gradient Boosting achieved the strongest overall ranking performance on both datasets, although its improvement over Logistic Regression was modest. The results indicate moderate predictive ranking ability rather than sufficient accuracy for independent lending decisions.

## Risk Prioritization Findings

A top-20% risk review analysis examined how many observed defaults would fall within the highest-ranked applicants.

1. LendingClub: The highest-risk 20% captured 34.2% of observed defaults, approximately 1.7 times random review.

2. Home Credit: The highest-risk 20% captured 50.2% of observed defaults, approximately 2.5 times random review.

These findings suggest that model rankings could help prioritize additional review when resources are limited. They do not imply that all defaults would be identified or that financial losses would necessarily be reduced.

## Explainability and Fairness Findings

Feature-importance analysis identified external source scores as influential predictors in Home Credit. In LendingClub, loan size, FICO score, and debt-to-income ratio were among the influential predictors.

The Home Credit fairness audit identified differences in flagged rates across age groups, particularly among applicants under 30. A group-specific threshold mitigation experiment substantially reduced the age-group flagged-share gap to approximately 0.007.

However, this mitigation came with a predictive tradeoff, resulting in 76 additional missed defaults and a 1.5 percentage-point reduction in recall.

The results demonstrate that reducing group-level disparities can affect predictive performance and requires further evaluation. The analysis does not establish that discrimination occurred or that the mitigation resolves all fairness concerns.

## Deployment and Monitoring Considerations

Phase 6 documents a proposed deployment and monitoring approach rather than an implemented production system.

Before any real-world use, additional work would be required, including probability calibration, legal and compliance review, fairness monitoring, model-performance monitoring, and appropriate governance.

The models developed in this project are research prototypes and are not approved for actual lending decisions.

## Limitations

- LendingClub contains accepted, resolved loans only; rejected applicants are not represented.
- Neither dataset contains race or ethnicity information.
- LendingClub supports geographic analysis, but geographic variables are not a substitute for race or ethnicity.
- Model scores are ranking scores and are not calibrated probabilities.
- Findings represent associations, not causal effects.
- Results from these datasets may not generalize to other lending populations or future economic conditions.

## Author

Moyosola Fadiya. CS703 Applied Data Science Project. Nicholas Nardi. Fall 2026.
