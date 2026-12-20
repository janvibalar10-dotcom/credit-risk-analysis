# What Separates Good Borrowers from Bad? A Statistical Analysis of Credit Risk

Course project for **MA 541 Statistical Methods** (Stevens Institute of Technology, Fall 2026) by **Janvi Balar**.

An end-to-end exploratory and inferential analysis of 1,000 past loan applicants at a German bank,
each labeled a good or bad credit risk, asking which borrower and loan characteristics go with being a bad risk.

📄 **[Read the full report (PDF)](report/Final_Report_Credit_Risk_Janvi_Balar.pdf)** · 💻 **[Open the notebook](credit_risk_analysis.ipynb)**

## Questions and key findings

| Question | Finding |
| --- | --- |
| **Q1.** Do bad-risk borrowers take larger or longer loans? | **Yes.** Their loans are about **5.7 months longer** and **953 DM larger** on average (Welch t-tests, both p < 0.001). Loans over 24 months are bad risks 44% of the time vs. 26% for shorter loans. |
| **Q2.** Which characteristics are associated with credit risk? | **Checking-account status** is the strongest single factor (Cramér's V = 0.35): a negative balance means a 49% bad-risk rate vs. 12% with no checking account. Credit history, duration and loan amount follow; each effect is significant but modest. |
| **Q3.** How well do duration and borrower characteristics explain loan size? | Duration alone explains **39%** of the variation in loan size. A **log-scale multiple regression** fixes the skewed, uneven residuals and explains about **54%** (adjusted R²). |

Credit amount is well described by a **log-normal distribution**, which explains the skewed residuals,
the impossible negative prediction limit of the simple regression, and why the Central Limit Theorem
needed larger samples for this variable.

## Methods

- **Data cleaning and description:** relabeling coded categories, outlier checks with the 1.5 × IQR rule, summary statistics and visualizations
- **Distributions:** Shapiro–Wilk and Lilliefors tests, QQ plots, log-normal parameter estimates with confidence intervals
- **Central Limit Theorem experiments** and confidence intervals for the mean
- **Hypothesis tests:** Welch t-tests, F-test for variances, two-proportion z-test, one-sample t and chi-square tests
- **Correlation:** Pearson and Spearman, point-biserial correlation and Cramér's V against credit risk
- **Regression:** simple and multiple linear regression with residual diagnostics (Breusch–Pagan, Durbin–Watson), and a log-transformed model
- **Categorical analysis:** chi-square tests of independence, one-way ANOVA, Kruskal–Wallis and Tukey's HSD
- **Extension:** logistic regression for bad-risk probability (held-out AUC 0.77)

Personal status/sex and foreign-worker status were deliberately not used as predictors, because
fair-lending rules restrict such variables in credit decisions.

## Repository contents

| File | Description |
| --- | --- |
| `credit_risk_analysis.ipynb` | Annotated Python notebook that produces every table, figure and test in the report |
| `German_Credit_Dataset_Janvi_Balar.xlsx` | The dataset (sheets: data, codebook, source) |
| `report/Final_Report_Credit_Risk_Janvi_Balar.pdf` | Final 20-page report (December 14, 2026) |
| `report/Code_Run_Credit_Risk_Janvi_Balar.pdf` | The notebook run end to end, with all outputs |
| `report/Draft_Report_Credit_Risk_Janvi_Balar.pdf` | Draft report (November 15, 2026) |
| `report/Proposal_Credit_Risk_Janvi_Balar.pdf` | Project proposal (October 4, 2026) |
| `requirements.txt` | Python packages used |

## Run it

**Google Colab:** open the notebook, run the first cell and upload the `.xlsx` file when asked, then choose **Runtime → Run all**.

**Locally** (Python 3.10+):

```bash
pip install -r requirements.txt
jupyter notebook credit_risk_analysis.ipynb
```

Keep the `.xlsx` file in the same folder as the notebook. Figures are saved to `figs/` and all numeric results to `results.json`.
Random sampling uses a fixed seed (541), so results reproduce exactly.

## Data

Hofmann, H. (1994). *Statlog (German Credit Data)* [Dataset]. UCI Machine Learning Repository.
https://doi.org/10.24432/C5NC77 — licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The data is more than 30 years old, comes from one bank and is observational, so the results describe
associations, not causes.
