# Kmart Australia – Online vs In-Store Sales Dashboard (Excel)

> **Disclaimer:** This is a portfolio project built on **synthetic (fictional) data**. It is not affiliated with, endorsed by, or connected to Kmart Australia Limited or its parent company, Wesfarmers Limited, and uses no real Kmart customer or sales data. The Kmart name is used only to describe the business scenario. No Kmart logos or brand images are used.

![Dashboard overview](images/dashboard-overview.png)

## Business question

In this simulated scenario, Kmart's national sales team wants a single view of performance across its two sales channels, Kmart Online and Kmart stores:

1. How are total sales **trending over time**, and is there a seasonal pattern?
2. How much do **online vs in-store** channels contribute, and how does average spend differ?
3. Which **states, suburbs and categories** drive the most revenue?
4. Which **managers and buyers** perform best, and how does their online vs store mix compare?

*(Edit this section if your brief was worded differently.)*

## Dataset

| Item | Detail |
|---|---|
| Source | Synthetic data created for a mentored analytics project |
| Period | Financial years 2023–2024 (monthly) |
| Channels | Kmart Online, Kmart Store |
| Coverage | All 8 states and territories, 10 product categories |
| Fields | Date, channel, state, suburb, category, manager, buyer, sales amount *(confirm column names)* |

The dataset is fully synthetic: no real customer data is used, and all names are fictional.

## Tools and approach

- **Data cleaning** – checked data types, blanks and duplicates; added month and financial-year columns
- **Excel Tables and PivotTables** – one pivot per visual, all fed from a single cleaned data table
- **Pivot charts** – area, line, stacked bar, 100% stacked column, doughnut and a filled map chart
- **KPI cards** – total sales, average sale per transaction, top suburb, top buyer and top manager (formula-driven so they update with the slicers)
- **Sparklines** – monthly trend by state for total, online and store sales
- **Interactive slicers** – channel type, financial year, state and category, connected to every pivot so the whole dashboard filters at once

## Key findings

| Metric | Value |
|---|---|
| Total sales | **$3.19M** |
| Average sale per transaction | **$707** |
| In-store share of sales | **79% ($2.53M)** |
| Online share of sales | **21% ($658K)** |
| Top suburb | **Frankston** |
| Top manager | **Rachael Long** |
| Top buyer | **Bruce Curran** |

1. **Stores dominate.** Physical stores bring in about 79% of revenue. Average in-store spend is also higher (roughly $700 to $900 per transaction vs about $300 to $600 online).
2. **Three states make up about 81% of sales.** NSW ($1.17M, 37%), Victoria ($825K, 26%) and Queensland ($604K, 19%) lead; Tasmania, NT and the ACT together contribute under 6%.
3. **Clothing & Fashion is the top category**, followed by Home & Living and Toys & Outdoor Play. Party & Gift Wrap and Stationery are the smallest.
4. **Online is strong in a few regional suburbs.** Albany, Alexandria and Armidale sell mostly online, while Frankston, Campbelltown and Chadstone are almost entirely in-store.
5. **Manager performance varies widely.** Rachael Long leads (about $310K, almost all in-store), while Brian Hubbard has the highest online share among managers.
6. **Seasonal peaks.** Monthly sales sit around $100K to $150K, with clear spikes mid-year and a peak of about $235K in August 2024.

## Recommendations

- **Grow online in high-population states** where online share is low, for example click-and-collect promotions in NSW and VIC stores.
- **Lift online basket size** with bundles and free-delivery thresholds, since online transactions average far less than in-store.
- **Use the regional online pattern** (Albany, Armidale) to test targeted digital campaigns in other regional areas with limited store access.
- **Plan stock and staffing around peak months**, especially Clothing & Fashion and Toys ahead of mid-year and end-of-year peaks.
- **Share practices from top managers** and pair low-online managers with Brian Hubbard's team to lift their online mix.

## Repository contents

```
├── README.md
├── Kmart_Sales_Dashboard.xlsx    # Excel dashboard (data, pivots and dashboard sheets)
└── images/                       # dashboard screenshots
```

## How to open

1. Download or clone this repository (green **Code** button → **Download ZIP**).
2. Open `Kmart_Sales_Dashboard.xlsx` in Microsoft Excel (desktop version recommended so the slicers and map chart work).
3. Go to the **Dashboard** sheet and use the slicers on the left to filter by channel, year, state and category.

## About me

**Preetha Sekar** – Junior Data Analyst, Sydney | Excel · SQL · Power BI · Python
[LinkedIn](https://www.linkedin.com/in/preethasekar) · Open to junior and graduate data analyst roles in retail and financial services.
