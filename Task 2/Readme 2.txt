Customer Segmentation Using Unsupervised Learning (Mall Customers Dataset)

Objective:
The goal of this project is to segment mall customers based on their demographic and spending patterns using unsupervised learning (K-Means clustering).
The insights from clustering are then translated into marketing strategies tailored for each customer group.

Dataset:
Source Mall Customers Dataset (Kaggle)
Rows 200 customers

Features:
CustomerID
Gender
Age
Annual Income (k$)
Spending Score (1-100)

Approach:
1. Exploratory Data Analysis (EDA)
Visualized gender distribution, age distribution, income vs. spending.
Observed patterns higher spending associated with certain age and income brackets.
2. Feature Selection & Scaling
Selected features Age, Annual Income (k$), Spending Score (1-100).
Standardized features using StandardScaler to ensure equal weight.
3. Clustering with K-Means
Determined optimal k using Elbow Method.
Applied K-Means clustering (k=5) to segment customers.
4. Dimensionality Reduction & Visualization
PCA (2D) → visualized clusters in reduced feature space.
t-SNE → non-linear visualization for better separation.
5. Cluster Profiling
Computed average Age, Income, and Spending Score for each cluster.
Interpreted clusters into customer personas.

Results:
Identified Customer Segments (example interpretation)
Cluster 0 High Income, High Spending → “Luxury Shoppers”
Cluster 1 Low Income, Low Spending → “Budget Customers”
Cluster 2 High Income, Low Spending → “Cautious Spenders”
Cluster 3 Young, Medium Spending → “Emerging Trendsetters”
Cluster 4 Average Income, High Spending → “Brand Loyalists”

Visualizations:
Elbow curve for choosing clusters.
PCA-based scatter plot.
t-SNE visualization.

Business Insights:
Marketing campaigns should target high-income, high-spending clusters with premium offers.
Budget customers can be engaged via discounts or loyalty points.
Cautious spenders (high income, low spending) represent potential for growth → personalized offers may convert them.
Trendsetters (younger group) respond well to digital campaigns (social media, influencer marketing).
Brand loyalists can be retained with memberships and exclusive deals.

Tech Stack:
Python, Pandas, NumPy
Scikit-learn (K-Means, PCA, t-SNE, StandardScaler)
Matplotlib, Seaborn