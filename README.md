# 🏨 Hotel Management Analytics | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-143D35?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-39876F?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Hospitality-C6A66D?style=for-the-badge)

## 📌 Project Overview

Hotel Management Analytics is an end-to-end Business Intelligence 
project developed using Microsoft Power BI to analyze hotel bookings,
revenue, guest behavior, stay performance, workforce management
and operational efficiency.

The project transforms raw hospitality data into meaningful business
insights through five interactive dashboards, enabling management
to make informed, data-driven decisions.

---

## 🏢 Business Context

The hospitality industry generates large volumes of data related to
hotel reservations, guest preferences, staff performance and daily
operations.

Without a centralized analytical solution, hotel management may
struggle to identify revenue opportunities, customer behavior,
booking patterns and operational challenges.

This project provides a consolidated view of hotel performance
through interactive visualizations and key performance indicators.

---

## ❓ Problem Statement

Hotel management needs an effective analytical solution to:

- Monitor booking and revenue performance.
- Identify high-performing hotel properties.
- Understand guest preferences and loyalty patterns.
- Analyze cancellations and no-shows.
- Evaluate workforce performance.
- Identify operational challenges and service improvement opportunities.

---

## 🎯 Project Objectives

- Analyze overall hotel revenue and booking performance.
- Identify monthly booking trends and customer demand.
- Evaluate booking channel performance.
- Analyze geographical booking distribution across India.
- Understand guest segmentation and loyalty behavior.
- Monitor completed stays, cancellations and no-shows.
- Evaluate staff availability and department distribution.
- Identify opportunities to improve operational efficiency.

---

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures and KPI calculations |
| Data Modeling | Establishing table relationships |
| CSV | Source datasets |
| Shape Map | Geographical analysis |
| Interactive Slicers | Dynamic report filtering |

---

## 📂 Dataset Overview

The project uses six interconnected datasets containing
7,045 records across different business entities.

| Dataset | Records | Description |
|---|---:|---|
| Bookings | 2,800 | Booking dates, channels, nights and amounts |
| Guests | 350 | Guest profiles, types and loyalty tiers |
| Hotels | 25 | Hotel properties and locations |
| Rooms | 600 | Room categories and pricing |
| Staff | 70 | Employee details, ratings and departments |
| Stays | 3,200 | Stay status, duration and service requests |
| **Total** | **7,045** | **Six related datasets** |

The total represents the combined number of dataset records,
not unique transactions.

---

## 📊 Key Performance Indicators

| KPI | Overall Value |
|---|---:|
| Total Revenue (Booking Amount) | 45,823,178.73 |
| Total Bookings | 2,800 |
| Average Booking Value | 16,365.42 |
| Total Nights Booked | 9,290 |
| Average Nights per Booking | 3.32 |
| Total Hotels | 25 |
| Total Guests | 350 |
| Total Rooms | 600 |
| Total Stay Records | 3,200 |
| Total Staff | 70 |
| Active Staff | 63 |
| Inactive Staff | 7 |
| Active Staff Rate | 90% |
| Total Problem Cases | 1,022 |
| Problem Rate | Approximately 32% |
| No-Show Rate | Approximately 17% |
| Average Service Requests | 0.73 |

> Revenue represents the booking amount reported in the dashboard
> and does not necessarily represent realized revenue from
> completed stays.

---

## 📈 Dashboard Previews

### 1️⃣ Booking & Revenue Analysis

![Booking and Revenue Analysis](./bookings.png)

This dashboard provides an overview of hotel booking performance,
revenue generation and geographical booking distribution.

#### Key Metrics

- Total Bookings: **2,800**
- Total Revenue: **45.82 Million**
- Average Booking Value: **16.37K**
- Average Nights per Booking: **3.32**
- Total Nights Booked: **9,290**

#### Key Insights

- Website emerged as the leading booking channel,
  contributing **35.14%** of total bookings.
- Mobile applications contributed **31.25%** of bookings.
- Website and mobile applications together accounted for
  **66.39%** of total bookings.
- May recorded the highest displayed monthly booking count
  of **316 bookings** across the available years.
- StayPoint Mumbai Grand recorded the highest booking count
  with **224 bookings**.
- An interactive India Shape Map highlights state-wise
  booking distribution.

---

### 2️⃣ Guest & Loyalty Analysis

![Guest and Loyalty Analysis](./guests.png)

This dashboard focuses on customer segmentation,
repeat guest behavior, loyalty programs and guest revenue.

#### Key Features

- Total and repeat guest analysis.
- Repeat guest rate.
- Guest-wise revenue contribution.
- Individual vs corporate guest analysis.
- Loyalty-tier revenue analysis.
- Interactive city slicer.

#### Key Insights — Coimbatore

- The selected city contains **15 guests**.
- All 15 guests are classified as repeat guests
  by the dashboard measure.
- Individual guests accounted for **73.33%** of guests.
- Corporate guests accounted for **26.67%**.
- Individual guests generated approximately **1.393 Million**
  in booking revenue.
- Guests without a loyalty tier contributed the highest
  displayed revenue among loyalty categories.

---

### 3️⃣ Stay Performance Analysis

![Stay Performance Analysis](./stays.png)

This dashboard evaluates hotel stay outcomes,
cancellation patterns, no-shows and stay duration.

#### Key Metrics — 2024

| Metric | Value |
|---|---:|
| Total Stays | 1,012 |
| Completed Stays | 669 |
| Cancelled Stays | 155 |
| No-Shows | 167 |
| In-Progress Stays | 21 |
| Average Stay Duration | 54.42 Hours |

#### Stay Status Distribution

| Status | Percentage |
|---|---:|
| Checked-out | 66.11% |
| Cancelled | 15.32% |
| No-show | 16.50% |
| In-progress | 2.08% |

#### Key Insights

- Approximately **66.11%** of stay records were
  successfully checked out.
- Cancellations and no-shows together represented
  approximately **31.82%** of stay records in 2024.
- StayPoint Mumbai Residency recorded the highest
  stay count in the selected year.
- Monthly stay trends help identify changes in hotel demand.

---

### 4️⃣ Staff & Hotel Performance

![Staff and Hotel Performance](./staff.png)

This dashboard evaluates workforce distribution,
staff availability, hotel revenue and operational performance.

#### Key Metrics

- Total Staff: **70**
- Active Staff: **63**
- Inactive Staff: **7**
- Active Staff Rate: **90%**

#### Department Distribution

| Department | Total Staff |
|---|---:|
| Housekeeping | 22 |
| Front Desk | 21 |
| Concierge | 14 |
| Guest Services | 8 |
| Maintenance | 5 |

#### Key Insights

- Housekeeping is the largest department with 22 employees.
- Front Desk is the second-largest department with 21 employees.
- StayPoint Mumbai Grand generated the highest displayed
  hotel revenue of approximately **3.77 Million**.
- StayPoint Mumbai Residency was identified as the hotel
  with the most problem cases.
- Hotel-wise cancellation rates help identify properties
  requiring further operational review.

---

### 5️⃣ Operational Intelligence

![Operational Intelligence](./operations.png)

This dashboard provides a consolidated view of operational
challenges, service requests and detailed hotel performance.

#### Key Metrics

| Metric | Value |
|---|---:|
| Total Problem Cases | 1,022 |
| Problem Rate | Approximately 32% |
| No-Show Rate | Approximately 17% |
| Average Service Requests | 0.73 |

#### Key Features

- Operational problem monitoring.
- No-show rate analysis.
- Service request analysis.
- Detailed staff performance table.
- Hotel-wise booking and revenue comparison.
- Average booking value analysis.

#### Key Insights

- The report identified 1,022 problem cases.
- The overall problem rate highlights opportunities
  for operational improvement.
- Detailed performance tables enable hotel-level
  and workforce-level comparisons.
- Cancellation and no-show analysis can support
  improved reservation management.

> Dashboard Filter Context:
> The guest dashboard is filtered to Coimbatore,
> while the stay dashboard is filtered to 2024.
> These selected results should not be interpreted
> as overall dataset totals.

---

## 💡 Key Business Insights

| Business Area | Finding |
|---|---|
| Revenue | Total booking amount exceeded 45.82 Million |
| Booking Demand | 2,800 bookings across 25 hotels |
| Booking Channels | Digital channels contributed 66.39% of bookings |
| Hotel Performance | Mumbai Grand led the displayed revenue ranking |
| Guest Behavior | Individual guests dominated the selected Coimbatore view |
| Workforce | 90% of staff members were active |
| Operations | Approximately 32% overall problem rate |
| No-Shows | Approximately 17% overall no-show rate |

---

## 🚀 Business Recommendations

### Improve Digital Booking Experience

Optimize website and mobile application booking experiences,
as these channels generate the majority of reservations.

### Reduce Cancellations and No-Shows

Introduce automated booking reminders, confirmation systems
and review cancellation policies.

### Strengthen Guest Loyalty

Develop targeted promotions, personalized offers and
loyalty enrollment strategies.

### Improve Hotel Operations

Investigate properties with higher problem counts
and cancellation rates to identify improvement opportunities.

### Optimize Workforce Management

Evaluate department-level staffing requirements alongside
booking demand and service requests.

### Improve Revenue Performance

Compare high-performing and low-performing hotel properties
to identify opportunities for revenue improvement.

---

## ⚙️ Project Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Cleaning]
    B --> C[Data Transformation]
    C --> D[Data Modeling]
    D --> E[DAX Measures]
    E --> F[Dashboard Development]
    F --> G[Business Insights]
    G --> H[Business Recommendations]
```

---

## 🧠 Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- Relational Data Modeling
- DAX Measures and Calculations
- KPI Development
- Interactive Dashboard Development
- Business Intelligence
- Customer Segmentation
- Geographical Data Visualization
- Revenue and Operational Analysis
- Data Storytelling
- Business Problem Solving

---

## 📁 Repository Structure

```text
Hotel-Management-Analytics-Power-BI/
│
├── POWER_BI_HOTEL_MAN_PROJECT.pbix
│
├── bookings.csv
├── guests.csv
├── hotels.csv
├── rooms.csv
├── staff.csv
├── stays.csv
│
├── bookings.png
├── guests.png
├── stays.png
├── staff.png
├── operations.png
│
└── README.md
```

---

## ▶️ How to Explore the Project

1. Download the Power BI (.pbix) project file.
2. Download the six supporting CSV datasets.
3. Open the project using Microsoft Power BI Desktop.
4. Update the data source paths in Power Query if required.
5. Refresh the report.
6. Explore all five interactive dashboards.
7. Use the available slicers to filter and analyze the data.

---

## 📌 Project Conclusion

This project demonstrates how Business Intelligence and
Data Analytics can transform raw hospitality data into
meaningful and actionable business insights.

By combining revenue analysis, customer segmentation,
stay performance, workforce management and operational
monitoring, the dashboard provides a comprehensive view
of hotel business performance.

The insights can support better decision-making,
improved customer experiences and operational efficiency.

---

## 👨‍💻 Author

**Mohammed Ibraheem**

Aspiring Data Analyst

Python | SQL | Excel | Power BI | Data Analytics

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ibraheem-cell)

---

⭐ If you find this project useful, feel free to star
the repository and share your feedback.

**Thank you for visiting my project!**
