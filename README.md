# IPL Analysis Dashboard (2008-2024)

An interactive Power BI dashboard analysing 17 seasons of IPL data (1,095 matches and 2.6 lakh+ deliveries): team performance, player stats and match trends.

LinkedIn post: (https://lnkd.in/p/d6WFMGDA)

## Dashboard
![Overview](overview.png)
![Teams](teams.png)
![Players](players.png..png)

## Pages
- **Overview**: total matches, runs, sixes, top team, team-wise wins, season-wise runs, top run scorers and the toss vs match win split
- **Teams**: pick a team to see total wins, season-wise wins, top venues, how they win (batting first or chasing) and top Man of the Match winners
- **Players**: pick a batter to see runs, strike rate, fours, sixes, season-wise stats, dismissal types and runs against each team

## Key insights
- Mumbai Indians lead with 144 wins, followed by CSK (138) and KKR (131)
- Toss winners won only about 51% of matches, so the toss has a small effect
- Total runs per season rose from about 18.6K in 2021 to about 26K in 2024
- Virat Kohli is the top run scorer with 8,014 runs

## Tools used
- Python (pandas) and Google Colab for data cleaning
- Power BI for data modelling and the dashboard
- DAX for measures (Strike Rate, Fours, Sixes, Top Team and more)

## Data cleaning
- Standardised team names (for example Delhi Daredevils to Delhi Capitals)
- Fixed season labels using the match date
- Handled missing values
- Cleaned venue names (merged duplicates such as "Wankhede Stadium, Mumbai")

Notebook: `[IPL_Cleaning.ipynb](IPL_Cleaning.ipynb)`

## Dataset
IPL Complete Dataset (2008-2024) on Kaggle by patrickb1912 (ball-by-ball source: Cricsheet). The data files are not included here because of their size.

## Note
Team logos are used for learning and portfolio purposes only.
