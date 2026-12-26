# Customer Segmentation Analysis using K-Means Clustering

## Oasis Infobyte Data Analytics Internship – Task 2

### Project Overview
This project performs customer segmentation using the Online Retail dataset. The objective is to identify different customer groups based on their purchasing behaviour using RFM analysis and K-Means clustering.

### Dataset
- Dataset: Online Retail Dataset
- Total original records: 541,909
- Total columns: 8
- Data source: [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

### Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

### Data Preprocessing
- Removed records with missing CustomerID.
- Removed duplicate records.
- Removed cancelled transactions.
- Removed transactions with non-positive quantities and unit prices.
- Created a TotalPrice column.
- Converted InvoiceDate into datetime format.

### RFM Analysis
Three customer metrics were calculated:

- Recency: Days since the customer's last purchase.
- Frequency: Number of unique invoices.
- Monetary: Total amount spent by each customer.

The final RFM dataset contained 4,338 customers.

### Clustering Method
- Applied StandardScaler to normalize RFM features.
- Used the Elbow Method to select 4 clusters.
- Applied K-Means clustering with random_state=42 and n_init=10.

### Customer Segments

| Cluster | Segment | Customers |
|---|---|---:|
| 0 | Regular Customers | 3,054 |
| 1 | At-Risk / Inactive Customers | 1,067 |
| 2 | VIP / High-Value Customers | 13 |
| 3 | Loyal Customers | 204 |

### Visualizations
- Elbow Method
- Customer Distribution Across Clusters
- Frequency vs Monetary Scatter Plot
- Recency vs Monetary Scatter Plot
- RFM Cluster Comparison Heatmap

### Business Recommendations
- Introduce loyalty rewards for regular customers.
- Launch win-back campaigns for inactive customers.
- Provide exclusive benefits to high-value customers.
- Encourage loyal customers through referral programs and membership benefits.

### Project Files
- `customer_segmentation.ipynb` – Complete analysis and visualizations.
- `customer_segments.csv` – Customer-level RFM values and cluster assignments.
- `customer_segment_summary.csv` – Summary of customer segments.
- `README.md` – Project documentation.

### Conclusion
The project demonstrates how RFM analysis and K-Means clustering can help businesses understand customer purchasing behaviour, identify valuable customer groups and develop targeted marketing strategies.
