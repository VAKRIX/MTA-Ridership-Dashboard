# 🚇 MTA Ridership & Subway Performance Dashboard

**Graduation Project: DEPI (Digital Egypt Pioneers Initiative), Data Analysis Track**

An end-to-end analytics project that joins three separate MTA open datasets into one interactive Power BI dashboard. It tracks ridership recovery since 2020, shows when and where subway demand peaks, and measures on-time performance by line and division.

---

## 👥 Team

| Name |
| --- |
| Amr Elshamnhory |
| Mohamed Medany |
| Mohamed Mamdouh |
| Mohamed Shihata |
| Mohamed Fayed |

**Advisor:** Dr. Ahmed Abdellatif

---

## 📌 Problem Statement

Since 2020, New York City transit demand has fallen sharply and recovered unevenly, while subway punctuality has stayed under pressure. The MTA publishes this information in separate open datasets, so the full picture is hard to see. This project combines them into one clear view.

**Scope:** 5.99B rides (2020–2024) · 23 subway lines · 428 subway stations

## 🎯 Objectives

1. Track ridership recovery against pre-pandemic levels, by mode.
2. Find when and where subway demand peaks.
3. Measure on-time performance by line and division.
4. Deliver an interactive dashboard for decision-makers.

---

## 🖼️ Dashboard Preview

### Dashboard Overview
![Dashboard Overview](images/dashboard_overview.jpg)

### 1. MTA Overview
![MTA Overview](images/page1_mta_overview.jpg)

### 2. Ridership & Recovery
![Ridership and Recovery](images/page2_ridership_recovery.jpg)

### 3. Subway Travel Patterns
![Subway Travel Patterns](images/page3_travel_patterns.jpg)

### 4. Subway On-Time Performance
![Subway On-Time Performance](images/page4_on_time_performance.jpg)

---

## 🗂️ Data Sources

| # | Dataset | Records | Period | Content |
| --- | --- | --- | --- | --- |
| 01 | Hourly subway ridership | 1,048,575 rows | Sep 2023 – Jun 2024 (sample) | Patterns by hour, station, borough and fare |
| 02 | Daily ridership & recovery | 1,574 daily rows | Mar 2020 – Jul 2024 | Annual comparisons, daily totals, recovery by mode |
| 03 | Terminal on-time performance | 2,524 monthly rows | Jan 2020 – Jun 2024 | Monthly on-time rate by line, division and day type |

Source: MTA open data (NY Open Data portal).

---

## 🛠️ Tools & Workflow

- **Python (pandas):** first-look EDA. Checked all three files and found no missing values and no duplicate rows.
- **Power Query:** data cleaning and feature engineering.
- **Power BI & DAX:** data modeling, measures and the interactive dashboard.

### Data cleaning & feature engineering
- **Hourly file:** created `Date` and `Hour` from the timestamp, `payment_key` from payment method + fare class, and `Time Band` (Morning, Midday, Evening, Night).
- **On-time file:** created `Day Type` (1 = Weekday, 2 = Weekend).
- **Dimension tables:** `DIM_STATION`, `DIM_PAYMENT`, `DIM_LINE`, `DIM_MODE`.

---

## 🧩 Data Model (Star Schema)

![Data Model](images/data_model.png)

| Fact Table | Rows | Foreign Key |
| --- | --- | --- |
| Daily_comparison | 1,574 | Date |
| Daily_Recovery | 11,223 | Date, Mode |
| Subway_Hours | 1,048,575 | Date, station_complex_id, fare_class_category |
| Subway_Performance | 2,416 | Month, line |

| Dimension Table | Rows | Primary Key |
| --- | --- | --- |
| Calendar | 1,827 days | Date |
| DIM_MODE | 7 modes | Mode |
| DIM_PAYMENT | 10 categories | fare_class_category |
| DIM_STATION | 428 stations | station_complex_id |
| DIM_LINE | 24 lines | Line |

Dimensions filter facts, so every chart shares the same dates, stations, fares, lines and modes.

<!-- 👉 OPTIONAL: put a screenshot of your DAX measures here -->
<!-- ![DAX Measures](images/dax_measures.png) -->

---

## ❓ Business Questions

1. Which stations, boroughs and fare/payment categories dominate?
2. How have subway ridership and modal recovery progressed since 2020?
3. How do weekday and weekend ridership volumes differ?
4. How has subway on-time performance trended from 2020 to 2024?
5. Which divisions and lines drive the most delayed trips?
6. When do subway rides peak by hour and time band across day types?

---

## 🔍 Key Insights

**Ridership & recovery**
- Average daily subway ridership grew every year, reaching about **3.19M/day in 2024**.
- Subway recovery reached about **71%** of pre-pandemic levels in 2024, with a monthly high of **74.2%** in Nov 2023 after a collapse to **8.2%** in Apr 2020.
- Bridges & Tunnels (92.9%) and Access-A-Ride (82.8%) lead overall recovery. Metro-North (49.3%) and Staten Island Railway (37.6%) lag the most.
- Weekdays carry **62.9%** of daily ridership (2.78M/day) versus **37.1%** on weekends (1.64M/day).

**Travel patterns (hourly sample)**
- The PM rush (hours 16–18, 9.28M rides) is larger than the AM rush (hours 7–9, 5.89M rides).
- OMNY carries **50.5%** of rides versus 49.5% for MetroCard, a tipping point in the fare transition.
- Manhattan accounts for **57.0%** of sampled rides. Times Sq–42 St is #1 with 1.43M rides, and the top 5 stations make up 11.5% of volume.

**On-time performance**
- On-time rate fell from **88.6% (2020)** to **81.7% (2024)**.
- The A Division outperforms the B Division by 3.0–5.6 percentage points every year.
- Lowest-performing lines: A (73.6%), F (73.9%), C (74.1%), B (74.4%) and N (75.0%).

---

## ✅ Recommendations

1. **Fix rush-hour crowding.** Adjust schedules around the 7–9 AM and 4–6 PM peaks (peak at 5 PM).
2. **Fix the least reliable lines first.** Prioritize operational reviews on lines N, A, F, 6 and E.
3. **Support the modes that recovered least.** Buses and the Staten Island Railway are still far below pre-pandemic levels.

## ⚠️ Limitations

- The hourly file is a sample capped at 1,048,575 rows. It is not complete annual ridership.
- The three datasets have different time bounds (daily: Mar 2020 – Jul 2024, on-time: Jan 2020 – Jun 2024).
- Correlation is not causation. No schedule or work-zone data was used to explain on-time drops.

---

## 📁 Repository Structure

```
MTA-Ridership-Dashboard/
├── README.md
├── dashboard/
│   └── MTA_Dashboard.pbix
├── data/
│   ├── hourly_ridership.csv
│   ├── daily_recovery.csv
│   └── on_time_performance.csv
├── notebooks/
│   └── EDA.ipynb
├── presentation/
│   └── MTA_Presentation.pptx
└── images/
    ├── dashboard_overview.jpg
    ├── page1_mta_overview.jpg
    ├── page2_ridership_recovery.jpg
    ├── page3_travel_patterns.jpg
    ├── page4_on_time_performance.jpg
    └── data_model.png
```

## ▶️ How to Open the Dashboard

1. Download the repository (**Code → Download ZIP**).
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `dashboard/MTA_Dashboard.pbix`.
4. If Power BI asks for the data location, go to **Transform data → Data source settings** and point it to the `data/` folder.

---

## 🙏 Acknowledgments

Built as a graduation project under the **Digital Egypt Pioneers Initiative (DEPI)**, Data Analysis Track, with guidance from **Dr. Ahmed Abdellatif**.
