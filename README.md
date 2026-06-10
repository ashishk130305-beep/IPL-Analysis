 IPL Player Performance Analysis (2008-2024)

 Overview
An end-to-end data analysis project covering 17 seasons of IPL cricket. 
The goal was to go beyond basic stats and find patterns that challenge 
popular assumptions — like whether winning the toss actually helps, 
which teams are truly dominant, and who the real legends of IPL are 
based on data rather than opinions.

Dataset covers 1,095 matches and 260,920 ball-by-ball deliveries 
from 2008 to 2024.

---

 Tools Used
- Python — core analysis
- Pandas — data cleaning and manipulation
- NumPy — numerical calculations
- Matplotlib and Seaborn — visualizations
- Jupyter Notebook — development environment

---

 Dataset
- Source: Kaggle IPL Complete Dataset
- Seasons: 2008 to 2024 (17 seasons)
- Total Matches: 1,095
- Total Deliveries: 260,920
- Teams Covered: 16 franchises

---

   Project Structure
 IPL-Analysis/
 
├── data/

│   ├── matches.csv

│   └── deliveries.csv

├── IPL_ANALYSIS.ipynb

└── README.md


---

 What I Analyzed

**Match Analysis**
Looked at total matches per season, team win counts across all 17 
seasons, and whether toss decisions actually influence match results.

**Batting Analysis**
Identified the top 10 run scorers of all time, compared boundary 
hitting styles between players, and broke down fours vs sixes for 
each top batsman.

**Bowling Analysis**
Found the top 10 wicket takers, calculated economy rates for bowlers 
with significant experience (500+ balls), and compared performance 
across pace and spin bowlers.

**Team Trends**
Tracked how the top 5 teams performed season by season using 
individual line charts — revealing consistent teams vs inconsistent ones.

---

 Key Findings

**Toss winning is misleading**
Conventional wisdom says winning the toss is an advantage — the data 
disagrees. Toss winners lose 58% of matches. Even when captains make 
the "right" decision by fielding first (chosen 64% of the time), they 
still win less than half — 43.89%. Batting first is worse at 38.36%. 
The conclusion is clear: match results are decided on the field, not 
at the coin toss.

**Two teams, one era**
IPL has had 16 franchises but only two have truly dominated. Mumbai 
Indians lead all time with 144 wins and Chennai Super Kings follow 
with 138. Together they account for 282 wins — averaging 16+ wins 
per season each. Every other team trails significantly, with third 
place Kolkata Knight Riders on 131 wins across the same period.

**Kohli vs everyone else**
Virat Kohli's 8,014 runs is not just a record — it's a statement. 
He sits 1,245 runs ahead of second place Shikhar Dhawan, a gap that 
represents roughly one full season of batting. What makes it more 
remarkable is consistency — Kohli appears in both the top run scorers 
and top boundary hitters lists. CH Gayle on the other hand tells a 
different story — 359 sixes against only 408 fours, a ratio that 
reflects pure power hitting rather than traditional strokeplay.

**Spin dominates where pace is expected**
T20 cricket is typically considered a format that suits pace bowlers 
— IPL data tells a different story. 6 of the top 10 wicket takers 
are spinners, led by YS Chahal with 213 wickets. The economy rate 
table reinforces this — A Kumble, Muralitharan, SP Narine and R Ashwin 
all appear among the most economical bowlers. IPL pitches, conditions 
and the pressure of playing in India consistently reward spin over pace.

---

 Charts
- Matches per season — bar chart
- All time team wins — horizontal bar chart
- Toss impact on match result — pie chart
- Win % by toss decision — bar chart
- Top 10 run scorers — horizontal bar chart
- Boundary hitters fours vs sixes — stacked bar chart
- Top 10 wicket takers — horizontal bar chart
- Best economy rates — horizontal bar chart
- Top 5 teams across all seasons — multi panel line chart

---

 How To Run
1. Clone this repository
2. Place matches.csv and deliveries.csv inside the data folder
3. Open IPL_ANALYSIS.ipynb in Jupyter Notebook
4. Run all cells from top to bottom

---

 Author
Ashish Kumar Shaw
GitHub: github.com/ashishk130305-beep
