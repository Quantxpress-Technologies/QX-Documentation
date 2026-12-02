# Tick Data Retention Cleanup Script

## 1. Purpose

The `prune_tickdata.py` script removes older market-data records from MySQL tables while retaining the most recent distinct calendar dates.

The script performs three cleanup operations:

1. Prunes all discovered or user-selected `tbl_*_tickdata` tables, retaining the latest number of distinct dates configured by `--keep-days`.
2. Prunes `tbl_straddle_intradayhistdata`, retaining the latest distinct dates configured by `--straddle-keep-days`.
3. Prunes synthetic STRADDLE/VWAP instruments in `tbl_nsecm_intradayhistdata`, retaining the latest distinct dates configured by `--synthetic-keep-days`.

Regular NSECM instruments that do not match the configured synthetic keywords are not modified by the synthetic-instrument cleanup.

The script supports a **dry-run mode** using `--execute false`. In dry-run mode, it reports which rows would be deleted but does not execute the deletion statements.

> **Warning:** This script can permanently delete historical market data when run with `--execute true` (the default). Verify the database, target tables, retention values, and execution mode before running it.

---

## 2. Main Functional Flow

```mermaid
flowchart TD
    A[Start] --> B[Parse CLI arguments]
    B --> C[Connect to MySQL]
    C --> D[Discover tick tables or use --tables]
    D --> E[Prune each tick table]
    E --> F[Check straddle history table]
    F --> G[Prune straddle history]
    G --> H[Check NSECM intraday table]
    H --> I[Find STRADDLE/VWAP instruments]
    I --> J[Prune matching synthetic history]
    J --> K{--execute true?}
    K -- Yes --> L[Commit changes]
    K -- No --> M[Rollback dry-run transaction]
    L --> N[Close DB connection]
    M --> N
    N --> O[Exit]
```

---

## 3. Database Configuration

### 3.1 Configuration Source

Database settings are read from:

```text
Processes.json
  └── global_config
       └── market_data_db
```

The script accesses the configuration through:

```python
from lib.global_config import get
```

The `get()` function supplies default values when a configuration value is not present.

### 3.2 Database Parameters

| Parameter | Default |
|---|---|
| Username | `root` |
| Password | `root` |
| Host | `localhost` |
| Database | `qx_market_histdb` |
| Port | `3306` |

These values can be overridden through command-line arguments.

### 3.3 `connect(args)`

```python
connect(args)
```

This function imports `pymysql` and creates a MySQL connection using the selected host, port, username, password, and database.

The connection is configured with:

```python
autocommit=False
```

This means database changes are not committed automatically. The script commits at the end of a successful execution when deletion mode is enabled.

---

## 4. Command-Line Argument Parsing

### 4.1 `parse_args()`

The `parse_args()` function defines the script's command-line options using Python's `argparse` module.

It configures database connection values, retention periods, table selection, synthetic instrument keywords, and execution mode.

### 4.2 Database Arguments

| Argument | Default source/value | Description |
|---|---|---|
| `--user` | `market_data_db.user`, fallback `root` | MySQL username |
| `--password` | `market_data_db.password`, fallback `root` | MySQL password |
| `--host` | `market_data_db.host`, fallback `localhost` | MySQL host |
| `--database` | `market_data_db.database`, fallback `qx_market_histdb` | Database name |
| `--port` | `market_data_db.port`, fallback `3306` | MySQL port |

### 4.3 Retention Arguments

| Argument | Default | Description |
|---|---:|---|
| `--keep-days` | `2` | Number of most recent distinct dates to retain in tick-data tables |
| `--straddle-keep-days` | `1` | Number of most recent distinct dates to retain in the straddle history table |
| `--synthetic-keep-days` | `1` | Number of most recent distinct dates to retain for matching synthetic instruments |

Despite the option name `keep-days`, the script counts **distinct dates present in the table**, not a rolling period of the last N calendar days. If data is missing for a date, that missing date does not count toward the retention count.

### 4.4 Table Selection Argument

```bash
--tables
```

This argument accepts zero or more table names.

- If `--tables` is not supplied, the script discovers tick-data tables automatically.
- If `--tables` is supplied, the listed tables are used instead of automatic discovery.

Example:

```bash
python prune_tickdata.py --tables tbl_nsecm_tickdata tbl_nsefo_tickdata
```

### 4.5 Synthetic Keyword Argument

```bash
--synthetic-keywords
```

This argument accepts zero or more keywords used to identify synthetic instruments in `tbl_nsecm_intradayhistdata`.

Default keywords:

```text
STRADDLE VWAP
```

An instrument is selected when its `InstrumentName` matches any configured keyword using SQL `LIKE`.

### 4.6 Execution Argument

```bash
--execute
```

| Value | Behavior |
|---|---|
| `true` (default) | Execute deletion statements and commit changes |
| `false` | Dry run; print deletion estimates but do not delete |

The script accepts common true/false values through `str2bool()`.

---

## 5. Boolean Argument Conversion

### 5.1 `str2bool(value)`

```python
str2bool(value)
```

This function converts string values into Boolean values for the `--execute` argument.

Accepted true values:

```text
true, t, yes, y, 1
```

Accepted false values:

```text
false, f, no, n, 0
```

The function is case-insensitive because it converts the input to lowercase before checking it.

If the value is not recognized, it raises:

```python
argparse.ArgumentTypeError
```

with an explanation of the expected true/false value.

---

## 6. Tick-Data Table Discovery

### 6.1 `discover_tick_tables(cursor)`

```python
discover_tick_tables(cursor)
```

When `--tables` is not supplied, this function executes:

```sql
SHOW TABLES LIKE 'tbl_%_tickdata';
```

It returns the table names from the query result.

The discovered tables are then processed one by one using the general date-retention logic.

> The automatic discovery pattern is a MySQL `LIKE` pattern. The underscore character in a `LIKE` pattern is a wildcard unless escaped.

### 6.2 Explicit Table List

If the user supplies `--tables`, the script skips automatic discovery and uses the provided list.

The script does not separately validate each explicitly supplied table name before calling the pruning function. Table names should therefore be checked carefully before using this argument.

---

## 7. Finding Dates in a Table

### 7.1 `get_distinct_dates(cursor, table)`

```python
get_distinct_dates(cursor, table)
```

This function groups records by the date portion of `TimeStamp` and counts rows for each date.

SQL:

```sql
SELECT DATE(TimeStamp) AS d, COUNT(*) AS cnt
FROM <table>
GROUP BY DATE(TimeStamp)
ORDER BY d DESC;
```

The result contains tuples of:

```text
(date, row_count)
```

Dates are ordered from newest to oldest.

The function is used by the standard tick-data pruning and the straddle history pruning.

---

## 8. Standard Tick-Data Pruning

### 8.1 `prune_table(cursor, table, keep_days, execute)`

```python
prune_table(cursor, table, keep_days, execute)
```

This function prunes historical data from a specified table.

### 8.2 Processing Steps

The function:

1. Loads the distinct dates and row counts from the table.
2. Skips the table if it contains no data.
3. Selects the newest `keep_days` dates.
4. Identifies all remaining older dates.
5. Calculates the number of rows that would be deleted.
6. Determines the cutoff date.
7. Executes the deletion only when `execute=True`.

### 8.3 Retained Dates and Cutoff

The retained dates are selected from the beginning of the date list:

```python
keep_dates = [r[0] for r in date_rows[:keep_days]]
```

Older dates are:

```python
drop_dates = date_rows[keep_days:]
```

The cutoff is the oldest date among the retained dates:

```python
cutoff = min(keep_dates)
```

The delete statement is:

```sql
DELETE FROM <table>
WHERE TimeStamp < %s;
```

The cutoff date is passed as a parameter.

Because the condition is strictly less than the cutoff, rows on the cutoff date are retained. The script keeps all records belonging to the selected distinct dates, not only a specific number of hours or rows.

### 8.4 No Data or Nothing to Delete

If the table has no records, the function prints a message and skips it.

If the number of distinct dates is less than or equal to `keep_days`, the function reports that there is nothing to delete.

---

## 9. Straddle Intraday History Cleanup

### 9.1 Target Table

```text
tbl_straddle_intradayhistdata
```

### 9.2 `table_exists(cursor, table)`

```python
table_exists(cursor, table)
```

This function checks whether a table exists using:

```sql
SHOW TABLES LIKE %s;
```

It returns `True` when the table is found and `False` otherwise.

### 9.3 `prune_straddle_table(cursor, keep_days, execute)`

```python
prune_straddle_table(cursor, keep_days, execute)
```

This function:

1. Checks whether `tbl_straddle_intradayhistdata` exists.
2. Skips the cleanup if the table is absent.
3. Calls `prune_table()` to retain the most recent `keep_days` distinct dates.

The default retention value is:

```text
--straddle-keep-days 1
```

The straddle table uses the same date-discovery and cutoff behavior as the standard tick-data tables.

---

## 10. Synthetic STRADDLE/VWAP Instrument Cleanup

### 10.1 Target Table

```text
tbl_nsecm_intradayhistdata
```

This table may contain regular NSECM instrument history as well as synthetic instrument history.

The script only prunes rows whose `InstrumentName` matches one or more configured synthetic keywords.

Default keywords:

```text
STRADDLE
VWAP
```

Examples of instrument names that may match:

```text
NIFTY 50 STRADDLE VWAP
NIFTY BANK STRADDLE
```

### 10.2 `prune_synthetic_instruments(cursor, keywords, keep_days, execute)`

```python
prune_synthetic_instruments(cursor, keywords, keep_days, execute)
```

This function performs the synthetic instrument cleanup.

### 10.3 Table and Keyword Checks

The function skips processing when:

- No keywords are supplied.
- `tbl_nsecm_intradayhistdata` does not exist.
- No instruments match the configured keywords.

### 10.4 Instrument Matching

The script builds a condition using `InstrumentName LIKE %s` for each keyword, joined by `OR`.

Conceptually, with the default keywords, the condition is:

```sql
InstrumentName LIKE '%STRADDLE%'
OR InstrumentName LIKE '%VWAP%'
```

The keyword values are passed as SQL parameters.

The function first retrieves the matching instrument names and row counts, then prints the matching instruments.

### 10.5 Date Discovery for Synthetic Instruments

The function retrieves distinct dates only from rows that match the synthetic keyword condition.

The date query groups matching rows by:

```sql
DATE(TimeStamp)
```

and orders the dates from newest to oldest.

**Important:** The script calculates the most recent dates across all matching synthetic instruments together. It does not independently calculate a separate retention cutoff for each `InstrumentName`.

### 10.6 Deletion

The function selects the newest `keep_days` matching dates and determines the cutoff date.

When execution is enabled, it deletes only matching synthetic rows older than the cutoff:

```sql
DELETE FROM tbl_nsecm_intradayhistdata
WHERE <synthetic keyword condition>
  AND TimeStamp < %s;
```

Regular NSECM rows whose names do not match the configured keywords are not affected by this deletion.

The default retention is:

```text
--synthetic-keep-days 1
```

---

## 11. Dry-Run Mode

Dry-run mode is enabled with:

```bash
--execute false
```

In this mode, the script still:

- Connects to MySQL.
- Discovers or uses the selected tables.
- Queries date counts.
- Identifies records that fall outside the retention window.
- Prints the dates and estimated deletion counts.

It does not execute the `DELETE` statements.

At the end of the run, the connection transaction is rolled back.

Example:

```bash
python prune_tickdata.py --execute false
```

Dry run is the recommended first step before a deletion run.

---

## 12. Transaction and Error Handling

### 12.1 Commit

When `args.execute` is `True`, the script commits after all cleanup functions complete:

```python
conn.commit()
```

It then prints:

```text
Committed.
```

### 12.2 Rollback

When `args.execute` is `False`, the script calls:

```python
conn.rollback()
```

If an exception occurs during execution, the script also rolls back and re-raises the exception.

### 12.3 Connection Closing

The database connection is closed in the `finally` block:

```python
conn.close()
```

This ensures the connection is closed whether the run succeeds or raises an error.

### 12.4 Exit Codes

| Exit code | Meaning |
|---:|---|
| `0` | Successful run, including a clean dry run |
| `1` | An error occurred |

The `main()` function prints errors to standard error and returns exit code `1`.

---

## 13. Validation of Retention Values

Before connecting to the database, `main()` checks that the following values are at least `1`:

- `--keep-days`
- `--straddle-keep-days`
- `--synthetic-keep-days`

If any value is less than `1`, the script prints an error and exits with code `1`.

This prevents a zero or negative retention count from being used in the pruning logic.

---

## 14. Complete Execution Sequence

```text
Start
  ↓
Parse command-line arguments
  ↓
Validate retention values
  ↓
Connect to MySQL
  ↓
Use --tables or discover tbl_*_tickdata tables
  ↓
For each tick-data table:
    Find distinct dates and row counts
    Keep newest --keep-days dates
    Identify older dates
    Report deletion count
    Delete rows if --execute true
  ↓
Check tbl_straddle_intradayhistdata
  ↓
If table exists:
    Keep newest --straddle-keep-days dates
  ↓
Check tbl_nsecm_intradayhistdata
  ↓
Find instruments matching synthetic keywords
  ↓
Find distinct dates across matching rows
  ↓
Keep newest --synthetic-keep-days dates
  ↓
Delete older matching synthetic rows if --execute true
  ↓
--execute true?
  ├── Yes → Commit
  └── No  → Rollback
  ↓
Close MySQL connection
  ↓
Return exit code
```

---

## 15. Command-Line Examples

### 15.1 Default Cleanup

```bash
python prune_tickdata.py
```

Uses the configured database settings and default retention values:

- Tick-data tables: 2 distinct dates
- Straddle intraday history: 1 distinct date
- Synthetic STRADDLE/VWAP history: 1 distinct date

The default execution mode deletes and commits data.

### 15.2 Dry Run

```bash
python prune_tickdata.py --execute false
```

Reports the cleanup plan without deleting data.

### 15.3 Keep Three Dates in Tick Tables

```bash
python prune_tickdata.py --keep-days 3
```

Retains the latest three distinct dates in the selected tick-data tables.

### 15.4 Specify Tables

```bash
python prune_tickdata.py --tables tbl_nsecm_tickdata tbl_nsefo_tickdata
```

Prunes only the specified tick-data tables in the standard tick-data phase.

The straddle and synthetic cleanup phases still run separately if their target tables exist.

### 15.5 Override Database Connection

```bash
python prune_tickdata.py \
  --host 10.0.0.5 \
  --database Blitz
```

Overrides the host and database name.

### 15.6 Keep More Straddle History

```bash
python prune_tickdata.py --straddle-keep-days 3
```

Retains the latest three distinct dates in `tbl_straddle_intradayhistdata`.

### 15.7 Keep More Synthetic History

```bash
python prune_tickdata.py --synthetic-keep-days 2
```

Retains the latest two distinct dates across rows matching the synthetic keywords.

### 15.8 Change Synthetic Keywords

```bash
python prune_tickdata.py \
  --synthetic-keywords STRADDLE VWAP
```

Uses the supplied keywords to identify synthetic instruments.

### 15.9 Custom Retention for a Dry Run

```bash
python prune_tickdata.py \
  --keep-days 3 \
  --straddle-keep-days 2 \
  --synthetic-keep-days 2 \
  --execute false
```

Reports the cleanup plan with the specified retention values without committing deletions.

---

## 16. Function Reference

| Function | Responsibility |
|---|---|
| `str2bool()` | Converts accepted string values to Boolean values for `--execute` |
| `parse_args()` | Defines and parses command-line arguments |
| `connect()` | Creates the MySQL connection with autocommit disabled |
| `discover_tick_tables()` | Finds tables matching the tick-data table pattern |
| `get_distinct_dates()` | Retrieves distinct `TimeStamp` dates and row counts in descending date order |
| `prune_table()` | Retains the newest distinct dates in a selected table and deletes older rows when enabled |
| `table_exists()` | Checks whether a MySQL table exists |
| `prune_straddle_table()` | Checks and prunes the straddle intraday history table |
| `prune_synthetic_instruments()` | Prunes matching synthetic STRADDLE/VWAP rows in the NSECM intraday table |
| `run()` | Connects to the database and executes all cleanup phases |
| `main()` | Validates arguments, runs the process, and returns the exit code |

---

## 17. Tables and Data Fields

### 17.1 Tick-Data Tables

Automatically discovered using:

```sql
SHOW TABLES LIKE 'tbl_%_tickdata';
```

The standard pruning logic uses:

```text
TimeStamp
```

to determine the date of each row.

### 17.2 Straddle History Table

```text
tbl_straddle_intradayhistdata
```

Uses `TimeStamp` for date-based retention.

### 17.3 NSECM Intraday History Table

```text
tbl_nsecm_intradayhistdata
```

The synthetic cleanup uses:

| Field | Purpose |
|---|---|
| `InstrumentName` | Matches configured keywords such as `STRADDLE` and `VWAP` |
| `TimeStamp` | Determines the dates to retain and the deletion cutoff |

---

## 18. Operational Notes and Safety Checklist

Before running the script in delete mode:

- [ ] Confirm the configured MySQL host, port, and database.
- [ ] Run a dry run first using `--execute false`.
- [ ] Review the discovered or explicitly selected table names.
- [ ] Confirm the retention values are correct.
- [ ] Check the dates and row counts printed for each table.
- [ ] Confirm the synthetic keyword list matches only the intended instruments.
- [ ] Verify that regular NSECM instruments are not included in the synthetic keyword match.
- [ ] Take a backup or confirm that a recovery procedure is available.
- [ ] Use `--tables` carefully; confirm each table name before executing.
- [ ] Run with `--execute true` only after reviewing the dry-run output.

---

## 19. Final Summary

`prune_tickdata.py` manages historical market-data retention in MySQL.

It retains the latest configured number of distinct dates in tick-data tables, the straddle intraday history table, and synthetic STRADDLE/VWAP records in the NSECM intraday table.

The script supports configurable database settings, table selection, retention counts, synthetic keywords, and a dry-run mode.

Use `--execute false` to review the proposed cleanup before running the script with deletion enabled.
