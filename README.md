## Implementation and Validation

### 1. Incremental ETL
- Implemented the `choose_action` decision policy with LOAD, SKIP, and REPLACE actions.
- Implemented atomic monthly replacement with row-count validation and load-ledger updates.
- Implemented bounded month-range processing.
- Verified idempotency by rerunning unchanged monthly loads.
- Tested transaction rollback using the simulated failure after DELETE.
- Successfully retried the corrected January load.

### 2. Final ETL Results

| Month | Trips | Total Fare |
|---|---:|---:|
| January 2024 | 2 | 33.00 |
| February 2024 | 2 | 40.00 |
| March 2024 | 2 | 30.00 |
| **Total** | **6** | **103.00** |

### 3. dbt Validation
- Verified the database connection using `dbt debug`.
- Successfully executed `dbt build`.
- Result: 17 tests and model operations passed, with 0 warnings, errors, or skipped operations.

### 4. Change Data Capture (CDC)
- Implemented CDC change application with an atomic checkpoint.
- Tested initial inserts, an update, a delete, and a new insert.
- Verified rollback and successful retry.
- Replayed the CDC script to verify that previously processed events were not applied again.
- Verified source-to-target reconciliation using two EXCEPT queries; both returned zero rows.

### 5. Final Test Results
- ETL unit tests: 9 passed, 0 failed.
- Final ETL totals: 6 trips and 103.00 in fares.
- CDC target successfully reconciled with the source.

All work was completed using the dedicated `nyc_taxi_lab03` database and bundled synthetic sample data.