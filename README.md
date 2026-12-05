<div align="center">

<img src="assets/banner.svg" alt="Mall Customer Segmentation animated banner" width="100%"/>

<img src="assets/marquee.svg" alt="Scrolling project highlights" width="100%"/>

**Unsupervised machine learning on 200 mall shoppers**

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Clustering-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2ea44f)
![Author](https://img.shields.io/badge/Author-Roshan%20Marathe-CC0000)

</div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 📖 The Story

A mall doesn't have one kind of customer — it has *many*, and treating them all the same wastes money.
This project listens to the data and lets **three clustering algorithms** discover the natural groups hiding
inside 200 shoppers, then turns each group into a **ready-to-use marketing strategy**.

> **Headline result:** Customers fall into **5 distinct segments**, and the biggest growth opportunity is
> a group of **35 high-income, low-spending shoppers** who can afford more but aren't buying.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧭 At a Glance

| | |
|---|---|
| **Dataset** | `Mall_Customers.csv` — 200 customers, 0 missing values |
| **Features** | Gender, Age, Annual Income (k$), Spending Score (1–100) |
| **Clustering features** | Annual Income + Spending Score (scaled) |
| **Algorithms** | K-Means, Agglomerative (Ward), DBSCAN |
| **Winner** | **K-Means with k = 5** (Silhouette **0.555**) |

<img src="assets/divider.svg" width="100%" alt=""/>

## 🔍 What the Data Revealed

- **Income and spending are independent** (correlation ≈ 0.01) — what a person *can* spend tells you nothing about what they *do* spend. That's exactly why they split customers so cleanly.
- **Age vs. spending score** is the only notable relationship (≈ **-0.33**): younger shoppers tend to score higher.
- **Gender** is uncorrelated with every other feature (112 female / 88 male).
- Plotting Income vs. Spending shows **five visible blobs** — no other feature pair does.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🎯 The 5 Customer Segments

<div align="center"><img src="assets/segments.svg" alt="Animated customers per segment" width="100%"/></div>

| Segment | Customers | Avg Age | Avg Income (k$) | Avg Spending | Marketing Play |
|---|:---:|:---:|:---:|:---:|---|
| 👑 **High Income · High Spenders** | 39 | 32.7 | 86.5 | 82.1 | VIP loyalty: early sale access, personal shopper, parking perks |
| 💎 **High Income · Low Spenders** | 35 | 41.1 | 88.2 | 17.1 | **Biggest opportunity.** Survey them, then personalised offers & premium events |
| 🎉 **Low Income · High Spenders** | 22 | 25.3 | 25.7 | 79.4 | Student discounts, budget promos, trend events |
| 🪙 **Low Income · Low Spenders** | 23 | 45.2 | 26.3 | 20.9 | Coupons for essentials, free community events |
| 🧺 **Average Income · Average Spenders** | 81 | 42.7 | 55.3 | 49.5 | Seasonal & family offers with a points-based rewards scheme |

<img src="assets/divider.svg" width="100%" alt=""/>

## ⚔️ Algorithm Showdown

<div align="center"><img src="assets/metrics.svg" alt="Animated metric comparison" width="100%"/></div>

| Algorithm | Clusters | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ |
|---|:---:|:---:|:---:|:---:|
| **K-Means** 🏆 | 5 | **0.5547** | **0.5722** | **248.65** |
| Hierarchical (Ward) | 5 | 0.5538 | 0.5779 | 244.41 |
| DBSCAN (noise excluded) | 4 | 0.4781 | 0.5912 | 146.89 |

**How each was tuned**

- **K-Means** — Elbow method suggested k = 5 (could be read as 4); the silhouette score peaked at **k = 5 (0.555)** and settled it.
- **Hierarchical** — Dendrogram cut across the longest uncrossed gap, yielding **5 clusters**. Nearly identical to K-Means.
- **DBSCAN** — `eps = 0.4`, `min_samples = 5`, chosen from a 4-NN distance plot and a grid search. Found 4 clusters and flagged **15 noise points** as outliers.

**Which one should you use?**

- **K-Means** → best metrics, easiest to explain, and new customers can be assigned by nearest centroid.
- **Hierarchical** → best for management presentations thanks to the dendrogram.
- **DBSCAN** → best when cluster shapes are unknown or you need to flag outliers. It scores lower here only because the metrics favour compact, round clusters — not because it's a weaker algorithm.

<img src="assets/divider.svg" width="100%" alt=""/>

## 🧪 Pipeline

<div align="center"><img src="assets/pipeline.svg" alt="Animated pipeline" width="100%"/></div>

<img src="assets/divider.svg" width="100%" alt=""/>

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/mall-customer-segmentation.git
cd mall-customer-segmentation

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter

# 3. Launch the notebook
jupyter notebook Mall_Customer_Segmentation.ipynb
```

> 💡 **Heads-up:** the notebook loads the CSV from a local Windows path. Change it to
> `pd.read_csv("Mall_Customers.csv")` before running.

<img src="assets/divider.svg" width="100%" alt=""/>

## 📂 Repository Structure

```
├── assets/
│   ├── banner.svg                     # Orbiting clusters header
│   ├── marquee.svg                    # Scrolling highlights ticker
│   ├── divider.svg                    # Bouncing-dots divider
│   ├── segments.svg                   # Animated donut chart
│   ├── metrics.svg                    # Animated score gauges
│   ├── pipeline.svg                   # Data packet travelling the pipeline
│   └── footer.svg                     # Rising emoji footer
├── Mall_Customer_Segmentation.ipynb   # Full analysis, step by step
├── Mall_Customers.csv                 # Dataset (200 customers)
├── requirements.txt                   # Pinned dependencies
└── README.md
```

<img src="assets/divider.svg" width="100%" alt=""/>

## 🛠️ Tech Stack

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `scikit-learn` · `SciPy` · `Jupyter`

<img src="assets/divider.svg" width="100%" alt=""/>

## 👤 Author

**Roshan Marathe**

If this project helped you, give it a ⭐ — it means a lot!

<img src="assets/divider.svg" width="100%" alt=""/>

<div align="center">

*Made with curiosity, data, and a lot of coffee ☕ by Roshan Marathe*

<img src="assets/footer.svg" alt="Thanks for visiting" width="100%"/>

</div>
