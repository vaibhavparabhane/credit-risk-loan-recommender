# Credit Risk Segmentation and Loan Recommendation System

**CDAC PG-DBDA Project** | Machine Learning (Unsupervised) | Python

## Objective
Group credit card customers into risk segments using K-Means clustering and suggest a loan amount for each customer based on their segment.

## Dataset
- **Name:** Default of Credit Card Clients (UCI Machine Learning Repository)
- **Size:** 30,000 rows, 25 columns (29,965 after removing 35 duplicates)
- **Currency:** NT dollars
- **Missing values:** None
- **Note:** The `Default` column is not used for clustering. It is used only to check the results.

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## Methodology
1. **Data cleaning:** removed duplicate rows, checked missing values.
2. **Outlier treatment:** bill and payment amounts capped at the 1st and 99th percentile.
3. **Feature engineering:** created new features from the billing and payment history.

| Feature | Meaning |
|---|---|
| Credit_Utilization | Average bill as % of credit limit |
| Late_Months | Number of months with late payment |
| Max_Delay | Longest payment delay (months) |
| Payment_Ratio | Share of the bill that was paid |
| Avg_Payment | Average monthly payment (used for loan estimate) |

4. **Features used for clustering:** LIMIT_BAL, Credit_Utilization, Late_Months, Max_Delay, Payment_Ratio
5. **Scaling:** StandardScaler
6. **Choosing K:** Elbow method and Silhouette score (K = 2 to 10). K = 3 gave the best silhouette score.
7. **Model:** K-Means with K = 3
8. **Labeling:** clusters named Prime, Standard and High-Risk using a simple risk score
9. **Validation:** compared segments with actual default rates
10. **Visualization:** PCA used to plot the clusters in 2D

SEX, EDUCATION, MARRIAGE and AGE were not used so that segments are not based on personal attributes.

## Results

| Metric | Value |
|---|---|
| Silhouette Score (K=3) | 0.403 |
| WCSS | 63,133.78 |
| PCA variance (2D plot) | 76.1% |

| Segment | Customers | Default Rate |
|---|---|---|
| Prime | 11,341 | 15.77% |
| Standard | 11,372 | 11.28% |
| High-Risk | 7,252 | 49.08% |

The High-Risk segment has a much higher default rate than the other two, so the clusters match real credit risk.

## Loan Recommendation
The dataset has no income column, so repayment capacity is estimated from the average monthly card payment. The values below are assumptions.

| Segment | % of payment as EMI | Interest | Tenure | Max Loan |
|---|---|---|---|---|
| Prime | 50% | 11% | 48 months | 500,000 |
| Standard | 35% | 14% | 36 months | 200,000 |
| High-Risk | 20% | 18% | 24 months | 50,000 |

**Formula:** `Loan = EMI × [1 − (1 + r)^-n] / r`, where `r` = yearly rate / 12 / 100

**Rules:**
- High-Risk customer with delay of 3 months or more: no loan
- Loan amount below 10,000: no loan
- Otherwise: loan offered according to segment

The notebook also has a FOIR-based calculation for cases where income is known.

## How to Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook Credit_Risk_Segmentation.ipynb
```
Download the dataset from UCI and update the file path in Cell 2.

## Files
```
├── Credit_Risk_Segmentation.ipynb
├── README.md
└── customer_product.csv
```

## Limitations
- Loan rules are assumptions, not real bank policy.
- Income is not available, so card payment is used as a substitute.
- Prime and Standard segments are close in default rate.

## Future Scope
- Try other clustering methods (GMM, Hierarchical)
- Build a supervised default prediction model
- Deploy as a Streamlit app

## Author
**Vaibhav**
CDAC PG-DBDA | B.Tech in AI & Data Science, AISSMS IOIT, Pune