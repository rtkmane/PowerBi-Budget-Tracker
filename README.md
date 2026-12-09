# Personal Budget Tracker (Power BI)

A Power BI dashboard that turns raw bank transactions into a monthly budget report. Every transaction is cleaned and categorized automatically in Power Query, compared against a monthly budget, and traceable back to its source through a drill-through page.

> The bank data and `.pbix` file are not included in this repository because they contain personal financial information. Screenshots are shown instead.

## Screenshots

| Overview | Category Detail (drill-through) |
|---|---|
| ![Overview](screenshots/overview.png) | ![Category Detail](screenshots/category-detail.png) |

## Tools

- **Power BI Desktop**: Power Query (M), data modelling, DAX, report design
- **Excel**: budget table (`Budget.xlsx`)
- **Source data**: bank transaction export (CSV)

## How it works

### 1. Clean and categorize (Power Query)

- Imports the bank's CSV export and sets proper date and number types.
- Normalizes merchant names (trim + uppercase) so one keyword rule catches every variation of a merchant.
- Assigns each transaction a category with a **rules list written in M**: one list of keywords per category, first match wins. Adding a new merchant takes one keyword, not a new conditional column.
- Covers **two years** of transactions (Dec 2024 to Dec 2026, 373 rows).
- **65 rules across 13 categories** left the *Other* bucket at zero.

Two cases needed more than a keyword match:

| Problem | Fix |
|---|---|
| Vending machines place a hold, refund it as a "correction" and charge the real amount, so a refund looked like income | Rules match on the **merchant**, not the transaction type, so the refund lands in the same category and cancels the hold |
| Rent is paid as one large e-transfer while roommates send their shares back, which inflated both spending and income | Rent and the roommates' shares both go to **Rent**, so the category nets to my actual share |
| A few one-off e-transfers over $1,000 (money moved in and out, not spending) would have swamped the monthly totals | Tagged **Large Transfer** and kept out of both spending and income |
| Bank fees and ABM rows have no merchant name | Rules also check the transaction type, so they land in **Bank Fees**, **Cash** or **Income** |

### 2. Data model

```
Date (1) ──< Tx (*) >── (1) Budget
```

- **Tx**: one row per transaction (Date, Description, Merchant, Amount, Balance, Category)
- **Budget**: monthly budget per category (from Excel)
- **Date**: calculated calendar table (marked as date table) with Month and MonthStart columns

### 3. DAX measures

```dax
Spending             = CALCULATE(-SUM(Tx[Amount]), NOT Tx[Category] IN {"E-Transfer In", "Income", "Large Transfer"})
Income               = CALCULATE(SUM(Tx[Amount]), Tx[Category] IN {"E-Transfer In", "Income"})
Net Cash Flow        = [Income] - [Spending]
Avg Monthly Spending = DIVIDE([Spending], DISTINCTCOUNT('Date'[Month]))
Budget Total         = SUM(Budget[Monthly Budget]) * DISTINCTCOUNT('Date'[Month])
Variance             = [Budget Total] - [Spending]
Spending YTD         = TOTALYTD([Spending], 'Date'[Date])
```

Spending and Income are split **by category, not by sign**, so refunds lower spending instead of being counted as income. The budget scales with the number of months selected, so the variance stays correct for one month or a full year.

### 4. Report pages

**Overview**
- Cards: Spending, Net Cash Flow, Avg Monthly Spending
- Clustered bar chart: Budget vs. Spending by category
- Waterfall: Net Cash Flow by month
- Variance table with conditional formatting (over budget shown in red)
- Month slicer

**Category Detail** (drill-through)
- Right-click any category on the Overview → *Drill through → Category Detail* to see the transactions behind it.
- Includes the running balance so identical transactions (e.g. a duplicate charge on the same day) show as separate rows and the detail always adds up to the total.

## Findings

- **Moving out changed everything.** Spending averaged about **$270 a month** from Dec 2025 to Sep 2026, then jumped to about **$1,500 a month** from October, when rent started. My share of rent is now the largest category.
- **Over the last 12 months** (Dec 2025 to Nov 2026), spending was about **$5,800** against about **$15,200** coming in, most of it a one-time education fund withdrawal in September, for a net cash flow of about **+$9,400**.
- **Shopping was the most over budget in November**, at nearly 3× its $100 limit.
- Small e-transfers to friends added up to the largest overspend across the year, about $260 over a $50/month allowance.
- This account receives no regular paycheque, so the report tracks **net cash flow** instead of a savings rate.
- The drill-through page surfaced two identical same-day charges from one merchant, which is now flagged to check with the bank.

## Refreshing with new data

1. Export a new CSV from online banking (remove any account-number columns).
2. In Power BI: *Transform data → Tx → Advanced Editor*, point the file path at the new CSV.
3. Click **Refresh**. New merchants that land in *Other* get a keyword added to the rules list.
