🧩 Customer Segmentation using Clustering Algorithms
📌 Project Overview

This project applies unsupervised learning techniques to perform customer segmentation. The dataset is analyzed and grouped using multiple clustering algorithms to identify meaningful customer groups.

The clustering algorithms implemented are:

KMeans Clustering (with Elbow Method to find optimal clusters)

Hierarchical Clustering

DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

⚙️ Technologies Used

Python 🐍

Pandas, NumPy

Matplotlib, Seaborn

scikit-learn

📊 Clustering Methods
1️⃣ KMeans Clustering

Used Elbow Method to determine the optimal number of clusters.

Found 3 clusters as the best fit.

Observation:
The clusters formed are well-separated, and customers are grouped based on purchasing patterns, helping in targeted marketing.

2️⃣ Hierarchical Clustering

Applied Agglomerative Clustering with dendrogram analysis.

Also concluded that 3 clusters is the optimal grouping.

Observation:
Hierarchical clustering gave similar grouping results as KMeans, validating the segmentation consistency.

3️⃣ DBSCAN

Performed clustering by tuning eps and min_samples.

After tuning, DBSCAN successfully identified 3 distinct clusters and filtered out some noise points.

Observation:
DBSCAN is effective in detecting outliers and non-linear cluster shapes, unlike KMeans/Hierarchical which assume spherical clusters.

✅ Final Insights

Across all three clustering techniques (KMeans, Hierarchical, DBSCAN), 3 clusters consistently emerged as the most meaningful segmentation.

DBSCAN additionally detected noise/outliers that the other methods grouped incorrectly.

These clusters can be leveraged for customer profiling, personalized marketing, and strategy building.

🚀 How to Run
# Clone the repository
git clone <https://github.com/Prabhudasu1306/Clusters.git>

# Navigate to project folder
cd customer-segmentation

# Install dependencies
pip install -r requirements.txt

# Run the script
python clustering.py