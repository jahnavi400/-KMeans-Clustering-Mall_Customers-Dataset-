# Task 8 - KMeans Clustering (Mall_Customers Dataset)

## 📌 Objective
The goal of this task is to perform **unsupervised machine learning** using **KMeans clustering** on the given dataset `Mall_Customers.csv`.  
The task identifies customer segments based on **Annual Income** and **Spending Score**.

---

## 📂 Files in this project
- `Mall_Customers.csv` → Input dataset (given in the task).  
- `task8_kmeans.ipynb` → Jupyter Notebook containing step-by-step solution.  
- `Mall_Customers_with_clusters.csv` → Output dataset with an extra `Cluster` column.  
- `kmeans_model_and_scaler.pkl` → Saved KMeans model & StandardScaler for reuse.  
- `requirements.txt` → Required Python libraries.  

---

## ⚙️ Steps Performed
1. Loaded the dataset (`Mall_Customers.csv`).  
2. Selected relevant features: **Annual Income (k$)** and **Spending Score (1-100)**.  
3. Standardized the data using `StandardScaler`.  
4. Used **Elbow Method** to find the optimal number of clusters.  
5. Applied **KMeans Clustering** with optimal `k` (chosen as **5**).  
6. Visualized clusters and centroids.  
7. Saved the output dataset and trained model.  

---

## 📊 Results
- Optimal clusters (from Elbow Method): **k = 5**  
- Customers are divided into **5 different segments** based on income and spending behavior.  
- A scatter plot shows clear separation of customer groups.  

---

## ▶️ How to Run
1. Create and activate a virtual environment (recommended).  
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
Start Jupyter Notebook:

jupyter notebook


Open task8_kmeans.ipynb.

Run all cells (Kernel → Restart & Run All).

✅ Outputs

A new CSV file Mall_Customers_with_clusters.csv will be generated containing cluster labels.

Trained model + scaler saved as kmeans_model_and_scaler.pkl.