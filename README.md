# 🚛 Transport & Logistics Analytics Dashboard
### Power BI Capstone Project

A **6-page Power BI dashboard** built on a trucking and logistics dataset covering executive performance, revenue and load analysis, lane profitability, driver performance, safety risk, and city-level delivery intelligence — across 15 interconnected data tables and 85,000+ trips.

---

## 📊 Dashboard Pages

| # | Page | Visuals | Focus |
|---|---|---|---|
| 1 | **Executive Overview** | 17 | Revenue · Profit · On-Time Rate · Cost Breakdown |
| 2 | **Revenue / Load / Trip** | 11 | Lane revenue · Load volume · Freight type · Trip trends |
| 3 | **Lane & Route Performance** | 12 | Best/worst lanes · Rev per mile · Scatter · Route table |
| 4 | **Driver** | 13 | Composite score · MPG gauge · On-time trend · Scorecard |
| 5 | **Safety** | 9 | Claims · At-fault · Preventable cost · Incident breakdown |
| 6 | **City / Event** | 7 | Delivery events · City revenue · Detention · On-time flag |

> Canvas size: **1280 × 720** (16:9 standard) · Theme: Power BI CY25SU12

---

## 🗂️ Page Breakdown

### Page 1 — Executive Overview
The top-level command centre. Combines KPI cards, a monthly revenue trend, cost breakdown, and booking type profitability in one view.

**Visuals:**
- **KPI Cards** — Total Revenue · Gross Profit · Revenue per Mile · Avg On-Time Rate · Active Drivers
- **Line Chart** — Revenue vs Cost vs Gross Profit, monthly trend
- **Donut Chart** — Cost breakdown: Fuel · Maintenance · Safety Claims
- **Column Chart** — Revenue by Load Type (Refrigerated vs Dry Van)
- **Column Chart** — Profit Margin % by Booking Type (Dedicated · Contract · Spot)
- **Slicer** — Booking Type
- **Navigation Buttons** — 6 action buttons for page-to-page navigation

---

### Page 2 — Revenue / Load / Trip
Deep dive into load volume, lane revenue, freight mix, and trip trends.

**Visuals:**
- **Bar Chart** — Revenue by Lane (Lane Short Code · Margin per Mile · Profit Margin %)
- **KPI Cards** — Total Miles · Total Pieces · Total Claim Amount · Total Maintenance Cost · Avg Revenue per Load
- **Treemap** — Trips by Home Terminal
- **Line Chart** — Total Loads by Month
- **Slicer** — Primary Freight Type (Customers table)
- **Slicer** — Event Type (Delivery Events)

---

### Page 3 — Lane & Route Performance
Full lane profitability analysis across all 58 routes with ranking, scatter plot, and detail table.

**Visuals:**
- **KPI Cards** — Best Lane Name & Rev/Mile · Worst Lane Name & Rev/Mile · Fleet Avg Rev/Mile · Avg Revenue per Load · Load Count
- **Bar Chart** — Top 10 Lanes by Revenue per Mile
- **Scatter Chart** — Revenue by Distance and Lane Name (Total Revenue · Typical Distance · Revenue per Mile)
- **Funnel Chart** — Lane ranking by origin state and revenue
- **Matrix (Pivot Table)** — Lane Detail Table: all 58 routes · Total Revenue · Revenue per Mile · Total Loads · Avg Revenue per Load
- **Slicer** — Origin State
- **Slicer** — Booking Type

---

### Page 4 — Driver
Comprehensive driver performance page with scorecard table, KPI cards, gauge, and monthly trend line.

**Visuals:**
- **Gauge** — Avg MPG (fleet average)
- **KPI Cards** — Avg On-Time Rate · Fleet Avg Score · Avg Idle Hours per Trip · Drivers Count · Avg Revenue per Driver · Total Incidents
- **Table** — Driver Scorecard: Full Name · Fleet Avg Score · Avg MPG · Avg On-Time Rate · Avg Revenue per Driver
- **Column Chart** — At-Fault Incidents by Driver (Full Name)
- **Line Chart** — Avg On-Time Rate monthly trend (dynamic chart title)
- **Slicer** — Employment Status
- **Slicer** — Preventable Flag

---

### Page 5 — Safety
Safety risk and financial impact page covering claims, at-fault incidents, and preventable costs.

**Visuals:**
- **KPI Cards** — Total Safety Claims · Preventable Claim Cost · Driver Incident Count · Safety Cost % of Revenue
- **Donut Chart** — Total Claim Amount by Incident Type
- **Bar Chart** — Safety Cost by Driver — Top Risk (Incident Count · At-Fault · Preventable · Vehicle Damage)
- **Pie Chart** — Incident Breakdown: At-Fault vs Preventable
- **Gauge** — Total Maintenance Cost

---

### Page 6 — City / Event
Delivery event intelligence at the city level — revenue, on-time performance, detention minutes, and trip concentration.

**Visuals:**
- **Bar Chart** — Revenue by Delivery Location City, split by Event Type
- **Bar Chart** — Revenue by Origin City with On-Time Flag breakdown
- **Pie Chart** — Total Loads by Event Type (Pickup vs Delivery)
- **Funnel Chart** — Cities with Highest Trip Count by Destination City
- **Funnel Chart** — Detention Minutes and On-Time Flag by Destination City
- **Slicer** — Load Type

---

## 📐 Measures & Calculated Columns

### Loads Table
```dax
Total Revenue =
SUM(loads[revenue]) + SUM(loads[fuel_surcharge]) + SUM(loads[accessorial_charges])

Gross Profit =
[Total Revenue] - [Total Cost]

Profit Margin % =
DIVIDE([Gross Profit], [Total Revenue], 0)

Avg Revenue per Load =
DIVIDE([Total Revenue], COUNTROWS(loads), 0)

Total Loads =
COUNTROWS(loads)

-- Calculated column
Load Month =
FORMAT(loads[scheduled_date], "MMM")
-- Sort by: Load Month Number = MONTH(loads[scheduled_date])
```

### Routes Table
```dax
Revenue per Mile =
DIVIDE([Total Revenue], SUM(trips[actual_distance_miles]), 0)

Margin per Mile =
DIVIDE([Total Revenue] - [Total Fuel Cost], SUM(trips[actual_distance_miles]), 0)

Fleet Avg Rev per Mile =
CALCULATE([Revenue per Mile], ALL(routes))

Best Lane Name =
CALCULATE(
    SELECTEDVALUE(routes[Lane Name]),
    TOPN(1, ALLSELECTED(routes[Lane Name]), [Revenue per Mile], DESC)
)

Best Lane Rev per Mile =
MAXX(ALLSELECTED(routes[Lane Name]), [Revenue per Mile])

Worst Lane Name =
CALCULATE(
    SELECTEDVALUE(routes[Lane Name]),
    TOPN(1, ALLSELECTED(routes[Lane Name]), [Revenue per Mile], ASC)
)

Worst Lane Rev per Mile =
MINX(ALLSELECTED(routes[Lane Name]), [Revenue per Mile])

vs Fleet Avg % =
DIVIDE([Revenue per Mile] - [Fleet Avg Rev per Mile], [Fleet Avg Rev per Mile], 0)

Lane Rank by Rev per Mile =
RANKX(ALL(routes[Lane Name]), [Revenue per Mile], , DESC, DENSE)

-- Calculated columns
Lane Name = routes[origin_city] & ", " & routes[origin_state]
          & " → "
          & routes[destination_city] & ", " & routes[destination_state]

Lane Short Code = routes[origin_state] & " → " & routes[destination_state]
```

### Driver M Metrics Table
```dax
Fleet Avg Score =
AVERAGEX(
    VALUES(driver_monthly_metrics[driver_id]),
    VAR vOT  = CALCULATE(AVERAGE(driver_monthly_metrics[on_time_delivery_rate]))
    VAR vMPG = CALCULATE(AVERAGE(driver_monthly_metrics[average_mpg]))
    VAR vREV = CALCULATE(SUM(driver_monthly_metrics[total_revenue]))
    VAR vIDL = CALCULATE(AVERAGE(driver_monthly_metrics[average_idle_hours]))
    VAR sOT  = DIVIDE(vOT  - 0.3652, 0.5077 - 0.3652) * 100
    VAR sMPG = DIVIDE(vMPG - 6.4422, 6.5631 - 6.4422) * 100
    VAR sREV = DIVIDE(vREV - 1749866, 2311844 - 1749866) * 100
    VAR sIDL = DIVIDE(7.3500 - vIDL, 7.3500 - 6.6778) * 100
    RETURN sOT * 0.30 + sMPG * 0.25 + sREV * 0.25 + sIDL * 0.20
)

Avg On-Time Rate (Driver Avg) =
AVERAGEX(
    VALUES(driver_monthly_metrics[driver_id]),
    CALCULATE(AVERAGE(driver_monthly_metrics[on_time_delivery_rate]))
)

Avg MPG =
AVERAGE(driver_monthly_metrics[average_mpg])

Avg Idle Hours per Trip =
AVERAGE(driver_monthly_metrics[average_idle_hours])

Avg Revenue per Driver =
DIVIDE([Total Revenue], DISTINCTCOUNT(driver_monthly_metrics[driver_id]), 0)

Active Drivers =
CALCULATE(
    DISTINCTCOUNT(drivers[driver_id]),
    drivers[employment_status] = "Active"
)

Terminated Drivers =
CALCULATE(
    DISTINCTCOUNT(drivers[driver_id]),
    drivers[employment_status] = "Terminated"
)

Total Trips =
SUM(driver_monthly_metrics[trips_completed])
```

### Drivers Table
```dax
Drivers count =
DISTINCTCOUNT(drivers[driver_id])

Driver Incident Count =
CALCULATE(COUNTROWS(safety_incidents))

Driver Trips Count =
CALCULATE(DISTINCTCOUNT(trips[trip_id]))

-- Calculated column
Full name = drivers[first_name] & " " & drivers[last_name]
```

### Safety Incidents Table
```dax
Total Safety Claims =
SUM(safety_incidents[claim_amount])
-- Use claim_amount only — equals vehicle_damage + cargo_damage in 97.6% of rows
-- Adding all three columns together will triple-count every incident

Preventable Claim Cost =
CALCULATE(
    SUM(safety_incidents[claim_amount]),
    safety_incidents[preventable_flag] = TRUE
)

At Fault Incidents =
CALCULATE(
    COUNTROWS(safety_incidents),
    safety_incidents[at_fault_flag] = TRUE
)

Preventable Incidents =
CALCULATE(
    COUNTROWS(safety_incidents),
    safety_incidents[preventable_flag] = TRUE
)

Total Incidents =
COUNTROWS(safety_incidents)

Total vehicle damage =
SUM(safety_incidents[vehicle_damage_cost])

Total Cargo Damage =
SUM(safety_incidents[cargo_damage_cost])

Safety Cost % of Revenue =
DIVIDE(SUM(safety_incidents[claim_amount]), [Total Revenue], 0)
```

### Fuel Purchases & Maintenance Tables
```dax
Total Fuel Cost =
SUM(fuel_purchases[total_cost])

Total Maintenance Cost =
SUM(maintenance_records[total_cost])
```

---

## 🔗 Data Model — Relationships

```
trips               → loads                trips[load_id]              → loads[Load_id]
loads               → routes               loads[route_id]             → routes[route_id]
trips               → drivers              trips[driver_id]            → drivers[driver_id]
trips               → trucks               trips[truck_id]             → trucks[truck_id]
delivery_events     → trips                delivery_events[trip_id]    → trips[trip_id]
fuel_purchases      → trucks               fuel_purchases[truck_id]    → trucks[truck_id]
maintenance_records → trucks               maintenance_records[truck_id] → trucks[truck_id]
safety_incidents    → drivers              safety_incidents[driver_id] → drivers[driver_id]
safety_incidents    → trips                safety_incidents[trip_id]   → trips[trip_id]
driver_monthly_metrics → drivers           driver_monthly_metrics[driver_id] → drivers[driver_id]
loads               → customers            loads[customer_id]          → customers[customer_id]
```

> All relationships: **Many-to-one · Single cross-filter direction**

---

## 📁 Dataset

```
📂 data/
├── customers.xlsx                  # 200 rows
├── delivery_events.xlsx            # 170,820 rows
├── driver_monthly_metrics.xlsx     # 4,464 rows
├── drivers.xlsx                    # 150 rows
├── facilities.xlsx                 # 50 rows
├── fuel_purchases.xlsx             # 196,442 rows
├── loads.xlsx                      # 85,410 rows
├── maintenance_records.xlsx        # 2,920 rows
├── routes.xlsx                     # 58 rows
├── safety_incidents.xlsx           # 170 rows
├── trailers.xlsx                   # 180 rows
├── trips.xlsx                      # 85,410 rows
├── truck_utilization_metrics.xlsx  # 3,312 rows
└── trucks.xlsx                     # 120 rows
```

---

## 📈 Key Findings

| Area | Metric | Value |
|---|---|---|
| Revenue | Total revenue | $298.6M |
| Profitability | Gross profit | $194.7M · 65.2% margin |
| Best lane | Philadelphia → New York | $3.62 / mile |
| Worst lane | Charlotte → Denver | $1.70 / mile |
| Fleet avg | Revenue per mile | $2.47 |
| Drivers | Fleet avg composite score | 53.9 / 100 |
| On-time | Driver-weighted avg | 44.6% |
| Safety | Total claims | $2.65M · $904K preventable |
| Fuel | Total spend | $95.5M |
| Maintenance | Total cost | $5.73M |

---

## ⚙️ Setup Instructions

1. Clone the repository
```bash
git clone https://github.com/your-username/transport-logistics-dashboard.git
```

2. Open `CAPSTONE.pbix` in **Power BI Desktop**

3. Update data source paths
   - Go to **Home → Transform Data → Data Source Settings**
   - Point each query to your local `/data/` folder

4. Refresh all tables — **Home → Refresh**

5. If normalisation constants shift after new data, update min/max values in `Fleet Avg Score`:
   - On-Time Rate: `min = 0.3652` · `max = 0.5077`
   - Avg MPG: `min = 6.4422` · `max = 6.5631`
   - Total Revenue: `min = 1,749,866` · `max = 2,311,844`
   - Avg Idle Hours: `min = 6.6778` · `max = 7.3500`

---

## 🛠️ Requirements

- Power BI Desktop (April 2024 or later)
- Microsoft Excel (source data files)
- No premium capacity required

---

## 📌 Notes

- `claim_amount` already equals `vehicle_damage_cost + cargo_damage_cost` — do not add all three to Total Cost
- `Avg On-Time Rate (Driver Avg)` is driver-equal-weighted (44.6%) — the trip-weighted version from `delivery_events` is 55.7%
- `Load Month` must be sorted by `Load Month Number` to render Jan → Dec correctly
- `fuel_purchases_1.xlsx` is a duplicate of `fuel_purchases.xlsx` — load only one file

---

## 📂 Repository Structure

```
📦 transport-logistics-dashboard
├── 📂 data/                    # Source Excel files
├── 📂 docs/                    # Page screenshots
│   ├── p1_executive_overview.png
│   ├── p2_revenue_load_trip.png
│   ├── p3_lane_performance.png
│   ├── p4_driver.png
│   ├── p5_safety.png
│   └── p6_city_event.png
├── CAPSTONE.pbix
└── README.md
```

---

## 📄 License

[MIT](https://choosealicense.com/licenses/mit/)

---

> Built with **Power BI Desktop** · **DAX** · **Excel** · **Python**
