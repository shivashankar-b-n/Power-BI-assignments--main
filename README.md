# 📊 Power BI Assignments & Dashboards — Complete Repository

## 🧩 Overview
This repository contains **Assignments 1–10** developed using **Microsoft Power BI Desktop**, focusing on data connection, cleaning, modeling, and visualization.  
Each assignment demonstrates a key skill in **Business Intelligence (BI)** and **Data Visualization**, progressing from basic data import to complete interactive dashboards.

All source assignment documents (`ASSISGNMENT-1` → `ASSISGNMENT-5`) and `.pbix` project files (`Assignment-6` → `Assignment-10`) are included.

---

## 📁 Repository Structure
```
/ (root)
├── README.md
├── docs/
│   ├── ASSISGNMENT-1.docx
│   ├── ASSISGNMENT-2.docx
│   ├── ASSISGNMENT-3.docx
│   ├── ASSISGNMENT-4.docx
│   └── ASSISGNMENT-5.docx
├── pbix/
│   ├── Assignment-6.pbix
│   ├── Assignment-7.pbix
│   ├── Assignment-8.pbix
│   ├── Assignment-9.pbix
│   └── Assignment-10.pbix
├── data/
│   └── (Excel / CSV data sources used)
└── LICENSE
```

---

## 🚀 Objective
To analyze business datasets, clean and transform raw data using **Power Query**, build KPIs using **DAX**, and visualize insights using **interactive Power BI dashboards**.

---

## 🧠 Tools & Technologies
| Tool | Purpose |
|------|----------|
| **Power BI Desktop** | Data modeling & dashboard visualization |
| **Power Query** | Data cleaning & transformation |
| **DAX (Data Analysis Expressions)** | KPI measures and calculated fields |
| **Excel / CSV** | Data sources |
| **GitHub** | Version control & collaboration |

---

## 📘 Assignments Summary & Analysis

### 🟢 **Assignment 1 — SkyData Basic Report**
**Objective:** Connect Excel file → Hide unwanted fields → Create Table visualization → Save as `SkyData.pbix`  
**Steps Performed:**
1. Connected Excel to Power BI Desktop.  
2. Hid columns like *Category ID* and *Origin State*.  
3. Created a **Table visual** grouped by `Customer Name`, showing `Revenue`, `Total Miles`, and `Trip Type`.  
4. Saved and formatted table layout.

**Visuals:**  
- Table: `Customer Name` | `Revenue` | `Total Miles` | `Trip Type`

**Enhancements Suggested:**  
✅ Add KPI Cards (Total Revenue, Total Miles)  
✅ Format currency and thousand separators.

---

### 🟡 **Assignment 2 — Sky Transport Dashboard**
**Objective:** Build dashboard analyzing transport KPIs and trip data.  
**Key Metrics:**  
- Total Miles  
- Total Revenue  
- Total Cost  

**Visuals Included:**
- Cards for KPIs  
- Bar Chart: *Revenue vs Miles by State/City*  
- Donut Chart: *% Trips by State*  
- Stacked Bar: *Trips by Trip Type*  
- Combo Chart: *Revenue vs Miles*  

**Power BI Skills Demonstrated:**
- Aggregation
- Conditional Formatting
- Data Filters (Slicers for Trip Type / State / City)

---

### 🔵 **Assignment 3 — Data Cleaning using Power Query**
**Dataset:** Richest People Dataset  
**Objective:** Clean “Wealth” column from `$120 billion` → `120`  

**Transformations Done:**
1. Replace values: remove `$` and `billion`.  
2. Change data type → Whole Number.  
3. Created Bar Chart visual: *Person Name* vs *Wealth*.

**Enhancements:**  
✅ Create calculated column `Wealth_in_USD = [Wealth] * 1,000,000,000`.  
✅ Format as currency.

---

### 🟠 **Assignment 4 — Advanced Sky Transport Dashboard**
**Goal:** Build complete Power BI dashboard for Sky Transport with key KPIs.  

**Metrics Created:**
- Total Miles  
- Total Revenue  
- Total Cost  
- Revenue per Mile  
- Revenue Miles %  

**Visuals Used:**
| Visual Type | Description |
|--------------|--------------|
| Card | Total Revenue / Miles / Cost |
| Combo Chart | Revenue vs Miles by State |
| Table | Revenue vs Miles by City |
| Donut | % Trips by State |
| Stacked Bar | Total Trips vs Trip Type |

**DAX Used:**
```DAX
TotalRevenue = SUM(Data[Revenue])
TotalMiles = SUM(Data[Total Miles])
RevenuePerMile = DIVIDE([TotalRevenue], [TotalMiles])
RevenueMilesPct = DIVIDE([RevenueMiles], [TotalMiles], 0)
```

---

### 🟣 **Assignment 5 — Conditional Columns (Sales Range)**
**Objective:** Use Power Query to create custom bins for Sales and Product Categories.  

**Steps Done:**
- Added Conditional Column `Sales Range`:
  - `<= 100` → “Less 100”  
  - `1001–5000` → “1001 to 5000”  
  - `5001–10000` → “5001 to 10000”  
  - `10001–25000` → “10001 to 25000”  
  - `> 25000` → “Above 25000”  

- Added `Product Infra`:
  - If *Product Category = Furniture* → “Office Infra”  
  - Else → “Non-Office Infra”  

**Visuals:**  
Table → `State`, `Sales Range`, `Revenue`, `Product Infra`.

---

### 🟤 **Assignments 6–10 — Power BI Dashboards**
The `.pbix` files (`Assignment-6.pbix` to `Assignment-10.pbix`) represent completed dashboards for various case studies and KPIs built upon previous data models.

**Contents:**
- **Assignment-6.pbix:** Transport dashboard (extended)  
- **Assignment-7.pbix:** Sales performance dashboard  
- **Assignment-8.pbix:** Customer insights analysis  
- **Assignment-9.pbix:** Profit & cost KPI report  
- **Assignment-10.pbix:** Final consolidated dashboard  

Each `.pbix` includes:
- **Data model relationships**
- **Custom DAX measures**
- **Interactive filters & slicers**
- **KPI cards, bar charts, pie charts, and line graphs**

---

## 📈 Data Model Summary
| Table | Description | Key Fields |
|--------|--------------|------------|
| SkyTransport | Transport trip records | Customer, State, Revenue, Miles, Cost |
| Sales | Product & sales data | Product Category, Revenue, Quantity |
| RichestPeople | Wealth dataset | Person Name, Wealth, Source |
| Calendar | Date dimension (for trends) | Date, Month, Year |

---

## ⚙️ Power BI Features Demonstrated
✅ Power Query Editor (Cleaning, Transformation)  
✅ Conditional Columns  
✅ Aggregations & Summaries  
✅ Calculated Columns and DAX Measures  
✅ KPI & Card Visuals  
✅ Bar, Column, Combo, and Donut Charts  
✅ Dashboard Formatting (Theme, Fonts, Alignment)  
✅ Filters, Slicers, and Drill-through

---

## 💡 Key Learnings
- Data transformation is the foundation for accurate BI reporting.  
- DAX measures help maintain consistency and reusability.  
- Visual storytelling simplifies business communication.  
- Dashboard design aesthetics improve readability and decision-making.

---

## 🧮 Example KPI DAX Measures
```DAX
Total Revenue = SUM(Sales[Revenue])
Total Cost = SUM(Sales[Cost])
Profit = [Total Revenue] - [Total Cost]
Profit Margin % = DIVIDE([Profit], [Total Revenue], 0)
Average Revenue per Trip = AVERAGE(SkyTransport[Revenue])
```

---

## 🎨 Dashboard Design Tips
- Maintain consistent color palette.  
- Use proper titles and labels.  
- Format numbers (e.g., ₹ 1.25 Cr instead of 12500000).  
- Add slicers for dynamic filtering.  
- Use “Themes” for brand consistency.

---

## 🧾 How to Use This Repository

### 1️⃣ **Open PBIX Files**
- Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).  
- Open any `.pbix` file from the `pbix/` folder.

### 2️⃣ **Explore the Data Model**
- Click on **Model View** → review relationships.  
- Go to **Transform Data** → check cleaning steps.

### 3️⃣ **Customize**
- Update data sources (if Excel/CSV files are missing).  
- Refresh the dashboard using **Home → Refresh**.

---

## 💻 GitHub Setup

```bash
git init
git add .
git commit -m "Initial commit - Power BI Assignments 1–10"
git branch -M main
git remote add origin https://github.com/<your-username>/PowerBI-Assignments.git
git push -u origin main
```

---

## 📜 License
This project is licensed under the **MIT License** — you are free to use and modify it for educational or personal use.

---

## 👤 Author
**Name:** Shivashankar B N  
**Role:** Data Analyst / Power BI Developer  
**Email:** shivabn702@gmail.com  
**LinkedIn:** [linkedin.com/in/shivashankar-b-n](#)

---

## ⭐ Acknowledgment
Thanks to instructors and mentors guiding Power BI skill development through real-world datasets and assignments.  
These projects showcase a progression from basic data loading to professional dashboard creation.

---

✅ **End of README — Fully Combined and Ready for GitHub Upload**
