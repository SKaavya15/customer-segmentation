Customer Segmentation using K-Means Clustering
Project Overview

Customer Segmentation is a data analysis technique used to group customers based on similar characteristics and purchasing behavior. This project uses the K-Means Clustering algorithm to identify different customer groups based on their annual income and spending patterns. The insights generated can help businesses create targeted marketing strategies and improve customer satisfaction.

Objectives
Analyze customer purchasing behavior.
Group customers into meaningful segments.
Identify high-value and low-value customer groups.
Improve marketing and customer relationship strategies.
Visualize customer clusters for better business understanding.
Dataset Information

The dataset contains information about customers visiting a shopping mall.

Features
CustomerID
Gender
Age
Annual Income (k$)
Spending Score (1-100)
Key Variables Used
Annual Income (k$)
Spending Score (1-100)

These variables are used to create customer clusters.

Problem Statement

Businesses often struggle to understand customer behavior. By segmenting customers into distinct groups, organizations can develop personalized marketing campaigns, improve customer retention, and increase revenue.

Data Preprocessing

The following preprocessing steps were performed:

Loaded the customer dataset.
Selected relevant features for clustering.
Checked for missing values.
Removed duplicate records if present.
Applied feature scaling using StandardScaler.
Prepared data for clustering analysis.
Technologies Used
Python
Pandas
Matplotlib
Scikit-Learn
Machine Learning Algorithm
K-Means Clustering

K-Means is an unsupervised machine learning algorithm that groups data points into clusters based on similarity.

Advantages
Simple and efficient.
Easy to implement.
Works well for customer segmentation.
Helps discover hidden patterns in data.
Project Workflow
Load the customer dataset.
Select Annual Income and Spending Score features.
Scale the data using StandardScaler.
Use the Elbow Method to determine the optimal number of clusters.
Train the K-Means clustering model.
Assign customers to clusters.
Visualize the clusters.
Analyze customer behavior within each segment.
Evaluation Method
Elbow Method

The Elbow Method is used to determine the optimal number of clusters by plotting:

Number of Clusters (K)
Within Cluster Sum of Squares (WCSS)

The point where the curve starts to bend is selected as the optimal number of clusters.

Customer Segments
Cluster 1: High Income – High Spending
Premium customers.
Most profitable customer group.
Suitable for luxury products and exclusive offers.
Cluster 2: High Income – Low Spending
Customers with strong purchasing power.
Potential targets for personalized promotions.
Cluster 3: Low Income – High Spending
Responsive to discounts and reward programs.
Frequent buyers despite lower income.
Cluster 4: Low Income – Low Spending
Budget-conscious customers.
Suitable for affordable product offerings.
Cluster 5: Average Customers
Moderate spending and income.
Stable customer segment.
Key Insights
Customers exhibit different spending behaviors even with similar income levels.
High-income customers are not always high spenders.
Customer segmentation enables personalized marketing strategies.
Businesses can improve customer retention by targeting specific segments.
High-value customers contribute significantly to revenue generation.
Expected Output
Optimal Clusters: 5

Cluster Distribution:
Cluster 0 : 39 Customers
Cluster 1 : 35 Customers
Cluster 2 : 42 Customers
Cluster 3 : 40 Customers
Cluster 4 : 44 Customers

Customer Segmentation Visualization Generated Successfully
Project Structure
Customer_Segmentation/
│
├── Mall_Customers.csv
├── customer_segmentation.py
├── requirements.txt
├── README.md
└── outputs/
