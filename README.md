# Diamonds Clustering and Fitting

## Project Overview

This project analyses the Diamonds dataset using statistical analysis, K-means clustering and regression fitting. The main objective is to identify diamond market segments based on carat weight and price, investigate relationships between numerical variables and predict diamond prices with associated uncertainty.

## Dataset

The Diamonds dataset contains 53,940 observations and 10 substantive attributes, including carat, cut, colour, clarity, depth, table, price and physical dimensions.

After data cleaning, 53,756 observations were retained for analysis.

Dataset source: https://www.kaggle.com/datasets/shivam2503/diamonds

## Project Objectives

- Clean and prepare the dataset for statistical analysis.
- Explore categorical distributions and numerical relationships.
- Apply K-means clustering to identify market segments.
- Determine the optimal number of clusters using elbow and silhouette methods.
- Predict cluster memberships for held-out observations.
- Compare linear and log-log regression models.
- Generate price predictions with confidence and prediction intervals.

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Statsmodels
- Git and GitHub

## Methodology

The dataset was cleaned by removing unnecessary identifiers, repeated profiles and invalid or inconsistent measurements. Descriptive statistics and visualisations were produced to investigate data characteristics.

K-means clustering was applied to standardised carat and price variables. Elbow and silhouette analysis identified three clusters. Cluster centres were transformed back into their original measurement units for interpretation.

Raw linear and log-log regression models were compared using held-out data, R², RMSE and MAE. Confidence intervals and calibrated prediction intervals were calculated to evaluate estimation uncertainty.

## Key Results

| Evaluation Metric | Result |
|---|---:|
| Original observations | 53,940 |
| Cleaned observations | 53,756 |
| Carat-price correlation | 0.9215 |
| Optimal number of clusters | 3 |
| Training silhouette score | 0.6204 |
| Test silhouette score | 0.6164 |
| Davies–Bouldin index | 0.5674 |
| Linear regression R² | 0.852 |
| Log-log regression R² | 0.835 |
| Log-log regression MAE | $844.76 |
| Log-log prediction interval coverage | 94.39% |

## Visualisations

The project generates six main analytical figures:

1. Diamond cut distribution.
2. Carat versus price scatter plot.
3. Pearson correlation heatmap.
4. Elbow and silhouette analysis.
5. K-means clustering with cluster centres and held-out predictions.
6. Regression fitting with confidence intervals and prediction error bars.

Additional residual diagnostics and raw linear regression comparison plots are also generated.

## How to Run

1. Download or clone this repository.
2. Open the Python notebook in Google Colab.
3. Select Runtime → Run all.
4. Upload the diamonds.csv dataset when prompted.
5. Execute all code sections.
6. Download the generated results ZIP file.

## Conclusion

The analysis identified three diamond market segments representing lower, middle and higher-priced observations. Carat weight demonstrated a strong positive relationship with price. Although raw linear regression achieved better squared-error performance, log-log regression provided positive price estimates and lower mean absolute error.

Future improvements could include cut, colour and clarity as additional regression predictors and further evaluation of prediction uncertainty across weight groups.

## References

- ggplot2 (n.d.). Prices of over 50,000 round cut diamonds. https://ggplot2.tidyverse.org/reference/diamonds.html
- James et al. (2023). An Introduction to Statistical Learning: With Applications in Python. https://www.statlearning.com/
- Pedregosa et al. (2011). Scikit-learn: Machine learning in Python. https://jmlr.org/papers/v12/pedregosa11a.html
- Rousseeuw (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. https://doi.org/10.1016/0377-0427(87)90125-7
- Statsmodels (n.d.). Regression prediction and confidence intervals. https://www.statsmodels.org/dev/generated/statsmodels.regression.linear_model.OLSResults.get_prediction.html

## Academic Purpose

This project was developed for the Clustering and Fitting assessment at the University of Hertfordshire for educational and academic purposes.
