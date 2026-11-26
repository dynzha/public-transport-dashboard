# Public Transport Performance Dashboard (Power BI)

An exploratory Power BI dashboard that answers one question for a transit operations manager:
**why are customers complaining, and what should we fix first?**

Built for **DSC651: Data Representation and Reporting Techniques**, Bachelor of Computer Science (Hons.), Universiti Teknologi MARA (UiTM), November 2026.

![Bus: 23% of passengers but 48% of complaints](images/01-passenger-vs-complaint-share.png)

---

## Key findings

| Metric | Network | Bus | MRT | LRT | KTM |
|---|---|---|---|---|---|
| Passenger share (%) | 100.0 | 22.9 | 36.0 | 28.1 | 13.0 |
| Complaint share (%) | 100.0 | **47.9** | 20.0 | 18.6 | 13.4 |
| Average delay (min) | 6.11 | **9.32** | 3.54 | 4.03 | 6.44 |
| Average satisfaction (1–5) | 3.96 | **3.66** | 4.16 | 4.16 | 3.96 |
| Average occupancy (%) | 82.1 | 88.8 | 80.2 | 79.9 | 73.3 |

1. **Buses are the weak link.** Buses carry 22.9% of passengers but receive 47.9% of complaints. Route **B03** is the worst route: 12.6 min average delay and 16.1% of all complaints from only 9% of records.
2. **Delay drives dissatisfaction.** Delay is the strongest driver of complaints (r = 0.70) and lower satisfaction (r = −0.53). Trips delayed 15+ minutes get about 5× more complaints than trips under 2 minutes. Heavy rain nearly doubles bus delays (7.9 → 15.4 min), and service disruptions (5.3% of trips) cause 14.8% of all complaints.
3. **Peak hours are over capacity while nights run half-empty.** 28.4% of trips are overcrowded. Evening buses average 104% occupancy, while night services run at 39–52%.

### Recommendations

| Priority | Action | Target to track on the dashboard |
|---|---|---|
| 1 | Audit Route B03 (scheduling, traffic hotspots, bus lanes) and apply fixes across all bus routes | Bus average delay below 7.0 min |
| 2 | Wet-weather and disruption plan: standby buses, live passenger alerts | Heavy-rain bus delay below 10.0 min |
| 3 | Move vehicles from night services to morning and evening peaks | Overcrowded trips below 15% |

---

## Dashboard pages

The report has 5 pages with shared KPI cards (total passengers, complaints, average delay, satisfaction, % overcrowded) and slicers for transport mode, time period, weather and month.

| Page | What it answers |
|---|---|
| **Home** | Navigation |
| **Overview** | How is the network performing overall? |
| **Service Reliability** | Where and why are services late? |
| **Capacity & Demand** | When and where are we overcrowded? |
| **Drivers** | What external factors (weather, disruptions, events) make things worse? |

### Overview
| | |
|---|---|
| ![Monthly trend](images/02-monthly-trend.png) | ![Average delay by mode](images/03-delay-by-mode.png) |

### Service Reliability
| | |
|---|---|
| ![Longer delays mean more complaints](images/04-delay-vs-complaints-satisfaction.png) | ![Complaints per record by route](images/05-complaints-by-route.png) |

![Route delay vs satisfaction](images/06-route-delay-vs-satisfaction.png)

### Capacity & Demand
| | |
|---|---|
| ![Occupancy heatmap](images/07-occupancy-heatmap.png) | ![Passengers by time period](images/08-passengers-by-time-period.png) |
| ![Passengers by zone](images/09-passengers-by-zone.png) | ![Occupancy by day type](images/10-occupancy-by-day-type.png) |

### Drivers
| | |
|---|---|
| ![Heavy rain doubles bus delays](images/11-weather-delay.png) | ![Disruptions triple complaints](images/12-disruptions.png) |

![Delay by special event](images/13-special-events.png)

---

## Data

- **Source:** synthetic dataset of **1,000 trip records** (fictional data created for academic use), covering 4 modes (Bus, MRT, LRT, KTM), 12 routes and 12 months.
- `data/Public_Transport_Usage_raw.xlsx`: raw data (22 columns) plus a data dictionary sheet.
- `data/Public_Transport_Clean.csv`: cleaned data with 6 added helper columns:

| Added column | Purpose |
|---|---|
| `Month_No`, `Time_Order` | Sort months and time periods in the correct order |
| `Delay_Band`, `Delay_Band_Order` | Group delays into 0–2, 2–5, 5–10, 10–15 and 15+ min bands |
| `Occupancy_Band`, `Overcrowded` | Flag trips at or above 100% capacity |

## Tools
Power BI Desktop · DAX · Power Query · Excel

## How to open
1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows).
2. Download `dashboard/Public_Transport_Dashboard.pbix` and open it. The data is already included in the file.

## Team
Group project for DSC651 (class CDCS2306A, 4 members): Masdiana binti Mahasim, Aina Sufia Qaisara binti Roslan, Siti Zulaikha binti Othman and Izyan Sarihah binti Ismail.

**My part (Masdiana):** data preparation, the 5-page Power BI dashboard and the analysis behind the findings. My teammates handled the written report.
