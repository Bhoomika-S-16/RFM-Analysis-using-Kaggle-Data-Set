# RFM-Analysis-using-Kaggle-Data-Set
Customer Segmentation using RFM Analysis and K-Means Clustering. Applied data analytics in Python to identify high-value customer segments for targeted marketing strategies.

# Customer Segmentation using RFM Analysis & K-Means Clustering

## Project Overview

This project aims to segment a retail company's customer base into distinct groups based on their purchasing behavior. By applying the Recency, Frequency, and Monetary (RFM) analysis framework combined with K-Means clustering, the goal is to identify high-value customers, at-risk segments, and lost accounts to enable targeted and effective marketing strategies.

## Motivation (The "Why")

The primary motivation for this project is to move beyond a "one-size-fits-all" marketing approach. By understanding which customers are our 'champions' versus those who are likely to churn, a business can allocate resources efficiently, improve customer retention rates, and maximize customer lifetime value (CLV). This approach shifts from intuition-based decisions to data-driven strategies.

## Methodology (The "How")

The analysis followed a structured data science approach:

### 1. Data Loading and Cleaning
The initial dataset (sourced from Kaggle) contained transactional data with potential errors. Initial steps involved:
*   Removing rows with missing `CustomerID` values.
*   Filtering out transactions with zero or negative quantities and prices to ensure valid sales data.
*   Calculating the total amount for each transaction (`Quantity` * `UnitPrice`).

### 2. RFM Calculation
For each unique customer, three key metrics were calculated:
*   **Recency:** Number of days since the last purchase (using a `reference_date` of the day after the last transaction).
*   **Frequency:** Total number of purchases made.
*   **Monetary:** Total amount spent by the customer.

### 3. Data Preprocessing for K-Means
Since K-Means is a distance-based algorithm, the RFM data needed preparation:
*   **Log Transformation:** Applied `numpy.log()` to the Recency, Frequency, and Monetary variables to reduce skewness and normalize the distribution.
*   **Feature Scaling:** Used `sklearn.preprocessing.StandardScaler()` to ensure all variables are on the same scale, preventing features with larger values (like Monetary) from dominating the clustering algorithm.

### 4. K-Means Clustering
*   **Optimal K Selection:** The **Elbow Method** (using Plotly for visualization) was employed to determine the optimal number of clusters. While the statistical elbow suggested K=2, **K=4** was chosen based on business requirements to provide more granular, actionable customer segments (e.g., Champions, At-Risk, New, Lost).
*   **Model Fitting:** The K-Means algorithm was run with 4 clusters to group customers based on their similar R, F, and M profiles.

### 5. Evaluation and Interpretation
The resulting clusters were analyzed by calculating the average R, F, and M scores for each segment. This allowed for the identification and naming of the 4 distinct customer groups.

### Technologies Used
Python
Pandas (for data manipulation and analysis)
Numpy (for numerical operations and log transforms)
Scikit-learn (for K-Means clustering and scaling)
Plotly (for interactive visualizations)

### License
This project is licensed under the MIT License.

### Acknowledgments
The original dataset source: https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci

The libraries used: pandas, scikit-learn, plotly.









