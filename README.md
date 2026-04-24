# Football Analysis Project

## Overview
This project analyzes historical football match data to uncover patterns in match outcomes, goal distributions, and team performance. The analysis is performed using Python in a Jupyter Notebook.

---

## Dataset
The dataset (`results.csv`) contains football match results with the following key attributes:
- Date of match  
- Home team  
- Away team  
- Home score  
- Away score  
- Country  

---

## Tools & Libraries Used
- Python  
- Pandas  
- Matplotlib  
- Jupyter Notebook (VS Code)  

---

## Analysis Performed

### 1. Data Exploration
- Checked dataset shape (rows & columns)  
- Identified date range of matches  
- Counted number of unique countries  

### 2. Team Analysis
- Determined most frequent home team  
- Identified top teams based on total wins  

### 3. Feature Engineering
- Created a new column: `total_goals = home_score + away_score`  
- Created a result column:
  - Home Win  
  - Away Win  
  - Draw  

### 4. Statistical Insights
- Average goals per match  
- Most common total goals in matches  
- Total goals scored by home vs away teams  

### 5. Visualizations
- 📊 Histogram: Distribution of total goals per match  
- 📊 Bar Chart: Match outcomes (Home Win, Away Win, Draw)  
- 📊 Bar Chart: Top 10 teams by total wins  

---

## Key Findings
- Home teams win more matches compared to away teams  
- Most matches have low goal counts (typically 1–3 goals)  
- Some teams consistently dominate in total wins (e.g., Brazil)  

---

## How to Run the Project
1. Open the project folder  
2. Launch the notebook:
3.Ensure `results.csv` is in the same directory  
4. Run all cells  

---

## Project Structure
football-analysis/
│
├── football_analysis.ipynb # Main analysis notebook
├── results.csv # Dataset
└── README.md # Project documentation

---

## Conclusion
This project demonstrates how data analysis techniques can be applied to sports datasets to extract meaningful insights and visualize trends.

---

## Author
**Maina Faith Njeri**  
S13/02960/23  
GitHub: https://github.com/fn-ui
