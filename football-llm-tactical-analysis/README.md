# From Match Data to Tactical Insights  
## Football Analytics with LLM-Generated Interpretations

This project demonstrates how professional football match event data can be transformed into **actionable tactical insights** by combining **data analytics, visualization, and Large Language Models (LLMs)**.

The objective is to bridge the gap between **raw sports data** and **clear tactical understanding**, supporting decision-making in modern football analysis.

---

## 🎯 Project Motivation

In professional football, vast amounts of match data are generated every game.  
However, **data alone does not create value** — insights do.

This project focuses on:
- Interpreting match behaviour rather than just reporting statistics
- Identifying tactical changes between match halves
- Using generative AI to translate data findings into **clear, human-readable tactical explanations**

The approach aligns with modern football analytics practices used by clubs, analysts, and innovation hubs.

---

## 🧠 Key Questions Addressed

- How does team behaviour change between the first and second half?
- How does passing activity reflect tempo and control?
- Which areas of the pitch are most frequently used by a team?
- How can LLMs help explain tactical patterns to non-technical staff?

---

## 📊 Data Source

This project uses **publicly available professional football event data** from:

- **StatsBomb Open Data**

The dataset includes:
- Match events (passes, shots, duels, fouls, etc.)
- Temporal information (minute, second, half)
- Team and possession context
- Spatial coordinates (x, y) on the pitch

> ⚠️ Due to data licensing restrictions, raw event files are **not included** in this repository.  
> Instructions to access the data are provided in the `data/README.md` file.

---

## 🛠️ Methodology

### 1️⃣ Data Preparation
- Loaded raw JSON event data
- Normalized nested structures into tabular format
- Selected only analysis-relevant fields
- Added match half classification

### 2️⃣ Descriptive & Tactical Analysis
- Compared team activity between first and second half
- Analysed passing volume as a proxy for tempo and control
- Generated clear statistical summaries

### 3️⃣ Visualization
- Line charts for passing intensity by match half
- Spatial heatmaps to identify pitch usage and tactical zones

### 4️⃣ LLM-Based Tactical Interpretation
- Structured match insights were passed to a Large Language Model
- The LLM acted as a **tactical analyst**, generating:
  - Behavioural interpretations
  - Tempo and control explanations
  - Possible coaching intentions

This ensures AI is used as a **decision-support tool**, not a black box.

---

## 📈 Visual Results

### Passing Activity by Match Half
This visualization highlights tempo changes and shifts in ball control between halves.

![Passing Activity](outputs/passing_activity.png)

---

### Spatial Activity Heatmap
The heatmap illustrates where a team concentrated its actions on the pitch, offering insight into spatial dominance and tactical structure.

![Heatmap](outputs/heatmap.png)

---

## 🧠 Example LLM-Assisted Tactical Interpretation

> *“The increase in passing activity during the second half suggests a shift toward controlled possession, likely intended to stabilize the match and manage tempo.  
The opposing team’s reduced involvement may indicate a deeper defensive posture or difficulty adapting to sustained ball circulation.”*

This example illustrates how **Large Language Models (LLMs) can assist in translating analytical findings into clear, coach-friendly tactical insights**.  
All statistical analysis and visual exploration were performed manually in Python.

## 📁 Repository Structure

