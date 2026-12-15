# Source data: Contoso Insurance claims extracts

Contoso Insurance is a fictional company. Every person, email address (all @example.com) and phone number (all 555-01xx) in these files is fake. This data exists only for practice.

## What these files are

The source system teams sent one CSV extract from each of their systems. The extracts are "as is": nobody has cleaned or checked them.

- Extract date: 2026-12-01
- Data covers: claims with a loss date from 2024-01-01 to 2026-11-30
- Format: CSV, comma-separated, first row is the header, UTF-8

| File | Source system | One row per | Rows (not counting header) |
|---|---|---|---|
| raw/claims.csv | Claims system | Claim change (see note below) | 7,502 |
| raw/policies.csv | Policy admin system | Policy | 8,274 |
| raw/customers.csv | CRM | Customer | 5,012 |
| raw/adjusters.csv | HR system | Claims adjuster | 24 |
| raw/regions.csv | Reference data | US state | 14 |

Note on claims.csv: the claims system writes a new row every time a claim changes, for example when it moves from Open to Closed. So the same claim_id can appear more than once. `last_updated_ts` shows when each row was written.

## Columns

### claims.csv
| Column | Meaning |
|---|---|
| claim_id | Claim number, for example CLM-000123 |
| policy_id | Policy the claim was filed against |
| claim_type | Kind of loss, for example Collision, Water Damage, Theft |
| loss_date | Date the loss happened |
| reported_date | Date the customer reported the claim |
| closed_date | Date the claim was closed or denied. Empty while the claim is still open |
| claim_status | Open, Under Review, Closed, or Denied |
| claim_amount | Amount the customer claimed, in US dollars |
| paid_amount | Amount paid so far, in US dollars. Empty if nothing has been decided yet |
| adjuster_id | Adjuster handling the claim |
| loss_description | Short text describing what happened |
| last_updated_ts | Date and time this row was written (YYYY-MM-DD HH:MM:SS) |

### policies.csv
| Column | Meaning |
|---|---|
| policy_id | Policy number, for example POL-100001 |
| customer_id | Customer who owns the policy |
| policy_type | Auto, Home, or Renters |
| start_date | Date coverage starts |
| end_date | Date coverage ends |
| annual_premium | Yearly price of the policy, in US dollars |
| deductible | Amount the customer pays before insurance pays, in US dollars |
| coverage_limit | Most the policy will pay for one claim, in US dollars |
| policy_status | Active, Expired, Lapsed, or Cancelled |
| sales_channel | How the policy was sold: Agent, Online, or Phone |

### customers.csv
| Column | Meaning |
|---|---|
| customer_id | Customer number, for example CUST-10001 |
| first_name, last_name | Customer name |
| date_of_birth | Date of birth (sensitive) |
| email | Email address (sensitive) |
| phone | Phone number (sensitive) |
| city, state, zip_code | Mailing address |
| customer_since | Date the customer first bought a policy |

### adjusters.csv
| Column | Meaning |
|---|---|
| adjuster_id | Adjuster number, for example ADJ-101 |
| first_name, last_name | Adjuster name |
| region | Region the adjuster covers |
| hire_date | Date the adjuster was hired |
| active_flag | Y if the adjuster still works here, N if not |

### regions.csv
| Column | Meaning |
|---|---|
| state_code | Two-letter state code, for example IL |
| state_name | Full state name |
| region | Sales and claims region: Midwest, Northeast, South, or West |
