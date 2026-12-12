# NSE 52-Week High/Low File Download

## 1. Overview

This BOD (Beginning of Day) script downloads the NSE Cash Market (CM) 52-week High/Low CSV file for the previous working day.

The downloaded file is saved in the `downloads` folder using its original dated filename. It is also copied to `InstrumentMaster/InstrumentFiles` with the fixed filename `CM_52_wk_High_low.csv`.

The Instrument Master application reads this file through `application.py`. The parser `parsers/update_52_week_high_low.py` updates these fields:

| Field | Description |
|---|---|
| `Reserve2` | 52-week High |
| `Reserve3` | 52-week Low |

**NSE URL pattern:**

`https://nsearchives.nseindia.com/content/CM_52_wk_High_low_DDMMYYYY.csv`

The date in the URL uses the `DDMMYYYY` format.

## 2. Execution Workflow
 
1. Determines the run date. If `--date` is not provided, the current system date is used.
2. Starts checking from the day before the run date.
3. Skips Saturdays and Sundays.
4. Attempts to download the NSE file for that date.
5. If NSE returns HTTP 404, treats the file as unavailable for that date and checks an earlier weekday.
6. Validates the response by checking for `SYMBOL` and `52` in the first 2,000 bytes.
7. Saves the file in the downloads directory using its original dated filename.
8. Copies the file to each configured destination using the fixed filename `CM_52_wk_High_low.csv`.
9. Returns success only after the download and all destination copies complete.

**Important:** Fallback to an earlier date happens only when NSE returns HTTP 404. Network errors, other HTTP errors, and invalid file content stop the process without falling back to an older file.

## 3. Previous Working Day Logic

The script starts with the calendar day before the supplied run date.

- Saturdays and Sundays are skipped.
- If NSE returns HTTP 404, the script checks an earlier date.
- The search stops when a valid file is found or the configured search limit is reached.

For example, when the script runs on Monday, it first checks Sunday, skips the weekend, and then checks Friday.

The default search limit is `7` calendar-day iterations. This is not seven trading days: weekend dates also consume loop iterations even though they are skipped.

## 4. Directory Structure

```text
Process/
│
├── downloads/
│   └── CM_52_wk_High_low_DDMMYYYY.csv
│
└── [Script Directory]/
    ├── [52-Week High/Low Script].py
    │
    └── InstrumentMaster/
        └── InstrumentFiles/
            └── CM_52_wk_High_low.csv
```

The downloads directory and destination directories are created automatically if they do not already exist. The actual paths are calculated relative to the script location.

## 5. Command-Line Arguments

| Argument | Description | Default |
|---|---|---|
| `--date` | Run date. The script downloads the file for the previous available working day. Accepts `YYYY-MM-DD`, `DDMMYYYY`, or `DD-MM-YYYY`. | Current system date |
| `--download_dir` | Directory where the original dated CSV is saved. | `<process>/downloads` |
| `--destination` | One or more directories where the file is copied using the fixed filename. | `InstrumentMaster/InstrumentFiles` |
| `--max_days_back` | Maximum number of calendar-day iterations to search backwards. | `7` |

## 6. Execution Commands

Run the script from the appropriate process environment.

### Default Execution

Uses the current system date and default directories.

```bash
python download_52_week_high_low.py
```

### Execute for a Specific Date

```bash
python download_52_week_high_low.py --date 2026-12-12
```

The compact date format is also supported:

```bash
python download_52_week_high_low.py --date 12122026
```

### Specify Download Directory

```bash
python download_52_week_high_low.py \
    --download_dir /path/to/downloads
```

### Specify Destination Directory

```bash
python download_52_week_high_low.py \
    --destination /path/to/InstrumentMaster/InstrumentFiles
```

### Specify Multiple Destination Directories

```bash
python download_52_week_high_low.py \
    --destination /path/to/InstrumentMaster/InstrumentFiles /path/to/another/folder
```

### Configure the Search Limit

```bash
python download_52_week_high_low.py --max_days_back 10
```

### Combined Execution

```bash
python download_52_week_high_low.py \
    --date 2026-12-12 \
    --download_dir /path/to/downloads \
    --destination /path/to/InstrumentMaster/InstrumentFiles \
    --max_days_back 10
```

## 7. File Validation

Before saving the response, the script checks the first 2,000 bytes after decoding with UTF-8 BOM support. The content must contain both:

- `SYMBOL`
- `52`

If these indicators are not found, the response is treated as invalid and processing stops. This helps prevent unexpected HTML pages or other incorrect responses from being saved as the required CSV file.

## 8. NSE Request Handling

The script uses a `requests.Session()` and sends browser-like request headers:

- User-Agent
- Referer
- Accept

If NSE responds with HTTP `401` or `403`, the script requests the NSE homepage to establish session cookies and retries the CSV download once.

The CSV request timeout is 30 seconds. The homepage request timeout is 15 seconds.

## 9. Output Files

After successful execution, the file is available in two locations:

| Location | Filename | Purpose |
|---|---|---|
| Downloads directory | `CM_52_wk_High_low_DDMMYYYY.csv` | Original dated download |
| InstrumentFiles directory | `CM_52_wk_High_low.csv` | Fixed-name file used by Instrument Master |

The original dated filename is retained in the downloads directory. Each destination copy uses the fixed filename.

## 10. Instrument Master Integration

The downloaded file is consumed by the Instrument Master application.

```text
BOD Process
    |
    v
NSE 52-Week High/Low CSV Download
    |
    v
Save Original Dated File
    |
    v
Copy as CM_52_wk_High_low.csv
    |
    v
InstrumentMaster/InstrumentFiles
    |
    v
application.py
    |
    v
parsers/update_52_week_high_low.py
    |
    v
Update Instrument Data
    |
    +---- Reserve2 = 52-Week High
    |
    +---- Reserve3 = 52-Week Low
```

The downloader retrieves and places the CSV file. Parsing the file and updating `Reserve2` and `Reserve3` are handled by the Instrument Master parser.

## 11. Logging and Error Handling

The script prints timestamped log messages during execution.

Example:

```text
[2026-12-12 08:30:00] Trying https://nsearchives.nseindia.com/content/CM_52_wk_High_low_11122026.csv
[2026-12-12 08:30:02] Saved /path/to/downloads/CM_52_wk_High_low_11122026.csv
[2026-12-12 08:30:02] Copied to /path/to/InstrumentMaster/InstrumentFiles/CM_52_wk_High_low.csv
```

### Error Handling

| Scenario | Script Behaviour |
|---|---|
| NSE returns HTTP 404 | Checks an earlier weekday. |
| Saturday or Sunday | Skips the date. |
| HTTP 401 or 403 | Requests the NSE homepage and retries once. |
| Network or other HTTP error | Stops without falling back to an older date. |
| Invalid CSV content | Stops processing. |
| Destination copy failure | Logs the error and returns failure. |
| No valid file found within the search limit | Logs a message and returns failure. |

## 12. Exit Status

| Exit Code | Meaning |
|---|---|
| `0` | Download and all destination copies completed successfully. |
| `1` | Download, validation, destination copy, or file search failed. |

The exit status can be used by the BOD process scheduler to determine whether the script completed successfully.

## 13. Important Notes

- The script downloads the NSE Cash Market 52-week High/Low file.
- The search starts from the day before the run date.
- Saturday and Sunday are skipped.
- HTTP 404 triggers a search for an earlier date.
- Other download errors and invalid content do not trigger fallback.
- The original dated file is retained in the downloads directory.
- The Instrument Master destination file always uses `CM_52_wk_High_low.csv`.
- The downloader does not directly update the database or instrument fields. The Instrument Master parser performs that work.
- `--max_days_back` counts calendar-day iterations, not trading days.
