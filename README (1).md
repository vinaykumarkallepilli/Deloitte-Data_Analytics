# 📊 Deloitte Data Analytics Virtual Experience

![Deloitte](https://img.shields.io/badge/Deloitte-Virtual%20Experience-86BC25?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgo=)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

---

## 🏢 About This Project

This repository contains my completed work for the **Deloitte Australia Data Analytics Virtual Experience Program** on Forage. The program simulates real-world data analyst tasks at Deloitte, working with manufacturing telemetry and employee equality data for the client **Daikibo Industrials**.

---

## 📁 Repository Structure

```
Deloitte-Data-Analytics/
│
├── Task-2-Telemetry-Analysis/
│   ├── daikibo-telemetry-data.json       ← Raw telemetry data (160,704 records)
│   ├── deloite_dashboard.pbix            ← Power BI dashboard file
│   └── dashboard-screenshot.png          ← Final dashboard screenshot
│
├── Task-5-Equality-Analysis/
│   ├── Task_5_Equality_Table.xlsx        ← Original file from Deloitte
│   └── Equality_Table_Updated.xlsx       ← Completed with Equality Class column
│
└── README.md
```

---

## ✅ Task 2 — Telemetry Data Analysis

### 📌 Background
Daikibo Industrials operates **4 factories** across the world:
| Factory | Location |
|---|---|
| Daikibo Factory Seiko | Osaka, Japan 🇯🇵 |
| Daikibo Factory Meiyo | Tokyo, Japan 🇯🇵 |
| Daikibo Berlin | Berlin, Germany 🇩🇪 |
| Daikibo Shenzhen | Shenzhen, China 🇨🇳 |

Each factory has **9 types of machines** sending a status message every **10 minutes** throughout May 2021 — totalling **160,704 records**.

### 🎯 Objective
Answer 2 key business questions:
1. Which factory had the **most machine downtime**?
2. Which **machine type** broke most often in that factory?

### 🛠️ Tools Used
- **Power BI Desktop** — data import, DAX formula, dashboard creation
- **JSON** — raw telemetry data format

### 📐 Methodology
- Imported JSON data into Power BI
- Created a calculated column `Unhealthy` using DAX:
```
Unhealthy = IF('daikibo-telemetry-data'[Column1.data.status] = "unhealthy", 10, 0)
```
- Built 2 interactive bar charts and linked them with cross-filtering
- Each unhealthy status = **10 minutes of downtime**

### 📊 Results

| Factory | Unhealthy Events | Downtime |
|---|---|---|
| 🔴 daikibo-factory-seiko | 48 | **480 minutes** |
| daikibo-shenzhen | 42 | 420 minutes |
| daikibo-factory-meiyo | 11 | 110 minutes |
| daikibo-berlin | 2 | 20 minutes |

### 🏆 Key Findings
- **Worst Factory → daikibo-factory-seiko** (480 minutes downtime)
- **Worst Machine → LaserWelder** (responsible for 100% of Seiko's downtime)

---

## ✅ Task 5 — Gender Pay Equality Analysis

### 📌 Background
Following internal complaints about gender inequality in salaries, Deloitte's Forensic Tech team generated an **Equality Score** for each job role across all Daikibo factories. The score ranges from **-100 to +100**, where **0 is ideal**.

### 🎯 Objective
Classify each role's equality score into one of 3 categories by adding an **Equality Class** column.

### 🛠️ Tools Used
- **Microsoft Excel** — formula creation and data classification

### 📐 Classification Formula
```excel
=IF(ABS(C2)<=10, "Fair", IF(ABS(C2)<=20, "Unfair", "Highly Discriminative"))
```

### 📊 Classification Rules

| Equality Class | Score Range | Color |
|---|---|---|
| 🟢 Fair | -10 to +10 | Green |
| 🟡 Unfair | -11 to -20 or +11 to +20 | Yellow |
| 🔴 Highly Discriminative | Beyond ±20 | Red |

### 🏆 Key Findings
- **Most senior roles (C-Level, VP, Director)** are Highly Discriminative
- **Junior Engineer roles** are the fairest across all factories
- Serious gender pay gap exists especially at **leadership levels**
- Only a small number of roles across all factories qualify as **Fair**

---

## 🧠 Skills Demonstrated

| Skill | Tool |
|---|---|
| Data Import & Transformation | Power BI |
| DAX Calculated Columns | Power BI |
| Interactive Dashboard Design | Power BI |
| Cross-filtering & Drill-down | Power BI |
| IF Formula & Classification | Excel |
| Data Analysis & Insight Generation | Excel + Power BI |
| Business Problem Solving | Both |

---

## 🎓 Certificate

**Program:** Deloitte Australia — Data Analytics Virtual Experience  
**Platform:** Forage  
**Status:** ✅ Completed

---

## 👤 Author

**Vinay Kumar Kallepilli**  
📧 Operations & Data Associate  
🔗 [GitHub](https://github.com/vinaykumarkallepilli)

---

*This project was completed as part of a virtual experience program and is intended for portfolio and learning purposes.*
