# Innomatics Research Labs – Coaching Power BI

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-Data%20Transformation-5A9BD5" />
  <img src="https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-4472C4" />
  <img src="https://img.shields.io/badge/M%20Language-Power%20Query-008CBA" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-6A5ACD" />
  <img src="https://img.shields.io/badge/Business%20Intelligence-Analytics-orange" />
</p>

<p align="center">
  <strong>Domain:</strong> Business Intelligence and Data Visualization
  <br/>
  <strong>Primary Tool:</strong> Microsoft Power BI Desktop
  <br/>
  <strong>Data Preparation:</strong> Power Query
  <br/>
  <strong>Query Language:</strong> M Language
  <br/>
  <strong>Calculation Language:</strong> DAX (Data Analysis Expressions)
  <br/>
  <strong>Data Modeling:</strong> Relationships, Cardinality, Star Schema
  <br/>
  <strong>Analytical Techniques:</strong> Aggregation, Filtering, KPI Development, Time Intelligence
  <br/>
  <strong>Visualization:</strong> Charts, Tables, Cards, Interactive Dashboards
  <br/>
  <strong>Interactivity:</strong> Filters, Slicers, Drill-Down, Drill-Through, Bookmarks
  <br/>
  <strong>Reporting:</strong> Power BI Reports and Power BI Service
  <br/>
  <strong>Learning Focus:</strong> Practical Exercises and Examination Preparation
</p>

---

## 1. Project Overview

Welcome to my **Innomatics Research Labs – Coaching Power BI Repository**!

This repository contains my Power BI learning materials, practical exercises, business intelligence concepts, and examination preparation resources completed as part of the Innomatics Research Labs Coaching Program.

The main objective is to develop practical Business Intelligence skills by learning how to import, clean, transform, model, analyze, and visualize data using Microsoft Power BI.

The repository focuses on understanding the complete Power BI workflow, from raw data ingestion to interactive dashboards and business reporting.

## 2. Project Objectives

- Understand Business Intelligence fundamentals.
- Learn the Power BI interface and components.
- Import data from different sources.
- Clean and transform datasets using Power Query.
- Understand M Language.
- Build data models and establish table relationships.
- Understand fact tables and dimension tables.
- Practice Star Schema modeling.
- Create calculated columns and DAX measures.
- Develop business KPIs.
- Design meaningful data visualizations.
- Build interactive reports and dashboards.
- Use slicers, filters, bookmarks, and drill-through.
- Prepare for Power BI assessments and examinations.

## 3. Individual Learning Projects and Modules

### Project 1: Power BI Fundamentals and Business Intelligence

**Objective**

To understand the fundamentals of Business Intelligence and learn how Microsoft Power BI supports data analysis and business decision-making.

**Problem Statement**

Organizations generate data from multiple sources, but raw data alone does not provide meaningful business insights.

Business Intelligence tools help transform data into useful information through analysis, visualization, and reporting.

**Technology Used**

- Microsoft Power BI Desktop
- Power BI Service
- Power BI Mobile

**Concepts Covered**

- Business Intelligence fundamentals.
- Power BI architecture.
- Power BI Desktop.
- Power BI Service.
- Power BI Mobile.
- Power Query.
- Power Pivot.
- DAX.

**Implementation Workflow**

1. Understand the purpose of Business Intelligence.
2. Explore Power BI components.
3. Understand the Power BI interface.
4. Learn how data connects to Power BI.
5. Explore the report, data, and model views.
6. Understand how reports and dashboards support decision-making.

**Outcome**

Developed a foundation in Business Intelligence and understood the role of Power BI in converting data into meaningful business insights.

---

### Project 2: Data Import and Connectivity

**Objective**

To learn how to connect Power BI to different data sources and import data for analysis.

**Problem Statement**

Business data is stored in different formats and platforms. Before analysis, the required information must be connected to and loaded into Power BI.

**Data Sources Covered**

- Microsoft Excel.
- CSV files.
- SQL Server.
- MySQL.
- Web sources.
- Text files.
- SharePoint.
- Folder-based datasets.

**Techniques and Methods**

- Data connection.
- Data import.
- Data preview.
- Import Mode.
- DirectQuery.
- Data refresh.

**Import Mode vs DirectQuery**

| Feature | Import Mode | DirectQuery |
|---|---|---|
| Data Storage | Data is loaded into the Power BI model | Data remains in the source |
| Performance | Often faster for report interactions | Depends on the source and queries |
| Refresh | Requires refresh to retrieve updates | Queries the source during interactions |
| Usage | Analytical reporting | Source-level querying scenarios |

**Implementation Workflow**

1. Open Power BI Desktop.
2. Select Get Data.
3. Choose the required data source.
4. Select the dataset or enter connection details.
5. Preview the data.
6. Choose Load or Transform Data.
7. Verify the imported tables.

**Outcome**

Learned how to connect Power BI to different data sources and prepare datasets for further transformation and analysis.

---

### Project 3: Power Query – Data Cleaning and Transformation

<badge color="success">Core Data Preparation Module</badge>

**Objective**

To learn how to clean, transform, and structure raw datasets using Power Query before loading them into the Power BI data model.

**Problem Statement**

Raw datasets may contain missing values, duplicate records, inconsistent text, incorrect data types, unwanted columns, and formatting issues.

Power Query provides tools to prepare datasets without manually changing the original source files.

**Technologies Used**

- Power BI Desktop.
- Power Query Editor.
- M Language.

**Techniques and Methods**

| Operation | Purpose |
|---|---|
| Remove Columns | Remove unnecessary fields |
| Remove Rows | Delete unwanted records |
| Remove Duplicates | Remove repeated records |
| Replace Values | Replace specified values |
| Change Data Type | Assign correct column types |
| Split Column | Divide a column into multiple columns |
| Merge Columns | Combine multiple columns |
| Trim | Remove leading and trailing spaces |
| Clean | Remove non-printable characters |
| Group By | Aggregate records |
| Pivot Column | Convert row values into columns |
| Unpivot Columns | Convert columns into attribute-value rows |
| Fill Down | Fill missing values using the previous value |

**M Language**

M is the formula language used by Power Query to define data extraction and transformation operations.

Example:

```powerquery
= Table.TransformColumnTypes(
    Source,
    {
        {"OrderDate", type date},
        {"Sales", type number}
    }
)
```

**Implementation Workflow**

1. Connect Power BI to a dataset.
2. Select Transform Data.
3. Open Power Query Editor.
4. Inspect column names and data types.
5. Remove unnecessary rows and columns.
6. Handle duplicate records.
7. Replace or handle missing values where appropriate.
8. Correct data types.
9. Apply required transformations.
10. Close and apply the changes.

**Outcome**

Developed practical knowledge of data cleaning, transformation, and M Language fundamentals using Power Query.

---

### Project 4: Data Modeling and Relationships

**Objective**

To understand how multiple tables can be organized and connected to create an effective analytical data model.

**Problem Statement**

Business datasets often contain multiple related tables. Without appropriate relationships, combining and analyzing information across tables can become difficult.

Data modeling establishes connections between tables and supports accurate calculations and reporting.

**Technologies Used**

- Power BI Desktop.
- Model View.
- DAX.

**Concepts and Techniques**

**1. Types of Relationships**

| Relationship | Explanation |
|---|---|
| One-to-One (1:1) | One record matches one record in another table |
| One-to-Many (1:*) | One record relates to multiple records |
| Many-to-One (*:1) | Multiple records relate to one record |
| Many-to-Many (*:*) | Multiple records in both tables can be related |

**2. Primary Key**

A column that uniquely identifies each record in a table.

Example: `CustomerID`

**3. Foreign Key**

A column that references a related record in another table.

Example: `CustomerID` in an Orders table.

**4. Star Schema**

A data modeling structure containing:

- Fact Tables: Store measurable business transactions.
- Dimension Tables: Store descriptive attributes.

Example:

```text
                 Customer
                    |
                    |
Product ------ Sales Fact ------ Date
                    |
                    |
                  Region
```

**Implementation Workflow**

1. Load the required tables.
2. Open Model View.
3. Identify common columns.
4. Establish table relationships.
5. Configure relationship cardinality.
6. Understand filter direction.
7. Identify fact and dimension tables.
8. Organize the model using a suitable schema.

**Outcome**

Learned how relationships, keys, cardinality, and Star Schema help organize data for effective reporting.

---

### Project 5: DAX – Data Analysis Expressions

<badge color="success">Core Analytical Calculation Module</badge>

**Objective**

To learn DAX and create calculations that support business analysis and dynamic reporting.

**Problem Statement**

Business reports require calculations such as total sales, average revenue, customer count, profit, and growth.

DAX enables users to create calculated columns, measures, and calculated tables in Power BI.

**Technology Used**

- DAX.
- Power BI Desktop.
- Data Model.

**A. Calculated Columns**

Calculated columns create new values by evaluating a formula for each row.

Example:

```dax
Total Amount =
Sales[Quantity] * Sales[Unit Price]
```

**Uses**

- Row-level calculations.
- Creating categories.
- Deriving new attributes.

**B. Measures**

Measures calculate results dynamically according to the current filter context.

Example:

```dax
Total Sales =
SUM(Sales[SalesAmount])
```

**Uses**

- KPI cards.
- Revenue calculations.
- Profit analysis.
- Dynamic reporting.

**Calculated Columns vs Measures**

| Feature | Calculated Column | Measure |
|---|---|---|
| Calculation | Row by row | Evaluated when queried |
| Storage | Stored in the model | Result calculated dynamically |
| Filter Context | Values are calculated during model processing | Responds to filter context |
| Common Use | Categories and row-level values | KPIs and aggregations |

**Important DAX Functions**

| Category | Functions |
|---|---|
| Aggregation | `SUM()`, `AVERAGE()`, `MIN()`, `MAX()` |
| Counting | `COUNT()`, `COUNTA()`, `DISTINCTCOUNT()` |
| Logical | `IF()`, `AND()`, `OR()`, `SWITCH()`, `NOT()` |
| Filtering | `CALCULATE()`, `FILTER()`, `ALL()`, `ALLEXCEPT()` |
| Context | `VALUES()`, `REMOVEFILTERS()` |
| Time Intelligence | `TOTALYTD()`, `TOTALQTD()`, `TOTALMTD()`, `DATEADD()` |
| Text | `LEFT()`, `RIGHT()`, `MID()`, `LEN()`, `UPPER()`, `LOWER()` |

**Implementation Workflow**

1. Understand the business calculation.
2. Identify the relevant table and columns.
3. Decide whether a calculated column or measure is required.
4. Write the DAX expression.
5. Validate the result.
6. Use the calculation in report visuals.
7. Test how the calculation responds to filters.

**Outcome**

Developed an understanding of DAX syntax, measures, calculated columns, aggregation functions, logical functions, and filter context.

---

### Project 6: KPI Development and Business Analysis

**Objective**

To learn how to calculate and display Key Performance Indicators that help evaluate business performance.

**Problem Statement**

Business users need summarized performance indicators rather than reviewing every individual transaction.

KPIs help monitor important business metrics and support decision-making.

**Concepts and Techniques**

- KPI development.
- Aggregation.
- Distinct counting.
- Percentage calculations.
- Business metric analysis.
- DAX measures.

**Common Business KPIs**

| KPI | Description |
|---|---|
| Total Sales | Overall revenue generated |
| Total Orders | Number of transactions |
| Total Customers | Number of unique customers |
| Average Order Value | Average revenue per order |
| Total Profit | Revenue minus costs |
| Profit Margin | Profit as a percentage of revenue |
| Growth Rate | Percentage change over a period |

**Example DAX Measures**

```dax
Total Sales =
SUM(Sales[SalesAmount])
```

```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

```dax
Total Customers =
DISTINCTCOUNT(Sales[CustomerID])
```

```dax
Average Order Value =
DIVIDE(
    [Total Sales],
    [Total Orders],
    0
)
```

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Sales],
    0
)
```

**Implementation Workflow**

1. Identify important business metrics.
2. Select the relevant data columns.
3. Create DAX measures.
4. Validate the calculations.
5. Display KPIs using Card visuals.
6. Analyze the results under different filter selections.

**Outcome**

Learned how to create business KPIs and summarize business performance using DAX.

---

### Project 7: Data Visualization and Dashboard Development

**Objective**

To understand how to represent analytical information using charts, tables, cards, and other Power BI visuals.

**Problem Statement**

Numerical data and business reports can be difficult to interpret when presented only as tables.

Data visualization helps communicate trends, comparisons, distributions, and performance indicators clearly.

**Technologies Used**

- Power BI Desktop.
- Power BI Visualizations.
- DAX Measures.

**Visualization Techniques**

| Visual | Purpose |
|---|---|
| Bar Chart | Compare categories |
| Column Chart | Compare values across categories |
| Line Chart | Analyze trends over time |
| Pie Chart | Show proportions |
| Donut Chart | Display category contributions |
| Area Chart | Visualize trends and cumulative patterns |
| Scatter Chart | Analyze numerical relationships |
| Card | Display a single KPI |
| KPI Visual | Compare performance against a target |
| Table | Display detailed records |
| Matrix | Display summarized data |
| Map | Visualize geographical information |
| Waterfall Chart | Explain increases and decreases |
| Funnel Chart | Analyze process stages |

**Dashboard Design Principles**

- Keep the layout simple and organized.
- Place important KPIs near the top.
- Use consistent colors and fonts.
- Use meaningful chart titles.
- Keep slicers and filters easy to locate.
- Maintain alignment and spacing.
- Avoid unnecessary visual elements.
- Highlight important business trends.

**Implementation Workflow**

1. Open Report View.
2. Select appropriate visualizations.
3. Add the required fields.
4. Configure chart axes and legends.
5. Add KPI cards.
6. Format titles, labels, and colors.
7. Arrange the visuals into a clear layout.
8. Validate the report.

**Outcome**

Developed an understanding of selecting suitable visualizations and designing professional business reports.

---

### Project 8: Filters, Slicers, and Interactive Reporting

**Objective**

To learn how to create interactive reports that allow users to explore data dynamically.

**Problem Statement**

Business users often need to analyze information based on specific dates, categories, regions, or customer segments.

Interactive features allow users to filter and explore the information without creating separate reports for every requirement.

**Concepts and Techniques**

**1. Filters**

Filters restrict the data displayed in reports.

Types:

- Visual-level filters.
- Page-level filters.
- Report-level filters.

**2. Slicers**

Slicers allow users to interactively select values.

Examples:

- Date.
- Region.
- Product Category.
- Customer Segment.
- Salesperson.

**3. Drill-Down**

Allows users to navigate through different levels of a hierarchy.

Example:

```text
Year → Quarter → Month → Day
```

**4. Drill-Through**

Allows users to navigate to another report page containing detailed information related to a selected data point.

**5. Bookmarks**

Save a particular report view and its selected filter or visual state.

**6. Conditional Formatting**

Changes the appearance of report visuals based on specified conditions or values.

**Implementation Workflow**

1. Add slicers to the report.
2. Configure the required fields.
3. Apply visual, page, and report filters.
4. Create hierarchical drill-down levels.
5. Configure drill-through pages.
6. Add bookmarks where appropriate.
7. Apply conditional formatting.
8. Test report interactions.

**Outcome**

Learned how to make Power BI reports interactive and improve the user experience through filtering and navigation features.

---

### Project 9: Power BI Examination Preparation

**Repository Folder:** `exam/`

**Objective**

To revise important Power BI concepts and prepare for assessments and examinations through organized learning materials.

**Topics Covered**

| Topic | Concepts |
|---|---|
| Power BI Fundamentals | BI concepts, components, workflow |
| Data Import | Data sources and connection modes |
| Power Query | Data cleaning, transformations, M Language |
| Data Modeling | Relationships, cardinality, Star Schema |
| DAX | Measures, calculated columns, functions |
| Data Visualization | Charts, tables, cards, KPIs |
| Interactivity | Filters, slicers, bookmarks |
| Advanced Reporting | Drill-down, drill-through, conditional formatting |
| Power BI Service | Publishing, sharing, refresh, security |

**Preparation Strategy**

1. Understand the purpose of Power BI components.
2. Revise data import methods.
3. Practice Power Query transformations.
4. Learn common DAX functions and syntax.
5. Understand measures versus calculated columns.
6. Revise table relationships and Star Schema.
7. Practice selecting suitable visualizations.
8. Understand filters and slicers.
9. Review publishing and sharing concepts.
10. Practice with practical examples.

**Outcome**

Organized important Power BI concepts for revision and strengthened theoretical and practical understanding of Business Intelligence.

---

## 4. Complete Power BI Development Workflow

```text
             Data Sources
                  |
                  v
              Data Import
                  |
                  v
              Power Query
                  |
                  v
       Data Cleaning & Transformation
                  |
                  v
              Data Modeling
                  |
                  v
             DAX Calculations
                  |
                  v
             KPI Development
                  |
                  v
             Data Visualization
                  |
                  v
       Interactive Reports & Dashboards
                  |
                  v
            Publish & Share
```

## 5. Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Report and dashboard development |
| Power Query | Data cleaning and transformation |
| M Language | Power Query transformation expressions |
| DAX | Analytical calculations and measures |
| Power BI Service | Online report publishing and sharing |
| Power BI Mobile | Viewing reports on mobile devices |
| Power Pivot | Data modeling and relationships |
| Excel | Spreadsheet data source |
| SQL / MySQL | Relational data sources |
| GitHub | Repository hosting and documentation |

## 6. Important Technical Concepts

| Category | Concepts |
|---|---|
| Data Connectivity | Get Data, Import Mode, DirectQuery |
| Data Transformation | Remove, Replace, Split, Merge, Pivot, Unpivot |
| Data Quality | Missing values, duplicates, data types |
| M Language | Source steps, transformation expressions |
| Data Modeling | Relationships, cardinality, primary and foreign keys |
| Schema Design | Fact tables, dimension tables, Star Schema |
| DAX Calculations | Measures, calculated columns, calculated tables |
| Aggregation | SUM, AVERAGE, MIN, MAX |
| Logical Analysis | IF, AND, OR, SWITCH |
| Filter Context | CALCULATE, FILTER, ALL |
| Time Intelligence | TOTALYTD, TOTALMTD, DATEADD |
| KPI Development | Revenue, orders, customers, profit |
| Visualization | Charts, cards, tables, matrices |
| Interactivity | Slicers, filters, bookmarks, drill-through |
| Reporting | Dashboard design, publishing, sharing |

## 7. Example DAX Formula Collection

### Total Sales

```dax
Total Sales =
SUM(Sales[SalesAmount])
```

### Total Quantity

```dax
Total Quantity =
SUM(Sales[Quantity])
```

### Average Sales

```dax
Average Sales =
AVERAGE(Sales[SalesAmount])
```

### Unique Customers

```dax
Total Customers =
DISTINCTCOUNT(Sales[CustomerID])
```

### Sales Category

```dax
Sales Category =
IF(
    Sales[SalesAmount] >= 1000,
    "High Sales",
    "Low Sales"
)
```

### Year-to-Date Sales

```dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)
```

*These formulas are illustrative examples for practicing Power BI calculations. Actual table and column names must match the dataset being analyzed.*

## 8. Typical Power BI Dashboard Layout

```text
+------------------------------------------------+
|                 DASHBOARD TITLE                |
+------------------------------------------------+
| KPI 1      | KPI 2      | KPI 3      | KPI 4    |
+------------------------------------------------+
| Date Filter | Category Filter | Region Filter  |
+------------------------------------------------+
|                                                |
|              Sales Trend Analysis              |
|                                                |
+------------------------------------------------+
|                                                |
| Category Analysis       | Region Analysis      |
|                                                |
+------------------------------------------------+
|                                                |
|              Detailed Summary Table            |
|                                                |
+------------------------------------------------+
```

## 9. Repository Structure

```text
Innomatics_Research_Labs_Coaching_PowerBI/
│
├── Power BI/
│   └── Power BI learning materials and practical work
│
├── exam/
│   └── Examination preparation materials
│
└── README.md
```

## 10. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_PowerBI.git
```

### Step 2: Navigate to the Repository

```bash
cd Innomatics_Research_Labs_Coaching_PowerBI
```

### Step 3: Install Power BI Desktop

Download Microsoft Power BI Desktop from:

https://powerbi.microsoft.com/desktop/

### Step 4: Explore the Learning Materials

Open the `Power BI` folder to access Power BI-related learning materials and practical work.

### Step 5: Review Examination Resources

Open the `exam` folder to access examination-related preparation materials.

### Step 6: Practice Power BI

Use Power BI Desktop to:

1. Import datasets.
2. Clean data using Power Query.
3. Build data models.
4. Create DAX measures.
5. Develop KPIs.
6. Design visualizations.
7. Build interactive reports.

## 11. Learning Outcomes

Through this coaching program, I have developed and practiced knowledge of:

- Business Intelligence fundamentals.
- Microsoft Power BI Desktop.
- Data import and connectivity.
- Power Query data cleaning and transformation.
- M Language fundamentals.
- Data modeling and table relationships.
- Primary keys and foreign keys.
- Fact and dimension tables.
- Star Schema.
- DAX syntax and calculations.
- Calculated columns and measures.
- Aggregation and filter functions.
- Time Intelligence functions.
- KPI development.
- Data visualization and dashboard design.
- Interactive reporting.
- Filters, slicers, bookmarks, and drill-through.
- Power BI examination preparation.

## 12. Future Learning Goals

- Develop more end-to-end Power BI projects.
- Strengthen advanced DAX skills.
- Practice complex data modeling.
- Explore Row-Level Security (RLS).
- Learn incremental refresh.
- Improve report performance and optimization.
- Develop better dashboard storytelling.
- Explore Power BI Service publishing and administration.
- Integrate Power BI with SQL and Python workflows.
- Work with larger and more complex datasets.

## 13. Conclusion

The Innomatics Research Labs Coaching Power BI repository represents my learning journey in Business Intelligence and data visualization.

Through this learning process, I have developed an understanding of how raw data can be imported, cleaned, transformed, modeled, analyzed, and presented through meaningful visual reports.

Learning Power Query, M Language, DAX, data modeling, KPI development, and interactive dashboard concepts has strengthened my ability to approach business data analysis systematically.

I look forward to applying these skills in real-world Business Intelligence projects and continuing to improve my Power BI expertise.

## 14. Acknowledgement

I sincerely thank **Innomatics Research Labs**, my trainers, and mentors for providing the coaching, learning materials, practical guidance, and examination preparation resources that supported my learning journey.

## 15. Connect With Me

- **GitHub:** [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)
- **Project Repository:** [Innomatics Research Labs – Coaching Power BI](https://github.com/Bhuvaneshwari244/Innomatics_Research_Labs_Coaching_PowerBI)
- **LinkedIn:** Add your LinkedIn profile URL

---

⭐ Thank you for visiting my repository!

**Connect | Transform | Analyze | Visualize** 🚀
