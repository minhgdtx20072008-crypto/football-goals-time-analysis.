# Football Goals Time Analysis

## 1. Introduction

This project analyzes the distribution of football goals across different time intervals during the first 90 minutes of matches.

The study focuses on five major European domestic leagues:
- Premier League
- La Liga
- Bundesliga
- Serie A
- Ligue 1

The goal is to investigate whether goals are distributed uniformly throughout a football match.

## 2. Research Objectives

- Explore the distribution of goals across six 15-minute intervals.
- Test whether goal distribution is uniform using the Chi-square test.
- Estimate the proportion of goals scored between minutes 46–60 using Bootstrap.
- Use Monte Carlo simulation to compare observed results with a uniform distribution.

## 3. Dataset

**Source:** [Football Charts Dataset](https://doi.org/10.5281/zenodo.23348754)

- Dataset version: 2026.10
- Selected competitions: Five domestic leagues
- Seasons: 2023–2024, 2024–2025, 2025–2026

## 4. Methodology

1. Data collection and cleaning
2. Exploratory Data Analysis (EDA)
3. Chi-square goodness-of-fit test
4. Bootstrap confidence interval estimation
5. Monte Carlo simulation
6. Data visualization

## 5. Key Findings

- Total matches after cleaning: 5,256
- Total goals within the first 90 minutes: 13,709
- The 46–60 minute interval contains the highest number of goals: 2,903.
- The proportion of goals scored between minutes 46–60 is approximately 21.18%.
- Bootstrap 95% confidence interval: [20.51%, 21.81%].
- Chi-square test indicates that goal distribution is not uniform.
- Monte Carlo simulation provides strong evidence against the uniform distribution assumption.

## 6. Visualization

![Actual vs Expected Goals](images/goals_comparison%20(1).png)

## 7. Project Structure

```text
football-goals-time-analysis/
├── README.md
├── notebooks/
│   ├── README.md
│   └── 01_data_collection.ipynb
└── images/
    ├── README.md
    └── goals_comparison.png
```

## 8. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Google Colab
- GitHub

## 9. Limitations

- The analysis focuses only on five domestic leagues.
- Goal times are recorded as whole minutes, which may affect the interpretation of stoppage-time goals around halftime.
- Some matches contain missing or inconsistent goal-time records and are excluded from goal-timing analysis.
- Monte Carlo simulation assumes a uniform and independent allocation of goals across the six intervals.

## 10. Data License and Attribution

Dataset: Football Match Results and Goal Timing, 92 Leagues (2023–2026), version 2026.10.

The dataset is provided under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Please refer to the original source for attribution details.
