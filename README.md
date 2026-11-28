# English Premier League (EPL) Performance & Scouting Analytics

![Status](https://img.shields.io/badge/Status-Completed-0E3A75?style=for-the-badge&logo=github&logoColor=white)
![Tools](https://img.shields.io/badge/Tools-Power%20BI%20%7C%20Excel-E0B84C?style=for-the-badge&logo=microsoftpowerbi&logoColor=black)
![Database](https://img.shields.io/badge/Database-SQL%20Server-9E2A6B?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Language](https://img.shields.io/badge/Language-Python-1F4E79?style=for-the-badge&logo=python&logoColor=white)

A comprehensive football analytics and player-scouting solution analyzing **1,399 English Premier League goals**, club attacking efficiency, player contribution scores, positional squad dependency, substitution impact, and disciplinary profiles using Python, SQL Server, Power BI (Star Schema & 15 custom DAX scouting measures), and Excel.

---

## Project Overview

This project transforms raw Premier League player-level statistics into a five-page interactive Power BI scouting suite and Excel dashboard, empowering analysts and recruitment teams to benchmark club output, identify high-impact forwards/midfielders, and evaluate disciplinary risk across positions.

**Key Metrics:**
- **1,399** Total League Goals Analyzed
- **16.41** Average Player Appearances
- **Mohamed Salah** — Top Scorer (**31 Goals** · **135** Contribution Score)
- **Manchester City** — Top Scoring Club (**146 Goals**) ahead of **Liverpool (145)**
- **35.1%** of All Goals Scored by **Midfielder/Forwards** (491 Goals)
- **15 Custom DAX Scouting KPIs** (`Goals per 90`, `Contribution Score`, `Squad Dependency %`, `Discipline Index`, `Sub Impact Ratio`)

---

## Navigation Pane

- **New to this project?** → [Getting Started](#getting-started)
- **Want dashboards?** → [Dashboards](#dashboards)
- **Looking for insights?** → [Key Insights](#key-insights)
- **Interested in the data model?** → [Data Model & DAX](#data-model--dax)
- **Want SQL analysis?** → [SQL Queries](#sql-queries)
- **Want scouting takeaways?** → [Tactical & Scouting Insights](#tactical--scouting-insights)
- **Need tech details?** → [Tech Stack](#tech-stack)
- **Contact information?** → [Support & Contact](#support--contact)

---

## Key Insights

### 1. Club Attacking Output & Title Contenders

| Rank | Club | Total Goals | Key Attacking Profile |
| :---: | :--- | :---: | :--- |
| 1 | **Manchester City** | **146** | Highest league firepower; distributed scoring + 11 penalties |
| 2 | **Liverpool** | **145** | Virtually tied at the summit (1 goal behind); led by Salah (31) & Mané (23) |
| 3 | **Chelsea** | **119** | Highest penalty count (13) & highest average substitutions (6.6) |
| 4 | **Leicester City** | **99** | Strong mid-table attacking overperformance (20 avg appearances) |
| 5 | **Tottenham Hotspur** | **85** | Anchored by Harry Kane (27) & Son Heung-min (24) |
| 6 | **West Ham United** | **83** | Balanced squad output (19 avg appearances) |
| 7 | **Arsenal** | **76** | Led by Bukayo Saka (12 goals · 46 contribution score) |
| 8 | **Manchester United** | **70** | Led by Cristiano Ronaldo (24 goals) |

**Insight:** Manchester City (146) and Liverpool (145) formed a clear two-team attacking tier — outscoring 3rd-place Chelsea by **26–27 goals** and outscoring the rest of the top six by **46+ goals**.

---

### 2. Top Goal Scorers & Player Impact Leaders

| Rank | Player | Goals | Contribution Score | Scouting Profile |
| :---: | :--- | :---: | :---: | :--- |
| 1 | **Mohamed Salah** | **31** | **135** | League Golden Boot & #1 overall impact rating |
| 2 | **Harry Kane** | **27** | **111** | High-volume central striker & playmaker |
| 3 | **Riyad Mahrez** | **24** | **109** | Elite efficiency + 7 penalties converted |
| 4 | **Cristiano Ronaldo** | **24** | **93** | Clinical finishing output |
| 5 | **Son Heung-min** | **24** | **93** | High-efficiency wide forward |
| 6 | **Sadio Mané** | **23** | **84** | Consistent wide threat & ironman availability (38 apps) |
| 7 | **Diogo Jota** | **21** | **78** | High goals-per-90 rotational attacker |
| 8 | **Kevin De Bruyne** | **19** | **74** | Elite scoring output from central midfield |

---

### 3. Positional Scoring & Squad Dependency

| Position | Total Goals | Share of Goals | Avg Substitutions | Yellow Cards | Red Cards | Cards / 90 Min |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Midfielder/Forward** | **491** | **35.10%** | **7.8** | 193 | 5 | 0.13 |
| **Forward** | **347** | **24.80%** | 7.2 | 148 | 7 | 0.15 |
| **Midfielder** | **317** | **22.66%** | 5.8 | 432 | 7 | **0.18** |
| **Defender** | 130 | 9.29% | 2.3 | **433** | **21** | 0.17 |
| **Defender/Midfielder** | 114 | 8.15% | 3.9 | 282 | 13 | 0.17 |
| **Goalkeeper** | 0 | 0.00% | 0.1 | 43 | 1 | 0.05 |

**Insight:** Hybrid **Midfielder/Forwards** generate more goals (**491 / 35.1%**) than traditional pure Forwards (**347 / 24.8%**) and are substituted most frequently (7.8 avg subs), reflecting modern Premier League reliance on inverted wingers and attacking hybrids.

---

### 4. Discipline, Penalties & Squad Rotation

- **Penalties:** Chelsea (13) and Manchester City (11) earned the most team penalties; **Jorginho (9)**, **Riyad Mahrez (7)**, **Ivan Toney (6)**, and **Mohamed Salah (6)** led individual spot-kicks.
- **Disciplinary Risk:** **Leeds United (103)**, **Manchester United (97)**, and **Chelsea (93)** accumulated the most yellow cards, while **Everton (7)** and **Arsenal (6)** led in red cards. Midfielders carry the highest booking density (**0.18 cards/90**), while Defenders accumulate the most red cards (**21**).
- **Super-Subs:** **James Milner (25)**, **Andriy Yarmolenko (24)**, **Steven Bergwijn (24)**, **Ruben Loftus-Cheek (22)**, and **Kelechi Iheanacho (21)** led the league in substitution appearances.

---

## Dashboards

### 1. Teams Performance Dashboard (Power BI)
![Teams Dashboard](Dashboards/Teams.png)

**Purpose:** Club-level benchmarking across goal scoring, squad rotation, appearances, penalties, and disciplinary records
**Key Metrics:** Teams Most Goals, Most Avg Substitutions, Most Avg Appearances, Most Penalties, Most Red Cards, Most Yellow Cards

---

### 2. Players Performance Dashboard (Power BI)
![Players Dashboard](Dashboards/Players.png)

**Purpose:** Individual player leaderboards across scoring, ironman availability, super-sub usage, penalties, and cards
**Key Metrics:** Top Scorers (Salah 31, Kane 27), Most Subbed Players (Milner 25), 38-Appearance Ironmen, Top Penalty Takers (Jorginho 9), Most Red & Yellow Cards

---

### 3. Scouting & Impact Dashboard (Power BI)
![Scouting Dashboard](Dashboards/Scouting.png)

**Purpose:** Recruitment-focused analytics ranking players by composite **Contribution Score**, **Goals per 90**, **Sub Impact Ratio**, and **Discipline Index**
**Key Metrics:** Top 10 Highest-Impact Players, Interactive Player Scouting Matrix, Position Squad Dependency Donut, Positions Cards per 90 Funnel

---

### 4. Positions Analysis Dashboard (Power BI)
![Positions Dashboard](Dashboards/Positions.png)

**Purpose:** Tactical breakdown comparing attacking output, substitution frequency, penalties, and card exposure across all 6 positional groups
**Key Metrics:** Goals, Avg Subs, Avg Appearances, Penalties, Red Cards, and Yellow Cards by Position

---

### 5. Statistical Relations Dashboard (Power BI)
![Relations Dashboard](Dashboards/Relations.png)

**Purpose:** Correlation exploration linking appearances to goals/cards, yellow cards to substitution rates, and club-level summary tables
**Key Metrics:** Appearances vs. Goals scatter, Appearances vs. Cards (segmented by Red Cards), Yellow Cards vs. Avg Subs curve, Position Subs treemap, Team Summary matrix

---

### 6. Excel Interactive Dashboard
![EPL Excel Dashboard](Dashboards/Excel.png)

**Purpose:** Self-service Premier League analytics workbook featuring club badge navigation buttons and pivot-driven charts
**Features:** Power Query ETL tabs, club filter sidebar (Man United, Man City, Liverpool, Chelsea, Arsenal, Tottenham, Wolves, Newcastle, Crystal Palace, Leicester, Aston Villa), Top Scorers, Team Goals, Position Goals, Appearances, and Discipline visuals

---

## Data Model & DAX

### Star Schema
![Data Model](Dashboards/Model.png)

| Table | Type | Purpose |
| :--- | :--- | :--- |
| `Fact` | Fact | Player-match season aggregates (`Goals`, `Appearances`, `Penalties`, `Substitutions`, `YellowCards`, `RedCards`, foreign keys) |
| `Dim_Player` | Dimension | Player master (`Player_id`, `Player`, `JerseyNo`) |
| `Dim_Team` | Dimension | Club master (`Team_id`, `Team`) |
| `Dim_Position` | Dimension | Tactical position lookup (`Position_id`, `Position`) |
| `Calculations` | Measure Table | 15 centralized DAX scouting & performance KPIs |

### Sample DAX Measures

```dax
Total Goals =
SUM ( Fact[Goals] )

Goals per Appearance =
DIVIDE ( [Total Goals], SUM ( Fact[Appearances] ), 0 )

Squad Dependency % =
DIVIDE (
    [Total Goals],
    CALCULATE ( [Total Goals], ALL ( Dim_Position[Position] ) ),
    0
)

Discipline Index =
SUM ( Fact[YellowCards] ) + ( 3 * SUM ( Fact[RedCards] ) )

Sub Impact Ratio =
DIVIDE ( SUM ( Fact[Substitutions] ), SUM ( Fact[Appearances] ), 0 )
```

---

## SQL Queries

### 1. Club Attacking & Discipline Leaderboard (Window Ranking)
```sql
SELECT
    dt.Team,
    SUM(f.Goals)                                       AS Total_Goals,
    SUM(f.Penalties)                                   AS Total_Penalties,
    ROUND(AVG(CAST(f.Appearances AS FLOAT)), 2)        AS Avg_Appearances,
    SUM(f.YellowCards)                                 AS Yellow_Cards,
    SUM(f.RedCards)                                    AS Red_Cards,
    RANK() OVER (ORDER BY SUM(f.Goals) DESC)           AS Attack_Rank
FROM Fact f
INNER JOIN Dim_Team dt ON f.Team_id = dt.Team_id
GROUP BY dt.Team
ORDER BY Total_Goals DESC;
```
**Output:** Ranks Manchester City #1 (146 goals) and Liverpool #2 (145 goals), while flagging Leeds United (103 yellows) and Everton (7 reds) for disciplinary exposure.

---

### 2. Top Scorer per Club (Partitioned Ranking)
```sql
WITH Player_Goals AS (
    SELECT
        dt.Team,
        dp.Player,
        SUM(f.Goals)       AS Goals,
        SUM(f.Appearances) AS Appearances,
        ROW_NUMBER() OVER (PARTITION BY dt.Team ORDER BY SUM(f.Goals) DESC) AS Team_Rank
    FROM Fact f
    INNER JOIN Dim_Team dt   ON f.Team_id   = dt.Team_id
    INNER JOIN Dim_Player dp ON f.Player_id = dp.Player_id
    GROUP BY dt.Team, dp.Player
)
SELECT
    Team,
    Player AS Team_Top_Scorer,
    Goals,
    Appearances,
    ROUND(Goals * 1.0 / NULLIF(Appearances, 0), 2) AS Goals_Per_App
FROM Player_Goals
WHERE Team_Rank = 1
ORDER BY Goals DESC;
```
**Output:** Extracts every club's leading goal scorer (e.g., Salah for Liverpool, Kane for Tottenham, Saka for Arsenal, Lukaku for Chelsea).

---

### 3. Positional Scoring Share & Discipline Density
```sql
SELECT
    dpos.Position,
    SUM(f.Goals)                                                     AS Total_Goals,
    ROUND(SUM(f.Goals) * 100.0 / SUM(SUM(f.Goals)) OVER (), 2)       AS Goal_Share_Pct,
    ROUND(AVG(CAST(f.Substitutions AS FLOAT)), 2)                    AS Avg_Subs,
    SUM(f.YellowCards)                                               AS Yellow_Cards,
    SUM(f.RedCards)                                                  AS Red_Cards
FROM Fact f
INNER JOIN Dim_Position dpos ON f.Position_id = dpos.Position_id
GROUP BY dpos.Position
ORDER BY Total_Goals DESC;
```
**Output:** Confirms Midfielder/Forwards account for 35.10% of league goals (491) while Defenders account for the highest yellow (433) and red (21) card totals.

---

## Tactical & Scouting Insights

1. **Prioritize Hybrid Attacking Midfielders/Wingers:** Midfielder/Forwards drive 35.1% of all goals — clubs seeking offensive lift should recruit versatile wide-attacking profiles rather than relying solely on traditional target strikers.
2. **Manage High-Intensity Attacking Rotation:** Forwards and hybrid attackers average 7.2–7.8 substitutions per season; structured bench depth directly sustains late-game scoring output.
3. **Monitor Midfield Booking Exposure:** Midfielders register the highest cards-per-90 rate (0.18); tracking individual `Discipline Index` helps managers proactively rotate cautioned players and reduce suspension risk.
4. **Separate Non-Penalty Output in Recruitment:** Because top clubs earn up to 13 penalties per season (and top takers score 6–9 spot-kicks), pairing `Total Goals` with non-penalty scoring rate gives a sharper measure of open-play threat.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Data Cleaning & EDA** | Python (`pandas`, `numpy`, `matplotlib`, `seaborn`) |
| **Dashboards** | Power BI Desktop (5-page scouting app, Star Schema, 15 DAX measures) |
| **Self-Service BI** | Microsoft Excel (Power Query, Pivot Tables, Macros, Club Slicers) |
| **Database / Queries** | SQL Server (T-SQL) |

---

## Getting Started

```bash
git clone https://github.com/mohamedfouad00/EPL-Project.git
cd EPL-Project
```

1. Open [`python project.ipynb`](python%20project.ipynb) to explore data cleaning, player statistics preprocessing, and EDA visualizations.
2. Browse all 7 visual snapshots inside `Dashboards/` (`Teams.png`, `Players.png`, `Scouting.png`, `Positions.png`, `Relations.png`, `Excel.png`, `Model.png`).

---

## Project Structure

```text
EPL-Project/
├── Dashboards/
│   ├── Teams.png
│   ├── Players.png
│   ├── Scouting.png
│   ├── Positions.png
│   ├── Relations.png
│   ├── Excel.png
│   └── Model.png
├── python project.ipynb
└── README.md
```

---

## Support & Contact

**Project Author:** Mohamed Fouad  
**Role:** BI & Analytics Engineer  
**Email:** m.fouad.business002@gmail.com  
**LinkedIn:** [Mohamed Fouad](https://linkedin.com/in/mohamed-fouad-88608424b)  
**GitHub:** [@mohamedfouad00](https://github.com/mohamedfouad00)

---

## License

This project is provided as-is for educational and sports analytics portfolio purposes.

---

**Last Updated:** 2026  
**Dataset:** English Premier League Player & Club Performance Statistics (1,399 goals)
