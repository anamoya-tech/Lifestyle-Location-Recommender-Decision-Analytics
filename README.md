# 🧭 Lifestyle Location Recommender — Decision Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Decision%20Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Advanced%20Measures-2E75B6?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-4CAF50?style=for-the-badge)
![UX](https://img.shields.io/badge/UX-Decision%20Flow-8E44AD?style=for-the-badge)

An end-to-end **Power BI decision analytics system** that recommends the best province to live in Spain based on user lifestyle preferences.

This project combines **data analytics, DAX modeling, UX design and explainable scoring logic** to transform a traditional dashboard into an interactive recommendation engine.

---

## 🔗 Live Dashboard

👉 [View the interactive Power BI dashboard](https://app.powerbi.com/links/QzaQIJAwhy?ctid=899789dc-202f-44b4-8472-a6d40f9eb440&pbi_source=linkShare&bookmarkGuid=a25d77c3-773f-437b-a5b2-ac2fd3c8101f)

> Access may depend on the Power BI sharing configuration.

---

## 📌 Project Overview

Choosing where to live is a complex decision. It involves balancing multiple lifestyle factors such as:

- Cost of living
- Climate
- Safety
- Leisure and social life
- Work-life balance

Most dashboards show data, but they do not directly support a decision.

This project solves that gap by building a **personalized recommendation system** that answers:

> **Which province in Spain best matches my lifestyle preferences?**

Instead of ranking locations by a generic quality-of-life score, the model evaluates the **fit between the user and each province**.

---

## 🎯 Business Problem

Relocation decisions involve multiple trade-offs.

A province can be affordable but have fewer leisure options.  
Another can offer excellent climate but have a higher cost of living.

The challenge is not simply identifying the “best” province overall.

The real challenge is identifying:

> **The best match for a specific user profile.**

This dashboard supports that decision by allowing users to:

1. Define their personal priorities
2. Receive a personalized recommendation
3. Understand why that recommendation was made
4. Evaluate the trade-offs before deciding

---

## 💡 Solution

The dashboard acts as a **decision-support system** built in Power BI.

It uses dynamic user inputs, province-level indicators and DAX-based scoring logic to calculate a personalized **Fit Score** for each province.

The result is a product-like experience where the user can change their preferences and instantly see how the recommendation changes.

---

## 🧠 What Makes This Project Different

| Traditional Dashboard | This Project |
|---|---|
| Shows data | Guides a decision |
| Static reporting | Dynamic recommendation |
| Generic insights | Personalized scoring |
| Descriptive analytics | Decision analytics |
| User interprets everything | Dashboard explains the outcome |

This project uses Power BI as a lightweight **decision intelligence tool**, not only as a reporting platform.

---

## 🏗️ Dashboard Structure

The report follows a clear 3-step decision journey:

```text
1. Decide       → Home
2. Understand   → Why
3. Validate     → Trade-offs
```

---

## 🟦 Page 1 — Home: Recommendation

**Goal:** Give the user an instant answer.

This page answers:

> **Where should I live?**

### Key Components

- 🏆 Best Match province
- 📊 Personalized Match Score
- ⭐ Match Quality indicator
- 🥈 Top 3 alternative provinces
- 🗺️ Dynamic map visualization
- 🎛️ User preference sliders

### Design Purpose

The Home page reduces cognitive load by focusing on one main message:

> “This is the best province for your lifestyle.”

The map is not just decorative. It works as a decision interface where each province is evaluated based on the user’s selected preferences.

---

## 🟨 Page 2 — Why: Explanation

**Goal:** Explain the recommendation clearly.

This page answers:

> **Why is this province recommended?**

### Key Components

#### 1. Driver Analysis

Shows which lifestyle factors contribute most to the recommendation.

Examples of drivers:

- Climate fit
- Leisure fit
- Safety fit
- Cost fit
- Work-life balance fit

#### 2. User vs Reality Comparison

Compares the user’s selected preferences with the actual province values.

This helps translate the scoring logic into a more intuitive explanation.

#### 3. Gap Analysis

Highlights where the province aligns with or fails against user expectations.

Positive gaps indicate strong fit.  
Negative gaps indicate weaknesses.

#### 4. Segmentation Context

Adds descriptive context such as:

- Region
- Cost category
- Lifestyle category
- Environment type

### Design Purpose

The Why page builds trust by making the recommendation explainable.

The user does not only see the result.  
They understand the reasoning behind it.

---

## 🟥 Page 3 — Trade-offs: Decision Validation

**Goal:** Help the user evaluate whether the recommendation is worth it.

This page answers:

> **What am I sacrificing if I choose this province?**

### Key Components

#### 1. Main Trade-off

A clear text insight summarizing the biggest weakness of the recommendation.

Example:

> Choosing this province may require sacrificing cost alignment.

#### 2. Negative Gap Analysis

Focuses only on the weakest factors.

This avoids noise and makes the decision risk clear.

#### 3. Top 1 vs Top 2 Comparison

Compares the best recommendation against the second-best alternative.

This helps the user understand why the recommended province wins and where the alternative may be stronger.

### Design Purpose

The goal of this page is not to show more data.

The goal is to support a confident final decision.

---

## 📸 Dashboard Preview

### Home — Recommendation

![Home page](docs/page1.png)

### Why — Explanation

![Why page](docs/page2.png)

### Trade-offs — Decision Validation

![Trade-offs page](docs/page3.png)

---

## ⚙️ How the Recommendation Engine Works

### 1. User Input

Users define their lifestyle preferences using sliders from 0 to 100:

- Cost importance
- Climate importance
- Safety importance
- Leisure importance
- Work-life balance importance

These inputs represent the user’s priorities.

---

### 2. Province Reality

Each province has measurable values for the same decision factors:

- Cost of living
- Climate
- Safety
- Leisure
- Work-life balance

The model compares what the user wants against what each province offers.

---

### 3. Fit Score Calculation

The recommendation is based on a personalized **Fit Score**.

Conceptually:

```text
Variable Fit = 1 - Distance between User Preference and Province Value

Final Fit Score = Weighted average of all variable-level fits
```

The model does not calculate the best province in absolute terms.

It calculates:

```text
Best Province = Highest Fit Score for the selected user profile
```

---

## 🧮 Analytical Model

The model was designed around a clean star schema to support stable filtering, scalable DAX and reliable recommendation logic.

### Core Modeling Decisions

#### 1. Stable Analytical Grain

The fact table was aggregated to one row per province.

```text
1 province = 1 row
```

This was a key modeling decision because recommendation logic requires a stable analytical grain.

---

#### 2. Fact Table

```text
Fact_LocationMetrics_Agg
```

Stores province-level metrics such as:

- Cost of living
- Climate score
- Safety score
- Leisure score
- Work-life balance score
- Other quality-of-life indicators

---

#### 3. Main Dimension

```text
Dim_Province_ES_PRO
```

Acts as the anchor dimension of the model.

It contains the main geographic and descriptive attributes used across the dashboard.

---

#### 4. User Preference Tables

The user input tables are intentionally disconnected from the model:

```text
Pref_Cost
Pref_Climate
Pref_Safety
Pref_Leisure
Pref_WorkLife
```

These tables do not filter the model directly.

Instead, they act as parameters inside DAX measures.

This enables real-time simulation and a product-like user experience.

---

## 🧠 DAX Logic

The project uses DAX not only for calculations, but to create a dynamic decision engine.

### Key DAX Concepts Used

- Dynamic user input through disconnected tables
- Normalized scoring logic
- Cost inversion logic
- Weighted Fit Score
- Nonlinear penalty to increase score differentiation
- Dynamic ranking
- Top 1 and Top 2 comparison
- Context-aware calculations
- Virtual tables
- Dynamic recommendation text

---

### Normalization

All user preferences and province metrics are normalized to a shared 0–1 scale.

This avoids comparing incompatible magnitudes and makes the scoring logic more reliable.

---

### Cost Inversion

Cost required special handling.

In raw form, a higher cost value means a province is more expensive.  
However, in the recommendation logic, a higher value should represent a better fit.

Therefore, cost was transformed so that:

```text
Higher value = More affordable
Lower value = Less affordable
```

---

### Nonlinear Penalty

A linear distance formula made many provinces appear too similar.

To solve this, the model applies a nonlinear penalty to amplify meaningful differences between provinces.

This improves the decision power of the ranking and makes the recommendation clearer.

---

### Context Control

A major challenge was ensuring that all visuals evaluated the Fit Score consistently.

The model uses DAX context management techniques such as:

- `CALCULATE()`
- `ALLSELECTED()`
- `TOPN()`
- `MAXX()`
- Virtual tables

This ensures that cards, rankings, maps and explanation visuals follow the same recommendation logic.

---

## 🎨 UX & Design Principles

The dashboard was designed as a decision product, not as a traditional BI report.

### Main UX Principles

- One page = one decision stage
- One visual = one question
- Minimal visual noise
- Clear visual hierarchy
- Dynamic storytelling
- Product-like interaction
- Explanations instead of raw metrics

---

### Color Semantics

Color is used consistently across the report:

- 🟢 Green = strong fit / positive contribution
- 🔴 Red = weakness / negative gap
- Neutral colors = context and structure

---

### Design Philosophy

```text
Reduce complexity → Explain the decision → Guide action
```

The objective is not to show more information.

The objective is to help the user decide faster and with more confidence.

---

## 📚 Project Documentation

- [Dashboard Design & Decision Process](Design/Dashboard_Design.md)
- [Data Model & DAX Decisions](Model_DAX/DataModel_DAX.md)

---

## 📂 Power BI File

The full Power BI report file is available in this repository:

[`LIFESTYLE_STUDY.pbix`](LIFESTYLE_STUDY.pbix)

It includes the data model, DAX measures, report pages and interactive recommendation logic.

---

## 📁 Repository Structure

```text
Lifestyle-Location-Recommender-Decision-Analytics/
│
├── README.md
├── LIFESTYLE_STUDY.pbix
│
├── docs/
│   ├── page1.png
│   ├── page2.png
│   └── page3.png
│
├── Design/
│   └── Dashboard_Design.md
│
└── Model_DAX/
    └── DataModel_DAX.md
```

---

## ✅ Key Features

- Personalized province recommendation
- Dynamic user preference sliders
- Real-time Fit Score calculation
- Top 3 alternative recommendations
- Interactive map
- Explainable recommendation logic
- Driver analysis
- User vs reality comparison
- Gap analysis
- Trade-off detection
- Top 1 vs Top 2 comparison
- Product-oriented UX design

---

## 🧩 Challenges Solved

### 1. Inconsistent Scores Across Visuals

Different visuals initially returned inconsistent recommendation scores due to filter context differences.

**Solution:**  
Used explicit DAX context control to ensure consistent evaluation across cards, rankings, map visuals and comparison charts.

---

### 2. User Sliders Not Affecting the Model Correctly

The What-if parameters needed to behave as dynamic user inputs instead of model filters.

**Solution:**  
Used disconnected preference tables and referenced them directly inside DAX measures.

---

### 3. Scores Were Too Flat

A basic linear distance formula produced rankings with little visible differentiation.

**Solution:**  
Applied nonlinear penalty logic to make meaningful differences clearer.

---

### 4. Region Mapping Issues

Some region mappings were inconsistent in the source structure.

**Solution:**  
Moved corrected region labels into the main province dimension instead of forcing unreliable joins through DAX.

---

## 🧠 Skills Demonstrated

### Power BI

- Interactive dashboard design
- Dynamic report navigation
- Map-based recommendation interface
- Decision-oriented storytelling
- KPI cards and ranking visuals
- Report page structure based on user decision flow

### DAX

- Dynamic ranking
- Context-aware measures
- Virtual tables
- Weighted Fit Score calculation
- Normalized scoring
- Top 1 vs Top 2 comparison
- Dynamic text outputs
- Filter context management

### Data Modeling

- Star schema
- Fact and dimension tables
- Disconnected What-if parameter tables
- Stable analytical grain: 1 province = 1 row
- Dimension-level data quality fixes

### Analytics & UX

- Recommendation logic
- Trade-off analysis
- Explainable scoring
- Product-oriented dashboard design
- Decision intelligence approach
- User-centered analytical storytelling

---

## 📌 Final Outcome

This project delivers a complete decision-support system that allows users to:

1. Define their lifestyle priorities
2. Identify the best matching province
3. Understand why it is recommended
4. Evaluate its weaknesses
5. Compare it with alternatives
6. Make a more informed relocation decision

The final result is not just a dashboard.

It is a **personalized location recommendation engine built in Power BI**.

---

## 🔮 Future Improvements

Potential next steps:

- Add predefined user profiles such as Student, Professional or Remote Worker
- Add multi-province comparison mode
- Add scenario simulation
- Include additional lifestyle indicators
- Improve explainability score
- Add data source documentation
- Publish a public demo version with anonymized or sample data

---

## 👤 Author

**Ana Moya Bustio**

Power BI | Data Analytics | Decision Intelligence

GitHub: [anamoya-tech](https://github.com/anamoya-tech)
