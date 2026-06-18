# Attendance Dashboard - Power BI

## Overview

The Attendance Dashboard is an interactive Power BI solution designed to track, monitor, and analyze attendance data efficiently. It provides actionable insights into attendance patterns, absenteeism trends, and overall attendance performance through dynamic visualizations and key performance indicators (KPIs).

---

## Project Objectives

- Monitor attendance records in real-time.
- Analyze attendance trends over different time periods.
- Identify absenteeism patterns and low attendance rates.
- Compare attendance performance across departments, teams, or classes.
- Enable data-driven decision-making through interactive reports.

---

## Features

### Key Performance Indicators (KPIs)

- Total Attendance Records
- Total Present Days
- Total Absent Days
- Attendance Percentage
- Absenteeism Rate

### Interactive Visualizations

- Attendance Trend Analysis
- Present vs Absent Distribution
- Attendance by Department/Class
- Monthly Attendance Performance
- Individual Attendance Tracking
- Dynamic Filters and Slicers

### Filters Available

- Date Range
- Month & Year
- Department/Class
- Employee/Student Name
- Attendance Status

---

## Dataset Information

The dashboard is built using attendance data containing the following fields:

| Column Name | Description |
|------------|-------------|
| Date | Attendance Date |
| ID | Unique Employee/Student Identifier |
| Name | Employee/Student Name |
| Department/Class | Department or Class Name |
| Attendance Status | Present, Absent, or Late |
| Attendance Percentage | Calculated Attendance Percentage |

---

## Key Metrics

### Attendance Percentage

```text
Attendance Percentage =
(Number of Days Present / Total Working Days) × 100
```

### Absenteeism Rate

```text
Absenteeism Rate =
(Number of Days Absent / Total Working Days) × 100
```

---

## Tools & Technologies Used

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel / CSV
- Data Modeling

---

## Dashboard Insights

This dashboard helps stakeholders:

- Track overall attendance performance.
- Identify employees/students with low attendance.
- Analyze attendance trends over time.
- Detect recurring absenteeism patterns.
- Compare attendance across departments or classes.
- Improve workforce or academic attendance management.

---

## Project Structure

```text
Attendance-Dashboard/
│
├── Attendance_Dashboard.pbix
├── Dataset.xlsx
├── README.md
└── Screenshots/
    ├── Dashboard_Overview.png
    └── Attendance_Analysis.png
```

---

## Getting Started

### Prerequisites

- Power BI Desktop installed on your system.

### Steps

1. Clone this repository.

```bash
git clone https://github.com/yourusername/Attendance-Dashboard.git
```

2. Open `Attendance_Dashboard.pbix` in Power BI Desktop.

3. Refresh the dataset if required.

4. Explore the dashboard using filters and slicers.

---

## Dashboard Preview

> Add screenshots of your dashboard in the `Screenshots` folder and display them here.

```markdown
![Dashboard Overview](Screenshots/Dashboard_Overview.png)
```

---

## Future Enhancements

- Predictive Attendance Analytics
- Automated Attendance Alerts
- Real-Time Attendance Monitoring
- Mobile-Friendly Dashboard Design
- HRMS/ERP Integration
