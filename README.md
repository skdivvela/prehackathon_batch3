# prehackathon_batch3

Goal of the hackathon is
1. Create datawarehouse data model (Facts and Dimensions) from OLTP database
2. Use Python and Pandas to transfer data from OLTP to datawarehouse tables
3. Generate insights

Students can upload in the drive - https://drive.google.com/drive/folders/1SiRzG9m1fpHzak8hRyquK4Wjk8ki9AFI
Kindly ensure that the file is named in the format: Name_RollNumber_datamodel,Name_RollNumber_Code, Name_RollNumber_insights  before submission.



OLTP Data Model (Normalized)

## 2.1 Customers Table

| Column | Type | Description |
|---|---|---|
| customer_id | INT (PK) | Unique customer ID |
| first_name | VARCHAR(50) | First name |
| last_name | VARCHAR(50) | Last name |
| dob | DATE | Date of birth |
| gender | CHAR(1) | M/F |
| email | VARCHAR(100) | Email |
| phone | VARCHAR(15) | Phone |
| city | VARCHAR(50) | City |
| state | VARCHAR(50) | State |
| created_at | DATETIME | Onboarding date |

## 2.2 Accounts Table

| Column | Type | Description |
|---|---|---|
| account_id | INT (PK) | Account ID |
| customer_id | INT (FK) | Linked customer |
| account_type | VARCHAR(20) | Savings / Current |
| balance | DECIMAL(12,2) | Current balance |
| branch_id | INT | Branch |
| created_at | DATETIME | Account opening |

## 2.3 Transactions Table

| Column | Type | Description |
|---|---|---|
| txn_id | INT (PK) | Transaction ID |
| account_id | INT | Account |
| txn_type | VARCHAR(20) | Debit/Credit |
| amount | DECIMAL(10,2) | Amount |
| txn_mode | VARCHAR(20) | UPI, ATM, NEFT |
| txn_timestamp | DATETIME | Timestamp |
| merchant | VARCHAR(100) | Merchant name |
| status | VARCHAR(20) | Success/Failed |

## 2.4 Branches Table

| Column | Type |
|---|---|
| branch_id | INT (PK) |
| branch_name | VARCHAR(100) |
| city | VARCHAR(50) |
| state | VARCHAR(50) |

## 2.5 Employees Table

| Column | Type |
|---|---|
| employee_id | INT (PK) |
| branch_id | INT |
| name | VARCHAR(100) |
| role | VARCHAR(50) |
| joining_date | DATE |

## 2.6 Loans Table

| Column | Type |
|---|---|
| loan_id | INT (PK) |
| customer_id | INT |
| loan_type | VARCHAR(50) |
| loan_amount | DECIMAL(12,2) |
| interest_rate | DECIMAL(5,2) |
| start_date | DATE |

## 2.7 Cards Table

| Column | Type |
|---|---|
| card_id | INT (PK) |
| customer_id | INT |
| card_type | VARCHAR(20) |
| limit_amount | DECIMAL(10,2) |
| issue_date | DATE |


Python sample codes

### 1. Pandas database connectivity for MySQL database

```python
import pandas as pd
import sqlalchemy

# MySQL connection string
user = "your_user"
password = "your_password"
host = "your_host"
port = 3306
database = "your_database"

connection_string = (
    f"mysql+pymysql://{user}:{password}@{host}:{port}/{database}"
)
engine = sqlalchemy.create_engine(connection_string)
```

### 2. Pandas code to fire SQL queries and write to DataFrame

```python
query = "SELECT * FROM customers LIMIT 100"
customers_df = pd.read_sql(query, engine)

query = "SELECT * FROM accounts WHERE balance > 1000"
accounts_df = pd.read_sql(query, engine)
```

### 3. Pandas code to do data transformations / cleaning

```python
# Example: clean customer data
customers_df["email"] = customers_df["email"].str.lower().str.strip()
customers_df["full_name"] = (
    customers_df["first_name"].fillna("") + " " + customers_df["last_name"].fillna("")
).str.strip()

# Convert date columns
customers_df["dob"] = pd.to_datetime(customers_df["dob"], errors="coerce")
customers_df["created_at"] = pd.to_datetime(customers_df["created_at"], errors="coerce")

# Filter invalid rows and fill missing values
customers_df = customers_df[customers_df["customer_id"].notna()]
customers_df["state"] = customers_df["state"].fillna("Unknown")

# Example: add derived columns
accounts_df["is_high_balance"] = accounts_df["balance"] > 100000
transactions_df["txn_timestamp"] = pd.to_datetime(transactions_df["txn_timestamp"], errors="coerce")
```

### 4. Pandas code to write to fact / dimension tables

```python
# Write cleaned DataFrames to the data warehouse schema
customers_df.to_sql(
    name="dim_customers",
    con=engine,
    if_exists="replace",
    index=False,
)

accounts_df.to_sql(
    name="dim_accounts",
    con=engine,
    if_exists="replace",
    index=False,
)

transactions_df.to_sql(
    name="fact_transactions",
    con=engine,
    if_exists="replace",
    index=False,
)
```

Business Scenario :

Use Case 1: Customer Segmentation
    Identify high-value customers
    Based on:
    total balance
    transaction volume

Use Case 2: Fraud Detection
    Multiple high-value debits in short time
    Transactions in different cities

Use Case 3: Revenue Analysis
    Fees from ATM / NEFT
    Loan interest income

Use Case 4: Product Performance
    Savings vs current accounts growth
    Card usage patterns
