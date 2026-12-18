# Pharmaceutical Sales & Logistics Intelligence

### Power BI \| Business Intelligence \| Pharmaceutical Distribution

> An end-to-end Power BI portfolio project analyzing **254,082
> pharmaceutical sales records** across Germany and Poland from
> **January 2017 to December 2020**. The report explores sales
> performance, product seasonality, distributor concentration,
> sales-team effectiveness, and potential distribution-hub locations.

**Project status:** Power BI report developed; documentation and
independent validation are ongoing.\
**Tools:** Microsoft Power BI · Power Query (M) · DAX · Python (EDA
support) · GitHub · Generative AI

------------------------------------------------------------------------
![Executive Overview](Screenshots/Executive_Overview.png)

## Table of Contents

-   [Project Overview](#project-overview)
-   [Business Questions](#business-questions)
-   [Dataset](#dataset)
-   [Data Preparation and Quality](#data-preparation-and-quality)
-   [Data Model](#data-model)
-   [Analysis and KPI Areas](#analysis-and-kpi-areas)
-   [Report Pages](#report-pages)
-   [Selected Findings](#selected-findings)
-   [Methodology and AI Assistance](#methodology-and-ai-assistance)
-   [Limitations and Validation
    Notes](#limitations-and-validation-notes)
-   [Repository Structure](#repository-structure)
-   [How to Explore the Project](#how-to-explore-the-project)
-   [About the Author](#about-the-author)

## Project Overview

Pharmaceutical distribution businesses need more than a headline sales
figure. They need to understand where revenue comes from, how demand
changes over time, whether sales are concentrated among a small number
of distributors, and where operational risks may be emerging.

This project transforms a flat pharmaceutical sales dataset into an
interactive Power BI report. It combines data preparation, dimensional
modeling, DAX measures, visual analysis, and management-oriented
interpretation.

The report contains **five visible analytical pages** and **one hidden
drill-through detail page**.

## Business Questions

1.  **Sales performance:** How did sales change across the four-year
    period, and which markets explain the major movements?
2.  **Returns:** How did returns change over time, and where are they
    concentrated?
3.  **Distributor exposure:** How dependent is the business on its
    largest distributors?
4.  **Product seasonality:** Which products and months show stronger or
    weaker sales patterns?
5.  **Sales execution:** How do sales teams and individual
    representatives compare?
6.  **Distribution footprint:** What do quantity-weighted geographic
    demand points suggest about potential warehouse locations?

These are analytical questions, not assumed conclusions. Findings should
be interpreted in the context of the dataset's coverage and limitations.

## Dataset

  -----------------------------------------------------------------------
  Attribute                           Description
  ----------------------------------- -----------------------------------
  Records                             254,082 rows

  Fields                              18 columns

  Period                              January 2017 -- December 2020

  Geographic coverage                 Germany and Poland

  Time coverage                       48 calendar months

  Business areas                      Products, customers, distributors,
                                      channels, sales teams, sales

  Measures available                  Quantity, price, sales

  Missing values                      Reported as zero null values in the
                                      original project analysis
  -----------------------------------------------------------------------

The dataset contains sales-related information. It does **not** provide
all the inputs required for a full profitability or inventory-planning
model.



## Data Preparation and Quality

The project used Power Query transformations and data-quality checks to
prepare the source data.

Reported preparation steps include: - Trimming leading and trailing
whitespace in customer and distributor text fields. - Normalizing
repeated spaces in distributor names to reduce inconsistent grouping and
matching. - Creating a continuous date key from the source month and
year fields. - Classifying negative transactions as `Return`, while
distinguishing positive `Sale` and zero-value records. - Preserving
negative transactions rather than deleting them, so net sales and return
analysis can account for them. - Flagging extreme values using a
`3 × IQR` rule for investigation, without automatically changing the
underlying sales values. - Checking the relationship
`Sales = Quantity × Price`.

### Reported data-quality observations

  Check                                                   Reported result
  -------------------------------- --------------------------------------
  Duplicate rows                                                        4
  Negative transactions                                             2,633
  Value of negative transactions                               -\$146.48M
  Missing values                                                        0
  Sales arithmetic check             Reported as matching across all rows

These figures are documented from the project analysis and should be
re-run against the final source file before being treated as
independently verified.

## Data Model

The flat source was organized into a Star Schema intended to support
clearer filtering and reusable measures.

### Fact table

-   **`Fact_Pharma_Sales`** --- transaction-level sales, quantity,
    price, transaction classification, and dimension keys.

### Dimension tables

-   **`Dim_Calender`** --- continuous calendar table covering
    2017--2020.
-   **`Dim_Customer`** --- customer attributes including city, country,
    channel, sub-channel, latitude, and longitude.
-   **`Dim_Product`** --- product attributes and product class.
-   **`Dim_Distrubtor`** --- distributor attributes.
-   **`Dim_SalesTeam`** --- sales representative, manager, and team
    mapping.

### Additional calculated table

-   **`Dim_Warehouse_CoG`** --- quantity-weighted geographic
    center-of-gravity results for the overall market and country-level
    views.

The model uses single-direction relationships from dimensions to the
fact table, as described in the project model.


## Analysis and KPI Areas

  -----------------------------------------------------------------------
  Area                                Examples of measures
  ----------------------------------- -----------------------------------
  Sales and returns                   Net Sales, Gross Sales, Returns
                                      Value, Return Rate %, Net Quantity,
                                      Weighted ASP

  Time intelligence                   Sales PY, Sales YoY %, Sales MoM %,
                                      Sales YTD, Return Rate vs LY

  Seasonality                         Seasonal Index, Seasonality Status,
                                      Seasonality Stars, Peak Month

  Product and customer                Product Share %, Active Products,
                                      Active Customers, Sales per
                                      Customer

  Supply chain and geography          Country Share %, Sales per City,
                                      CoG Latitude, CoG Longitude

  Sales team                          Sales per Rep, Rep Rank, Rep Star
                                      Rating
  -----------------------------------------------------------------------

Measure names and definitions should be cross-checked against the final
PBIX model before publishing a separate DAX reference.

## Report Pages

The report includes five visible pages and one hidden drill-through
page.

  -----------------------------------------------------------------------
  Page                                Purpose
  ----------------------------------- -----------------------------------
  **1. Executive Overview**           High-level KPIs, sales trends,
                                      country split, channel and
                                      sub-channel mix, and product-class
                                      overview.

  **2. Product & Seasonality**        Product performance, monthly
                                      seasonal index, weighted ASP versus
                                      net quantity, and leading products.

  **3. Distributors & Logistics**     Distributor and customer rankings,
                                      geographic demand, and
                                      quantity-weighted center-of-gravity
                                      analysis.

  **4. Sales Team Performance**       Manager and team comparisons,
                                      monthly trends, and a
                                      representative leaderboard.

  **5. Executive Insights & Actions** Summary of key findings, potential
                                      risks, and proposed management
                                      actions.

  **6. Entity Detail (hidden)**       Drill-through analysis for a
                                      selected distributor, product,
                                      sales representative, or customer.
  -----------------------------------------------------------------------

### Screenshots



#### Executive Overview

![Executive Overview](Screenshots/Executive_Overview.png)

#### Product & Seasonality

![Product & Seasonality](Screenshots/Product_Seasonality.png)

#### Distributors & Logistics

![Distributors & Logistics](Screenshots/Distributors_Logistics.png)

#### Sales Team Performance

![Sales Team Performance](Screenshots/Sales_Team_Performance.png)

#### Executive Insights & Actions

![Executive Insights & Actions](Screenshots/Executive_Insights.png)

#### Entity Detail --- Hidden Drill-through

![Entity Detail](Screenshots/Entity_Detail.png)

## Selected Findings



### 1. Sales movement and market coverage

-   Reported total sales increased by **29.81% in 2018** to
    approximately **\$3.51B**.
-   Reported total sales decreased by **16.42% in 2019** to
    approximately **\$2.93B**.
-   The project analysis attributes much of this movement to Poland
    appearing in the dataset only in 2018.
-   Germany is reported as representing **94.23%** of revenue over the
    analyzed period.

**Potential management action:** Confirm whether Poland's 2018-only
presence represents a genuine one-year market activity, a pilot, or a
source-data coverage limitation before drawing conclusions about market
entry or exit.

### 2. Distributor concentration

-   The project analysis reports that the five largest distributors
    account for **83.0%** of net sales.
-   Two distributors, `Gerlach LLC` and `Koss`, are reported to account
    for **55.85%** combined.

**Potential management action:** Review dependency on major distribution
partners and assess whether developing mid-tier distributors could
improve resilience.

### 3. Returns trend

-   The reported return rate increased from **0.61% in 2017** to **2.17%
    in 2020**.
-   Returns are reported to total approximately **-\$58.88M in 2020**.
-   `Koss` is reported as a major contributor to returns.

**Potential management action:** Investigate return reasons, affected
products, order patterns, and distributor-level processes. The dataset
alone does not establish the operational cause of returns.

### 4. Seasonality and potential distribution locations

-   The project reports a seasonal index ranging from **0.69 in
    January** to **1.21 in August**.
-   Quantity-weighted center-of-gravity coordinates are reported for
    Germany and Poland.

**Potential management action:** Use the seasonal pattern as a
hypothesis for further demand and capacity planning. Treat
center-of-gravity results as an initial geographic screening method, not
a final warehouse-location decision.

## Methodology and AI Assistance

This project followed a **human-in-the-loop, AI-assisted workflow**.

AI tools were used to accelerate selected tasks such as: - Exploring and
profiling the dataset. - Drafting and reviewing DAX patterns. -
Supporting Power Query and analytical troubleshooting. - Exploring
visualization and report-design options. - Improving documentation and
communicating analytical findings.

The project owner remained responsible for business framing, reviewing
proposed logic, implementing changes in Power BI, and checking outputs.

AI-generated code, calculations, and interpretations require independent
validation. AI assistance is not evidence that a calculation or business
conclusion is correct.

For examples of the workflow, prompts, decisions, and corrections, see:

`AI_Workflow/AI_Assisted_Methodology.md`

## Limitations and Validation Notes

-   **No cost data:** COGS and operating costs are unavailable, so
    profit and gross margin cannot be calculated.
-   **No inventory balances:** On-hand inventory, stockouts, expiry, and
    service levels cannot be measured directly.
-   **Limited time coverage:** The analysis covers 2017--2020 and should
    not be presented as current market performance.
-   **Market coverage needs context:** Poland appears only in 2018 in
    the reported analysis; this may affect year-over-year comparisons.
-   **Returns need operational context:** Negative transactions can be
    identified, but the underlying return reasons are not provided.
-   **Static executive narrative:** The Executive Insights page is
    described as a fixed-period summary, not a fully dynamic narrative
    that changes with report filters.
-   **Center of Gravity is a screening model:** It does not account for
    road networks, transport costs, facility costs, capacity, service
    constraints, or regulatory requirements.
-   **Outlier flags are not proof of errors:** High-value transactions
    may represent valid bulk or tender activity and should be
    investigated rather than automatically removed.

### Recommended validation before publication

-   Reconcile key sales totals between the source data and Power BI.
-   Confirm the treatment of negative quantity and sales records.
-   Verify the denominator and filter context for Return Rate %.
-   Confirm the logic used for YoY and MoM calculations.
-   Test measures under country, channel, product, and date filters.
-   Validate distributor concentration using the intended net-sales
    definition.
-   Check the Center of Gravity calculation and coordinate weighting.
-   Confirm that screenshots and README figures match the final PBIX
    version.

## Repository Structure

A suggested repository layout:

``` text
Pharmaceutical-Sales-Analytics-PowerBI/
├── README.md
├── Data/
│   └── pharma-data.csv
├── PowerBI/
│   ├── POWER BI PROJECT AI ASSESTING.pbix
│   └── pharma_executive_theme.json
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Product_Seasonality.png
│   ├── Distributors_Logistics.png
│   ├── Sales_Team_Performance.png
│   ├── Executive_Insights.png
│   └── Entity_Detail.png
├── Documentation/
│   └── Business_Insights.md
└── AI_Workflow/
    └── AI_Assisted_Methodology.md

```

Only include files that actually exist and are ready to share. Do not
upload confidential source data, credentials, personal information, or
files you do not have permission to distribute.

## How to Explore the Project

1.  Open the `.pbix` file using Microsoft Power BI Desktop.
2.  Navigate through the five visible report pages.
3.  Use the available slicers to explore the report under different
    filters.
4.  Use the drill-through interaction to inspect an individual entity.
5.  Review the documentation folder for the data-preparation and
    analytical methodology.

## About the Author

**Mohamed Shehata Sakr**\
Aspiring Supply Chain Planning & Business Intelligence Professional

Interested in applying data analytics, Power BI, and AI-assisted
workflows to improve business visibility and support evidence-based
decisions.

-   **LinkedIn:**(https://www.linkedin.com/in/mohamed-ali-sakr/)

------------------------------------------------------------------------

*This project is presented for portfolio and learning purposes. Findings
are based on the stated dataset and should not be interpreted as
recommendations for a real pharmaceutical operation without additional
validation and business context.*
