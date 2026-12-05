# Tennis Major Tournament Match Statistics — Data Narrative (ES-114)

A statistical and exploratory data analysis of the **2013 Grand Slam Tennis Major Tournament Match Statistics** dataset (UCI Machine Learning Repository), examining player performance, probability distributions, and playing-style clusters across the Australian Open, French Open, Wimbledon, and US Open[cite: 10].

---

## 📊 Dataset Overview

- **Source:** UCI Machine Learning Repository (`Tennis Major Tournament Match Statistics`)[cite: 10]
- **Scope:** Men's and Women's singles matches from all four 2013 Grand Slam tournaments (Australian Open, French Open, Wimbledon, US Open)[cite: 10]
- **Key Features Analyzed:** Event metadata, surface type, match round, player identifiers, aces, double faults, first serve percentage (`FSP`), first serve points won (`FSW`), break points created/won, net points attempted/won, unforced errors, and total points won[cite: 10, 13, 14]

---

## 🛠️ Tech Stack & Libraries

- **Python 3.x**[cite: 11]
- **Pandas:** Data cleaning, grouping, filtering, and aggregation[cite: 11]
- **NumPy:** Numerical operations and array processing[cite: 11]
- **Matplotlib:** Histograms, stem plots, bar charts, and scatter plots[cite: 11]
- **Seaborn:** Joint regression plots and hexbin density visualizations[cite: 11, 13]
- **SciPy & Scikit-Learn:** Probability density functions (Normal & Binomial distributions) and K-Means clustering[cite: 11, 14]

---

## 🔬 Hypotheses & Key Findings

| ID | Research Question | Statistical Method & Visualization | Key Finding |
| :--- | :--- | :--- | :--- |
| **A** | Top 5 break point creators in the 2013 Australian Open & distribution | Histogram + Normal PDF overlay | Top 5: Novak Djokovic, David Ferrer, Tomas Berdych, Janko Tipsarevic, and Nicolas Almagro ($\mu = 23.4$, $\sigma = 6.3$)[cite: 11] |
| **B** | Probability density of Player 1's First Serve % (`AusOpen-women-2013`) | Stem Plot (PDF) | Roughly normal distribution centered around a mean First Serve % of **~60%**[cite: 11, 12] |
| **C** | Player with the most break points won (2013 French Open Men's) | Grouping & Bar Chart (Top 10) | **Rafael Nadal** led the tournament with **45** total break points won[cite: 12] |
| **D** | Does winning the most total points guarantee winning the match? | Difference Histogram & Empirical Probability | Winning more total points yields a **~97.4%** probability of winning the match[cite: 12] |
| **E** | Ace leader & relationship between `FSP` and `FSW` (2013 US Open Men's) | Histogram + Normal CDF & Seaborn Joint Regression Plot | **John Isner** led with **65 aces**; positive linear correlation confirmed between `FSP` and `FSW`[cite: 13] |
| **F** | Break point success rate vs. average net points won (`USOpen-women-2013`) | Hexbin Density Plot + Linear Regression | Positive, modest correlation; higher average net points won trends with higher break point conversion[cite: 13, 14] |
| **G** | Break point conversion rate vs. match win probability (Wimbledon 2013) | Binomial Distribution Scatter Plot | Positive association overall, though high variance indicates other match variables also drive outcomes[cite: 14] |
| **H** | Playing style clusters: Net Points Attempted vs. Unforced Errors (`Wimbledon-women-2013`) | K-Means Clustering ($k = 2$) | Identified two distinct styles: **Aggressive** (high net approaches, higher unforced errors) vs. **Defensive** (fewer net approaches, fewer errors)[cite: 14] |

---

## 📈 Visualizations Included

1. **Fig. 1:** Top 5 Players with Highest Break Points Created (Histogram & Normal Curve)[cite: 11]
2. **Fig. 2:** Distribution of First Serve Percentages for Player 1 (Stem Plot)[cite: 12]
3. **Fig. 3:** Top 10 Players with Most Break Points Won — French Open 2013 (Bar Chart)[cite: 12]
4. **Fig. 4:** Distribution of Total Points Difference (Histogram)[cite: 12]
5. **Fig. 5a & 5b:** Distribution of Aces by Player & Joint Regression Plot (`FSP.1` vs. `FSW.1`)[cite: 13]
6. **Fig. 6:** Break Point Success Rate vs. Average Net Points Won (Hexbin Plot)[cite: 14]
7. **Fig. 7:** Break Point Conversion Rate vs. Probability of Winning (Binomial Scatter)[cite: 14]
8. **Fig. 8:** K-Means Clustered Data — Net Points Attempted vs. Unforced Errors[cite: 14]

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/tennis-data-narrative-es114.git
cd tennis-data-narrative-es114

# Install required dependencies
pip install pandas numpy matplotlib seaborn scipy scikit-learn

# Run the analysis notebook or script
jupyter notebook ES114_Tennis_Data_Narrative.ipynb
```

---

## 📚 References

- UCI Machine Learning Repository — *Tennis Major Tournament Match Statistics (2013)*[cite: 10]
- [Matplotlib Documentation](https://matplotlib.org/)[cite: 16]
- [Seaborn Documentation](https://seaborn.pydata.org/tutorial/introduction)[cite: 16]
- [SciPy Documentation](https://scipy.org/)[cite: 16]

---

## 👤 Author

- **Yash Patkar** (`22110296`) — Department of Computer Science & Engineering, Indian Institute of Technology Gandhinagar[cite: 10]
