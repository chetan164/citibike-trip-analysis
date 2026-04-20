# citibike-trip-analysis
Exploratory Data Analysis on Citi Bike e-bike trip data using Python — uncovering ride patterns, station trends, and user behavior.EDA project analyzing Citi Bike trip data to explore usage patterns, membership behavior, and peak ride times using Pandas and Matplotlib. Python-based EDA on e-bike sharing data insights on trip duration, 
# 🚲 Exploratory Data Analysis on E-Bike (Citi Bike) Trip Data

> **Author:** Chetan Satpute  
> **Tool:** Python (Jupyter Notebook)  
> **Dataset:** Citi Bike Trip Data (`citibike_tripdata.csv`)

---

## 📌 Project Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** on Citi Bike e-bike trip data. The goal is to uncover meaningful patterns in bike usage — including when, where, and by whom bikes are used most — to help inform decisions around bike-sharing operations, user behavior, and fleet management.

---

## 🎯 Objectives

- Understand overall trip patterns (duration, frequency, timing)
- Compare usage behavior between **Customers** and **Subscribers**
- Analyze trip trends by **time of day**, **day of week**, and **month**
- Identify the **busiest stations** and **most popular routes**
- Examine **membership types** and their average trip durations
- Determine the **most and least used bikes** by Bike ID

---

## 📂 Dataset

| Field | Description |
|-------|-------------|
| `tripduration` | Duration of the trip (converted from seconds → minutes) |
| `starttime` | Start timestamp of the trip |
| `start station name` | Name of the starting station |
| `end station name` | Name of the ending station |
| `bikeid` | Unique identifier for each bike |
| `usertype` | Customer or Subscriber |
| `MEMBERSHIP_TYPE` | Type of membership plan (renamed from `name_localizedValue`) |

> ℹ️ **Note:** The dataset covers trips from the month of **May** only.

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation and aggregation |
| `numpy` | Numerical operations and conditional column creation |
| `matplotlib` | Data visualization (bar, pie, line charts) |
| `seaborn` | Enhanced statistical plotting |
| `datetime` | Time-based feature extraction |

---

## 🔍 Key Analysis Performed

### 🧹 Data Preprocessing
- Renamed `name_localizedValue` → `MEMBERSHIP_TYPE` for clarity
- Converted `tripduration` from seconds to minutes
- Extracted time-based features: `day_name`, `year`, `hour`, `month_name`
- Created derived columns:
  - `TYPE_OF_WEEK` → `WEEKDAY` or `WEEKEND`
  - `Time_of_Day` → `Morning`, `Afternoon`, `Evening`, `Night`

### 📊 Analytical Questions Answered

1. **What is the average trip duration overall?**
2. **Which are the top 3 busiest stations (start + end)?**
3. **Which are the least used stations?**
4. **What are the most popular routes (start → end)?**
5. **Who rides longer — Customers or Subscribers?**
6. **Which membership types have the highest average trip duration?**
7. **Which bikes are used the most/least?**
8. **When during the day are bikes used the most?**
9. **Do people ride more on weekdays or weekends?**
10. **How does trip count vary by month?**

---

## 📈 Visualizations

The notebook includes the following charts:

| Chart | Type | Insight |
|-------|------|---------|
| Avg Trip Duration by User Type | Bar | Customers vs Subscribers |
| Top 10 Most Used Bikes | Bar | Fleet utilization |
| Top 6 Most Used Bikes | Line | Usage trend across top bikes |
| Top 6 Memberships by Avg Duration | Bar | Membership-level behavior |
| Avg Duration Share by User Type | Pie | Customer vs Subscriber proportion |
| Avg Duration Share by Top 3 Memberships | Pie | Membership breakdown |
| Bike Usage by Time of Day (Count) | Bar | Peak hours analysis |
| Avg Trip Duration by Time of Day | Pie | When rides are longest |
| Avg Duration by Time of Day | Bar | Hourly behavior |
| Weekday vs Weekend Trip Count | Bar | Volume comparison |
| Weekday vs Weekend Avg Duration | Bar | Duration comparison |
| Monthly Trip Count | Bar | Seasonal trends |

---

## 💡 Key Insights

- **Customers ride longer on average** than Subscribers, suggesting casual riders take leisure trips while Subscribers use bikes for commuting.
- **Weekday trip counts are higher**, but **weekend average duration is longer** — people commute more often on weekdays but ride more leisurely on weekends.
- **Evening is the busiest time** of the day by trip count, aligning with post-work commute hours.
- A small set of stations account for a disproportionate share of all trips, indicating **hotspot zones** for operations.

---

## 🚀 About Running the Project

The analysis is built entirely in a Jupyter Notebook using Python. It requires standard data science libraries — `pandas`, `numpy`, `matplotlib`, and `seaborn` — which are commonly available in most Python environments. The notebook reads the Citi Bike trip dataset from a local path, so the CSV file needs to be available before running the cells. All steps from data cleaning to visualization are sequential and well-commented, making it easy to follow along or reproduce the results.

---

## 📁 Project Structure

```
ebike-eda/
│
├── Exploratory_Data_Analysis_on_E_Bike_(Chetan_satpute).ipynb   # Main notebook
├── citibike_tripdata.csv                                          # Dataset (not included)
└── README.md                                                      # Project documentation
```

---

## 🙋‍♂️ Author

**Chetan Satpute**  
📧 [Your Email]  
🔗 [LinkedIn Profile](https://linkedin.com/in/your-profile)  
🐙 [GitHub](https://github.com/your-username)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

⭐ *If you found this project helpful, feel free to give it a star!*

