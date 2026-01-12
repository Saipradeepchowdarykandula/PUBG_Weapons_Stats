# PUBG Weapons Data Analytics

## Project Overview

This project presents a data-driven analysis of **PUBG Mobile weapon statistics** with the objective of identifying the most effective weapons for different combat ranges. Using exploratory data analysis, visualization techniques, and unsupervised machine learning, the study evaluates weapon performance based on attributes such as damage, range, fire rate, and bullet speed.

The insights derived from this analysis aim to support strategic weapon selection and demonstrate the application of data analytics techniques in the esports and gaming domain.

---

## Objectives

* Analyze and compare ranged weapons used in PUBG Mobile
* Identify key factors influencing weapon effectiveness
* Classify weapons into meaningful groups using clustering
* Recommend optimal weapon types and combinations for gameplay

---

## Dataset Description

* **Source:** PUBG Weapons Statistics Dataset (Kaggle)
* **File:** `pubg-weapon-stats.csv`

The dataset includes detailed statistics for various PUBG weapons, such as:

* Weapon type and ammunition type
* Damage metrics
* Magazine capacity
* Effective range
* Rate of fire
* Bullet speed
* Shots required to kill (head and chest)

Melee weapons and non-ranged items were excluded to ensure the analysis focuses solely on ranged combat.

---

## Tools and Technologies

* **Python**
* **Pandas, NumPy** – Data preprocessing and analysis
* **Matplotlib, Seaborn** – Data visualization
* **Scikit-learn** – K-Means clustering
* **Jupyter Notebook** – Development and analysis environment

---

## Data Preprocessing

* Removal of missing values associated with melee weapons
* Filtering of ranged weapons only
* Feature selection for analytical relevance
* Data normalization for clustering algorithms

---

## Methodology

### Exploratory Data Analysis

* Distribution analysis of weapon types
* Comparison of bullet types and associated damage
* Analysis of magazine capacity and fire rate
* Evaluation of bullet speed across weapon categories

### K-Means Clustering

* Weapons clustered using performance-related features such as:

  * Damage per second
  * Range
  * Rate of fire
  * Bullet speed
* Optimal clustering achieved with **four clusters**, effectively grouping similar weapon classes (Assault Rifles, Sniper Rifles, Shotguns, etc.)

---

## Key Findings

* **Sniper Rifles** are most effective for long-range engagements due to superior damage and range
* **Assault Rifles** perform best in short to medium-range combat
* **Shotguns** are suitable only for very close-range encounters
* Higher bullet speed significantly improves weapon effectiveness
* Damage and range are the most influential factors in determining weapon performance

---

## Weapon Recommendations

* **Long Range:** AWM (Sniper Rifle)
* **Short to Medium Range:** Groza (Assault Rifle)
* **Optimal Loadout Combination:** Groza + AWM

---

## Visualizations

The project includes multiple visualizations to support analysis, including:

* Weapon category distributions
* Range vs. damage comparisons
* Bullet speed analysis
* K-Means clustering plots
* Violin plots illustrating cluster characteristics

---

## Repository Structure

```
├── PUBG_Weapons_Stats.ipynb   # Data analysis and modeling notebook
├── pubg-weapon-stats.csv     # Dataset
├── Presentation.pdf          # Project presentation
├── README.md                 # Project documentation
```

---

## Conclusion

The analysis demonstrates that **Assault Rifles and Sniper Rifles** consistently outperform other weapon types across multiple performance metrics. A combination of high damage, extended range, optimal fire rate, and bullet speed makes these weapons most suitable for competitive gameplay. This project highlights how data analytics can be effectively applied to esports strategy optimization.

---

## Author

**Sai Pradeep Chowdary Kandula**
