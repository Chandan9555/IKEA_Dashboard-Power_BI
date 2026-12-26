# IKEA E-commerce Customer Analytics Dashboard

## Project Overview
An interactive Power BI dashboard exploring e-commerce revenue, customer segmentation, RFM analysis and customer churn. The project uses an Excel dataset and a Power BI report to support customer and sales analysis.

## Objectives
- Track total revenue, total customers and average customer value.
- Explore customer segments and churn percentage.
- Analyze revenue and customer trends over time.
- Compare customer metrics across countries and segments.
- Support customer retention and marketing decisions.

## Tools Used
- Microsoft Power BI Desktop
- Microsoft Excel
- DAX (Power BI measures)

## Project Files
- `IKEA.pbix` — Interactive Power BI report.
- `EcommerceDashboard.xlsx` — Excel dataset used for analysis.

## Dataset
The Excel workbook contains 779,495 data rows and 19 columns in Sheet1.

Key fields include:
- Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer_ID, Country
- SourceSheet, InvoiceMonth, Revenue
- Recency, Frequency, Monetary
- R_Score, F_Score, M_Score, Segment, IsChurned

## Dashboard Features
### Overview
- KPI cards: Total Customers, Total Revenue, Avg Customer Value and Churned %.
- Revenue and customer comparisons by segment.
- Customer churn and time-based trend visuals.
- Interactive filters for month, quarter, country, segment and churn status.

### RFM Analysis
- Customer segmentation using recency, frequency and monetary value.
- Segment-level customer and average customer value comparisons.
- Country-level customer value analysis.
- Monthly, quarterly and yearly trend exploration.

## Analysis Workflow
1. Prepare transaction and customer-level fields in Excel.
2. Load the dataset into Power BI.
3. Build measures for customer and revenue KPIs.
4. Create RFM and churn-focused visuals.
5. Add slicers and report navigation for interactive exploration.

## Skills Demonstrated
- Data analysis and KPI development
- Power BI dashboard design
- DAX measures
- RFM customer segmentation
- Customer churn analysis
- E-commerce revenue analysis
- Interactive data visualization
