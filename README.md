# Thiranex02

# Customer Segmentation Analysis Using K-Means Clustering

## 📊 Project Overview

Customer Segmentation is a data analytics and machine learning project that groups customers based on their characteristics and purchasing behavior.

In this project, K-Means Clustering is used to divide customers into different segments based on:

- Age
- Annual Income
- Spending Score

The goal is to understand different types of customers and provide useful business insights for targeted marketing.

---

## 🎯 Objectives

The main objectives of this project are:

1. Analyze customer demographic information.
2. Understand customer spending behavior.
3. Clean and prepare customer data.
4. Apply K-Means clustering.
5. Identify different customer segments.
6. Visualize customer groups.
7. Generate business insights from the clusters.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- K-Means Clustering
- Git & GitHub

---

## 📁 Project Structure

customer-segmentation/

│
├── data/
│   └── customers.csv
│
├── customer_segmentation.py
├── requirements.txt
├── README.md
├── .gitignore
└── customer_segments.csv

---

## 📂 Dataset

The dataset contains customer information such as:

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income |
| Spending Score (1-100) | Customer spending score |

---

## 🔄 Project Workflow

### 1. Data Collection

Customer data is stored in a CSV file.

### 2. Data Cleaning

The dataset is checked for:

- Missing values
- Duplicate records
- Incorrect data

Duplicate records are removed before analysis.

### 3. Exploratory Data Analysis

Different visualizations are created to understand:

- Customer age distribution
- Income distribution
- Spending score distribution

### 4. Feature Selection

The following features are selected for clustering:

- Age
- Annual Income
- Spending Score

### 5. Data Standardization

StandardScaler from Scikit-learn is used to standardize the selected features.

### 6. Elbow Method

The Elbow Method is used to determine a suitable number of clusters.

### 7. K-Means Clustering

K-Means clustering is applied to divide customers into 5 groups.

### 8. Visualization

Customer segments are visualized using scatter plots.

---

## 📈 Key Analysis

The project analyzes relationships between:

- Annual Income and Spending Score
- Age and Spending Score
- Customer segments and their characteristics

---

## 💡 Business Insights

Customer segmentation can help businesses identify:

### High-Value Customers

Customers with higher income and high spending scores.

**Strategy:**
- Premium offers
- Loyalty programs
- Exclusive products

### Potential Customers

Customers with high income but relatively low spending.

**Strategy:**
- Personalized recommendations
- Special promotions
- Product awareness campaigns

### Budget Customers

Customers with lower income and lower spending.

**Strategy:**
- Discounts
- Affordable products
- Value-based offers

### High-Spending Customers

Customers with high spending scores.

**Strategy:**
- Reward programs
- Personalized offers
- Early access to new products

---

## 📊 Output

The project generates:

- Customer age distribution
- Income distribution
- Spending score distribution
- Elbow curve
- Customer segmentation scatter plot
- Age vs spending visualization
- Cluster characteristics
- `customer_segments.csv`

---

## 🚀 How to Run

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL


##Author##

NEHA RAJPUT
