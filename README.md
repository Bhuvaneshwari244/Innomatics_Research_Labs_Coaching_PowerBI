# 📊 Power BI | Innomatics Research Labs Coaching

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=powerbi&logoColor=white" />
  <img src="https://img.shields.io/badge/DAX-512BD4?style=for-the-badge&logo=powerbi&logoColor=white" />
  <img src="https://img.shields.io/badge/Business%20Intelligence-0078D4?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Data%20Cleaning-Transformation-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Data%20Modeling-Relationships-green?style=flat-square" />
  <img src="https://img.shields.io/badge/DAX-Measures-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/KPI%20Development-Analytics-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/Interactive%20Dashboards-Visualization-red?style=flat-square" />
  <img src="https://img.shields.io/badge/Report%20Design-Data%20Storytelling-informational?style=flat-square" />
</p>

**Key Skills:** Microsoft Power BI | Power Query | DAX | Data Import | Data Cleaning | Data Transformation | Data Modeling | Table Relationships | Calculated Columns | Measures | KPI Development | Data Visualization | Interactive Dashboards | Business Intelligence | Analytical Thinking

---

## 📌 1. About This Repository

This repository contains my Power BI learning materials, practical exercises, and examination preparation work completed as part of the **Innomatics Research Labs Coaching Program**.

The purpose of this repository is to develop practical Business Intelligence skills by learning how to transform raw data into meaningful information through data preparation, modeling, calculations, visualization, and reporting.

Power BI helps convert data from different sources into interactive reports and dashboards that support business analysis and data-driven decision-making.

### 🎯 Learning Objectives

- Understand Business Intelligence and Power BI fundamentals.
- Import data from different sources.
- Clean and transform data using Power Query.
- Understand data types and data quality.
- Combine datasets using Merge and Append operations.
- Build data models and establish table relationships.
- Create calculated columns and DAX measures.
- Develop business KPIs.
- Design interactive reports and dashboards.
- Use filters, slicers, drill-down, and drill-through.
- Prepare for Power BI assessments and examinations.

---

## 🧠 2. What is Business Intelligence?

Business Intelligence (BI) is the process of collecting, transforming, analyzing, and presenting business data to help organizations make informed decisions.

BI tools help businesses understand performance, identify trends, monitor KPIs, and discover opportunities for improvement.

### Examples of Business Intelligence

| Business Area | Example Analysis |
|---|---|
| Sales | Total revenue and monthly sales trends |
| Finance | Profit, expenses, and financial performance |
| Human Resources | Employee count and attrition |
| Marketing | Campaign performance and customer engagement |
| Operations | Production and operational efficiency |
| Customer Analytics | Customer segmentation and retention |

### What is Microsoft Power BI?

Microsoft Power BI is a Business Intelligence and data visualization platform used to connect to data sources, transform data, build data models, create reports, and share insights.

### Power BI Components

| Component | Purpose |
|---|---|
| Power BI Desktop | Create data models, reports, and visualizations |
| Power BI Service | Publish, share, and manage reports online |
| Power BI Mobile | View reports on mobile devices |
| Power Query | Clean and transform data |
| Power Pivot | Work with data models and relationships |
| DAX | Create calculations and analytical measures |

---

## 🔄 3. Power BI Workflow

A typical Power BI development process follows these stages:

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
Data Visualization
     |
     v
Interactive Reports & Dashboards
     |
     v
Publish & Share
```

### Explanation of Each Stage

1. **Data Sources:** Connect to Excel, CSV, databases, web sources, and other supported sources.
2. **Data Import:** Load or connect to the required datasets.
3. **Power Query:** Clean and transform raw data.
4. **Data Modeling:** Establish relationships between tables.
5. **DAX Calculations:** Create measures and calculated columns.
6. **Visualization:** Present data through charts, tables, cards, and other visuals.
7. **Publishing:** Publish reports to Power BI Service for sharing and collaboration.

---

## 📥 4. Data Import in Power BI

Data import is the process of connecting Power BI to different data sources.

### Common Data Sources

- Microsoft Excel
- CSV files
- SQL Server
- MySQL
- Web
- Text files
- SharePoint
- Folder-based datasets

### Importing Data

1. Open Power BI Desktop.
2. Select **Home → Get Data**.
3. Choose the required data source.
4. Select the file or provide connection details.
5. Preview the data.
6. Select **Load** or **Transform Data**.

### Import Mode vs DirectQuery

| Feature | Import Mode | DirectQuery |
|---|---|---|
| Data Storage | Data is loaded into the Power BI model | Data remains in the source |
| Performance | Often faster for report interactions | Depends on the source and queries |
| Data Refresh | Requires refresh to retrieve updates | Queries the source during interactions |
| Use Case | Analytical reporting and smaller models | Scenarios requiring source-level querying |

---

## 🧹 5. Power Query – Data Cleaning and Transformation

Power Query is the data preparation and transformation engine available in Power BI.

It helps convert raw data into a structured format before loading it into the data model.

### Why is Power Query Important?

Real-world datasets may contain:

- Missing values
- Duplicate records
- Incorrect data types
- Unnecessary columns
- Inconsistent text values
- Incorrect date formats
- Extra spaces
- Unwanted rows

Power Query provides tools to handle these issues without manually modifying the original source files.

### Common Power Query Operations

| Operation | Purpose |
|---|---|
| Remove Columns | Remove unnecessary fields |
| Remove Rows | Delete unwanted records |
| Remove Duplicates | Identify and remove repeated records |
| Replace Values | Replace specific values |
| Change Data Type | Assign correct column data types |
| Split Column | Divide a column into multiple columns |
| Merge Columns | Combine multiple columns |
| Trim | Remove leading and trailing spaces |
| Clean | Remove non-printable characters |
| Group By | Aggregate records |
| Pivot Column | Convert row values into columns |
| Unpivot Columns | Convert columns into attribute-value rows |
| Fill Down | Fill missing values using the previous value |

### Power Query Example

```powerquery
= Table.TransformColumnTypes(
    Source,
    {
        {"OrderDate", type date},
        {"Sales", type number}
    }
)
```

This example changes the data types of the `OrderDate` and `Sales` columns.

### What is M Language?

M is the language used by Power Query to define data extraction and transformation steps.

Example:

```powerquery
let
    Source = Excel.Workbook(
        File.Contents("Sales.xlsx"),
        null,
        true
    ),
    SalesData = Source{[Item="Sheet1",Kind="Sheet"]}[Data]
in
    SalesData
```

Power Query generates M code as transformation steps are applied through its interface.

---

## 🔗 6. Data Modeling

Data modeling is the process of organizing tables and defining relationships between them.

A good data model helps improve report accuracy, calculation logic, and performance.

### Types of Relationships

| Relationship | Explanation |
|---|---|
| One-to-One (1:1) | One record in each table matches one record in the other table |
| One-to-Many (1:*) | One record in the first table can match multiple records in the second |
| Many-to-One (*:1) | Multiple records in the first table relate to one record in the second |
| Many-to-Many (*:*) | Multiple records in both tables can relate to each other |

### Primary Key

A Primary Key uniquely identifies each record in a table.

Example: `CustomerID`

### Foreign Key

A Foreign Key connects a record to a related record in another table.

Example: `CustomerID` in a Sales table referencing the Customer table.

### Star Schema

A Star Schema is a common data modeling design consisting of:

- Fact Table: Stores measurable business transactions.
- Dimension Tables: Store descriptive information used for filtering and grouping.

Example:

```text
              Customer
                  |
                  |
Product ---- Sales Fact ---- Date
                  |
                  |
               Region
```

### Fact Table

Contains measurable business data such as:

- Sales Amount
- Quantity
- Profit
- Order Count

### Dimension Table

Contains descriptive attributes such as:

- Customer Name
- Product Category
- Region
- Date
- Department

---

## 🧮 7. DAX – Data Analysis Expressions

DAX stands for **Data Analysis Expressions**.

It is a formula language used in Power BI to create calculations, measures, calculated columns, and calculated tables.

DAX helps analyze data dynamically based on report filters and user selections.

### 7.1 Calculated Columns

A calculated column creates a new column in a table by evaluating a DAX expression for each row.

Example:

```dax
Total Amount = Sales[Quantity] * Sales[Unit Price]
```

**Uses:**
- Row-level calculations.
- Creating categories.
- Deriving new attributes from existing columns.

### 7.2 Measures

A measure is a dynamic calculation evaluated according to the current filter context.

Example:

```dax
Total Sales = SUM(Sales[SalesAmount])
```

**Uses:**
- KPI cards.
- Revenue calculations.
- Profit analysis.
- Dynamic reporting.

### Calculated Columns vs Measures

| Feature | Calculated Column | Measure |
|---|---|---|
| Calculation | Row by row | Evaluated when queried |
| Storage | Stored in the data model | Result calculated dynamically |
| Filter Context | Does not automatically change with report filters after calculation | Responds to filter context |
| Common Use | Creating categories and row-level values | KPIs and aggregations |

---

## 📚 8. Important DAX Functions

DAX provides functions for aggregation, logical operations, filtering, date calculations, and text manipulation.

### 8.1 Aggregation Functions

| Function | Purpose | Example |
|---|---|---|
| `SUM()` | Adds values | `SUM(Sales[Amount])` |
| `AVERAGE()` | Calculates average | `AVERAGE(Sales[Amount])` |
| `MIN()` | Returns minimum | `MIN(Sales[Amount])` |
| `MAX()` | Returns maximum | `MAX(Sales[Amount])` |
| `COUNT()` | Counts numeric values | `COUNT(Sales[OrderID])` |
| `COUNTA()` | Counts non-blank values | `COUNTA(Sales[Customer])` |
| `DISTINCTCOUNT()` | Counts unique values | `DISTINCTCOUNT(Sales[CustomerID])` |

### 8.2 Logical Functions

| Function | Purpose |
|---|---|
| `IF()` | Checks a condition |
| `AND()` | Checks whether multiple conditions are true |
| `OR()` | Checks whether at least one condition is true |
| `SWITCH()` | Evaluates multiple conditions |
| `NOT()` | Reverses a logical result |

Example:

```dax
Sales Category =
IF(
    Sales[SalesAmount] >= 1000,
    "High Sales",
    "Low Sales"
)
```

### 8.3 Filter Functions

| Function | Purpose |
|---|---|
| `CALCULATE()` | Evaluates an expression under modified filter context |
| `FILTER()` | Returns rows satisfying a condition |
| `ALL()` | Removes filters from a table or column |
| `ALLEXCEPT()` | Removes filters except specified columns |
| `REMOVEFILTERS()` | Clears filters from specified tables or columns |
| `VALUES()` | Returns distinct values in the current context |

Example:

```dax
High Value Sales =
CALCULATE(
    SUM(Sales[SalesAmount]),
    Sales[SalesAmount] > 1000
)
```

### 8.4 Time Intelligence Functions

| Function | Purpose |
|---|---|
| `TOTALYTD()` | Calculates year-to-date values |
| `TOTALQTD()` | Calculates quarter-to-date values |
| `TOTALMTD()` | Calculates month-to-date values |
| `SAMEPERIODLASTYEAR()` | Returns the corresponding period in the previous year |
| `DATEADD()` | Shifts dates by a specified interval |
| `DATESYTD()` | Returns dates from the beginning of the year to the current context |

Example:

```dax
YTD Sales =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)
```

Time intelligence calculations generally require a properly configured date table.

### 8.5 Text Functions

| Function | Purpose |
|---|---|
| `LEFT()` | Extracts characters from the beginning |
| `RIGHT()` | Extracts characters from the end |
| `MID()` | Extracts characters from a specified position |
| `LEN()` | Returns text length |
| `CONCATENATE()` | Combines text values |
| `UPPER()` | Converts text to uppercase |
| `LOWER()` | Converts text to lowercase |

---

## 📊 9. KPI Development

KPI stands for **Key Performance Indicator**.

A KPI is a measurable value used to evaluate how effectively a business is achieving a particular objective.

### Common Business KPIs

| KPI | Description |
|---|---|
| Total Sales | Overall revenue generated |
| Total Orders | Number of transactions |
| Total Customers | Number of unique customers |
| Average Order Value | Average revenue per order |
| Total Profit | Revenue minus costs |
| Profit Margin | Profit as a percentage of revenue |
| Growth Rate | Percentage change over a period |

### Example DAX Measures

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

KPIs help users quickly understand business performance without examining every individual transaction.

---

## 📈 10. Data Visualization in Power BI

Data visualization represents information using charts, graphs, tables, and other visual elements.

Power BI offers a variety of visuals to communicate business information effectively.

### Common Power BI Visuals

| Visual | Purpose |
|---|---|
| Bar Chart | Compare categories |
| Column Chart | Compare values across categories |
| Line Chart | Analyze trends over time |
| Pie Chart | Show proportions |
| Donut Chart | Display category contributions |
| Area Chart | Visualize trends and cumulative patterns |
| Scatter Chart | Analyze relationships between numerical variables |
| Card | Display a single KPI |
| KPI Visual | Compare performance against a target |
| Table | Display detailed records |
| Matrix | Display summarized data in rows and columns |
| Map | Visualize geographical information |
| Waterfall Chart | Explain increases and decreases |
| Funnel Chart | Analyze stages in a process |

### Choosing the Right Visual

- Use a line chart for time-based trends.
- Use a bar chart for category comparisons.
- Use cards for important KPIs.
- Use a matrix for hierarchical summaries.
- Use a scatter chart to explore numerical relationships.

The visual should match the analytical question rather than being selected only for appearance.

---

## 🎛️ 11. Filters, Slicers, and Interactivity

Power BI provides interactive features that allow users to explore reports.

### Filters

Filters restrict the data displayed in a report.

Types of filters include:

- Visual-level filters
- Page-level filters
- Report-level filters

### Slicers

A slicer is a visual filter that allows users to interactively select values.

Examples:

- Date
- Region
- Product Category
- Customer Segment
- Salesperson

### Drill-Down

Drill-down allows users to move from a higher-level category to a more detailed level within a hierarchy.

Example:

```text
Year → Quarter → Month → Day
```

### Drill-Through

Drill-through allows users to navigate to a separate report page containing detailed information related to a selected data point.

### Bookmarks

Bookmarks save a particular report view, including selected filters and visual states, so users can return to it or use it in navigation.

### Conditional Formatting

Conditional formatting changes the appearance of visual elements based on values or conditions.

Example: Highlighting low-profit values in a table.

---

## 🎨 12. Dashboard Design Principles

A professional dashboard should communicate important information clearly and consistently.

### Best Practices

1. Keep the layout simple and organized.
2. Place important KPIs near the top.
3. Use consistent colors and fonts.
4. Avoid unnecessary visual elements.
5. Use meaningful chart titles.
6. Keep slicers and filters easy to locate.
7. Maintain alignment and spacing.
8. Highlight important business trends.
9. Avoid overcrowding the report.
10. Use a consistent visual hierarchy.

### Typical Dashboard Layout

```text
+----------------------------------------------+
|              DASHBOARD TITLE                 |
+----------------------------------------------+
| KPI 1 | KPI 2 | KPI 3 | KPI 4                 |
+----------------------------------------------+
| Date Filter | Category Filter | Region Filter |
+----------------------------------------------+
|          Trend Analysis Chart                |
+----------------------------------------------+
| Category Analysis | Region Analysis          |
+----------------------------------------------+
|          Detailed Summary Table              |
+----------------------------------------------+
```

---

## 📝 13. Power BI Exam Preparation

The repository also includes an `exam` folder for Power BI examination-related material.

### Important Topics to Prepare

| Topic | Concepts |
|---|---|
| Power BI Fundamentals | BI concepts, components, workflow |
| Data Import | Data sources and connection modes |
| Power Query | Data cleaning, transformations, M language |
| Data Modeling | Relationships, cardinality, star schema |
| DAX | Measures, calculated columns, functions |
| Data Visualization | Charts, tables, cards, KPIs |
| Interactivity | Filters, slicers, bookmarks |
| Advanced Reporting | Drill-down, drill-through, conditional formatting |
| Power BI Service | Publishing, sharing, refresh, security |

### Exam Preparation Strategy

- Understand the purpose of every Power BI component.
- Practice Power Query transformations.
- Learn common DAX functions and their syntax.
- Understand the difference between measures and calculated columns.
- Practice building relationships between tables.
- Learn which visual is appropriate for each analytical requirement.
- Practice filters, slicers, and report interactions.
- Revise concepts using practical examples.

---

## 📁 14. Repository Structure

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

The repository is organized into two main areas:

- **Power BI:** Power BI-related learning and practical materials.
- **exam:** Examination-related resources and preparation work.

---

## 🎓 15. Key Learnings

Through this learning journey, I am developing practical knowledge of:

- Business Intelligence fundamentals.
- Data import and connection methods.
- Power Query data cleaning and transformation.
- M language fundamentals.
- Data modeling and relationships.
- Star Schema concepts.
- DAX syntax and calculations.
- Calculated columns and measures.
- KPI development.
- Data visualization and dashboard design.
- Interactive report development.
- Power BI examination preparation.

---

## 🚀 16. Future Learning Goals

- Develop more end-to-end Power BI projects.
- Strengthen advanced DAX skills.
- Practice complex data modeling.
- Explore row-level security (RLS).
- Learn incremental refresh and performance optimization.
- Improve dashboard storytelling.
- Publish and manage reports using Power BI Service.
- Integrate Power BI with SQL and Python workflows.

---

## 🏁 17. Conclusion

This repository represents my practical learning journey in Microsoft Power BI through the Innomatics Research Labs Coaching Program.

It brings together Power BI learning materials, practical exercises, and examination preparation resources.

The learning process strengthens my understanding of how raw data can be transformed into structured models, meaningful calculations, interactive visualizations, and business insights.

My goal is to continue developing my Business Intelligence skills and apply them to real-world analytical problems.

---

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

Data Analytics | Business Intelligence | Power BI | SQL | Python

**Learning Program:** Innomatics Research Labs Coaching
