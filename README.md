# Print-on-Demand Manufacturing & Order Fulfilment Performance Analysis

## 1. Project Overview

The Print-on-Demand Manufacturing & Order Fulfilment Performance Analysis project focuses on evaluating order performance, production costs, manufacturing processes, and order fulfilment operations.

The project uses an order-level dataset containing information about customer orders, product details, production processes, order values, production costs, courier partners, and delivery statuses.

Microsoft Excel is used to prepare and analyse the dataset, create performance summaries, develop key performance indicators (KPIs), and build an interactive dashboard.

The analysis aims to identify production patterns, understand cost and contribution performance across manufacturing processes, examine monthly order trends, and evaluate courier and delivery operations.

The findings provide a business-oriented view of manufacturing and fulfilment performance, helping identify opportunities for improved production planning, cost monitoring, and operational decision-making.

## 2. Dashboard Preview

![Print-on-Demand Manufacturing & Order Fulfilment Dashboard](Dashboard_Screenshots/POD_Dashboard.png)

## 3. Business Objectives

The primary objectives of this project are:

- Analyse overall order and manufacturing performance.
- Evaluate total orders, units, order value, and production costs.
- Assess production contribution across different manufacturing processes.
- Identify production processes with the highest order volumes.
- Compare production costs and contribution percentages across processes.
- Examine monthly order trends and identify variations in order volume.
- Analyse order distribution across courier partners.
- Understand the distribution of recorded delivery statuses.
- Develop an interactive Excel dashboard to communicate key findings.
- Identify potential opportunities for improving production planning and fulfilment operations.

## 4. Dataset Description

The project uses the Oowia Print-on-Demand India Order Dataset, containing order-level information about customer orders, products, manufacturing processes, financial values, courier partners, and delivery tracking.

The dataset includes information such as:

- Order date and order identifiers.
- Customer and product details.
- Production process and product specifications.
- Quantity and order value.
- Production cost, including GST.
- Courier partner and AWB details.
- Delivery status and tracking information.

**Dataset Statistics**

| Metric | Value |
|---|---:|
| Total Orders | 636,120 |
| Total Units | 1,115,899 |
| Total Order Value | ₹104.17 Cr |
| Total Production Cost | ₹56.48 Cr |

### Dataset Source

The original dataset is available on Hugging Face.

- **Dataset:** Oowia Print-on-Demand India Order Dataset
- **Source:** [Hugging Face – Original Dataset](https://huggingface.co/datasets/gnomedster/oowia-print-on-demand-india-order-dataset)
- **Dataset Size:** Approximately 472 MB (local CSV file)
- **License:** CC BY 4.0

The original dataset is hosted externally and is not included in this GitHub repository because of its large file size.

Attribution is provided to the original dataset publisher, Oowia.

## 5. Tools & Technologies

| Category | Tools |
|---|---|
| Spreadsheet Analysis | Microsoft Excel |
| Data Preparation | Power Query |
| Data Analysis | PivotTables |
| Data Visualisation | PivotCharts and Excel Charts |
| Dashboard Development | Microsoft Excel |
| Data Storage | CSV and Excel Workbook |

## 6. Data Preparation & Excel Analysis

Microsoft Excel and Power Query were used to prepare the dataset and develop the analytical summaries required for the project.

### Data Preparation

The preparation process included:

- Importing the source dataset using Power Query.
- Promoting the first row as column headers.
- Assigning appropriate data types to relevant columns.
- Preparing the data for analysis and reporting.

### Excel Analysis

The analysis was organised into the following areas:

**1. KPI Summary**
- Total Orders.
- Total Units.
- Total Order Value.
- Total Production Cost.
- Production Contribution Proxy.
- Production Contribution Proxy Percentage.

**2. Process Value Analysis**
- Order value by production process.
- Production cost by production process.
- Contribution proxy by production process.
- Contribution proxy percentage by production process.

**3. Monthly Trend Analysis**
- Monthly order volume.
- Comparison of order volumes across months.
- Identification of highest and lowest order-volume months.

**4. Production Analysis**
- Unique orders associated with each production process.
- Identification of processes with the highest order volumes.

**5. Courier Analysis**
- Unique orders associated with each courier partner.
- Comparison of courier partner distribution.

**6. Delivery Analysis**
- Unique orders associated with each recorded delivery status.
- Examination of the different stages of order fulfilment.

### Key Metrics and Definitions

**Production Contribution Proxy**

Production Contribution Proxy = Total Order Value − Total Production Cost

**Production Contribution Proxy %**

Production Contribution Proxy % = (Production Contribution Proxy / Total Order Value) × 100

The contribution proxy represents the difference between order value and production cost. It is not actual net profit because other expenses, such as shipping, returns, discounts, and overheads, may not be included.

## 7. Dashboard Overview

An interactive dashboard was developed in Microsoft Excel to present the key performance indicators and analytical findings in a consolidated view.

### Key Performance Indicators

- Total Orders: 636,120
- Total Units: 1,115,899
- Total Order Value: ₹104.17 Cr
- Total Production Cost: ₹56.48 Cr
- Production Contribution Proxy: ₹47.69 Cr
- Production Contribution Proxy %: 45.78%

### Dashboard Visualisations

**1. Monthly Order Volume**

Displays monthly order trends to understand variations in order volume throughout the year.

**2. Delivery Status**

Shows the number of unique orders associated with each recorded delivery status.

**3. Courier Order Volume**

Compares the number of unique orders associated with different courier partners.

**4. Total Order Value by Production Process**

Compares the order value generated across different manufacturing processes.

**5. Production Contribution Proxy by Process**

Highlights the contribution proxy generated by each production process.

**6. Contribution Proxy % by Production Process**

Compares contribution proxy percentages across manufacturing processes to understand differences in production cost performance relative to order value.

## 8. Key Business Insights & Findings

The analysis of 636,120 orders revealed the following insights into manufacturing performance, order trends, and fulfilment operations.

### 1. Overall Business Performance

- The dataset contains 636,120 orders and 1,115,899 units.
- Total order value reached approximately ₹104.17 crore.
- Total production cost was approximately ₹56.48 crore.
- The resulting production contribution proxy was approximately ₹47.69 crore.
- The overall contribution proxy percentage was 45.78%.

### 2. Production Process Performance

- DTG LIGHT recorded the highest order volume with 244,278 orders.
- DTG DARK followed with 186,713 orders.
- Together, these two processes accounted for approximately 67.8% of total orders.
- DTG LIGHT generated the highest contribution proxy by value, at approximately ₹15.15 crore.
- DTG DARK recorded the highest contribution proxy percentage at 49.55%, followed by DTG LIGHT at 49.05%.
- All Over Print POLYESTER recorded the lowest contribution proxy percentage at 36.09%.

**Business implication:** Production planning should pay particular attention to DTG LIGHT and DTG DARK because of their significant share of order volume. Processes with lower contribution proxy percentages may also warrant further investigation into pricing and production costs.

### 3. Monthly Order Trends

- May recorded the highest monthly order volume with 54,490 orders.
- February recorded the lowest monthly order volume with 48,633 orders.
- Monthly order volume remained relatively consistent throughout the year.
- The average monthly order volume was approximately 53,010 orders.

**Business implication:** The relatively consistent order volume can support production scheduling, workforce planning, and material procurement.

### 4. Courier Partner Analysis

The courier analysis identified the following distribution:

- BlueDart Air: 429,947 unique orders.
- BlueDart Surface: 164,358 unique orders.
- Delhivery Surface: 148,651 unique orders.
- Delhivery Air: 22,197 unique orders.
- IndiaPost: 9,053 unique orders.
- XpressBees: 3,443 unique orders.
- DTDC: 2,516 unique orders.
- Shadowfax: 1,996 unique orders.

BlueDart Air had the highest number of associated orders in the analysis.

**Business implication:** Courier partners can be evaluated further using delivery time, delivery success, return-to-origin (RTO) performance, and shipping costs to support logistics decisions.

### 5. Delivery Status Analysis

The delivery analysis showed the following major recorded status counts:

- Delivered: 265,325.
- In Production: 187,147.
- Despatched: 107,905.
- In Transition: 92,447.
- Reached Location: 74,283.
- Ready For Despatch: 74,189.
- RTO: 29,006.
- RTO In Transit: 19,515.
- RTO Delivered: 19,299.

Delivered was the status with the highest associated order count.

**Business implication:** Delivery tracking and fulfilment performance can be investigated further to identify opportunities to improve order visibility and understand return-to-origin patterns.

**Important interpretation note:** Delivery status and courier partner categories may overlap because an order can have multiple associated records. Their category counts should not be interpreted as mutually exclusive distributions or added together to calculate total orders.

### 6. Overall Business Recommendations

Based on the findings, the following areas may be considered for further business investigation:

- Prioritise production planning for high-volume manufacturing processes.
- Review the cost structure and pricing of processes with lower contribution proxy percentages.
- Use monthly order trends to support production and inventory planning.
- Evaluate courier partners using delivery performance, RTO rates, and shipping costs.
- Monitor fulfilment stages to identify potential delays and operational bottlenecks.

These recommendations represent opportunities for further investigation rather than confirmed operational problems.

## 9. Project Structure

The GitHub repository contains the project documentation and dashboard preview. The larger project files are hosted externally.

```text
oowia-print-on-demand-india-order/
│
├── Dashboard_Screenshots/
│   └── POD_Dashboard.png
│
└── README.md
```

**External Project Files**

- Original dataset: Hugging Face.
- Excel analysis workbook: Google Drive.

## 10. How to Explore the Project

**Step 1: Dataset**

Access the original dataset through the Hugging Face link provided in the Dataset Source section.

**Step 2: Excel Workbook**

Download the Excel workbook using the link below:

[Download the Excel Workbook](https://docs.google.com/spreadsheets/d/1R426SFlKB-Ty4uo7O-uzXFR5pGs35c2d/edit?usp=sharing)

The workbook contains the analytical summaries, PivotTables, PivotCharts, KPI calculations, and interactive dashboard.

**Step 3: Dashboard**

Open the workbook and navigate to the Dashboard sheet to explore the consolidated performance dashboard.

Explore the available charts and interactive filters, if applicable, to examine different aspects of manufacturing and fulfilment performance.

**Step 4: Documentation**

Refer to this README for the project overview, business objectives, analytical approach, key findings, and recommendations.

**Note:** The workbook's Power Query connection uses the original local dataset file path. If you download the workbook on another computer, you may need to update the source file path in Power Query to your own copy of the dataset before refreshing the queries.

## 11. Limitations

- The analysis is based on the information available in the supplied dataset.
- Production Contribution Proxy does not represent actual net profit.
- Shipping expenses, returns, discounts, and overheads may not be fully reflected in the contribution calculation.
- Delivery status and courier partner counts may overlap due to multiple associated records.
- The analysis identifies descriptive patterns and does not establish causal relationships.
- Further analysis using delivery timestamps, shipping costs, and return details would be required for a more comprehensive fulfilment performance evaluation.

## 12. Author

**Ghanashyam T V**

Data Analytics & Data Science

- **LinkedIn:** https://linkedin.com/in/ghanashyam-tv
- **GitHub:** https://github.com/shyam16843

This project demonstrates practical experience in Excel-based data preparation, business analysis, KPI development, PivotTables, PivotCharts, and dashboard development, with a focus on manufacturing and order fulfilment performance.