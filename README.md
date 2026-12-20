# 🏏 IPL Auction Analysis & Performance Dashboard | Power BI

An interactive Power BI dashboard designed to analyse IPL auction results, team budgets, player purchases, and on-field player performance. The project brings auction and ball-by-ball performance data together to provide a consolidated view of team spending, squad availability, and player statistics.

## 📌 Project Overview

The **IPL Auction Analysis & Performance Dashboard** explores two important sides of the IPL ecosystem:

- **Auction analysis:** How teams allocate their auction purse, purchase players, and manage their remaining budgets and squad slots.
- **Player performance analysis:** How auctioned players perform on the field, using batting and bowling statistics from IPL ball-by-ball data.

The report is organised into three interactive pages, with a custom dark theme and visual elements designed for clear comparison and exploration.

## 🎯 Project Objectives

- Analyse player purchases and auction prices.
- Compare team-wise auction spending and remaining purse.
- Understand squad availability through open squad slots.
- Compare teams' opening purse, spending, and remaining budgets.
- Identify batting and bowling leaders using performance metrics.
- Connect auction purchases with available IPL performance records.

## 📊 Dashboard Pages

### 1. Auction Overview

A high-level view of auction activity and team-wise player purchases.

**Key analysis:**
- Players sold, with the highest-priced players highlighted.
- Number of players purchased by each team.
- Team-wise auction spending (₹ Crore).
- Remaining purse after the auction.
- Open squad slots remaining for each team.
- Team filter to explore auction results for a selected franchise.

### 2. Team Budgets

A focused comparison of team purse allocation and spending.

**Key analysis:**
- Opening purse available before the auction.
- Total amount spent by each team.
- Purse remaining after the auction.
- Purse available per open squad slot.
- Team-wise budget-versus-spend comparison.

### 3. Player Performance

A player-level view using IPL ball-by-ball records.

**Key analysis:**
- Batting leaders ranked by total runs.
- Batting strike rate and balls faced.
- Bowling leaders ranked by wickets.
- Bowling economy and bowling strike rate.
- Season and bowler filters.
- Auction purchase price compared with the player's available IPL bowling record.

**Performance data source:** [Cricsheet](https://cricsheet.org/). The report page describes the season coverage as 2024–2026. Only players with a matching IPL performance record are included in the auction-versus-performance table.

## 🧰 Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and data visualisation |
| Power Query | Data preparation and transformation within Power BI |
| DAX | Measures and analytical calculations |
| Data Modelling | Connecting auction, team, and player-performance data |
| Cricsheet | IPL ball-by-ball performance data |
| Custom JSON Theme | Consistent dark dashboard styling |

## 🗂️ Data Model

The report references the following model tables:

| Table | Role in the report |
|---|---|
| `Auction_Results` | Auction player and purchase-price information |
| `Team_Purse` | Team purse and budget information |
| `Deliveries` | Ball-by-ball player performance records |
| `Player_Map` | Mapping between auction player names and Cricsheet player names |
| `_Measures` | Centralised DAX measures used by report visuals |

The `Player_Map` table supports matching auction player names to names used in the performance dataset.

## 📈 Key Metrics & Analysis Areas

The report includes analysis of:

- Players sold and player purchase prices.
- Team-wise players bought.
- Total auction spend by team.
- Remaining team purse.
- Open squad slots.
- Purse available per open slot.
- Batting runs, balls faced, and strike rate.
- Bowling wickets, economy, and bowling strike rate.

> Note: The dashboard is intended for interactive exploration. Actual values depend on the data loaded in the Power BI model and the filters selected by the viewer.

## 🎨 Dashboard Design

- Custom dark navy theme.
- Amber, cyan, green, and purple accent colours.
- Consistent visual styling across report pages.
- Clear chart titles and metric-focused layouts.
- Interactive slicers for team, season, and bowler analysis.

## 🖥️ How to Use

1. Download or clone this repository.
2. Open `IPL_Auction_Dashboard_Professional.pbix` using **Microsoft Power BI Desktop**.
3. Allow the report to load.
4. Navigate between **Auction Overview**, **Team Budgets**, and **Player Performance**.
5. Use the available slicers to explore teams, seasons, and players.
6. Hover over charts and visuals to inspect additional details.

## 📁 Repository Structure

```text
IPL-Auction-Dashboard/
│
├── IPL_Auction_Dashboard_Professional.pbix
├── README.md
└── assets/
    ├── auction-overview.png
    ├── team-budgets.png
    └── player-performance.png
```

*Add your dashboard screenshots to the `assets` folder and keep the image names consistent with the paths above.*

## 📷 Dashboard Preview

Explore the three pages of the interactive Power BI report below.

### 1. Auction Overview

![IPL Auction Dashboard - Auction Overview](https://raw.githubusercontent.com/analyst-arbaz/IPL_Auction_Dashboard/e667a1b07a088a815dcdb440ce11f75b382a34bf/Dashboard%201.png)

### 2. Team Budgets

![IPL Auction Dashboard - Team Budgets](https://raw.githubusercontent.com/analyst-arbaz/IPL_Auction_Dashboard/e667a1b07a088a815dcdb440ce11f75b382a34bf/Dashboard%202.png)

### 3. Player Performance

![IPL Auction Dashboard - Player Performance](https://raw.githubusercontent.com/analyst-arbaz/IPL_Auction_Dashboard/e667a1b07a088a815dcdb440ce11f75b382a34bf/Dashboard%203.png)

## 💡 Skills Demonstrated

- Power BI dashboard development
- Data visualisation and reporting
- DAX measures and calculations
- Data modelling and player-name mapping
- Team budget and spending analysis
- Player performance analysis
- Interactive report design
- Analytical thinking and data storytelling

## 👨‍💻 Author

**Arbaz Khan**  
M.Sc. Computer Science | Aspiring Data Analyst / Power BI Developer

- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/arbaz-data-analyst/)
- **GitHub:** [analyst-arbaz](https://github.com/analyst-arbaz)
- **Portfolio:** [View my portfolio](https://analyst-arbaz.github.io/)

---

⭐ If you find this project useful, consider giving the repository a star.

*Built with Microsoft Power BI.*
