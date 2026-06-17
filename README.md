# ⚽ FIFA World Cup 2026 Data Analysis

##  Project Overview

This project presents an Exploratory Data Analysis (EDA) of a FIFA World Cup 2026 dataset to identify the key factors that contribute to team success and winning probability.

The analysis focuses on team performance, player quality, tactical efficiency, coaching experience, and environmental factors to uncover meaningful insights that influence match outcomes.

---

##  Objectives

- Analyze factors associated with winning matches.
- Evaluate the impact of team quality and FIFA rankings.
- Investigate attacking and defensive performance metrics.
- Examine tactical indicators such as possession and passing accuracy.
- Explore the influence of coaching, experience, and external conditions.
- Identify the strongest predictors of success through correlation analysis.

---

##  Dataset Information

**Dataset Size:** 1000 Records

**Features:** 26 Variables

### Categories of Features

#### Team Strength
- FIFA Rank
- FIFA Points
- Win Rate Last Year
- Recent Form Score

#### Attacking Performance
- Goals Scored Average
- Shots Per Game
- Shots On Target Ratio

#### Defensive Performance
- Goals Conceded Average
- Clean Sheets Last 10 Matches

#### Player Quality
- Average Player Rating
- Star Players Count
- Market Value

#### Experience & Coaching
- Experience Average Caps
- Coach Experience Years

#### Tactical Metrics
- Possession Average
- Passing Accuracy

#### External Factors
- Host Advantage
- Travel Distance
- Climate Similarity Score

#### Target Variable
- Winner (0 = No, 1 = Yes)

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

##  Exploratory Data Analysis

The project investigates multiple analytical questions, including:

### Team Quality
- Does a better FIFA ranking increase winning probability?
- Do teams with higher FIFA points perform better?

### Attacking Performance
- Do teams that score more goals win more often?
- Does shot accuracy correlate with winning?
- Do teams that attempt more shots perform better?

### Defensive Performance
- Do winning teams concede fewer goals?
- Are clean sheets associated with success?

### Player Quality
- Does market value affect performance?
- Do teams with higher player ratings perform better?
- Does having more star players improve results?

### Experience & Coaching
- Does international experience contribute to success?
- Is coach experience associated with winning?

### Tactical Analysis
- Is possession related to winning?
- Does passing accuracy improve success?
- Is passing accuracy associated with possession?

### Environmental Factors
- Does host advantage matter?
- Does travel distance affect performance?
- Does climate similarity provide a competitive advantage?

---

##  Key Findings

### Strongest Positive Correlations with Winning

| Feature | Correlation |
|----------|------------:|
| Average Player Rating | +0.376 |
| Goals Scored Average | +0.355 |
| Win Rate Last Year | +0.333 |
| Market Value | +0.328 |
| FIFA Points | +0.327 |
| Recent Form Score | +0.320 |
| Passing Accuracy | +0.319 |

### Strongest Negative Correlations

| Feature | Correlation |
|----------|------------:|
| FIFA Rank | -0.352 |
| Goals Conceded Average | -0.308 |
| Losses Last 10 Matches | -0.283 |

---

##  Main Insights

Teams with higher player ratings are more likely to win.

Scoring goals has a stronger impact on success than most other metrics.

Recent form and historical win rates are strong indicators of performance.

Passing accuracy and possession are highly correlated.

Experienced players and coaches contribute positively to team success.

Travel distance and host advantage have relatively weak effects on winning probability.

---

##  Visualizations

The project includes:

- Correlation Heatmap
- Feature Correlation Analysis
- Market Value Analysis
- FIFA Ranking Analysis
- Offensive Performance Visualizations
- Defensive Performance Visualizations
- Tactical Metrics Analysis

---

##  Project Structure

```text
FIFA-World-Cup-2026-Data-Analysis/
│
├── notebooks&data/
├── images/
├── presentation/
├── README.md
└── requirements.txt
```

---

##  Future Improvements

- Build Machine Learning prediction models.
- Create an interactive dashboard using Power BI or Streamlit.
- Perform feature importance analysis.
- Simulate tournament outcomes.

---

##  Author

### Abdelrhman Khalil Abdallah

Bachelor of Computer Science and Artificial Intelligence

Fayoum University – Egypt

**Interests:** Data Science, Data Analysis, Machine Learning, Artificial Intelligence

GitHub: https://github.com/ABDELRHMAN4004

LinkedIn: Add Your LinkedIn Profile Here

---

##  If you found this project useful, consider giving it a star.