# Claims Dashboard: Technical Specification

- Requested by: Maria Lopez, Director of Claims Operations
- Author: Veera Vamsi Jujjavarapu
- Version: 0.1 (draft)
- Date: 2026-12-15

## 1. Business goal
Right now, each regional claims team builds its own Excel reports from claims system extracts, so the numbers don't match in leadership meetings. We will build one shared claims dashboard, refreshed every morning before 7 AM, using agreed definitions for claim counts, payments, time to close, claim aging, and denial rate. This gives leadership and regional managers one trusted set of numbers, with each person seeing only the data they're allowed to see.

## 2. Users and access
| Role | Who | Can see |
|---|---|---|
| Leadership | Director and VPs of Claims | All regions. No customer contact details. |
| Regional manager | One manager per region (Midwest, Northeast, South, West) | Only claims for customers in their own region. No customer contact details. |
| Claims Ops analyst | Maria's analyst team | All regions, including customer email, phone, and date of birth. |

Access rules:
- Region means the customer's home state, mapped to a region through regions.csv.
- Row-level security (RLS) limits each regional manager to their own region's rows.
- Object-level security (OLS) hides the email, phone, and date_of_birth columns from everyone except Claims Ops analysts.
- Access is given to security groups, not to individual people.
## 3. Metrics and definitions
| Metric | Definition | Source columns |
|---|---|---|
| Claims reported | Count of claims, by month of reported date. Users can switch to month of loss date. | claim_id, reported_date, loss_date |
| Claims closed | Count of claims with status Closed, by month of closed date. | claim_status, closed_date |
| Claims denied | Count of claims with status Denied, by month of closed date. | claim_status, closed_date |
| Total claimed | Sum of claim amount. | claim_amount |
| Total paid | Sum of paid amount to date, including partial payments on open claims. | paid_amount |
| Paid to claimed ratio | Total paid divided by total claimed. | paid_amount, claim_amount |
| Average days to close | Average days from reported date to closed date, for Closed claims only. | reported_date, closed_date |
| Average days to deny | Average days from reported date to closed date, for Denied claims only. | reported_date, closed_date |
| Open claims | Count of claims with status Open or Under Review. | claim_status |
| Open claim age bucket | Days from reported date to the as-of date, grouped as 0-30, 31-60, 61-90, and over 90. Open claims only. | reported_date |
| Denial rate | Denied claims divided by decided claims (Closed plus Denied). | claim_status |

Rules for all metrics:
- Each claim is counted once, using its most recent row (latest last_updated_ts).
- Dimensions: month, region (from the customer's state), claim type, policy type, and adjuster.
- As-of date: the extract date of the data (2026-12-01 for the current extracts).

## 4. Source data
| File | Source system | Grain (one row per) | Key | Links to |
|---|---|---|---|---|
| claims.csv | Claims system | Claim change (a claim can have several rows) | claim_id plus last_updated_ts | policies (policy_id), adjusters (adjuster_id) |
| policies.csv | Policy admin system | Policy | policy_id | customers (customer_id) |
| customers.csv | CRM | Customer | customer_id | regions (state to state_code) |
| adjusters.csv | HR system | Claims adjuster | adjuster_id | none |
| regions.csv | Reference data | US state | state_code | none |

Notes:
- Files arrive as CSV extracts. Current extract date: 2026-12-01.
- How a claim gets its region: claim, then policy, then customer, then the customer's state, then region.
- customers.csv contains personal data (name, date of birth, email, phone). It must follow the access rules in section 2.

## 5. Data quality rules
Approach: bad rows are not deleted. Rows that fail a blocking check go to a quarantine table with the reason, are left out of the metrics, and are listed for Claims Ops analysts to fix in the source system.

| Check | Rule | Action if it fails |
|---|---|---|
| Duplicates | Remove exact duplicate rows. For claims, keep only the latest row per claim_id. | Remove (count them) |
| Standard values | Trim spaces and fix letter case for claim_status, policy_type, and state. Convert amounts like "$1,234.50" to numbers. Convert dates to YYYY-MM-DD. | Fix |
| Valid values | claim_status is Open, Under Review, Closed, or Denied. policy_type is Auto, Home, or Renters. state exists in regions.csv. | Block |
| Required fields | claim_id, policy_id, reported_date, claim_status, and claim_amount are not empty. | Block |
| Amounts | claim_amount and paid_amount are zero or more. | Block |
| Dates | No date after the as-of date. reported_date is not before loss_date. closed_date is not before reported_date. | Block |
| Relationships | Every claim's policy_id exists in policies. Every policy's customer_id exists in customers. | Block |
| Business rules | Denied claims have no payment. paid_amount is not more than claim_amount. | Warn |

Reconciliation: for every load, rows in = rows loaded + rows quarantined + duplicates removed. The load fails if these numbers don't add up.

## 6. Refresh and delivery
- Schedule: the load runs every day at 5:00 AM Central Time. Data must be ready by 7:00 AM Central Time (the SLA).
- Delivery: one Power BI report, shared through security groups as described in section 2.
- Freshness: the report shows a "Data as of" date on every page, so users can see how current the numbers are.
- If a load fails: the report keeps showing the last good data, an alert goes to the data engineer, and the Claims Ops analysts are told the numbers are not updated yet.
- Environments: changes are built and tested in DEV, reviewed, and then released to PRD.

## 7. Out of scope for version 1
- Asking questions in plain English (chatbot). Planned for a later version, after the dashboard numbers are trusted.
- Updates during the day. Version 1 refreshes once a day.
- Fixing bad data in the source systems. This project lists bad records; Claims Ops analysts fix them at the source.
- Forecasting or predicting future claim costs.
- Claims with a loss date before 2024-01-01.

## 8. Open questions
| # | Question | Owner | Status |
|---|---|---|---|
| 1 | Who belongs in each security group (leadership, each regional manager, Claims Ops analysts)? | Maria Lopez | Open |
| 2 | How will IT deliver new extracts each day (location, file names, arrival time)? | IT | Open |
| 3 | What time zone is last_updated_ts in? | IT | Open |
| 4 | Should open claims assigned to inactive adjusters be shown under the adjuster's name or as "Unassigned"? | Maria Lopez | Open |
| 5 | Does Maria need trends of open claims over time (a daily history), or only today's picture? | Maria Lopez | Open |

## 9. Done when
Version 1 is done when all of these pass:

- [ ] Every metric in section 3 appears in the report.
- [ ] For one month and one region, each metric matches a separate manual calculation.
- [ ] Each claim is counted once (latest row only), and every load reconciles: rows in = rows loaded + rows quarantined + duplicates removed.
- [ ] Claims Ops analysts can see the quarantine list, with a reason for each row.
- [ ] Security test: a test user in each regional manager group sees only their region's claims.
- [ ] Security test: users outside Claims Ops analysts cannot see email, phone, or date of birth.
- [ ] The daily load runs on schedule and finishes before 7:00 AM Central Time.
- [ ] Every report page shows the "Data as of" date.
- [ ] All code and documents are in Git, and changes are reviewed before release to PRD.
- [ ] Maria Lopez reviews and signs off on version 1.