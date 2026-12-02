# NSE and BSE Bhavcopy Downloader and Processor

## 1. Purpose

The `download_and_process_bhavcopy.py` script downloads daily NSE and BSE Bhavcopy files, normalizes the market-data records, generates standardized instrument names, and inserts or updates the processed records in MySQL.

The active workflow handles four exchange/segment combinations:

- NSE Futures and Options (FO)
- NSE Capital Market (CM)
- BSE Futures and Options (FO)
- BSE Capital Market (CM)

The script supports a configurable trade date through `--date`. If the date is not supplied, it uses the current system date in `YYYYMMDD` format.

The script also contains a Yahoo Finance historical-index workflow, but that code is commented out and is not executed by the active `main()` function.

> **Important:** The script creates database tables and inserts or updates market data. Verify the selected database and trade date before running it.

---

## 2. Main Execution Flow

```mermaid
flowchart TD
    A[Start] --> B[Parse command-line arguments]
    B --> C[Build database URLs]
    C --> D[Create database if required]
    D --> E[Create NSE and BSE daily tables]
    E --> F[Create SQLAlchemy engine]
    F --> G{Date argument supplied?}
    G -- Yes --> H[Use supplied YYYYMMDD date]
    G -- No --> I[Use current system date]
    H --> J[Build four Bhavcopy URLs]
    I --> J
    J --> K[Process NSE FO]
    K --> L[Process NSE CM]
    L --> M[Process BSE FO]
    M --> N[Process BSE CM]
    N --> O[Download file]
    O --> P{File available?}
    P -- No --> Q[Keep exchange segment pending]
    P -- Yes --> R[Read and normalize file]
    R --> S[Route by FinInstrmTp]
    S --> T[Insert or update rows]
    T --> U{Rows inserted/updated?}
    U -- Yes --> V[Mark exchange segment done]
    U -- No --> Q
    V --> W[Check pending segments]
    Q --> W
    W --> X{Any pending?}
    X -- Yes --> Y[Return failure]
    X -- No --> Z[Return success]
```

The script processes each exchange/segment inside its own exception-handling block. A failure in one segment is printed and does not immediately stop the remaining segments.

---

## 3. Project Path and Download Directory

### 3.1 `PROCESS_PATH`

The script calculates the project path relative to the location of the Python file:

```python
PROCESS_PATH = os.path.abspath(
    os.path.join(os.path.dirname(__file__), '..')
)
```

This points to the parent directory of the script's directory.

### 3.2 Default Download Directory

The default download directory is:

```text
<PROCESS_PATH>/downloads
```

It is configured using:

```python
DOWNLOAD_FOLDER = os.path.join(PROCESS_PATH, "downloads")
```

The directory is created automatically when a file is downloaded.

### 3.3 `--download_dir`

The download location can be overridden:

```bash
--download_dir <directory>
```

The supplied directory is assigned to `DOWNLOAD_FOLDER` after command-line parsing.

---

## 4. Command-Line Arguments

The script defines its command-line options through `parse_args()` using Python's `argparse` module.

| Argument | Default | Description |
|---|---|---|
| `--download_dir` | Project `downloads` directory | Directory for downloaded and extracted files |
| `--host` | `market_data_db.host`, fallback `127.0.0.1` | MySQL host |
| `--port` | `market_data_db.port`, fallback `3306` | MySQL port |
| `--user` | `market_data_db.user`, fallback `root` | MySQL username |
| `--password` | `market_data_db.password`, fallback `root` | MySQL password |
| `--database` | `market_data_db.database`, fallback `qx_market_histdb` | Database name |
| `--date` | Current system date | Bhavcopy trade date in `YYYYMMDD` format |

### 4.1 Date Argument

Example:

```bash
python download_and_process_bhavcopy.py --date 20261126
```

The date is used to construct the NSE FO and CM archive URLs and the BSE FO and CM URLs.

If `--date` is omitted, the script uses:

```python
datetime.datetime.today().strftime("%Y%m%d")
```

The script does not independently validate the date string's format before building the URLs.

---

## 5. Database Configuration

### 5.1 Configuration Source

The script imports the global configuration helper:

```python
from lib.global_config import get
```

It reads the `market_data_db` configuration section:

```python
get("market_data_db", "host", "127.0.0.1")
get("market_data_db", "port", 3306)
get("market_data_db", "user", "root")
get("market_data_db", "password", "root")
get("market_data_db", "database", "qx_market_histdb")
```

Configured values are used when available. The values shown above are fallback defaults.

### 5.2 Database URL

The script builds a base connection URL:

```text
mysql+pymysql://<user>:<password>@<host>:<port>
```

It then appends the database name to create the full URL:

```text
mysql+pymysql://<user>:<password>@<host>:<port>/<database>
```

The variables are:

- `DATABASE_URL` — connection URL without the database name
- `FULL_DB_URL` — connection URL including the database name

These URLs are created from the parsed command-line arguments.

> **Security note:** The database password is included in the SQLAlchemy URL. Avoid printing the URL or exposing it in logs.

---

## 6. Database Creation

### 6.1 `create_database()`

```python
create_database()
```

This function connects using `DATABASE_URL`, which does not specify a database, and executes:

```sql
CREATE DATABASE IF NOT EXISTS <database>;
```

The database is created only if it does not already exist.

After the operation, the script prints a message indicating that the configured database is ready.

---

## 7. Daily Market-Data Tables

### 7.1 `create_tables()`

```python
create_tables()
```

The function creates the following six tables using `CREATE TABLE IF NOT EXISTS`:

| Exchange | Instrument type | Table |
|---|---|---|
| NSE | Futures | `tbl_nsecm_futures_daily` |
| NSE | Options | `tbl_nsecm_options_daily` |
| NSE | Equity | `tbl_nsecm_equity_daily` |
| BSE | Futures | `tbl_bsecm_futures_daily` |
| BSE | Options | `tbl_bsecm_options_daily` |
| BSE | Equity | `tbl_bsecm_equity_daily` |

The NSE and BSE tables use the same base schema.

### 7.2 Table Schema

| Column | MySQL type | Description |
|---|---|---|
| `InstrumentName` | `VARCHAR(100)` | Standardized instrument name |
| `Timestamp` | `DATETIME` | Market-data date/time |
| `Open` | `FLOAT` | Opening price |
| `High` | `FLOAT` | Highest price |
| `Low` | `FLOAT` | Lowest price |
| `Close` | `FLOAT` | Closing price |
| `LTP` | `FLOAT` | Last traded price |
| `Volume` | `BIGINT` | Trading volume |
| `OpenInterest` | `BIGINT` | Open interest |
| `PrevSettle` | `FLOAT` | Previous settlement price |
| `FinalSettle` | `FLOAT` | Final settlement price |
| `ContractsTraded` | `BIGINT` | Number of contracts traded |
| `TradeValue` | `FLOAT` | Total trade value |

The primary key is:

```text
InstrumentName + Timestamp
```

This key identifies a market-data record by its standardized instrument name and timestamp.

The normalized source DataFrame may contain additional fields such as `Symbol`, `FinInstrmTp`, `ExpiryDate`, `StrikePrice`, and `OptionType`. During insertion, only columns present in the destination table are written.

---

## 8. Exchange Referer Configuration

The script defines a referer for each exchange:

```python
REFERERS = {
    "nse": "https://www.nseindia.com/",
    "bse": "https://www.bseindia.com/",
}
```

The appropriate referer is passed to the download function for each exchange.

This allows the same download helper to be used for both NSE and BSE files.

---

## 9. Bhavcopy Download Function

### 9.1 `download_bhavcopy_file()`

```python
download_bhavcopy_file(
    url,
    destination_folder=".",
    date_str=None,
    unzip_if_zip=True,
    referer="https://www.nseindia.com/"
)
```

This function downloads a Bhavcopy file from the supplied URL.

It performs the following operations:

1. Creates the destination folder if it does not exist.
2. Extracts the filename from the URL.
3. Builds the local file path.
4. Prints the file name and URL being downloaded.
5. Creates the request headers.
6. Sends a GET request using a `requests.Session`.
7. Checks the HTTP response status.
8. Validates that the response appears to contain a file.
9. Saves the response content to disk.
10. Extracts the first member if the downloaded file is a ZIP archive.
11. Deletes the ZIP archive after successful extraction.
12. Returns the downloaded or extracted file path.

If an error occurs, the function prints the download error and returns `None`.

### 9.2 Request Headers and Timeout

The function sends:

```text
User-Agent: Mozilla/5.0
Referer: <exchange referer>
```

The request uses:

```python
timeout=(10, 30)
```

This specifies a connection timeout of 10 seconds and a read timeout of 30 seconds.

### 9.3 File Availability Check

The function checks the downloaded response content before saving it.

The response is treated as unavailable when:

- The response is smaller than 1000 bytes.
- The response content begins with an HTML `<` character after leading whitespace is removed.

This is particularly relevant to BSE, which may return an empty response or an HTML error page even when the HTTP status is successful.

Unavailable files are not saved and the function returns `None`.

---

## 10. ZIP and CSV File Handling

### 10.1 ZIP Extraction

The function checks whether the downloaded file is a ZIP archive:

```python
zipfile.is_zipfile(file_path)
```

If the file is a ZIP archive and ZIP extraction is enabled:

1. The archive is opened.
2. The first member in the archive is selected.
3. The selected member is written to the destination folder.
4. The original ZIP file is removed.
5. The extracted file path is returned.

The current extraction logic uses the first ZIP member; it does not iterate through all archive members.

### 10.2 NSE and BSE File Types

The NSE URLs point to ZIP files containing CSV data.

The BSE URLs point directly to `.CSV` files. These files are saved directly because they are not ZIP archives.

---

## 11. Bhavcopy URL Construction

The script builds four URLs inside `main()` using the selected date.

### 11.1 NSE Futures and Options

```text
https://nsearchives.nseindia.com/content/fo/BhavCopy_NSE_FO_0_0_0_<YYYYMMDD>_F_0000.csv.zip
```

### 11.2 NSE Capital Market

```text
https://nsearchives.nseindia.com/content/cm/BhavCopy_NSE_CM_0_0_0_<YYYYMMDD>_F_0000.csv.zip
```

### 11.3 BSE Futures and Options

```text
https://www.bseindia.com/download/BhavCopy/Derivative/BhavCopy_BSE_FO_0_0_0_<YYYYMMDD>_F_0000.CSV
```

### 11.4 BSE Capital Market

```text
https://www.bseindia.com/download/BhavCopy/Equity/BhavCopy_BSE_CM_0_0_0_<YYYYMMDD>_F_0000.CSV
```

The URL dictionary uses the exchange/segment pair as the key:

```python
("nse", "fo")
("nse", "cm")
("bse", "fo")
("bse", "cm")
```

---

## 12. CSV Processing

### 12.1 `process_file()`

```python
process_file(fp, exchange="nse")
```

This function reads a downloaded CSV file and passes the DataFrame to `normalize_df()`.

If the file path is empty or `None`, it returns an empty DataFrame.

### 12.2 Reading with Pandas

The initial read uses:

```python
pd.read_csv(fp, engine="python")
```

If the resulting DataFrame contains only one column, the function attempts another read using comma separation:

```python
pd.read_csv(fp, sep=",")
```

If reading the file fails, the error is printed and an empty DataFrame is returned.

The `exchange` value is passed into the normalization function so that NSE and BSE instrument naming rules can be handled separately.

---

## 13. Data Normalization

### 13.1 `normalize_df()`

```python
normalize_df(df, exchange="nse")
```

This function converts the exchange's source columns into the standard field names used by the database processing workflow.

If the DataFrame is `None` or empty, the function returns an empty DataFrame.

### 13.2 Source Field Mapping

| Source field | Standard field |
|---|---|
| `TckrSymb` | `Symbol` |
| `OpnPric` | `Open` |
| `HghPric` | `High` |
| `LwPric` | `Low` |
| `ClsPric` | `Close` |
| `LastPric` | `LTP` |
| `PrvsClsgPric` | `PrevSettle` |
| `SttlmPric` | `FinalSettle` |
| `TtlTradgVol` | `Volume` |
| `OpnIntrst` | `OpenInterest` |
| `TtlNbOfTxsExctd` | `ContractsTraded` |
| `TtlTrfVal` | `TradeValue` |
| `TradDt` | `Timestamp` |
| `TIMESTAMP` | `Timestamp` |
| `FinInstrmTp` | `FinInstrmTp` |
| `XpryDt` | `ExpiryDate` |
| `StrkPric` | `StrikePrice` |
| `OptnTp` | `OptionType` |

The function keeps only the fields listed in its normalized column list.

---

## 14. Date and Numeric Conversion

### 14.1 Timestamp

If the `Timestamp` column exists, it is converted using:

```python
pd.to_datetime(df["Timestamp"], errors="coerce")
```

Invalid timestamp values become `NaT`.

### 14.2 Expiry Date

The script converts:

```python
df["ExpiryDate"] = pd.to_datetime(df["ExpiryDate"])
```

The current code expects the `ExpiryDate` field to be present after source-field normalization.

### 14.3 Numeric Fields

The following fields are converted to numeric values:

- `Open`
- `High`
- `Low`
- `Close`
- `LTP`
- `Volume`
- `OpenInterest`
- `PrevSettle`
- `FinalSettle`
- `ContractsTraded`
- `TradeValue`
- `StrikePrice`

The conversion uses:

```python
pd.to_numeric(df[col], errors="coerce").fillna(0)
```

Invalid numeric values become `0`.

---

## 15. Standardized Instrument Names

The `fix_name()` function generates the instrument name based on the financial instrument type, symbol, expiry date, strike price, and option type.

The naming logic runs over the DataFrame records using a `ThreadPoolExecutor`.

### 15.1 Options

For option instrument types:

- NSE: `STO`
- BSE: `STO` and `IDO`

The option type must be `CE` or `PE`.

The standardized name is:

```text
<Symbol><ExpiryDate><StrikePrice><OptionType>
```

The expiry date is formatted as:

```text
%d%b%y
```

and converted to uppercase.

Example format:

```text
NIFTY26NOV2615000CE
```

### 15.2 Futures

For futures instrument types:

- NSE: `STF`
- BSE: `STF` and `IDF`

The standardized name is:

```text
<Symbol><ExpiryDate>FUT
```

Example format:

```text
NIFTY26NOV26FUT
```

### 15.3 Equity

For `STK` instrument type:

```text
InstrumentName = Symbol
```

The function returns the updated row.

### 15.4 NSE and BSE Differences

The script deliberately preserves the NSE instrument-type rules while including BSE index derivative types:

| Instrument category | NSE types | BSE types |
|---|---|---|
| Options | `STO` | `STO`, `IDO` |
| Futures | `STF` | `STF`, `IDF` |
| Equity | `STK` | `STK` |

This allows BSE index options and futures such as SENSEX and BANKEX contracts to be named by their contract details.

### 15.5 Final Row Validation

After instrument names are generated, the function returns only rows where both fields are present:

```text
InstrumentName
Timestamp
```

Rows with missing instrument names or timestamps are excluded.

---

## 16. Destination Table Routing

### 16.1 `TABLE_PREFIX`

The script defines exchange-specific table prefixes:

```python
TABLE_PREFIX = {
    "nse": "tbl_nsecm",
    "bse": "tbl_bsecm",
}
```

### 16.2 `get_table_name()`

```python
get_table_name(tp, exchange="nse")
```

The function maps the financial instrument type to a table category.

| `FinInstrmTp` | Category |
|---|---|
| `STK` | `equity` |
| `STO` | `options` |
| `IDO` | `options` |
| `STF` | `futures` |
| `IDF` | `futures` |

The final table name is built using:

```text
<table prefix>_<category>_daily
```

Examples:

```text
NSE + STO → tbl_nsecm_options_daily
NSE + STF → tbl_nsecm_futures_daily
BSE + IDO → tbl_bsecm_options_daily
BSE + IDF → tbl_bsecm_futures_daily
```

If the financial instrument type is unknown, the function returns `None`.

---

## 17. Insert and Update Processing

### 17.1 `insert_df_by_type()`

```python
insert_df_by_type(df, engine, exchange="nse")
```

This function routes normalized records to the correct MySQL table and inserts or updates them.

### 17.2 Validation

The function skips processing when:

- The DataFrame is empty.
- The `FinInstrmTp` column is missing.

In these cases, it prints a message and returns `0`.

### 17.3 SQLAlchemy Table Reflection

For each row, the function:

1. Reads `FinInstrmTp`.
2. Gets the destination table name.
3. Skips the row if the type is unknown.
4. Reflects the destination table using SQLAlchemy `Table` and `MetaData`.
5. Removes `FinInstrmTp` and `Sgmt` from the row data.
6. Keeps only fields that exist in the destination table.
7. Excludes `None` values from the insert data.

### 17.4 Insert Statement

The function uses the MySQL dialect insert:

```python
mysql_insert(table).values(**data)
```

The table's primary-key columns are identified.

All data fields that are not primary-key columns are included in the duplicate-key update values.

The statement uses:

```python
on_duplicate_key_update()
```

Therefore:

- A new `(InstrumentName, Timestamp)` key inserts a row.
- An existing key updates the non-primary-key values supplied by the current record.

### 17.5 Transaction

The insert operation is executed inside:

```python
with engine.begin() as conn:
```

SQLAlchemy manages the transaction for that block.

### 17.6 Inserted/Updated Count

The function increments `inserted_rows` for each successfully executed insert/update statement.

It prints the exchange and the total number of inserted or updated rows, then returns that count.

---

## 18. Exchange and Segment Processing

The main function iterates through the four exchange/segment URL entries.

For each entry:

1. Check whether the pair is already present in the global `done` set.
2. Skip it if it has already been marked complete.
3. Download the file using the exchange-specific referer.
4. If the file is available, process it using the exchange name.
5. Insert or update the normalized DataFrame.
6. Add the pair to `done` only when the insert/update count is greater than zero.
7. Catch and print errors for the individual exchange/segment.

A failed segment does not prevent the remaining segments from being attempted.

### 18.1 `done` Set

The script defines:

```python
done = set()
```

It stores exchange/segment pairs that have successfully inserted or updated at least one row.

Examples:

```python
("nse", "fo")
("bse", "cm")
```

The set is used to avoid processing an already-completed pair again if `main()` is called again within the same Python process.

---

## 19. Pending Segment Detection

After processing all URLs, the script creates a list of exchange/segment pairs that are not present in `done`.

Example:

```text
nse/fo, bse/cm
```

If any pair remains pending, the script prints the pending list and returns:

```python
False
```

If all four pairs are marked complete, it returns:

```python
True
```

A file that downloads successfully but produces zero inserted/updated rows is not marked complete.

---

## 20. `main()` Function

The `main()` function controls the full workflow.

It:

1. Prints the Bhavcopy processing message.
2. Creates the database.
3. Creates the required NSE and BSE daily tables.
4. Creates the SQLAlchemy engine.
5. Selects the supplied date or current system date.
6. Builds the four exchange/segment URLs.
7. Processes each exchange/segment independently.
8. Determines whether any segments remain pending.
9. Returns `True` or `False`.

If an exception occurs outside the individual segment blocks, the function prints a main-level error and returns `False`.

---

## 21. Program Entry Point and Exit Code

The script runs `main()` under:

```python
if __name__ == "__main__":
```

The result is stored in:

```python
ok = main()
```

If the result is false, the script prints a failure message to standard error.

The process exits with:

| Result | Exit code |
|---|---:|
| `main()` returns `True` | `0` |
| `main()` returns `False` | `1` |

This allows a scheduler or BOD/EOD process to detect whether the Bhavcopy job completed successfully.

---

## 22. Yahoo Finance Workflow (Currently Commented Out)

The script contains a Yahoo Finance historical OHLC workflow, but the relevant functions and calls are commented out.

The commented implementation includes:

- A mapping of index names to Yahoo Finance symbols.
- A function to fetch historical OHLC data.
- A function to insert Yahoo data into MySQL.
- A function to retrieve the latest date stored for an index.
- Optional retry configuration for HTTP errors.

The active `main()` function does not call this Yahoo Finance workflow. The active data source is the NSE and BSE Bhavcopy download process.

---

## 23. Function Reference

| Function / Variable | Responsibility |
|---|---|
| `parse_args()` | Defines and parses command-line arguments |
| `download_bhavcopy_file()` | Downloads an exchange file, validates its content, and extracts ZIP files |
| `create_database()` | Creates the configured database if it does not exist |
| `create_tables()` | Creates the NSE and BSE daily market-data tables |
| `process_file()` | Reads the downloaded CSV and calls normalization |
| `normalize_df()` | Renames fields, converts values, and generates standardized instrument names |
| `get_table_name()` | Maps financial instrument types to exchange-specific table names |
| `insert_df_by_type()` | Routes rows and inserts or updates records in MySQL |
| `main()` | Executes the full download and processing workflow |
| `PROCESS_PATH` | Project root path derived from the script location |
| `DOWNLOAD_FOLDER` | Download directory |
| `DATABASE_URL` | SQLAlchemy connection URL without database name |
| `FULL_DB_URL` | SQLAlchemy connection URL including database name |
| `REFERERS` | Exchange-specific HTTP referer values |
| `done` | Tracks exchange/segment pairs completed in the current process |

---

## 24. Operational Notes

### File Not Available

If the downloaded response is too small or appears to be HTML, the function treats the file as unavailable and returns `None`.

The exchange/segment remains pending.

### Unknown Financial Instrument Type

If `FinInstrmTp` does not map to a supported category, the row is skipped.

### Missing `FinInstrmTp`

If the normalized DataFrame does not contain `FinInstrmTp`, the insert function skips the entire DataFrame.

### Duplicate Records

The primary key is `InstrumentName` and `Timestamp`.

Duplicate records update the non-primary-key values included in the insert statement.

### Instrument Naming

Instrument names are generated according to `FinInstrmTp`, exchange, symbol, expiry date, strike price, and option type.

### Date Selection

The script uses the system date unless `--date` is supplied. The date argument should be supplied in `YYYYMMDD` format.

### Partial Exchange Failure

A failure in one exchange/segment is caught locally. The script continues processing the other segments and reports pending entries at the end.

---

## 25. Example Commands

### 25.1 Run for Current Date

```bash
python download_and_process_bhavcopy.py
```

Uses the current system date and default database configuration.

### 25.2 Run for a Specific Date

```bash
python download_and_process_bhavcopy.py --date 20261126
```

Downloads Bhavcopy files for the specified date.

### 25.3 Specify Database

```bash
python download_and_process_bhavcopy.py \
  --host 127.0.0.1 \
  --port 3306 \
  --user root \
  --database qx_market_histdb
```

Overrides the database connection settings.

### 25.4 Specify Download Directory

```bash
python download_and_process_bhavcopy.py \
  --download_dir ./downloads/bhavcopy
```

Stores downloaded and extracted files in the selected directory.

### 25.5 Run with Date and Custom Directory

```bash
python download_and_process_bhavcopy.py \
  --date 20261126 \
  --download_dir ./downloads/20261126
```

Uses the specified date and download directory.

---

## 26. Pre-Execution Checklist

Before running the script:

- [ ] Confirm the MySQL host, port, username, and database.
- [ ] Verify the database configuration in `Processes.json` or the global configuration source.
- [ ] Confirm the intended trade date.
- [ ] Verify that the download directory is writable.
- [ ] Check that the NSE and BSE source files are available for the selected date.
- [ ] Confirm the six daily tables exist or can be created.
- [ ] Verify the destination table schema and primary key.
- [ ] Check that the instrument naming format matches downstream application expectations.
- [ ] Review the pending exchange/segment output after execution.
- [ ] Ensure database credentials are not exposed in logs or command history.

---

## 27. Final Summary

`download_and_process_bhavcopy.py` downloads and processes daily NSE and BSE Bhavcopy files for FO and CM segments.

The script creates the required MySQL database and tables, downloads exchange files for the selected date, normalizes the source data, generates standardized instrument names, and routes records to the appropriate exchange-specific daily table.

It uses MySQL duplicate-key handling to update existing records and tracks successful exchange/segment processing through the `done` set.

The active workflow supports four segments: NSE FO, NSE CM, BSE FO, and BSE CM. The Yahoo Finance historical-index code remains commented out and is not part of the active execution.
