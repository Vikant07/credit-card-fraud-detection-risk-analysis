# Credit Card Fraud Detection & Risk Analysis

**Portfolio project | Python · MySQL · Power BI · DAX**

A descriptive analysis of 100,000 synthetic credit-card transactions. The project explores fraud-labelled transaction patterns, compares risk segments, documents data-quality concerns, and translates the results into investigation priorities.

> **Scope:** This is a synthetic-data analytics project. It is not a production fraud model, real-time detection service, or validated transaction-blocking system.

## Business questions
- How does the observed fraud-label rate differ by channel, merchant category, country-risk flag, and transaction hour?
- Are transaction velocity and unusual spend ratios associated with different fraud-label rates?
- What data-quality issues must be resolved before operational use?
- Which segments warrant further investigation, considering both rates and volumes?

## Dataset
- 100,000 transaction rows and 54 columns in the reviewed cleaned dataset.
- 2,055 fraud-labelled records (2.055% of all records).
- Synthetic customer, card, merchant, transaction, and risk fields.
- Dataset currency is not confirmed; amounts are shown in dataset currency units.

The repository includes two CSV files under DATA/. Review each file and its schema before selecting the input for a new analysis run.

## Highlighted descriptive patterns
The following values are transcribed from the prior project analysis documentation and are presented as reported results, not independently recalculated during this repository-structure review. They are descriptive associations from synthetic data, not causal findings:

| Segment | Fraud-labelled rate |
|---|---:|
| Online channel | 3.18% (1,447 / 45,532) |
| In-store channel | 0.80% (287 / 35,777) |
| High-risk-country flag = 1 | 11.05% (545 / 4,932) |
| High-risk-country flag = 0 | 1.59% (1,510 / 95,068) |
| 01:00–04:59 transaction window | 8.52% (123 / 1,444) |
| Other hours | 1.96% (1,932 / 98,556) |

Always show sample sizes with rates. These comparisons do not establish why a transaction was labelled as fraud.

## Data quality and analytical limitations
- The data is synthetic and must not be represented as real bank/customer activity.
- The source transaction_day_of_week field disagrees with the weekday derived from transaction_datetime in the reviewed file. The is_weekend flag also shows substantial disagreement. Use timestamp-derived fields only after a documented validation step.
- Fraud outcome fields such as fraud_type and fraud_amount_lost are target-derived and must not be used as predictive features for is_fraud (target leakage).
- The dataset is imbalanced; accuracy alone would be an unsuitable measure for a future predictive model.
- SQL has been reviewed but is not documented as executed against a live MySQL instance.
- The Power BI file is included, but its model relationships, DAX measures, filter behaviour, and drill-through should be checked in Power BI Desktop before claiming full validation.

## Repository contents
```text
.
├── README.md
├── Credit_Card_Fraud_Detection_Business_Problem.pdf
├── DATA/
│   ├── credit_card_fraud_cleaned.csv
│   └── credit_card_fraud_detection_2026.csv
├── NOTEBOOK/
│   └── credit-card-fraud-detection-python-data-cleaning.ipynb
├── SQL/
│   └── Credit_Card_Fraud_Detection_SQL_Analysis_UPDATED.sql
├── POWER BI/
│   ├── credit-card-fraud-detection-risk-analysis.pbix
│   └── page 1.png ... page 6.png
└── REPORT/
    ├── Credit_Card_Fraud_Detection_Executive_Deck.pptx
    └── Credit_Card_Fraud_Detection_Management_Report.pdf
```

## Tools and methods
- **Python:** Pandas, NumPy, Matplotlib, notebook-based data profiling and exploratory analysis.
- **MySQL:** business-focused queries and segment summaries.
- **Power BI:** multi-page dashboard and KPI reporting.
- **Documentation:** management report and executive presentation.

## Reproduce
1. Clone the repository and inspect the CSV schemas in DATA/.
2. Install the notebook dependencies: pip install pandas numpy matplotlib jupyter.
3. Open the notebook under NOTEBOOK/ and update the input path to the chosen CSV.
4. Import the selected dataset into MySQL using a table name that matches the SQL script, then execute queries section by section.
5. Open the PBIX file under POWER BI/ in Power BI Desktop and validate the data source, relationships, measures, and report interactions.

## Suggested next improvements
1. Reconcile weekday/weekend source fields with the transaction timestamp.
2. Add a reproducible environment file and a concise data dictionary.
3. Execute and record SQL validation results.
4. Add a documented model-measure inventory and test dashboard interactions.
5. For any future predictive modelling, use leakage-safe features and evaluate precision, recall, PR-AUC, calibration, and false-positive trade-offs.

---
**Author:** Vikant Kumar
**Project type:** Financial services analytics (synthetic data)