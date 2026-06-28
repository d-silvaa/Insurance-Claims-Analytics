# Data Dictionary - Aura Insurance P&C

This project utilizes a **Star Schema** architecture to separate dimensions from facts, optimizing the data for OLAP queries and BI visualization.

## 1. dim_customer (Clients/Insured)
Contains demographic and firmographic data of the policyholders.
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `customer_id` | VARCHAR(10) | Unique identifier for the customer (PK). |
| `industry_sector` | VARCHAR(50) | The business sector (e.g., Retail, Manufacturing). |
| `annual_revenue` | NUMERIC | Estimated annual revenue of the customer in USD. |

## 2. dim_location (Geographic & AMIS Zoning)
Contains geographic details and AMIS (Asociación Mexicana de Instituciones de Seguros) risk zoning.
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `location_id` | VARCHAR(10) | Unique identifier for the risk location (PK). |
| `state` | VARCHAR(50) | State or province. |
| `city` | VARCHAR(50) | City or municipality. |
| `cresta_zone` | VARCHAR(20) | AMIS earthquake risk zone. |
| `alfa_zone` | VARCHAR(20) | AMIS hydrometeorological risk zone. |

## 3. dim_policy (Policies)
Contains policy coverage and premium details.
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `policy_id` | VARCHAR(10) | Unique identifier for the policy (PK). |
| `customer_id` | VARCHAR(10) | Foreign key mapping to dim_customer. |
| `effective_date` | DATE | Policy start date. |
| `expiration_date` | DATE | Policy end date. |
| `annual_premium` | NUMERIC | Total annual premium charged. |
| `coverage_limit` | NUMERIC | Maximum liability limit of the policy. |
| `deductible` | NUMERIC | Deductible amount applicable per claim. |

## 4. fact_claims (Claims)
Transactional table recording all reported claims.
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `claim_id` | VARCHAR(15) | Unique identifier for the claim (PK). |
| `policy_id` | VARCHAR(10) | Foreign key mapping to dim_policy. |
| `location_id` | VARCHAR(10) | Foreign key mapping to dim_location. |
| `date_of_loss` | DATE | Date the incident occurred. |
| `date_reported` | DATE | Date the claim was reported to the insurer. |
| `peril_type` | VARCHAR(50) | Cause of loss (e.g., Earthquake, Hurricane, SRCC, Fire). |
| `claim_status` | VARCHAR(20) | Current status (Open, Closed, Denied). |
| `reserve_amount` | NUMERIC | Current outstanding reserve for the claim. |
| `paid_amount` | NUMERIC | Total amount paid to date. |