# PBS Utah Donor Prediction

Individual analytics portfolio by **Yutong He**  
IS 6813 Capstone, University of Utah, Fall 2026

## Project overview

PBS Utah wanted to identify donors who might reach at least **$1,200 in recognized giving** in a future fiscal year. This target includes positive direct payments and positive soft credits linked to a constituent. The goal was to help PBS Utah prioritize limited fundraising capacity and decide which donors should receive outreach first.

The project uses a synthetic dataset prepared to resemble PBS Utah's donor records. No real PBS donor appears in this portfolio, so the numerical results demonstrate the method rather than describe actual PBS donor behavior.

## Business problem and objective

Gift officers cannot contact every donor. A useful outreach list should therefore answer two questions:

1. Which donors are most likely to reach the $1,200 target next year?
2. Which donors are most likely to change their behavior because of outreach?

The first question is a prediction problem. The second is an uplift or causal-effect problem. Keeping these questions separate was important because a donor who is likely to upgrade without a call is not necessarily the best donor to contact.

## Group solution

Our group used a two-stage approach:

1. **Rank donors.** We created constituent-fiscal-year records and used historical giving information to estimate each eligible donor's probability of reaching the target band.
2. **Measure what outreach adds.** We used a simulated treatment and control design. A random quarter of each shortlist was set aside without contact, and the next year's upgrade rates were compared with the contacted group.
3. **Turn the results into a plan.** The two models were combined into an example ranked contact list and a yearly experiment that PBS Utah could run on its own donor records.

The public project dashboard is available here:

[Who to Call: A Worked Example](https://kuan51.github.io/pbs-donor-prediction/dashboard.html)

## My individual contribution

My work focused on data exploration, target construction, feature preparation, model development, and time-based validation.

### Exploratory data analysis

My EDA examined:

- the grain and coverage of each source table;
- the construction of recognized giving from positive payments and positive soft credits;
- the rarity of the $1,200 target;
- the relationship between previous-year giving and next-year target status;
- campaign history, Passport viewing history, legacy history, and cultivation fields;
- data quality, potential leakage, duplicated information, and population-definition choices.

The analysis showed that source tables were stored at different levels of detail. Payments, solicitations, and Passport records needed to be aggregated before being joined to a constituent-year modeling table. It also showed that previous-year recognized giving was the clearest predictive signal in the available data.

[My EDA notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/yutong-eda.html)

### Individual modeling

For my modeling notebook, I built a constituent-fiscal-year dataset using only information available before the target fiscal year. I compared:

- a prior-year recognized-giving benchmark;
- a fuller logistic regression using giving amount, payment frequency, gift days, soft-credit information, prior target status, and lagged giving;
- a decision tree for possible nonlinear relationships.

Because target donors were rare, I emphasized PR AUC, ROC AUC, recall, top-of-list capture, lift, and precision among the top 500 prospects. I used rolling out-of-time validation so that each validation year was predicted only from earlier years. FY2026 was held out as the final test year.

In rolling validation, the full logistic model had a PR AUC of **0.422**, compared with **0.376** for the prior-year benchmark. On the held-out FY2026 test year, the logistic model had a PR AUC of **0.427**, compared with **0.371** for the benchmark. These results suggest that the engineered historical features improved ranking in this synthetic example, while also showing why future-year testing is necessary.

[My modeling notebook](https://kuan51.github.io/pbs-donor-prediction/notebook-pages/yutong-modeling.html)

## Business value

The project provides PBS Utah with a repeatable way to prioritize outreach rather than contacting donors in an arbitrary order. In the group's simulated worked example, the first 520 names on the ranked list were associated with approximately 67 additional upgrades and about $96,400 in credited giving for the following year. About $28,500 of that amount was the donors' own money.

These figures are not forecasts of actual PBS results. Their business value is that they show how a ranked list can connect model scores to outreach capacity, expected upgrades, credited giving, and the cost of contacting additional donors. PBS Utah would need to run the randomized experiment on its own records before using the estimates for budgeting or staffing decisions.

## Difficulties and limitations

Several issues required careful decisions:

- The source tables had different grains, so raw tables could not be joined directly without inflating counts or dollar amounts.
- Payment and soft-credit records needed separate cleaning and aggregation.
- Soft credits help define recognized giving but do not represent additional PBS revenue.
- The target was rare, so accuracy alone would have been misleading.
- Current snapshot fields and future-year information could create leakage, so predictors were restricted to prior-year information.
- Random row splits could allow later years to predict earlier years, so I used rolling out-of-time validation instead.
- The cultivation/contact data were simulated. They cannot establish the actual causal impact of outreach for PBS Utah.

## What I learned

This project helped me connect data preparation, statistical modeling, and business decisions. I learned that defining the unit of analysis and target is as important as choosing the model. I also learned why temporal validation is necessary for donor prediction, why PR AUC is useful for rare outcomes, and why a likelihood model should not be confused with an uplift model.

The project also strengthened my ability to build reproducible analyses in R and Quarto, explain model results to a nontechnical audience, and use GitHub to organize individual analytical work.

## Reproducibility and data note

The notebooks are designed to document the analysis and make the workflow reproducible. The project data are not included in this GitHub portfolio because the assignment instructions prohibit putting project data on GitHub.

## AI use note

I used ChatGPT to help structure parts of the Quarto notebook, draft R code for feature engineering and out-of-time validation, and identify possible data-leakage checks. I reviewed the data fields, ran the code in R, compared the benchmark and candidate-model metrics, and verified that target-year information was not used as a predictor.
