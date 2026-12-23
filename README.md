# Data Science & Generative AI: Emilio Guisset

Portfolio for IB2AD0 *Data Science & Generative AI* (Warwick Business School, 2026–27). Module notebooks by Dr M. Mortenson; my own additions are in the cells marked **"Follow-up"** and **"My notes"**. Some notebooks were executed with help from an AI assistant, as declared in my assignment.

**Theme of my extensions:** machine learning for credit decisions and financial inclusion, where the choice of metric, threshold and data decides who gets a loan.

| Notebook | Topic | My key finding |
|---|---|---|
| 2_01, 2_02 | Pandas, feature engineering, joins | The join type (inner/outer/left/right) decides which customers survive into the dataset |
| 2_05 | Exploratory data analysis | *(add after running)* |
| 3_0X | Statistical EDA | IQR outliers and missingness checks before modelling |
| 4_01 Linear Regression | Statistics vs ML | Test R² = 0.76; the Boston dataset contains a racially derived variable, an ESG red flag |
| 4_02 Logistic Regression | Explainable baseline | 0.96 accuracy with a model a regulator can read |
| 4_01 Decision Trees | Trees and tuning | Tuning lowered accuracy (0.96 → 0.93): "optimised" is not automatically better |
| **5_01 RF & GBDT (credit)** | Ensembles and cost-sensitive credit scoring | Tuning on the wrong metric cut RF macro F1 from 0.67 to 0.45. A cost-based threshold (bad loan = 5× cost) raised bad-loan recall from 0.47 to 0.75 and cut total cost by 23%, but approvals fell from 77% to 46%. Younger applicants (below median age) were approved less (37% vs 54%) |
| 6_02 DNN 101 | Neural network regression | Original MSE 23,308 was worse than predicting the mean (5,362); scaling the target brought it to ~2,700–2,800 |
| 6_03 ML in practice | Over/underfitting, class imbalance | 99% accuracy with 2% minority recall: why accuracy misleads in default prediction |
| 8_01 Transformers | BERT backbone vs fine-tuning | Fixed two bugs in the class version (argmax on a single output always predicted "positive"; BERT was never unfrozen). On 500 unseen test reviews, a frozen BERT + head scored 0.61 accuracy (F1 0.69); real fine-tuning reached 0.87 (F1 0.86). Single run |
| 5_02 Hackathon | End-to-end student-pass model | GBDT best on macro F1 (0.59 vs 0.51 logistic, 0.47 RF), but the test set is only 28 students, so the gap may be noise |
| Class test (gym retention) | GenAI-assisted build (rebuilt from the chat transcript) | Leakage caught: `Cancel_Reason` mapped one-to-one to the target and was dropped. App users retained 77% vs 51%; random forest macro F1 0.65 on 43 test members |

## License
MIT License (see [LICENSE](./LICENSE)).
