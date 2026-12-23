# NFL 2026 Stat Sheet data (through Week 15)

Plain-file copy of the data behind https://mpatricio1.github.io/NFL-Stats/ , rebuilt every Wednesday with the page. Data as of 2026-12-23.
Sources: nflverse (play-by-play EPA, Next Gen Stats, FTN charting, PFR advanced stats, snap counts, rosters) and FTN's weekly DVOA ratings.

## Files

- [data.json](data.json): The full dataset the page is drawn from (every file listed here, plus team colors and per-team detail)
- [team_summary.csv](team_summary.csv): One row per team: record, points, EPA/play and success rate (offense, defense, pass, rush) with ranks, FTN DVOA, broken tackles, pressure, coverage allowed, FTN charting rates, average personnel on the field, accepted penalties, presnap motion, play action by QB alignment, heavy sets (32 rows)
- [dvoa.csv](dvoa.csv): FTN DVOA ratings through Week 15 (total, offense, defense, special teams, with ranks) (32 rows)
- [team_efficiency.csv](team_efficiency.csv): Team EPA, success rate, points and ranks (also inside team_summary.csv) (32 rows)
- [qbs.csv](qbs.csv): Quarterbacks: EPA per dropback, CPOE, success rate, sack rate, NGS time to throw and aggressiveness (q = meets NGS qualifier) (66 rows)
- [rushers.csv](rushers.csv): Rushers league-wide: carries, yards, EPA per carry, success rate, NGS rush yards over expected (112 rows)
- [receivers_ngs.csv](receivers_ngs.csv): Receivers and TEs league-wide (NGS qualifiers): targets, separation, YAC over expected, intended air yards (121 rows)
- [qb_pressure_to_sack.csv](qb_pressure_to_sack.csv): QB pressures, sacks and pressure-to-sack rate (PFR) (65 rows)
- [broken_tackles_team.csv](broken_tackles_team.csv): Broken tackles by team (PFR, rushing + receiving), per game and rank (32 rows)
- [broken_tackles_leaders.csv](broken_tackles_leaders.csv): Broken tackle leaders (PFR) (10 rows)
- [personnel_avg_on_field.csv](personnel_avg_on_field.csv): Average players on the field per snap by position (from snap counts) (32 rows)
- [motion_team.csv](motion_team.csv): Presnap motion by team (FTN is_motion + pbp EPA): motion rate and EPA/play, yards/play, success rate with (_m) and without (_n) motion, all plays / pass_ / run_, offense (o_) and defense faced (d_), with ranks (32 rows)
- [pa_under_center_team.csv](pa_under_center_team.csv): Play action from under center by team (FTN is_play_action + qb_location U, pbp EPA): rate = share of all dropbacks, arate = share of under-center dropbacks; EPA/play, yards/play, success rate on those plays (_m) and on all dropbacks without play action (_n); offense (o_) and defense faced (d_), with ranks (32 rows)
- [pa_shotgun_team.csv](pa_shotgun_team.csv): Play action from shotgun by team (FTN qb_location S; pistol is in formation_splits_team.csv), same columns as pa_under_center_team.csv (32 rows)
- [formation_splits_team.csv](formation_splits_team.csv): Plays by QB alignment (kind qb: U under center, S shotgun, P pistol) and backfield (kind bf: 0, 1, 2, 3+ players besides the QB, jumbo = extra lineman reported eligible) for each team, offense (side o) and defense faced (side d), team LG = league: plays, share, EPA/play, success rate, dropbacks and runs with EPA, play action count, share and EPA with/without (520 rows)
- [heavy_sets_team.csv](heavy_sets_team.csv): Heavy sets by team: plays with 2+ players in the backfield besides the QB (FTN n_offense_backfield) or an extra lineman reported eligible (jumbo; a proxy, since per-play personnel isn't published for 2026), same columns as motion_team.csv (32 rows)
- [situational_splits_team.csv](situational_splits_team.csv): Situational splits by team, offense (side o) and defense (side d), team LG = league: key pass/run, early (1st+2nd), d1-d4 by down, d3s/d3m/d3l (3rd and 1-3/4-6/7+), own (own half), opp (opp 21-50), rz (red zone), g2g (goal to go), rztd (red-zone trips; conv = TD share), game state from the unit's side up9/up1/tied/dn1/dn9 (score margin 9+ / 1-8) and neu (win prob 20-80%, outside last 2 min of a half), hud/nohud (FTN no-huddle, charted games), pass attempts by depth ay_b/ay_s/ay_i/ay_d (air yards <0, 0-9, 10-19, 20+) and direction loc_l/loc_m/loc_r (share = share of attempts, cmp = completion rate); plays, share, EPA/play, success rate, yards/play, conv = 3rd/4th-down conversion, with ranks (offense 1 = highest, defense 1 = lowest allowed; no rank under 10 plays) (1980 rows)
- [penalties_team.csv](penalties_team.csv): Accepted penalties by team: count and yards, split offense/defense/special teams, first downs given by defensive fouls; per game and rank (1 = fewest) (32 rows)
- [ftn_offense.csv](ftn_offense.csv): FTN charting rates, offense: play action, motion, interceptable throws, drops, blitzes faced, out of pocket, screens (32 rows)
- [ftn_defense.csv](ftn_defense.csv): FTN charting rates, defense (same columns, as faced/allowed) (32 rows)
- [team_games.csv](team_games.csv): Game log: opponent, score, EPA, success rate, yards, turnovers (all 32 teams, team column) (448 rows)
- [team_pa_split.csv](team_pa_split.csv): Play action vs. not: EPA per dropback (all 32 teams, team column) (64 rows)
- [team_blitz.csv](team_blitz.csv): Blitzed vs. not: EPA per dropback (all 32 teams, team column) (64 rows)
- [team_qb_ngs.csv](team_qb_ngs.csv): NGS passing by week (week 0 = season) (all 32 teams, team column) (491 rows)
- [team_rushers.csv](team_rushers.csv): Team rushers: carries, yards, EPA, success rate, RYOE (all 32 teams, team column) (188 rows)
- [team_rush_pfr.csv](team_rush_pfr.csv): Yards before and after contact (PFR) (all 32 teams, team column) (328 rows)
- [team_bt_players.csv](team_bt_players.csv): Broken tackles by player (PFR) (all 32 teams, team column) (592 rows)
- [team_lanes.csv](team_lanes.csv): Run results by gap/lane (all 32 teams, team column) (252 rows)
- [team_rec.csv](team_rec.csv): Receiving: targets, share, EPA/target, separation, YAC over expected (all 32 teams, team column) (442 rows)
- [team_snaps.csv](team_snaps.csv): Snap counts and shares, offense and defense (all 32 teams, team column) (2181 rows)
- [team_defense.csv](team_defense.csv): Defenders: snaps, coverage allowed, pressures, missed tackles, tackles, sacks (all 32 teams, team column) (883 rows)
- [team_st.csv](team_st.csv): Special teams: kicking, punting, returns (all 32 teams, team column) (272 rows)
- [team_sacks.csv](team_sacks.csv): Every sack taken, with FTN context (rushers, blitzers, QB fault) and bucket (all 32 teams, team column) (1074 rows)
- [team_backs.csv](team_backs.csv): Offense by backs in the backfield (FTN), with league comparison (all 32 teams, team column) (96 rows)
- [team_box_off.csv](team_box_off.csv): Designed runs by defenders in the box (FTN), with league comparison (all 32 teams, team column) (96 rows)
- [team_box_def.csv](team_box_def.csv): Run defense by box count (FTN), with league comparison (all 32 teams, team column) (96 rows)
- [team_rush_def.csv](team_rush_def.csv): Pass defense by number of pass rushers (FTN), with league comparison (all 32 teams, team column) (96 rows)
- [team_penalty_players.csv](team_penalty_players.csv): Accepted penalties by player and page section (QB, RB, WR incl. TE, OL, FRONT, DB; ST = any flag on a kick or punt) (all 32 teams, team column) (1283 rows)
- [team_penalties_by_group.csv](team_penalties_by_group.csv): Accepted penalties by page section: flags, yards and per-game rank among 32 teams, 1 = fewest (TEAM = no player named) (all 32 teams, team column) (288 rows)
- [penalties.csv](penalties.csv): Every accepted foul: game, week, team, phase (off/def/st), type, yards, player, roster position, page section (3045 rows)
- [team_coverage_by_group.csv](team_coverage_by_group.csv): Coverage allowed by position group (CB, S, LB, Edge/DL), PFR (all 32 teams, team column) (137 rows)
- [commentary.csv](commentary.csv): Hand-written team write-ups, one row per team and section (512 rows)
- [commentary.md](commentary.md): The same write-ups as one readable Markdown file (512 rows)

## Columns in team_summary.csv

- `team`: nflverse abbreviation (LA = Rams, LAC = Chargers, LV = Raiders).
- `off_epa`, `def_epa`: expected points added per play (nflverse play-by-play). Higher is better on offense; lower (more negative) is better on defense.
- `off_sr`, `def_sr`: success rate, share of plays with positive EPA.
- `*_pass_epa`, `*_rush_epa`: the same split by pass (per dropback, sacks included) and designed run.
- `proe`: pass rate over expected, in percentage points.
- `sack_rate`, `def_sack_rate`: sacks per dropback, taken and made.
- `pf`, `pa`, `w`, `l`, `t`, `gp`, `pt_diff`, `pf_pg`, `pa_pg`: points and record.
- Any column ending `_rk` is a rank out of 32 where 1 is best (for defense, 1 is the stingiest).
- `dvoa_*`: FTN DVOA, percent better (+) or worse (-) than average, adjusted for situation and opponent. Negative defensive DVOA is good.
- `bt`, `bt_pg`, `bt_rk`: broken tackles by the team's ball carriers (PFR), total, per game and rank.
- `pressure_*`, `pressures_pg`: pressures generated by the defense (PFR).
- `cov_allowed_*`: passing allowed in coverage, per PFR charting (can exceed actual passing yards).
- `ftn_off_*`, `ftn_def_*`: FTN charting rates (share of dropbacks or plays) and counts.
- `avg_on_field_*`: average number of players at each position per snap.
- `penalties_*`: accepted penalties committed by the team (nflverse play-by-play; declined and offsetting fouls excluded). `n`, `yds`, `off_n`, `def_n`, `st_n` (flags on kicks and punts), `fd` (first downs given by defensive fouls), each with `_pg` per game and `_rk`, where 1 is fewest.
- `motion_*`: presnap motion (FTN charting, every pass and run play). `o_` offense, `d_` defense faced; `pass_` / `run_` split by dropbacks and designed runs. `rate` = share of plays with motion (`_rk` 1 = most). `epa_m` / `epa_n`, `ypp_m` / `ypp_n`, `sr_m` / `sr_n` = EPA per play, yards per play and success rate with and without motion; `gain` = `epa_m` minus `epa_n`. `n` plays, `n_m` plays with motion. EPA ranks: 1 is best.
- `pa_uc_*`, `pa_gun_*`: play action from under center (FTN qb_location U) and from shotgun (S), dropbacks only; pistol is in formation_splits_team.csv. `rate` = share of all dropbacks (`_rk` 1 = most), `arate` = share of that alignment's dropbacks. `_m` = those play-action plays, `_n` = every dropback without play action from any alignment; `n_m` and `n_o` are their play counts, `n` all dropbacks. Other columns as in `motion_*`.
- `heavy_*`: heavy sets, meaning two or more players in the backfield besides the QB (FTN n_offense_backfield >= 2) or an extra lineman reported as eligible (jumbo). Play-level personnel groupings aren't published for 2026, so this is a proxy: it counts fullback, two-back, H-back and jumbo looks, not extra tight ends on the line with one back. `_m` heavy, `_n` all other plays, `n_o` their count; columns as in `motion_*`.
