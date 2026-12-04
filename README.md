# Fantasy Premier League (2025/26) — Interactive Power BI Dashboard

An interactive multi-page analytics dashboard for the **Fantasy Premier League (2025/26)** season through **GW 28**, covering cumulative league standings, matchweek dynamics, player scouting & value, team of the week, and a 5-chapter season story.

## Key Features
- **League Standings & Match Dynamics:** Cumulative standings (`MP`, `W`, `D`, `L`, `GF`, `GA`, `GD`, `PTS`, `Rank`) and matchweek goal/assist trends.
- **Top Performers:** Leaders across goals, assists, total fantasy points, clean sheets, and defensive contributions (`DefCon`).
- **Scouting & Player Value:** Evaluating players by points per million (`PTS/1M`), form, price bands, and head-to-head player comparisons.
- **Match Center & Team of the Week:** Gameweek-by-gameweek results/highlights and best XI breakdown.
- **Season Story:** 5-chapter narrative (*Goal Rush*, *Title Race*, *Surprises*, *Champions*, and *Best & Worst Gameweek*).

## Tools & Data Model
- **Tools:** Power BI, DAX, Star Schema Data Modeling.
- **Model Structure:** Star Schema centered around `Fact_Player_Fixtures` with dimension tables (`Dim_teams`, `Dim_players`, `Dim_Gameweeks`, `Dim_position`, `Dim_status`, `Dim_Fixtures`).

## Dashboard Preview

### Landing & Intro
![Landing](01_landing.png)
![Intro Splash](02_intro_splash.png)

### League Standings
![Standing](03_standing.png)
![Standing Filters](04_standing_filters.png)
![Standing GW 11](05_standing_gw11.png)

### Scouting & Player Value
![Scouting](06_scouting.png)
![Scouting Compare](07_scouting_compare.png)
![Scouting Compare Players](08_scouting_compare_players.png)

### Match Center
![Match Center](09_match_center.png)

### Team of the Week (TOTW)
![TOTW 3-4-3](10_totw_3-4-3.png)
![TOTW 4-4-2](11_totw_4-4-2.png)

### Season Story
![Chapter 1: Goal Rush](12_story_ch1_goal_rush.png)
![Chapter 2: Title Race](13_story_ch2_title_race.png)
![Chapter 3: Surprises](14_story_ch3_surprises.png)
![Chapter 4: Champions](15_story_ch4_champions.png)
![Chapter 5: Best & Worst](16_story_ch5_best_worst.png)

## Acknowledgments
Special thanks to my instructor **[Mention Instructor Name]** and my mentor **[Mention Mentor Name]** for their guidance and feedback.
