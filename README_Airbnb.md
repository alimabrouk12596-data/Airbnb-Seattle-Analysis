# 🏠 Airbnb Seattle — Full Market Analysis

![Python](https://img.shields.io/badge/Tool-Python%20%28Pandas%29-3776AB?style=flat&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Tool-Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)
![Listings](https://img.shields.io/badge/Listings-3%2C818-blue?style=flat)

## 📌 Overview

End-to-end market analysis of Seattle's Airbnb ecosystem, joining **3 real datasets** to uncover pricing patterns, occupancy trends, and seasonal demand cycles across **87 neighbourhoods**.

---

## 🔗 Live Dashboard

👉 **[View Interactive Dashboard](https://ali-data-analyst.netlify.app/airbnb_seattle_dashboard.html)**

---

## 📂 Datasets Used

| Dataset | Rows | Description |
|---------|------|-------------|
| `Listings.xlsx` | 3,818 | Property details, prices, host info, neighbourhoods |
| `Calendar.xlsx` | 1,048,575 | Daily availability & pricing for every listing |
| `Reviews.xlsx` | 84,849 | Guest reviews with dates |

> All 3 datasets joined on `listing_id` — Star Schema model

---

## 📊 Key Findings

| Insight | Detail |
|---------|--------|
| Highest priced ZIP | 98134 (SoDo) — $206.6/night avg |
| Peak occupancy month | January — 43.7% |
| Peak price month | July — $155/night avg |
| Most common listing | Entire home/apt — 66.6% |
| Best value bedroom | Studio earns more than 1BR ($103 vs $95) |
| Summer review spike | August 4.5× more reviews than February |

---

## 🗺️ Dashboard Sheets

| Sheet | Content |
|-------|---------|
| Price by ZIP Code | Bar chart — avg price per ZIP |
| Map by ZIP Code | Bubble map — geographic price distribution |
| Revenue for Year | Weekly price trends across top 6 ZIPs |
| Avg Price/Bedroom | Column chart — price by bedroom count |
| Bedroom Listings Count | Supply distribution + detail table |
| Dashboard | Full combined overview |

---

## 🛠️ Skills Demonstrated

- **Python (Pandas)** — Joining 3 datasets, occupancy calculation, weekly aggregation
- **Multi-dataset modeling** — Star schema: Listings × Calendar × Reviews
- **Geo analysis** — ZIP code pricing and mapping
- **Seasonality analysis** — Weekly & monthly trend detection
- **HTML/Chart.js** — Interactive dashboard

---

## 📁 Files

| File | Description |
|------|-------------|
| `Listings.xlsx` | Main listings dataset |
| `airbnb_seattle_dashboard.html` | Interactive dashboard |

---

## 👤 Author

**Ali Mabrouk Amin** — Data Analyst  
📧 alimabrouk12596@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/ali-mabrouk-524966164)  
🌐 [Portfolio](https://ali-data-analyst.netlify.app)
