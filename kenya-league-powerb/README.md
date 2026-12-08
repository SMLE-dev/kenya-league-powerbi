# Kenya Premier Showcase League: Power BI Analysis

A beginner-friendly data analysis project built in **Power BI**, using a fictional 12-team football league (2025/26 season).

## Questions explored

- Who won the league?
- How big is home advantage?
- Does a bigger budget buy a better squad?
- Which referees are the strictest?
- Which players and positions are the most productive?

## Key findings

- **Nairobi Lions won the league** with 51 points and a +38 goal difference. Kisumu Hawks were second (46) and Thika Titans third (37).
- **Home advantage is strong:** home teams scored 225 goals against 118 for away teams. 11 of 12 teams scored more at home than away. The exception was Nyeri Rhinos.
- **Goals don't always mean wins:** Kisumu won 9 of 11 home games with only 23 home goals.
- **Referees:** M. Wanjiru was the strictest (4.40 yellows per game) and S. Achieng the most lenient (3.67), but the gap is small and could be chance.
- **Players:** midfielders were the most creative (219 assists), forwards the most clinical (174 goals). Age showed no meaningful effect on scoring rate.

## Dashboard

![Overview](football_analysis_screenshots/Overview.png)
![League table](football_analysis_screenshots/league_table.png)
![Home vs away](football_analysis_screenshots/home_vs_away.png)
![Referees](football_analysis_screenshots/referees.png)
![Players](football_analysis_screenshots/players.png)

## Data

The data is **synthetic** (randomly generated for learning purposes) and does not represent real teams or players.

| File | Description |
|---|---|
| `data/Teams.csv` | 12 teams with city, stadium capacity, squad rating and budget |
| `data/Matches.csv` | 132 matches with scores, attendance, referee and cards |
| `data/Players.csv` | 120 players with position, age, appearances, goals and assists |

## Skills practised

- Loading and modelling data with relationships (including an inactive relationship activated with `USERELATIONSHIP`)
- DAX calculated columns and measures
- Cards, bar, column, line and scatter charts, tables and slicers
- Building a league table from raw match results

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).
2. Download `report/Football Dashboard.pbix`.
3. Open it in Power BI Desktop.

If Power BI asks where the data is, point it to the CSV files in the `data` folder.
