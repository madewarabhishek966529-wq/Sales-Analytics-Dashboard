\# Sales Data Studio — 2026 Overview



An interactive Excel-based sales analytics dashboard and structured dataset tracking 100 sales transactions across 2026. Designed as a lightweight, formula-driven Business Intelligence (BI) studio with dynamic KPIs, regional and category breakdowns, and automated calculations.



\---



\## Project Overview



This repository contains `sales\_data\_studio.xlsx`, organized into two core sheets:



1\. \*\*`Data Studio`\*\* — Executive summary dashboard powered by live Excel formulas referencing the underlying transaction log. Displays high-level KPIs (Total Revenue, Total Profit, Total Orders, Units Sold, Average Order Value, and Overall Margin) alongside regional, category, and order status summaries.

2\. \*\*`Sales Data`\*\* — Granular transactional dataset containing \*\*100 orders\*\* spanning \*\*January 5, 2026 – December 7, 2026\*\* across 4 regions, 4 product categories, 15 products, and 12 sales representatives.



\---



\## Key Metrics Summary



\*Numbers below are derived directly from the 100 records in `Sales Data`.\*



| Metric | Value |

| :--- | :--- |

| \*\*Total Revenue\*\* | 258,492 |

| \*\*Total Cost\*\* | 130,571 |

| \*\*Total Profit\*\* | 127,921 |

| \*\*Overall Profit Margin\*\* | 49.49% |

| \*\*Total Orders\*\* | 100 |

| \*\*Total Units Sold\*\* | 815 |

| \*\*Average Order Value (AOV)\*\* | 2,584.92 |



\### Performance by Region



| Region | Orders | Revenue | Profit |

| :--- | :---: | :---: | :---: |

| \*\*South\*\* | 27 | 85,140 | 45,256 |

| \*\*North\*\* | 25 | 83,513 | 33,276 |

| \*\*West\*\* | 23 | 53,903 | 26,478 |

| \*\*East\*\* | 25 | 35,936 | 22,911 |



\### Performance by Category



| Category | Orders | Revenue | Profit |

| :--- | :---: | :---: | :---: |

| \*\*Electronics\*\* | 25 | 132,250 | 46,495 |

| \*\*Software\*\* | 33 | 75,312 | 57,897 |

| \*\*Furniture\*\* | 22 | 42,655 | 19,535 |

| \*\*Office Supplies\*\* | 20 | 8,275 | 3,994 |



\### Order Status Breakdown



\* \*\*Completed:\*\* 61

\* \*\*Shipped:\*\* 14

\* \*\*Cancelled:\*\* 13

\* \*\*Pending:\*\* 12



\---



\## Key Insights



\* \*\*Electronics drives revenue, Software drives profit:\*\* Electronics accounts for the highest share of revenue (132,250 across 25 orders), while Software generates the highest total profit (57,897 across 33 orders) due to higher unit margins.

\* \*\*Strong regional performance in South and North:\*\* Together, the South (85,140) and North (83,513) regions contribute over 65% of total revenue.

\* \*\*Order fulfillment:\*\* 75% of orders are either Completed (61%) or Shipped (14%), with 13% Cancelled and 12% Pending.



\---



\## Dataset Schema (`Sales Data`)



| Column | Description |

| :--- | :--- |

| `Order ID` | Unique identifier for each order (e.g., `ORD-1048`) |

| `Order Date` | Date the order was placed (`2026-01-05` to `2026-12-07`) |

| `Region` | Geographic sales territory (`North`, `South`, `East`, `West`) |

| `Sales Rep` | Name of the representative (12 unique reps) |

| `Category` | Product category (`Electronics`, `Software`, `Furniture`, `Office Supplies`) |

| `Product` | Specific product sold (15 unique products) |

| `Quantity` | Number of units ordered |

| `Unit Price` | Selling price per unit |

| `Unit Cost` | Cost per unit |

| `Total Revenue` | Calculated: `Quantity \* Unit Price` |

| `Total Cost` | Calculated: `Quantity \* Unit Cost` |

| `Profit` | Calculated: `Total Revenue - Total Cost` |

| `Profit Margin` | Calculated: `Profit / Total Revenue` |

| `Status` | Current order status (`Completed`, `Shipped`, `Cancelled`, `Pending`) |



\---



\## How to Use



1\. Clone or download this repository.

2\. Open `sales\_data\_studio.xlsx` in Microsoft Excel (or LibreOffice Calc / Google Sheets).

3\. Navigate to the \*\*`Data Studio`\*\* tab to explore the executive summary and KPI cards.

4\. Any updates or new entries added to \*\*`Sales Data`\*\* will dynamically recalculate the summary tables in \*\*`Data Studio`\*\*.



\---



\## Repository Structure



```text

sales-data-studio/

├── sales\_data\_studio.xlsx   # Main Excel workbook (Data Studio dashboard + 100-row dataset)

└── README.md                # Project documentation

