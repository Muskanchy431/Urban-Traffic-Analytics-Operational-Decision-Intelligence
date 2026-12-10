# Case Study: Urban Traffic Patterns and Congestion Drivers

**Context:** Prodigy InfoTech Data Science internship, Task 5 (July 2025). Written up afterwards from the data and notebook in this repo.
**Question:** When does congestion occur, and which vehicle types drive it?

## Data
- `Traffic.xlsx`: 2,976 observations at 15-minute intervals over 31 days. Columns: time, date, weekday, car/bike/bus/truck counts, total, and a traffic situation label (low / normal / high / heavy). No missing values or duplicates.
- Source link: _add dataset source_

## Key findings
| Finding | Evidence |
|---|---|
| Two clear rush periods | Busiest hours: 16:00–17:00 (about 181 vehicles per 15 min), then 06:00 and 08:00 (about 174) |
| Quietest hours | 23:00–02:00 (about 42 vehicles per 15 min), roughly one quarter of peak |
| Congestion is concentrated | "Heavy" occurs in only 17 of 24 hours; at 16:00 it is 76.6% of intervals, 17:00 74.2%, 06:00 73.4% |
| Overall mix | normal 56.1%, heavy 22.9%, high 10.8%, low 10.2% |
| Cars dominate volume | Cars 60.1%, buses 13.4%, trucks 13.4%, bikes 13.1% |
| Cars and buses move with total traffic | Correlation with total: cars 0.97, bikes 0.80, buses 0.79 |
| Trucks run off-peak | Truck correlation with total is −0.56; average trucks per interval: 19.8 in "normal" vs 5.2 in "heavy" |
| Weekday vs weekend barely differs here | Average total 113.9 vs 115.1; heavy share 23.2% vs 22.0% |

## Method
Cleaned and validated the data, aggregated by hour and weekday, compared vehicle mix across congestion levels, and ran correlation and chi-square feature scoring.

## Limitations
- Only 31 days, so each weekday appears about four times. Weekday conclusions are tentative.
- The situation label appears to be derived from the counts themselves (a tree using the total reaches 100% accuracy), so "predicting" it from counts is circular. This notebook analyzes patterns and ranks features; it does not train a predictive model.
