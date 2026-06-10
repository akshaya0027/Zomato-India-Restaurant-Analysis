# 🍕 Zomato India Restaurant Analysis

**Tools Used:** Excel | SQL (SQLite) | Python (Pandas, Matplotlib, Seaborn) | Tableau Public

> Analyzed 8,631 restaurants across 41 Indian cities to identify key factors driving restaurant success on Zomato.

---

## 📌 Business Question

**What factors predict a restaurant's success on Zomato in India?**

---

## 📂 Project Structure

```
Zomato-India-Restaurant-Analysis/
├── zomato_indian_cleaned.csv     ← Cleaned dataset (8,631 rows)
├── zomato_analysis.ipynb         ← Python EDA notebook
├── charts/
│   ├── chart1_city_ratings.png
│   ├── chart2_delivery_impact.png
│   ├── chart3_price_rating.png
│   ├── chart4_top_cuisines.png
│   └── chart5_correlation.png
└── README.md
```

---

## 📊 Dataset

- **Source:** Kaggle — Zomato Restaurants Data
- **Rows:** 8,631 restaurants
- **Cities:** 41 Indian cities
- **Columns:** 23 (ratings, votes, cuisines, cost, delivery, location)

---

## 🔍 Key Insights

### Insight 1 — City Ratings
South Indian cities consistently outperform North Indian cities on Zomato:

| Rank | City | Avg Rating |
|------|------|------------|
| 🥇 1 | Bangalore | 4.38 |
| 🥈 2 | Hyderabad | 4.34 |
| 🥉 3 | Chennai | 4.31 |
| 4 | Kolkata | 4.25 |
| 5 | Goa | 4.25 |

> North Indian cities like Gurgaon (2.65) and Faridabad (1.87) rank lowest.

---

### Insight 2 — Online Delivery Impact

| | Without Delivery | With Delivery |
|---|---|---|
| Avg Rating | 2.24 | 3.24 |
| Avg Votes | 109 | 209 |

> Restaurants with online delivery have **44% higher ratings** and **nearly double the votes**.

---

### Insight 3 — Price vs Rating

| Price Category | Avg Rating | Restaurants |
|---|---|---|
| Luxury | 3.73 | 382 |
| Premium | 3.68 | 1,105 |
| Mid-Range | 3.31 | 2,851 |
| Budget | 3.20 | 4,293 |

> Higher priced restaurants consistently receive better ratings on Zomato.

---

### Insight 4 — Top Cuisines

| Rank | Cuisine | Avg Rating |
|---|---|---|
| 1 | Modern Indian | 4.35 |
| 2 | Cafe, Continental, Italian | 4.08 |
| 3 | Pizza, Italian | 3.67 |
| 4 | North Indian, Chinese, Continental | 3.61 |

> Modern Indian and fusion cuisines outperform traditional single-cuisine restaurants.

---

### Insight 5 — City-wise Delivery Impact

Cities with biggest rating improvement from online delivery:

| City | Without Delivery | With Delivery | Improvement |
|---|---|---|---|
| Faridabad | 1.67 | 3.07 | +1.40 |
| New Delhi | 2.14 | 3.24 | +1.10 |
| Gurgaon | 2.26 | 3.30 | +1.04 |

> North Indian cities benefit most from online delivery adoption.

---

## 📈 Tableau Dashboard

🔗 [View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/akshaya.ragha4180/viz/ZomatoIndiaRestaurantAnalysisDashboard/Dashboard1?publish=yes)

---

## 🛠️ Tools & Skills Demonstrated

- **Excel** — Data cleaning, filtering, pivot tables, calculated columns
- **SQL (SQLite)** — Aggregations, GROUP BY, HAVING, CASE statements
- **Python** — Pandas, Matplotlib, Seaborn, EDA, data visualization
- **Tableau Public** — Interactive dashboard, filters, color formatting

---

## 👩‍💻 Author

 Ragha Akshaya | MCA Graduate |   
📍 Andhra pradesh India
