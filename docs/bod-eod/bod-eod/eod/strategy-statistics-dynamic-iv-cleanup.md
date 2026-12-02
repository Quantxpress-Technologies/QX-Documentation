# Strategy Statistics and Dynamic IV Cleanup Script

## 1. Purpose

The `rt_ivobj_and_sstat.py` script performs strategy-retention cleanup and Redis-based instrument validation in one execution.

The script performs the following operations:

1. Retains `StrategyStatisticsLogs` and `DynamicIVObjects` data for selected strategy instances.
2. Excludes copy-trade strategy instances marked for deletion in Redis from the retention list.
3. Removes statistics and dynamic IV objects that are not retained, including zero-position legs.
4. Loads the instrument master from Redis and validates instrument references.
5. Removes stale strategy instances or missing instrument pairs.
6. Applies an expiry-date filter to the Redis instrument master only when the script runs at or after 16:00 server-local time.

The script uses:

- MySQL
- Redis
- JSON-formatted `IVObjects` data
- Newline-separated CSV records stored in the Redis `INSTRUMENTS` string

> **Warning:** This script performs destructive database operations. Verify the MySQL database, strategy selection, Redis keys, instrument-master data, and expiry column before running it.

---

## 2. Main Functional Flow

```mermaid
flowchart TD
    A[Start] --> B[Parse command-line arguments]
    B --> C[Initialize logger]
    C --> D[Build MySQL configuration]
    D --> E[Parse strategy selection]
    E --> F[Connect to MySQL]
    F --> G[Find retained StrategyInstanceId values]
    G --> H[Read copy-trade deletion flags from Redis]
    H --> I[Exclude flagged IDs from retention]
    I --> J[Clean StrategyStatisticsLogs]
    J --> K[Clean DynamicIVObjects]
    K --> L[Commit retention cleanup]
    L --> M[Clear processed copy-trade flag keys]
    M --> N{Server time before 16:00?}
    N -- Yes --> O[Load instruments without expiry filtering]
    N -- No --> P[Exclude instruments expiring today or earlier]
    O --> Q[Validate StrategyInstances]
    P --> Q
    Q --> R[Delete stale instances or missing instrument pairs]
    R --> S[Close MySQL connection]
    S --> T[End]
```

---

## 3. Logging

### 3.1 Logger Initialization

The script initializes a logger named:

```text
rt_ivobj_and_sstat
```

The logger can be reinitialized using:

```python
init_logger(log_file)
```

The logger records informational messages, warnings, and errors related to database cleanup, Redis processing, skipped records, and failures.

### 3.2 Log File

The default log file is:

```text
rt_ivobj_and_sstat.log
```

It is created beside the script and opened in append mode. Messages from later executions are added to the existing file.

A custom log file can be supplied using:

```bash
--log-file <path>
```

---

## 4. MySQL Connection

### 4.1 Database Configuration

The script obtains default database configuration values through:

```python
get("db", ...)
```

The configuration includes:

| Parameter | Default source |
|---|---|
| User | Global configuration / `root` |
| Password | Global configuration / `root` |
| Host | Global configuration / `127.0.0.1` |
| Database | Global configuration / `Blitz` |
| Port | Global configuration / `3306` |

Command-line arguments can override these values.

### 4.2 `get_db_connection()`

```python
get_db_connection(config)
```

This function creates a MySQL connection using `mysql.connector` and the configured username, password, host, database, and port.

If the connection succeeds, the connection object is returned. If a MySQL connection error occurs, the error is logged and `None` is returned. The main process stops if it cannot connect to MySQL.

**Security note:** The current script prints the database connection details, including the password, to standard output before connecting. Remove or mask the password in that print statement before using the script in shared logs, terminals, or production environments.

---

## 5. Redis Connection

### 5.1 `get_redis_connection()`

```python
get_redis_connection(args)
```

The Redis client uses the following arguments:

| Parameter | Argument |
|---|---|
| Host | `--redis-host` |
| Port | `--redis-port` |
| Database | `--redis-db` |

The client is created with:

```python
decode_responses=True
```

The script validates the connection by calling:

```python
redis_conn.ping()
```

If Redis connection fails, the error is logged and `None` is returned. The retention phase can still proceed, but Redis-dependent copy-trade flag processing and instrument cleanup will not be available.

---

## 6. Strategy Retention

### 6.1 Strategy Input

Strategy selection is supplied using:

```bash
--strategies
```

The default is:

```text
Copy Trade:Matrix
```

The supported format is:

```text
StrategyName:InstanceName1|InstanceName2,StrategyName2
```

Example:

```bash
python rt_ivobj_and_sstat.py --strategies "ABX1:Instance1|Instance2,XYZ"
```

This selects the named instances `Instance1` and `Instance2` for strategy `ABX1`, and all instances for strategy `XYZ`.

### 6.2 Strategy Parsing

The script splits multiple strategy definitions using a comma:

```text
,
```

If a strategy definition contains a colon, it is split into the strategy name and instance names. Instance names are separated using a pipe:

```text
|
```

For example:

```text
ABX1:Instance1|Instance2,XYZ
```

is parsed as:

```text
ABX1 -> Instance1, Instance2
XYZ  -> all instances
```

### 6.3 Strategy Without Instance Names

A strategy supplied without a colon, such as:

```text
XYZ
```

is accepted when the strategy string is alphanumeric. It is stored as:

```python
{
    "XYZ": ["*"]
}
```

The `*` marker means all instances for that strategy.

### 6.4 Invalid Strategy Input

Invalid strategy definitions are logged and are not added to the strategy dictionary. Examples include malformed colon-separated values or strategy names that do not satisfy the parser's alphanumeric check.

---

## 7. Finding Retained Strategy Instances

The script queries `StrategyStatisticsLogs` to find the `StrategyInstanceId` values that match the selected strategies. These IDs are collected in `instance_ids`.

### 7.1 Retain All Instances

When a strategy is selected with the `*` marker, the script runs:

```sql
SELECT StrategyInstanceId
FROM StrategyStatisticsLogs
WHERE StrategyName = %s
```

All matching IDs are added to the retention list.

### 7.2 Retain Specific Instances

For a selection such as:

```text
ABX1:Instance1|Instance2
```

the script queries by strategy name and the selected instance names:

```sql
SELECT StrategyInstanceId
FROM StrategyStatisticsLogs
WHERE StrategyName = %s
  AND StrategyInstanceName IN (...)
```

Only matching `StrategyInstanceId` values are retained.

---

## 8. Copy-Trade Deletion Flags in Redis

### 8.1 Redis Key Format

Copy-trade instances marked for deletion are represented by Redis keys with this format:

```text
<prefix>:<EntityId>:<StrategyInstanceId>
```

The default prefix is:

```text
COPYTRADEINSTANCEDELETE
```

Example:

```text
COPYTRADEINSTANCEDELETE:<EntityId>:<StrategyInstanceId>
```

The key's value is treated as a marker; the script identifies the flagged instance from the final segment of the key.

### 8.2 `load_copytrade_delete_ids()`

```python
load_copytrade_delete_ids(redis_conn, prefix)
```

This function scans Redis using:

```text
<prefix>:*
```

It extracts the final key segment as the `StrategyInstanceId`, converts it to uppercase, and stores the Redis key under that ID.

The returned structure is a dictionary similar to:

```python
{
    "UPPERCASED_STRATEGY_INSTANCE_ID": [
        "COPYTRADEINSTANCEDELETE:<EntityId>:<StrategyInstanceId>"
    ]
}
```

Malformed keys that do not contain at least three colon-separated segments, or have an empty final segment, are ignored and logged.

If Redis is unavailable or scanning fails, the function returns `None`. In that case, the script does not apply copy-trade deletion flags to the retention list.

### 8.3 Excluding Flagged Instances from Retention

After finding the selected strategy instance IDs, the script checks them against the IDs loaded from the Redis deletion keys.

Matching IDs are removed from `instance_ids`. They are therefore treated as non-retained by the retention cleanup.

The retention phase removes the flagged IDs' rows from:

- `StrategyStatisticsLogs`
- Dynamic rows in `DynamicIVObjects` according to the retention cleanup rules

**Important:** The copy-trade flag handling does not directly delete the corresponding row from `StrategyInstances`. That table is handled separately by the stale-instance cleanup.

### 8.4 `clear_copytrade_delete_keys()`

```python
clear_copytrade_delete_keys(redis_conn, delete_ids)
```

After the retention database operations have completed and been committed, this function deletes the Redis flag keys that were collected.

If deletion of the Redis keys fails, the error is logged. A leftover key can cause the same instance to be excluded from retention again on a later run.

---

## 9. Behavior When No Instances Are Retained

If the final `instance_ids` list is empty, the script deletes all rows from:

```text
StrategyStatisticsLogs
DynamicIVObjects
```

The corresponding operations are:

```sql
DELETE FROM StrategyStatisticsLogs;
```

```sql
DELETE FROM DynamicIVObjects;
```

The changes are committed.

> **Warning:** An empty retention list can result from an incorrect strategy selection, no matching instances, or all selected instances being excluded by copy-trade deletion flags. In this branch, the script deletes all rows from both retention tables. It does not directly delete rows from `StrategyInstances`.

---

## 10. Cleanup for Retained Instances

When retained IDs exist, the script performs the following operations:

1. Capture zero-position statistics for retained instances.
2. Delete statistics for non-retained instances.
3. Delete zero-position statistics from retained instances.
4. Delete dynamic IV objects for non-retained instances.
5. Delete dynamic IV objects corresponding to captured zero-position legs.

The cleanup uses the retained `StrategyInstanceId` list to determine which rows remain.

---

## 11. Capturing Zero-Position Legs

Before deleting zero-position statistics, the script captures:

```text
StrategyInstanceId
IVName
```

for retained instances where:

```text
NetPosition = 0
```

The query is:

```sql
SELECT StrategyInstanceId, IVName
FROM StrategyStatisticsLogs
WHERE StrategyInstanceId IN (...)
  AND NetPosition = 0;
```

The resulting pairs are stored in `zero_position_keys`.

The script uses `(StrategyInstanceId, IVName)` to match the corresponding `(StrategyInstanceId, Name)` values in `DynamicIVObjects`. The script comments state that `StrategyStatisticsLogs.IVName` and `DynamicIVObjects.Name` are expected to match.

---

## 12. Deleting Non-Retained Statistics

All `StrategyStatisticsLogs` rows belonging to IDs outside the retained list are deleted:

```sql
DELETE FROM StrategyStatisticsLogs
WHERE StrategyInstanceId NOT IN (...);
```

This removes statistics for strategy instances that were not selected for retention.

---

## 13. Deleting Zero-Position Statistics

For retained instances, rows with:

```text
NetPosition = 0
```

are deleted:

```sql
DELETE FROM StrategyStatisticsLogs
WHERE StrategyInstanceId IN (...)
  AND NetPosition = 0;
```

The affected row count is added to the statistics deletion count.

---

## 14. Deleting Dynamic IV Objects for Non-Retained Instances

The script deletes dynamic IV objects belonging to non-retained strategy instances:

```sql
DELETE FROM DynamicIVObjects
WHERE IsDynamic = 1
  AND StrategyInstanceId NOT IN (...);
```

Only rows where `IsDynamic = 1` are targeted by this retention cleanup step.

---

## 15. Deleting Dynamic IV Objects for Zero-Position Legs

The previously captured `(StrategyInstanceId, IVName)` pairs are matched against `(StrategyInstanceId, Name)` in `DynamicIVObjects`.

The script deletes matching dynamic rows:

```sql
DELETE FROM DynamicIVObjects
WHERE IsDynamic = 1
  AND (StrategyInstanceId, Name) IN (...);
```

This aligns the dynamic IV cleanup with zero-position entries removed from `StrategyStatisticsLogs`.

---

## 16. Transaction Handling

The retention phase commits its database changes after the cleanup operations:

```python
conn.commit()
```

If a MySQL error occurs during the retention phase, the script rolls back:

```python
conn.rollback()
```

and logs the error.

The script does not use one transaction for the entire program. Retention cleanup and orphan cleanup perform commits as their respective operations complete.

Copy-trade Redis deletion keys are cleared after the retention cleanup has completed and committed. If the retention phase raises a MySQL error, the flag-clearing code is skipped so the keys remain for a later run.

---

## 17. Redis Instrument Master

### 17.1 `INSTRUMENTS` Key

The default Redis key containing the instrument master is:

```text
INSTRUMENTS
```

The key is expected to be a Redis STRING containing newline-separated CSV records, one instrument per line.

Example:

```text
110010002000016,NSE,NIFTY MIDCAP 100,...
110010002000017,NSE,BANKNIFTY,...
```

### 17.2 Instrument ID Field

The script extracts the instrument ID from a configurable CSV field.

The default field index is:

```text
0
```

The index is zero-based. For example, field index `0` extracts the first value in a record.

### 17.3 `load_instrument_ids_from_redis()`

```python
load_instrument_ids_from_redis(
    redis_conn,
    instrument_key,
    field_index,
    expiry_index=None
)
```

The function:

1. Reads the configured Redis key.
2. Splits the string into lines.
3. Splits each line into comma-separated fields.
4. Extracts the configured instrument ID field.
5. Optionally checks the expiry-date field.
6. Adds valid instrument IDs to a set.

The function returns a set of instrument ID strings.

If the Redis key is missing, empty, unreadable, or produces zero valid IDs, the function returns `None`. The caller aborts orphan cleanup rather than treating an unavailable instrument master as an empty set.

**CSV parsing note:** The current script uses `line.split(',')`; it does not use a CSV parser that handles commas inside quoted fields.

---

## 18. Instrument Expiry Filtering

### 18.1 Expiry Column

The expiry-date field index is configurable through:

```bash
--redis-instrument-expiry-index
```

The default index is:

```text
21
```

The index is zero-based. Expiry values are expected in this format:

```text
YYYY-MM-DD
```

### 18.2 Expiry Rules

When expiry filtering is enabled:

- Instruments with expiry date today or earlier are excluded from the Redis instrument ID set.
- Instruments with a blank expiry value are retained.
- Instruments with an unparseable expiry value are retained.
- If a row does not contain the configured expiry field, the script does not apply an expiry check to that row.

The script logs the number of active IDs loaded and the number excluded as expired.

### 18.3 16:00 Server-Local Cutoff

The script defines:

```python
EXPIRY_CUTOFF_HOUR = 16
```

The expiry check uses the server's local time.

| Script start time | Expiry filtering |
|---|---|
| Before 16:00 | Disabled |
| At or after 16:00 | Enabled |

Before 16:00, the script passes `expiry_index=None` to the instrument loader, preserving the previous behavior of loading instrument IDs without filtering expiry dates.

At or after 16:00, the configured expiry field is used and instruments expiring today or earlier are excluded from the valid instrument set.

---

## 19. Redis Instrument Validation

### 19.1 `is_instrument_present()`

```python
is_instrument_present(instrument_ids, instrument_id)
```

This function checks whether an instrument ID exists in the set loaded from Redis.

```text
InstrumentId exists in Redis
        ↓
Present

InstrumentId does not exist
        ↓
Missing
```

If the instrument set is `None`, the function returns `True` as a defensive fallback. In normal cleanup flow, the instrument loader is checked first and orphan cleanup is aborted when the set is unavailable.

---

## 20. Orphaned Strategy Instance Cleanup

### 20.1 `cleanup_stale_strategy_instances()`

```python
cleanup_stale_strategy_instances(
    conn,
    redis_conn,
    redis_instrument_key,
    redis_instrument_field_index,
    redis_expiry_index=None
)
```

This function compares the instrument references stored in MySQL against the Redis instrument master.

It reads:

```sql
SELECT StrategyInstanceId, IVObjects
FROM StrategyInstances;
```

Each row is processed according to its `IVObjects` value.

Before processing strategy instances, the function loads the Redis instrument IDs. If the instrument master cannot be loaded, it logs an error and aborts orphan cleanup.

---

## 21. `IVObjects` JSON Structure

The `IVObjects` column is expected to contain a JSON array. Each item can contain an `InstrumentId` field.

Example:

```json
[
  {
    "InstrumentId": "110010002000016"
  },
  {
    "InstrumentId": "110010002000017"
  }
]
```

The script parses this field using `json.loads()`.

---

## 22. Invalid `IVObjects` Data

If `IVObjects` contains invalid JSON, the script logs an error and skips that `StrategyInstanceId`.

If the JSON parses successfully but the value is not a list, the script also logs an error and skips the strategy instance.

Examples of unsupported data include malformed JSON or a JSON object where an array is expected.

---

## 23. Strategy Instance with Non-Empty `IVObjects`

When `IVObjects` contains one or more objects, the script checks each available `InstrumentId` against the Redis instrument set.

The script stops checking when it finds the first missing instrument ID.

If any referenced instrument is missing, the script deletes **all rows for that `StrategyInstanceId`** from:

- `StrategyStatisticsLogs`
- `DynamicIVObjects`
- `StrategyInstances`

The deletes are performed using the `StrategyInstanceId`, without filtering the dependent-table deletes by instrument ID.

The transaction is committed after the deletes succeed.

> **Important:** The script does not delete only the missing instrument from a non-empty `IVObjects` array. It deletes the complete strategy instance and its associated rows from the three tables.

If all referenced instrument IDs are present, the strategy instance is left unchanged.

---

## 24. Strategy Instance with Empty `IVObjects`

When:

```text
IVObjects = []
```

the script does not delete the `StrategyInstances` row.

Instead, it queries the dynamic IV objects for that instance:

```sql
SELECT InstrumentId
FROM DynamicIVObjects
WHERE StrategyInstanceId = %s;
```

Each returned instrument ID is checked against the Redis instrument set.

---

## 25. Missing Instruments for Empty `IVObjects`

When a `DynamicIVObjects` instrument ID is missing from Redis, the script deletes the matching instrument pair from both:

- `DynamicIVObjects`
- `StrategyStatisticsLogs`

The deletes are filtered by `StrategyInstanceId` and `InstrumentId`.

```sql
DELETE FROM DynamicIVObjects
WHERE StrategyInstanceId = %s
  AND InstrumentId = %s;
```

```sql
DELETE FROM StrategyStatisticsLogs
WHERE StrategyInstanceId = %s
  AND InstrumentId = %s;
```

The changes are committed.

The corresponding `StrategyInstances` row remains unchanged in this branch.

---

## 26. Orphan Cleanup Statistics

The orphan cleanup tracks two counters.

### 26.1 `total_deleted_instances`

Counts `StrategyInstances` rows deleted because an instrument referenced by a non-empty `IVObjects` array was missing from Redis.

### 26.2 `total_deleted_pairs`

Counts instrument pairs cleaned up when `IVObjects` is empty and a missing instrument ID is found in `DynamicIVObjects`.

At completion, the script logs the number of deleted strategy instances and cleaned instrument pairs.

---

## 27. Command-Line Arguments

### 27.1 Database Arguments

| Argument | Default | Description |
|---|---|---|
| `--user` | Global config / `root` | MySQL username |
| `--password` | Global config / `root` | MySQL password |
| `--host` | Global config / `127.0.0.1` | MySQL host |
| `--database` | Global config / `Blitz` | Database name |
| `--port` | Global config / `3306` | MySQL port |

### 27.2 Strategy Argument

| Argument | Default | Description |
|---|---|---|
| `--strategies` | `Copy Trade:Matrix` | Strategy names and optional instance names to retain |

Example:

```bash
--strategies "ABX1:Instance1|Instance2,XYZ"
```

### 27.3 Redis Arguments

| Argument | Default | Description |
|---|---|---|
| `--redis-host` | Global config / `127.0.0.1` | Redis host |
| `--redis-port` | Global config / `6379` | Redis port |
| `--redis-db` | Global config / `0` | Redis database index |
| `--redis-instrument-key` | `INSTRUMENTS` | Redis key containing instrument master data |
| `--redis-instrument-field-index` | `0` | Zero-based CSV field containing `InstrumentId` |
| `--redis-instrument-expiry-index` | `21` | Zero-based CSV field containing expiry date |
| `--redis-copytrade-delete-key` | `COPYTRADEINSTANCEDELETE` | Redis prefix for copy-trade deletion flags |

Copy-trade deletion keys are expected to follow:

```text
<prefix>:<EntityId>:<StrategyInstanceId>
```

### 27.4 Logging Argument

| Argument | Default | Description |
|---|---|---|
| `--log-file` | `rt_ivobj_and_sstat.log` beside the script | Log file path |

The log file is appended to on each run.

---

## 28. Command-Line Examples

### 28.1 Retain Specific Strategy Instances

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1:Instance1|Instance2"
```

This retains matching IDs for strategy `ABX1` and the specified instance names.

### 28.2 Retain All Instances of a Strategy

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1"
```

The strategy is treated as:

```text
ABX1:*
```

All matching instances for `ABX1` are selected.

### 28.3 Multiple Strategies

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1:Instance1|Instance2,XYZ"
```

This selects the two named `ABX1` instances and all instances of `XYZ`.

### 28.4 Custom Redis Instrument Key

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1" \
  --redis-instrument-key INSTRUMENTS
```

### 28.5 Custom Redis Database

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1" \
  --redis-db 1
```

### 28.6 Custom Expiry Field

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1" \
  --redis-instrument-expiry-index 21
```

### 28.7 Custom Copy-Trade Delete Prefix

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1" \
  --redis-copytrade-delete-key COPYTRADEINSTANCEDELETE
```

### 28.8 Custom Log File

```bash
python rt_ivobj_and_sstat.py \
  --strategies "ABX1" \
  --log-file /var/log/rt_ivobj_and_sstat.log
```

---

## 29. Complete Execution Sequence

```text
Start
  ↓
Parse command-line arguments
  ↓
Initialize logger
  ↓
Build MySQL configuration
  ↓
Parse --strategies
  ↓
Connect to MySQL
  ↓
Find retained StrategyInstanceId values
  ↓
Read copy-trade deletion flags from Redis
  ↓
Exclude flagged IDs from retention list
  ↓
Is the retention list empty?
  ├── Yes → Delete all StrategyStatisticsLogs
  │         and DynamicIVObjects rows
  └── No  → Capture zero-position legs
            ↓
            Delete non-retained statistics
            ↓
            Delete zero-position statistics
            ↓
            Delete non-retained dynamic IV objects
            ↓
            Delete dynamic IV objects for zero-position legs
  ↓
Commit retention cleanup
  ↓
Clear processed copy-trade flag keys
  ↓
Check server-local time
  ├── Before 16:00 → Disable expiry filtering
  └── At/after 16:00 → Enable expiry filtering
  ↓
Load Redis INSTRUMENTS
  ↓
Instrument master available?
  ├── No → Abort orphan cleanup
  └── Yes
       ↓
       Read StrategyInstances
       ↓
       Parse IVObjects
       ↓
       Check InstrumentIds
       ↓
       Delete stale instances or missing instrument pairs
       ↓
Close MySQL connection
  ↓
End
```

---

## 30. Retention Phase Summary

The retention phase selects strategy instances using `--strategies`, then removes data that should not be retained.

```text
--strategies
      ↓
Find StrategyInstanceId values
      ↓
Load copy-trade deletion flags
      ↓
Exclude flagged IDs from retention
      ↓
Keep selected instances
      ↓
Remove non-retained statistics
      ↓
Remove zero-position statistics
      ↓
Remove non-retained dynamic IV objects
      ↓
Remove dynamic IV objects for zero-position legs
      ↓
Commit retention changes
      ↓
Clear processed Redis deletion flags
```

---

## 31. Orphan Cleanup Phase Summary

The orphan cleanup compares database instrument references against the Redis instrument master.

```text
Redis INSTRUMENTS
       ↓
Load InstrumentIds
       ↓
Apply expiry filtering when enabled
       ↓
Read StrategyInstances
       ↓
Parse IVObjects
       ↓
Check InstrumentIds
       ↓
Instrument present?
   ┌───────┴───────┐
  Yes             No
   ↓               ↓
Keep instance    Remove stale records
```

For empty `IVObjects`, the script checks `DynamicIVObjects` directly and removes only missing instrument pairs.

---

## 32. Important Operational Behavior

### Missing Redis Instrument Master

If the Redis `INSTRUMENTS` key cannot be loaded or parsed into instrument IDs, orphan cleanup is aborted.

The script does not treat unavailable instrument-master data as an empty set. This prevents the cleanup from incorrectly treating every database instrument as missing.

### Missing Instrument in Non-Empty `IVObjects`

If one instrument ID referenced by a non-empty `IVObjects` array is missing from Redis, the entire `StrategyInstance` and its associated rows are deleted.

### Empty `IVObjects`

If `IVObjects` is empty, the `StrategyInstances` row is retained. Only missing instrument pairs in `DynamicIVObjects` and `StrategyStatisticsLogs` are removed.

### Expiry Filtering

Expiry filtering is disabled before 16:00 server-local time. At or after 16:00, instruments whose expiry date is today or earlier are excluded from the valid Redis instrument set.

### Invalid JSON

If `IVObjects` contains invalid JSON, the strategy instance is skipped and an error is logged.

### Unsupported JSON Structure

If `IVObjects` parses successfully but is not a list, the strategy instance is skipped.

### Copy-Trade Flag Clearing

The Redis copy-trade deletion flags are cleared after retention database changes are committed. If Redis key deletion fails, the leftover keys can be processed again on a later run.

---

## 33. Error Handling

The script handles MySQL errors during:

- Database connection
- Strategy retention queries
- Statistics deletion
- Dynamic IV cleanup
- Strategy instance cleanup

Redis errors are handled during:

- Redis connection
- Copy-trade deletion-key scan
- Instrument-master retrieval
- Redis instrument validation

Errors are written to the configured log file.

Database errors during a cleanup operation trigger:

```python
conn.rollback()
```

The retention phase and orphan cleanup handle their database operations separately.

---

## 34. Database Connection Closing

The MySQL connection is closed after the retention and Redis orphan-cleanup phases complete.

The main function closes the connection using:

```python
conn.close()
```

---

## 35. Function Reference

| Function | Responsibility |
|---|---|
| `init_logger()` | Initializes the application logger with the selected log file |
| `get_db_connection()` | Connects to MySQL using the supplied configuration |
| `get_redis_connection()` | Connects to Redis and validates the connection |
| `load_instrument_ids_from_redis()` | Loads instrument IDs from the Redis instrument master and optionally filters expired instruments |
| `load_copytrade_delete_ids()` | Scans Redis for copy-trade deletion flags and groups them by strategy instance ID |
| `clear_copytrade_delete_keys()` | Removes processed copy-trade deletion flag keys from Redis |
| `is_instrument_present()` | Checks whether an instrument ID exists in the Redis-derived set |
| `cleanup_stale_strategy_instances()` | Removes stale strategy instances or missing instrument pairs |
| `main()` | Controls argument parsing, retention cleanup, Redis flag handling, expiry cutoff, and orphan cleanup |

---

## 36. Data Sources and Tables

### 36.1 MySQL Tables

The script operates on:

```text
StrategyStatisticsLogs
DynamicIVObjects
StrategyInstances
```

#### `StrategyStatisticsLogs`

Used to:

- Find retained `StrategyInstanceId` values.
- Remove non-retained strategy statistics.
- Remove zero-position statistics.
- Remove statistics associated with missing instruments.

#### `DynamicIVObjects`

Used to:

- Remove dynamic objects for non-retained instances.
- Remove objects associated with zero-position legs.
- Remove missing instrument pairs during orphan cleanup.

#### `StrategyInstances`

Used during orphan cleanup to:

- Read `StrategyInstanceId`.
- Read `IVObjects`.
- Validate referenced instrument IDs.
- Remove stale strategy instances when a non-empty `IVObjects` array references a missing instrument.

### 36.2 Redis Keys

| Redis key | Purpose |
|---|---|
| `INSTRUMENTS` | Contains the instrument master as newline-separated CSV records |
| `COPYTRADEINSTANCEDELETE:<EntityId>:<StrategyInstanceId>` | Marks a copy-trade strategy instance for exclusion from retention |

The copy-trade deletion prefix can be changed using `--redis-copytrade-delete-key`.

---

## 37. Pre-Execution Safety Checklist

Before running the script:

- [ ] Confirm the MySQL host, port, and database.
- [ ] Confirm the selected strategy and instance names.
- [ ] Check whether the retention list could become empty.
- [ ] Confirm the Redis database and key names.
- [ ] Verify the `INSTRUMENTS` record format.
- [ ] Verify the instrument ID field index.
- [ ] Verify the expiry field index and date format.
- [ ] Confirm the server-local time relative to the 16:00 expiry cutoff.
- [ ] Review copy-trade deletion flag keys.
- [ ] Take a database backup or ensure a tested recovery procedure is available.
- [ ] Ensure database credentials are not printed or exposed in logs.

---

## 38. Final Summary

`rt_ivobj_and_sstat.py` performs two cleanup phases in one run.

The retention phase keeps selected strategy instances, excludes instances flagged for copy-trade deletion, and removes non-retained or zero-position statistics and dynamic IV objects.

The orphan cleanup phase validates instrument references against Redis. It applies expiry filtering at or after 16:00 server-local time, removes complete strategy instances when a missing instrument is found in a non-empty `IVObjects` array, and removes only missing instrument pairs when `IVObjects` is empty.

The script relies on accurate MySQL configuration, strategy selection, Redis data, and instrument-master field indexes. Because it deletes database records, these inputs should be verified before every execution.
