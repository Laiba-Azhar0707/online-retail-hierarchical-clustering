# **online-retail-customer-segmentation-hierarchical**

## 📌 Project Overview

This project performs **customer segmentation** on an **online retail dataset** using **Hierarchical Clustering** and **RFM (Recency, Frequency, Monetary) analysis**.
The goal is to identify different customer groups based on purchasing behavior to help in **targeted marketing**, **loyalty programs**, and **business strategy**.

---

## 📂 Dataset

**Source:** [Online Retail Dataset - UCI / Kaggle](https://archive.ics.uci.edu/ml/datasets/online+retail)
**Description:**
The dataset contains transactional data from a UK-based online retail store, including:

* `InvoiceNo` – Unique transaction ID
* `InvoiceDate` – Date and time of purchase
* `StockCode` – Product code
* `Description` – Product description
* `Quantity` – Units purchased
* `UnitPrice` – Price per unit
* `CustomerID` – Unique customer identifier
* `Country` – Country of customer

---

## 🛠 Project Steps

### **1. Data Cleaning**

* Removed missing `CustomerID` entries
* Removed negative quantities (returns)
* Dropped unnecessary columns for clustering

### **2. Feature Engineering (RFM Analysis)**

Created three features per customer:

* **Recency** → Days since last purchase
* **Frequency** → Number of purchases
* **Monetary** → Total amount spent

### **3. Data Scaling**

* Applied **StandardScaler** to normalize RFM features for distance-based clustering.

### **4. Hierarchical Clustering**

* Used **Ward’s method** to calculate linkage matrix
* Plotted **Dendrogram** to decide optimal clusters
* Assigned cluster labels to customers

### **5. Insights & Applications**

* Identified customer groups such as **loyal customers**, **big spenders**, and **one-time buyers**
* Useful for **targeted marketing campaigns** and **customer retention strategies**

---

## 📊 Visualizations

* **Dendrogram** – Visual representation of hierarchical clustering
* **Cluster Distribution** – Pie chart/bar chart showing proportion of customers in each group
* **RFM scatter plots** – Customer behavior by cluster

---

## 🚀 How to Run the Project

```bash
# Clone the repository
git clone https://github.com/your-username/online-retail-customer-segmentation-hierarchical.git

# Install dependencies
pip install -r requirements.txt

# Run the Python script / notebook
python customer_segmentation.py
```

---

## 📦 Dependencies

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn
* scipy

---

## 📌 Future Improvements

* Compare performance with **K-Means** and **Birch** clustering
* Automate RFM scoring and segmentation
* Deploy as a **web dashboard** for business users

---

## ✨ Author

**Laiba Azhar**


