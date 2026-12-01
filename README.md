# ✈️ Airline Flight Delay & Performance Analysis

## 📌 Project Overview
This project analyzes over 1 million airline flight records using Python to understand flight delays, cancellations, diversions, airline performance, and airport operations.

The objective is to identify operational patterns, evaluate airline punctuality, and generate actionable business recommendations.

## 🎯 Business Objectives
- Analyze overall flight performance.
- Compare airline-wise delays and on-time performance.
- Identify the busiest airports and flight routes.
- Analyze monthly flight and cancellation trends.
- Understand major contributors to flight delays.
- Identify routes and destination cities with higher average delays.

## 📊 Dataset Information
- Original flight records: 1,048,575
- Completed flights analyzed: 1,005,504
- Cancelled flights: 40,527
- Diverted flights: 2,544
- Time period represented: January–March

**Note:** The available dataset covers January to March only. It does not represent a full-year analysis.

## 🛠️ Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 🧹 Data Cleaning & Preparation
- Loaded flight, airline, and airport datasets.
- Merged airline names with flight records.
- Added origin and destination airport names and cities.
- Checked duplicate records and missing values.
- Separated cancelled and diverted flights from completed-flight analysis.
- Created a cleaned dataset for further analysis.

Missing arrival-delay values for cancelled and diverted flights were not replaced with zero.

## 📈 Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Flights | 1,048,575 |
| Completed Flights | 1,005,504 |
| Cancelled Flights | 40,527 |
| Diverted Flights | 2,544 |
| Cancellation Rate | 3.86% |
| Diversion Rate | 0.24% |
| Average Departure Delay | 11.24 min |
| Average Arrival Delay | 7.61 min |
| Average Taxi Out | 16.64 min |
| Average Taxi In | 7.55 min |

## 🔍 Key Insights

1. Southwest Airlines recorded the highest flight volume.
2. Alaska Airlines achieved the highest on-time arrival rate at 66.87%.
3. Frontier Airlines had the lowest on-time arrival rate at 42.68%.
4. February recorded the highest cancellation count.
5. March recorded the highest monthly cancellation rate at 5.37%.
6. Late aircraft delay was the largest contributor to recorded delay minutes.
7. Atlanta was the busiest origin and destination airport.
8. SFO–LAX was the busiest route in the analyzed dataset.
9. MCO–TTN had the highest average arrival delay among the analyzed routes with at least 100 flights.

## 💡 Business Recommendations

- Improve aircraft turnaround and scheduling to reduce late aircraft delays.
- Monitor airline punctuality and investigate consistently delayed operations.
- Review monthly cancellation trends and strengthen operational planning.
- Focus on high-delay routes and airports.
- Improve ground operations to reduce taxi-out time.
- Monitor both average delays and flight volumes before prioritizing routes.

## 📁 Project Files

- `Untitled4.ipynb` – Complete Python analysis notebook.
- `airline_data_part_1.csv.gz` to `airline_data_part_51.csv.gz` – Compressed cleaned dataset, split into 51 parts for easier storage and access.
## 📝 Conclusion

This project demonstrates how Python-based data analysis can help identify flight performance patterns, understand delay contributors, and support data-driven operational decisions.

The analysis covers more than one million flight records and provides insights into airline efficiency, cancellations, airport activity, and route performance.

---

**Project Type:** Data Analytics | Python | Exploratory Data Analysis
