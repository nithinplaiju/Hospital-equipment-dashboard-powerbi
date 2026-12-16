# Hospital Equipment Management Dashboard (Power BI)



## 1. Project Overview

This project is an interactive Power BI dashboard that gives hospital management a clear view of the condition of their medical equipment. It was designed from a biomedical engineer's perspective, covering equipment availability, maintenance schedules, breakdowns, downtime and service costs.

## 2. Business Problem

Hospitals depend on equipment such as ventilators, defibrillators and X-ray machines. When a device is overdue for service or breaks down, patient care can be affected.

Management needs to know quickly:

- How many devices are available, under maintenance or broken down
- Which departments hold the most equipment
- Where maintenance money is being spent
- Which devices lose the most time to downtime
- Which devices have missed their maintenance date

## 3. Objectives

1. Monitor equipment status and availability.
2. Analyse the distribution of equipment across departments.
3. Analyse maintenance costs by equipment type.
4. Identify equipment with the highest downtime.
5. Flag overdue maintenance so action can be taken.

## 4. Dataset

A sample dataset of 50 medical devices, created  to simulate hospital equipment records. **It is not real hospital data.**

| Column           | Description                                 |
| ---------------- | ------------------------------------------- |
| Equipment_ID     | Unique device ID (EQ001 to EQ050)           |
| Equipment_Name   | Type of device (for example Ventilator)     |
| Department       | Department where the device is used         |
| Status           | Operational, Under Maintenance or Breakdown |
| Last_Maintenance | Date of the last service                    |
| Next_Maintenance | Date the next service is due                |
| Downtime_Hours   | Hours the device was unavailable            |
| Maintenance_Cost | Maintenance cost of the device              |
| Criticality      | High, Medium or Low                         |

Equipment types: ECG machine, patient monitor, ventilator, infusion pump, defibrillator, ultrasound, X-ray machine, suction machine and autoclave.

Departments: ICU, Emergency, Cardiology, Radiology, General Ward, OT and CSSD.

## 5. Tools and Skills

- **Power BI Desktop** for report design
- **Power Query** for loading the CSV and checking data types
- **DAX** for a calculated column and measures
- **Data visualisation** for KPI cards, donut chart, bar charts, table and slicer

## 6. Methodology

1. **Data loading:** Imported `equipment.csv` into Power BI and confirmed text, date and number data types in Power Query.
2. **Calculated column:** Created `Maintenance Alert`, which labels each device as Overdue or OK by comparing its due date with a fixed report date.
3. **Measures:** Created DAX measures for the KPI cards.
4. **Visuals:** Built the cards, charts, table and a Department slicer.
5. **Formatting:** Applied a consistent navy and color-coded theme.

### Key DAX

```DAX
Maintenance Alert = IF(Equipment[Next_Maintenance] < DATE(2026,11,9), "Overdue", "OK")

Total Equipment = COUNTROWS(Equipment)

Operational = CALCULATE(COUNTROWS(Equipment), Equipment[Status] = "Operational")

Under Maintenance = CALCULATE(COUNTROWS(Equipment), Equipment[Status] = "Under Maintenance")

Breakdown = CALCULATE(COUNTROWS(Equipment), Equipment[Status] = "Breakdown")

Overdue Maintenance = CALCULATE(COUNTROWS(Equipment), Equipment[Maintenance Alert] = "Overdue")
```

The report date is fixed at **9 November 2026** so the figures stay consistent whenever the file is opened.

## 7. Dashboard Components

| Component                                                             | Purpose                                |
| --------------------------------------------------------------------- | -------------------------------------- |
| KPI cards (Total, Operational, Under Maintenance, Overdue, Breakdown) | Overall equipment health at a glance   |
| Equipment Status donut                                                | Share of devices by status             |
| Department-Wise Distribution                                          | Where equipment is concentrated        |
| Maintenance Cost Analysis                                             | Maintenance cost by equipment type     |
| Breakdown and Downtime Analysis                                       | Downtime hours by equipment type       |
| Overdue Maintenance table                                             | Devices that missed their service date |
| Department slicer                                                     | Filters the whole page by department   |

## 8. Key Findings

- 42 of 50 devices (84%) are operational; 5 are under maintenance and 3 have broken down.
- ICU (12) and Emergency (11) hold the most equipment.
- X-ray machines (34,500) and ventilators (30,000) have the highest maintenance cost.
- Ventilators (69 hours) and X-ray machines (62 hours) have the highest downtime.
- 6 devices were overdue for maintenance on the report date, including 2 breakdowns (an X-ray machine and an ECG machine).

## 9. Recommendations

1. Prioritise preventive maintenance for ventilators and X-ray machines, which combine high cost with high downtime.
2. Service the 6 overdue devices first, starting with the X-ray machine that is 60 days overdue.
3. Keep backup units in ICU and Emergency, where equipment concentration is highest.
4. Review replacement plans for devices with repeated breakdowns.

## 10. Limitations

- The dataset is simulated and small (50 records).
- Each device has a single cost and downtime value, so monthly trends are not shown.
- The report date is fixed rather than live.

## 11. Repository Contents

| File                                             | Description                                  |
| ------------------------------------------------ | -------------------------------------------- |
| `Hospital_Equipment_Dashboard.pbix`              | Power BI report (open with Power BI Desktop) |
| `equipment.csv`                                  | Sample dataset                               |
| `dashboard.png`                                  | Dashboard screenshot                         |
| `Hospital_Equipment_Dashboard.pdf`               | PDF export of the dashboard                  |
| `Hospital_Equipment_Dashboard_Presentation.pptx` | Project presentation                         |

## 12. How to Use

1. Download `Hospital_Equipment_Dashboard.pbix`.
2. Open it in Power BI Desktop.
3. If asked, point the data source to your local copy of `equipment.csv`.

## 13. Author

&#x20;Nithin p Laiju
