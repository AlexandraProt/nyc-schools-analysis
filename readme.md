# 🏫 NYC Schools Data Analysis & Cleaning Project  

## 📌 Overview  
This repository contains a collection of projects focused on analyzing and cleaning datasets from the **New York City public school system**.  

It integrates work on:  
1. SAT Results Cleaning & Outlier Removal  
2. Brooklyn School Data Analysis  
3. NYC School Incidents Analysis  
4. General NYC Schools Demographics & Performance Analysis  

🎯 The goal is to produce high-quality, cleaned datasets and insightful analytics to better understand school performance, demographics, and safety across NYC boroughs.  

---

## 📊 Datasets & Data Cleaning  

### 1️⃣ SAT Results Cleaning & Outlier Removal  
**Source:** NYC Public High Schools SAT Scores Dataset  

**Cleaning Steps:**  
- Renamed columns to consistent `snake_case`.  
- Removed irrelevant or duplicate columns (`sat_critical_readng_avg_score`, `internal_school_id`, `contact_extension`).  
- Converted percentages (graduation & attendance rates) from `"85%"` → numeric values.  
- Replaced missing values with `NaN` instead of dropping rows.  
- Removed statistical outliers using the **IQR method** for:  
  - `sat_critical_reading`  
  - `sat_math`  
  - `sat_writing`  
  - `graduation_rate`  
  - `attendance_rate`  

**Before vs. After Cleaning:**  

| Metric            | Before Cleaning | After Cleaning |
|-------------------|-----------------|----------------|
| Total Rows        | 450             | 437            |
| SAT Critical Read | 180–900         | 200–800        |
| SAT Math          | 180–950         | 200–800        |
| SAT Writing       | 150–920         | 200–800        |
| Graduation Rate % | 0–150%          | 50–100%        |
| Attendance Rate % | 0–140%          | 60–100%        |

**Final Schema:**  

| Column              | Type   | Description                     |
|---------------------|--------|---------------------------------|
| dbn                 | TEXT   | Unique school code              |
| school_name         | TEXT   | School name                     |
| sat_critical_reading| INT    | Avg score (200–800)             |
| sat_math            | INT    | Avg score (200–800)             |
| sat_writing         | INT    | Avg score (200–800)             |
| graduation_rate     | FLOAT  | % graduated (0–100)             |
| attendance_rate     | FLOAT  | % attendance (0–100)            |
| academic_tier_rating| INT    | School tier (1–4, nullable)     |

---

### 2️⃣ Brooklyn School Data Analysis  
**Objective:** Analyze Brooklyn high schools for performance and enrollment trends.  

**Key Steps:**  
- Filtered dataset for Brooklyn schools only.  
- Normalized column names.  
- Counted **unique schools** and **Grade 9 entry offerings**.  
- Summarized **average student count per borough**.  
- Created **bar charts** showing school distribution by borough.  

**Insights:**  
- Brooklyn has the **highest number of schools**.  
- Many Brooklyn schools offer **Grade 9 entry**.  
- Enrollment varies significantly between boroughs.  

---

### 3️⃣ NYC School Incidents Analysis  
**Objective:** Understand incident patterns in NYC schools.  

**Data Cleaning:**  
- Standardized column names (lowercase, underscores).  
- Used formulas for quick cleaning:  
  ```excel
  =LOWER(REGEXREPLACE(SUBSTITUTE(A1," ","_"),"[^a-z0-9_]",""))
  ```

**Analysis Performed:**
- Counted total & unique schools.
- Summed incident types (major_n, oth_n, nocrim_n, prop_n, vio_n).
- Found the most frequent incident type.
- Calculated % of incidents in the Bronx.
- Built pivot tables & borough-level charts.

**Insights:**
- Bronx shows higher incident rates compared to its number of schools.
- Some schools reported zero incidents — possible underreporting.
- Certain years had spikes in specific incident types.

---

### 4️⃣ General NYC Schools Analysis (PostgreSQL + Python)
Focus: Demographics & performance queries.

**Key Analysis:**
- Count schools by borough:
```sql
SELECT borough, COUNT(*) AS school_count
FROM nyc_schools.high_school_directory
GROUP BY borough;
```
- Avg % of English Language Learners (ELL) by borough.
- Joined datasets on dbn to merge demographics with SAT performance.

---

## 🛠 Technologies Used
- Python 3.x: Pandas, Matplotlib, Seaborn, SQLAlchemy
- PostgreSQL: Structured storage & querying
- Google Sheets: Quick data cleaning & transformations
- Jupyter Notebook: Interactive analysis & visualization

---

## 🚀 How to Run

1. Clone repository:  
```bash
git clone https://github.com/your-username/nyc-schools-analysis.git
cd nyc-schools-analysis
```
2. Create virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate     # Mac/Linux
venv\Scripts\activate        # Windows
```
3. Install dependencies:
```bash
pip install -r requirements.txt
```
4. Explore data in Jupyter Notebook or run scripts:
```bash
jupyter notebook
```

## 📈 Example Outputs  
- Charts: school counts per borough, incident distributions, SAT score histograms.  
- Tables: borough-level summaries, top schools by performance, outlier-free SAT results.  

## 📌 Why This Project Matters  
This project ensures **data integrity** for NYC school performance analysis.  
It provides actionable insights for policymakers and educators, helping identify trends in student outcomes, school safety, and demographics.  

## 🔮 Future Improvements  
- Automate cleaning workflows using Python & Google Apps Script.  
- Build dashboards with Tableau or Power BI.  
- Integrate with BigQuery for large-scale queries.  
- Apply predictive modeling for performance forecasting.  

## 📜 License  
This project is licensed under the **MIT License**.
