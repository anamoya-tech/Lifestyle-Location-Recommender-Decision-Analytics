[LIFESTYLE_DAX_MODEL.md](https://github.com/user-attachments/files/29456210/LIFESTYLE_DAX_MODEL.md)

# 🧮 Data Modeling & DAX Decisions — Lifestyle Recommender

## 🎯 Purpose of the Analytical Model

The goal of the model was not to build a descriptive report, but a **decision engine** capable of recommending the best province in Spain based on a user’s lifestyle preferences.

This required moving beyond static reporting and designing a model that could:

- accept dynamic user inputs
- evaluate multiple provinces in real time
- calculate a personalized fit score
- explain both strengths and weaknesses transparently

---

# 🧩 1. DATA MODELING DECISIONS

## ✅ Star Schema as the Core Structure

The data model was intentionally designed using a **star schema**, because the project needed:

- clean filtering behavior
- strong performance
- scalable DAX measures
- a clear separation between descriptive attributes and measurable facts

---

## 🔴 Fact Table

### `Fact_LocationMetrics_Agg`

The central fact table stores province-level metrics such as:

- cost of living
- climate
- safety
- leisure
- work-life balance
- and other quality-of-life indicators

### Key decision:
The fact table was aggregated to **one row per province**.

### Why this mattered:
At earlier stages, multiple rows per province created ambiguity in DAX calculations and caused measures to behave inconsistently.

💡 Final decision:
> A recommendation engine needs a stable grain.  
> In this project, the correct grain is:
>
> **1 province = 1 row**

---

## 🟢 Main Dimension

### `Dim_Province_ES_PRO`

This became the **anchor dimension** of the model.

It contains:
- Province name
- Province ID
- Region ID
- geographic and descriptive fields

### Why it matters:
All recommendation logic revolves around the selected or top-ranked province.

---

## 🟡 Region Dimension

### `Dim_Region_ES_PRO`

Originally intended as a linked descriptive dimension.

### Issue identified:
The region logic became unreliable because the `RegionID` mapping in source data was not consistent across all provinces.

### Modeling decision:
Instead of forcing unreliable joins in DAX, the correct solution was to bring the final region label directly into the province dimension.

💡 Key principle:
> If an attribute is needed repeatedly as part of a main business entity, it should live in the main dimension whenever possible.

This led to the creation of a fixed region field inside the province dimension.

---

## 🔵 Location Profile Dimension

### `Dim_LocationProfile_ES_PRO`

Used for attributes such as:
- lifestyle category
- cost category
- environment type

### Modeling observation:
The relationship with the core province logic was not stable enough for direct analytical dependency in some measures.

### Practical decision:
Use it as a contextual dimension, but avoid overloading the dashboard with dependencies on non-essential relationships.

---

## 🟣 User Input Tables

### `Pref_Cost`, `Pref_Climate`, `Pref_Safety`, `Pref_Leisure`, `Pref_WorkLife`

These tables were intentionally left **disconnected** from the model.

### Why?
Because they do not represent data entities.  
They represent **user input controls**.

### Key modeling principle:
> User preferences should not filter the data model directly.  
> They should act as parameters inside DAX.

This allowed:
- real-time simulation
- scalable preference tuning
- a product-like user experience

---

# ⚙️ 2. DAX DECISIONS

## ✅ Fit Score as the Core Metric

The recommendation logic is built around a custom **Fit Score**, which compares:

- what the user wants
- what each province offers

The goal was not to find the “best province overall”, but:

> the province that best matches a specific lifestyle profile

---

## 🔍 Variable-Level Fit

Each factor (cost, climate, safety, leisure, work-life) is converted into an individual fit component.

Example logic:
- user preference is normalized to 0–1
- actual province values are normalized to 0–1
- the distance between both is calculated
- that distance is penalized
- the result becomes a fit score per factor

### Why this matters:
This approach allows the engine to remain:
- interpretable
- modular
- explainable

Instead of black-box scoring, it creates a transparent fit-based system.

---

## 🔁 Normalization Strategy

A critical design decision was to normalize both:

- user preferences
- province metrics

to a shared **0–1 scale**.

### Why?
Without normalization, the score would mix incompatible magnitudes, creating misleading results.

### Special case:
Cost required inversion, because higher raw values meant **more expensive**, while in the model higher values should mean **better fit**.

So cost was transformed into:
- high value = more affordable
- low value = less affordable

---

## 📉 Nonlinear Penalty

A standard linear distance formula made the scores too flat and visually indistinguishable.

### Problem observed:
When differences between user and province values were small, almost every province looked like a very good match, and the ranking lost decision power.

### DAX decision:
Apply a nonlinear penalty to amplify meaningful differences.

### Why?
Because a decision model should not just be mathematically correct — it must produce **visible differentiation** between options.

---

## 🧠 Weighting Preferences

User sliders define the relative importance of each factor.

### Initial issue:
Linear weights made the model too soft.  
Changes in sliders had too little visible impact.

### Final approach:
Preferences were normalized and used as weighted drivers in the Fit Score.

### Why?
This preserved:
- personalization
- responsiveness
- interpretability

without turning the model into an unstable scoring system.

---

# 🔗 3. CONTEXT CONTROL IN DAX

## ❗ Problem: Visuals showing inconsistent scores

At one stage, the dashboard showed different scores for:
- the Best Match card
- the Top 3 ranking
- tooltips and comparative visuals

### Root cause:
Measures were being evaluated under different filter contexts.

---

## ✅ Solution: Explicit Context Management

Several DAX decisions were made to solve this:

### Use of `ALLSELECTED()`
This allowed ranking logic to respect the active user context while still comparing provinces across the available decision space.

### Use of `CALCULATE()`
This was essential to force correct evaluation row by row inside ranking functions and virtual tables.

### Use of `TOPN()`
Used to isolate:
- best province
- second-best province
- top 3 recommendations

### Use of `MAXX()`
Used to extract scalar values cleanly from virtual tables.

---

## 💡 Key lesson:
> In interactive recommendation systems, the biggest DAX challenge is not the formula itself —  
> it is ensuring that every visual evaluates the formula under the same logic.

---

# 📊 4. VIRTUAL TABLES AND DECISION LOGIC

A major part of the project relied on **virtual tables** inside DAX.

These were used to:
- rank provinces dynamically
- calculate top 1 vs top 2
- build recommendation text
- identify strongest and weakest factors
- support trade-off storytelling

### Why virtual tables were important:
They allowed the model to remain:
- dynamic
- context-aware
- reusable

without requiring physical tables for every scenario.

---

# ⚠️ 5. DATA QUALITY DECISIONS

One of the most important modeling lessons came from region assignment.

## Problem identified:
Some region mappings were inconsistent in the source structure.

### Incorrect approach:
Trying to “fix” wrong mappings only through DAX.

### Correct approach:
Create a corrected region field at the dimension level.

### Why?
Because:
- data problems should be solved in the model
- logic measures should not become data-cleaning tools

💡 Key principle:
> Clean dimensions simplify everything downstream.

---

# 🧭 6. WHY THE MODEL WORKS AS A DECISION SYSTEM

This model succeeds because it combines three essential layers:

---

## 1. User intent
Captured through disconnected preference tables

## 2. Province reality
Stored in a clean, aggregated province-level fact table

## 3. Decision logic
Implemented through context-aware DAX measures

---

The result is not a dashboard that “shows where things are good”.

It is a system that answers:

- Which province fits me best?
- Why?
- What am I sacrificing?
- What alternative should I consider?

---

# ✅ 7. FINAL MODELING PRINCIPLES USED

The project ultimately followed these principles:

### Modeling
- one province = one row in the fact table
- descriptive attributes concentrated in the main dimension
- disconnected input tables for user simulation

### DAX
- normalized scoring
- nonlinear fit logic
- explicit context control
- reusable virtual tables for decision logic

### Product thinking
- one measure = one purpose
- one visual = one question
- one page = one decision stage

---

# 🚀 Final Takeaway

This project demonstrates that strong Power BI work is not just about writing DAX.

It is about knowing:

- what the grain of the model should be
- where dimensions should live
- how context changes measure behavior
- when to fix data in the model instead of the calculation layer

> A decision-support dashboard only works when the model, the DAX, and the UX all reinforce the same logic.
