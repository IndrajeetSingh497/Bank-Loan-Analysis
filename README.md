Bank Loan Analysis Dashboard

## 1. Project overview

This project analyses a bank's loan portfolio using **Microsoft SQL Server, SQL and Power BI**. It turns loan-level records into a set of reports that help lending, credit-risk and portfolio-management teams understand:

- How much lending activity the bank is generating.
- How much money has been disbursed and how much has been received from borrowers.
- How the portfolio is distributed across loan status, geography, purpose, loan term and borrower characteristics.
- What proportion of the portfolio is performing versus charged off.
- Which areas may require closer investigation or management attention.

The Power BI file contains three report pages: **Summary, Overview and Details**. The accompanying project material describes SQL-based data analysis and the business requirements for these pages.

> **Important scope note:** This is a historical portfolio-monitoring and descriptive-analysis dashboard. The supplied project materials do not establish that it is a credit-approval model, a default-prediction model, a fraud-detection system, or a collections workflow. The report supports investigation and management decisions; it does not make lending decisions automatically.

## 2. Business problem being addressed

A bank may hold thousands of loan records. When the information is reviewed only as raw rows or disconnected spreadsheets, managers can struggle to answer basic but important questions quickly:

1. **Are we growing our lending book?** How many loans are being issued, and how does activity compare with the previous month?
2. **How much capital are we deploying?** What is the total amount funded, and how is that changing over time?
3. **Are repayments coming in?** How much has been received from borrowers, and how does the amount received compare across periods?
4. **What is the health of the loan book?** How many loans are fully paid, current or charged off? What share is classified as good or bad in the report?
5. **Where is lending concentrated?** Which states, loan purposes, employment-length groups and home-ownership categories account for more lending?
6. **What does the portfolio look like by risk and borrower profile?** How do grade, sub-grade, interest rate and debt-to-income ratio (DTI) vary across the portfolio?
7. **Which records need attention?** Can a user move from a portfolio-level view to the underlying loan details for further review?

The dashboard brings these views together so users can monitor portfolio performance, spot concentrations and changes, and decide where deeper analysis is needed.

## 3. Who is this dashboard for?

| Intended user | What they need to understand | How the dashboard helps |
|---|---|---|
| Head of Lending / Lending Manager | Lending volume, funded value, repayment receipts and monthly movement | Summary KPIs and month-to-date (MTD) / month-over-month (MoM) comparisons |
| Credit Risk Manager | Loan-status mix, charged-off exposure, borrower DTI and risk-grade distribution | Good-loan / bad-loan indicators, status grid and borrower/loan segmentation |
| Portfolio Manager | Portfolio composition and changes across products, terms and regions | Overview charts for issue-date trends, state, term, purpose, employment length and home ownership |
| Collections / Recovery Manager | Charged-off and outstanding loan records that may warrant follow-up | Status-level portfolio view and detailed loan records; users can investigate records, but the report does not itself assign collection actions |
| Finance / MIS Analyst | Funded amount, amount received, interest-rate and DTI metrics for management reporting | Consolidated KPIs, period comparisons and drill-down/detail view |
| Senior Management | A concise view of the scale and broad health of the lending portfolio | Summary page with headline measures and supporting breakdowns |

These are the intended business audiences inferred from the stated reporting requirements and the fields in the supplied report. The project files do not specify an actual bank, named stakeholder, or formal operating procedure.

## 4. What each report page answers

### Page 1 — Summary

**Purpose:** Give managers a high-level snapshot of loan activity and portfolio performance.

The stated KPI requirements include:

- **Total Loan Applications:** Number of loan applications in the selected reporting context.
- **MTD Loan Applications:** Applications recorded month-to-date.
- **MoM change in applications:** Change against the previous month. This helps distinguish growth or decline from the absolute application count.
- **Total Funded Amount:** Total loan principal funded/disbursed.
- **MTD Funded Amount and MoM change:** Current-month funding and its movement against the previous month.
- **Total Amount Received:** Total borrower payments received, as represented by the dataset's `total_payment` field.
- **MTD Amount Received and MoM change:** Recent repayment receipts and their movement.
- **Average Interest Rate:** Average rate across the selected loans; the requirements also call for MTD and MoM analysis.
- **Average DTI:** Average debt-to-income ratio across the selected loans; the requirements also call for MTD and MoM analysis.

**Good-loan and bad-loan measures**

The requirements call for good-loan and bad-loan application counts, percentages, funded amounts and amounts received. The status field in the dataset contains `Fully Paid`, `Current` and `Charged Off`. The dashboard's good/bad grouping should be interpreted according to the report's implemented measure definitions; do not assume that every institution uses the same classification policy.

**Loan status grid**

The status grid consolidates measures by loan status, including application count, funded amount, amount received, MTD funded amount, MTD amount received, average interest rate and average DTI.

**Decisions this page can support**

- Check whether applications and funding are increasing or slowing.
- Compare funding growth with payment receipts rather than judging performance from application volume alone.
- Identify whether the status mix is shifting toward charged-off loans.
- Decide which period, status or portfolio segment should be investigated on the Overview or Details page.
- Prepare a concise portfolio update for lending leadership.

### Page 2 — Overview

**Purpose:** Explain where lending activity is concentrated and how it varies across time and borrower/loan segments.

The supplied requirements specify these analyses, with total applications, total funded amount and total amount received as the measures:

| Analysis / visual | Business question | Potential management use |
|---|---|---|
| Monthly trends by Issue Date (line chart) | How does loan issuance move month by month? Are there visible seasonal patterns or changes in activity? | Review lending campaigns, operational capacity and monthly business trends. |
| Regional analysis by State (filled map) | Which states contribute more applications and lending value? | Review geographic concentration, regional strategy and areas that merit additional risk review. |
| Loan term analysis (donut chart) | How is lending distributed across different loan durations, such as 36- and 60-month terms? | Understand the maturity profile and the balance between shorter- and longer-term lending. |
| Employee length analysis (bar chart) | How do applications and lending measures vary by employment-length group? | Examine whether lending is concentrated among borrowers with different levels of employment history. |
| Loan purpose breakdown (bar chart) | What reasons do borrowers give for taking loans? | Understand customer demand and consider how products or marketing are positioned. |
| Home ownership analysis (treemap) | How are applications and lending distributed across RENT, MORTGAGE, OWN and other recorded categories? | Understand borrower-segment composition and identify concentrations for further analysis. |

**Decisions this page can support**

- Identify months with unusually high or low loan issuance.
- Determine which states or purposes contribute a large share of lending.
- Review whether a large share of the book is concentrated in longer loan terms.
- Compare borrower segments and decide where more detailed credit-quality analysis is required.
- Inform regional planning, product mix reviews and portfolio monitoring.

A chart showing higher lending in a segment does **not** prove that the segment is riskier or more profitable. It identifies a pattern for investigation; performance and risk conclusions must be checked against loan status, repayment and other relevant evidence.

### Page 3 — Details

**Purpose:** Provide a consolidated, record-level view of the loan data behind the summary and overview pages.

The project statement describes this page as a one-stop view of essential loan information, borrower profiles and loan performance. The supplied data includes fields such as:

- Loan ID and member ID
- State, application type, employment length and employee title
- Grade and sub-grade
- Home ownership and loan purpose
- Issue date, last credit pull date, last payment date and next payment date
- Loan status and term
- Verification status
- Annual income and DTI
- Instalment and interest rate
- Loan amount, total accounts and total payment

**Decisions this page can support**

- Inspect the underlying records contributing to an aggregate KPI or chart.
- Review the characteristics of loans within a selected status or segment.
- Identify records for follow-up analysis by credit-risk, lending or collections teams.
- Validate whether a portfolio-level pattern is also visible in the underlying loan records.

The Details page is an analysis and inspection view. The supplied documentation does not describe automated alerts, customer contact, repayment scheduling or case assignment.

## 5. How the dashboard can help the business

The business value is primarily better visibility and faster, more consistent portfolio monitoring.

1. **Improved portfolio visibility:** Management can see applications, disbursements, receipts and loan-status distribution in one reporting experience.
2. **Earlier identification of adverse movement:** A rising charged-off share or a deterioration in a segment can be noticed and investigated sooner. The dashboard flags patterns; it does not establish their cause.
3. **Better allocation of analytical attention:** State, purpose, term and borrower-profile breakdowns help teams prioritize which segments to examine.
4. **More informed lending strategy discussions:** Monthly trends and portfolio mix provide evidence for discussions about lending volume, regional focus and product mix.
5. **More efficient management reporting:** Standardized KPIs and consistent visual breakdowns reduce the need to manually compile the same portfolio views from raw records.
6. **More targeted follow-up analysis:** Users can move from high-level metrics to detailed loan records to investigate what is driving a result.

### Example management scenarios

- **Applications rise but funded amount does not rise proportionately:** Lending management can investigate approval, processing or loan-size patterns. The dashboard shows the difference; operational data would be needed to identify the cause.
- **Amount received falls while funded exposure remains high:** Finance and collections teams can review payment trends and loan-status composition, then investigate affected records.
- **Charged-off loans are concentrated in a particular segment:** Credit Risk can examine that segment's grade, DTI, term, purpose and borrower characteristics before considering policy or monitoring changes.
- **A particular state accounts for a large share of lending:** Management can assess geographic concentration and decide whether a deeper regional portfolio review is needed.
- **Longer-term loans form a substantial share of the portfolio:** Portfolio managers can review maturity exposure and expected repayment horizon.

## 6. Data used

The supplied CSV contains **38,576 loan records and 24 columns**. Important fields include:

| Data area | Fields |
|---|---|
| Identifiers | `id`, `member_id` |
| Geography / borrower profile | `address_state`, `application_type`, `emp_length`, `emp_title`, `home_ownership` |
| Credit classification | `grade`, `sub_grade`, `verification_status`, `dti`, `annual_income` |
| Loan attributes | `purpose`, `term`, `loan_amount`, `installment`, `int_rate` |
| Dates | `issue_date`, `last_credit_pull_date`, `last_payment_date`, `next_payment_date` |
| Performance | `loan_status`, `total_payment` |
| Other borrower information | `total_acc` |

The supplied data contains these loan statuses:

- `Fully Paid`
- `Current`
- `Charged Off`

The domain document explains that loan data can be sourced from applications, credit reports, internal transaction records, online portals and third-party data. Those are general banking sources; the project package itself supplies a CSV dataset and does not document an actual production integration to all those systems.

## 7. Technology and workflow

The project materials identify the following tools and activities:

- **Microsoft SQL Server:** Database platform for importing and storing the loan dataset.
- **SQL / SQL Server Management Studio:** Creating the database and table, querying and aggregating loan data, and answering business questions.
- **Power BI:** Connecting to SQL Server, preparing and modelling data, defining measures with DAX, and building interactive report pages.
- **Power Query:** Data preparation and transformation.
- **DAX:** KPI calculations, filter-aware measures and time-intelligence comparisons such as MTD and MoM.
- **Excel / Tableau:** Mentioned in the project statement as tools for comparing query results and reporting outputs.

### End-to-end workflow

1. Import the loan CSV into SQL Server.
2. Create the database and table structure.
3. Inspect fields, data types, date fields, missing values and loan-status categories.
4. Use SQL queries to calculate and validate portfolio measures and segment-level summaries.
5. Connect Power BI to SQL Server.
6. Prepare and transform the data using Power Query.
7. Build the data model and date-related calculations needed for period analysis.
8. Create DAX measures for applications, funded amount, amount received, average interest rate, average DTI, MTD and MoM metrics, and good/bad-loan measures.
9. Build the Summary, Overview and Details pages.
10. Compare dashboard outputs with SQL results and use the detail view to investigate portfolio patterns.

The project statement lists SQL concepts such as `SELECT`, `GROUP BY`, `ORDER BY`, date functions, `CAST`, `COUNT`, `DISTINCT`, CTEs and window functions, along with Power BI concepts including data cleaning, modelling, date tables, DAX, KPI cards, charts and navigation.

## 8. Important metric definitions and interpretation

- **Applications:** Count of loan records/applications represented by the report. Confirm whether the measure uses distinct loan IDs or row count when reproducing it.
- **Funded amount:** The dataset's `loan_amount` field, interpreted as the loan principal amount.
- **Amount received:** The dataset's `total_payment` field. It should not automatically be interpreted as profit or interest income.
- **Average interest rate:** Average of the `int_rate` field. Confirm whether the report averages loan-level rates equally or uses a weighted calculation.
- **Average DTI:** Average of the `dti` field. DTI is a measure of debt burden relative to income; the source data stores it as a decimal ratio.
- **MTD:** Month-to-date, calculated from the start of the relevant month through the selected/current reporting date, depending on the measure's date context.
- **MoM:** Month-over-month comparison. The exact percentage-change formula and treatment of a zero prior-month value should be checked in the report's DAX.
- **Good / bad loan:** A reporting classification. Use the exact DAX definition in the PBIX; the project statement names the categories but does not fully define the classification rule in the written brief.
- **Loan status:** The observed status values are `Fully Paid`, `Current` and `Charged Off`. A `Current` loan is not the same as a fully repaid loan.
