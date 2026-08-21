# Bank Loan Credit Risk & Analysis Report

A comprehensive Power BI analytics solution designed to evaluate lending performance, track portfolio growth, monitor key risk indicators (KPIs), and perform granular borrower inspections.

---

## Executive Summary (KPIs)

| Metric | Total | Month-to-Date (MTD) | Month-over-Month (MoM) |
| :--- | :--- | :--- | :--- |
| **Total Applications** | **39K** | 4.3K | +6.9% |
| **Total Funded Amount** | **$435.8M** | $54.0M | +13.0% |
| **Total Amount Received** | **$473.1M** | $58.1M | +15.8% |
| **Average Interest Rate** | **12.0%** | 12.4% | +3.5% |
| **Average DTI Ratio** | **13.3%** | 13.7% | +2.7% |

---

## Dashboard Pages & Features

The Power BI report contains three interactive pages with unified navigation and global slicers (`Purpose`, `Grade`, `State`):

### 1. Summary Page
Provides executive oversight and risk segmentation between good and bad loans.
![Summary Page](Summary%20page.PNG)
* **Good Loans (Fully Paid / Current):** 33K applications | $370.2M funded | $435.8M received
* **Bad Loans (Charged Off):** 5K applications | $65.5M funded | $37.3M received
* **Loan Status Matrix:** Breaks down total applications, funded amount, amount received, MTD figures, interest rates, and DTI ratios across `Fully Paid`, `Current`, and `Charged Off` statuses.

### 2. Overview Page
Visualizes key portfolio trends and distributions across different borrower dimensions:
![Overview Page](Overview%20page.PNG)
* **Monthly Trend:** Line chart tracking total application growth (peaking at 4.3K in Dec).
* **Geographic Distribution:** US map visualizing applicant concentration by state.
* **Term Breakdown:** Donut chart showing loan tenure (**36 Months:** 73.2% vs. **60 Months:** 26.8%).
* **Employment Length:** Horizontal bar chart displaying applicant volume by work history (led by 10+ years at 8.9K).
* **Loan Purpose:** Highlights primary borrowing motives (Debt Consolidation leading with 18.2K, followed by Credit Card with 5.0K).
* **Home Ownership:** Treemap breaking down Rent (18.4K) vs. Mortgage (17.2K).

### 3. Details Page
Offers a granular transaction-level table for thorough audit and risk inspection
![Details Page](Details%20page.PNG)
* Displays specific loan attributes including `ID`, `Purpose`, `Home Ownership`, `Grade`, `Sub Grade`, `Issue Date`, `Funded Amount`, `Interest Rate`, `Installment`, and `Amount Received`.

---

## Data Model & DAX Highlights

* **Time Intelligence:** Dynamic MTD and MoM metrics created using DAX to track month-over-month performance.
* **Risk Categorization:** Calculated measures categorizing portfolio health into Good vs. Bad loans.
* **Slicers & Dynamic Filtering:** Inter-page navigation and global slicers for responsive cross-filtering.

---

## Repository Structure

```text
├── Data/
│   └── bank_loan_data.csv          # Source dataset
├── Dashboard/
│   └── Bank_Loan_Report.pbix       # Power BI report file
└── README.md                       # Project documentation
