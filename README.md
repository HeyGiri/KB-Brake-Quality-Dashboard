# Brake Component Manufacturing Quality Dashboard
## Knorr-Bremse Domain | Power BI Portfolio Project

### Business Problem
Brake component manufacturing quality directly impacts railway safety and supplier reliability. 
This dashboard provides operational visibility into defect rates, supplier performance, 
plant efficiency, and batch-level traceability across a multi-site manufacturing operation.

### Dataset
Synthetic dataset — 1,000 rows, 18 columns — representing brake component manufacturing 
data across 3 plants (Pune, Vadodara, Chennai), 5 suppliers, and 5 product lines 
(Disc Brake, Drum Brake, Brake Caliper, Brake Pad, Brake Rotor) over 12 months (2024).

**Key columns:** Batch_ID, Date, Plant, Product_Line, Supplier, Shift, Units_Produced, 
Units_Passed, Defects, Defect_Type, Rework_Units, Scrap_Units, On_Time_Delivery, 
Delivery_Delay_Days, Cycle_Time_Minutes

### Dashboard Pages

**Page 1 — Quality Overview**
- Overall Defect Rate %, First Pass Yield %, Total Units Produced KPI cards
- Defect Rate % by Product Line
- Defect Type Breakdown donut chart
- Monthly Defect Rate % trend
- Plant slicer for cross-filtering

**Page 2 — Supplier Performance**
- On Time Delivery % KPI card
- Defect Rate % by Supplier
- On-Time vs Late delivery split by Supplier
- Supplier scorecard table — Defect Rate % and OTD%

**Page 3 — Plant & Shift Analysis**
- Plant x Product Line defect rate matrix
- Defects by Shift (Morning/Afternoon/Night)
- Average Cycle Time by Month trend

**Page 4 — Drill Through Detail**
- Batch-level detail table with drill-through from Supplier visuals
- Filterable by Supplier, Plant, Product Line

### DAX Measures Written

Defect Rate % = DIVIDE(SUM(KB_Brake_Quality_Dataset[Defects]), SUM(KB_Brake_Quality_Dataset[Units_Produced])) * 100

First Pass Yield % = DIVIDE(SUM(KB_Brake_Quality_Dataset[Units_Passed]), SUM(KB_Brake_Quality_Dataset[Units_Produced])) * 100

On Time Delivery % = DIVIDE(COUNTROWS(FILTER(KB_Brake_Quality_Dataset, KB_Brake_Quality_Dataset[On_Time_Delivery] = "Yes")), COUNTROWS(KB_Brake_Quality_Dataset)) * 100

Scrap Rate % = DIVIDE(SUM(KB_Brake_Quality_Dataset[Scrap_Units]), SUM(KB_Brake_Quality_Dataset[Units_Produced])) * 100

MTD Defects = CALCULATE(SUM(KB_Brake_Quality_Dataset[Defects]), DATESMTD(KB_Brake_Quality_Dataset[Date]))

### Key Insights
- Overall defect rate: 6.4% across all plants and product lines
- SupplierD has lowest On-Time Delivery at 54.5% — highest delivery risk
- SupplierC has highest defect rate at 6.8% — highest quality risk
- Vadodara plant shows highest overall defect rate at 6.6%
- Night shift produces highest defect count across all plants

### Tools Used
- Power BI Desktop
- DAX
- CSV dataset (synthetic, generated for portfolio demonstration)

### Author
Girdhar Shrivastava | Senior PLM Engineer | M.Tech Railway Engineering (GSV)
linkedin.com/in/girdhar-shrivastava
