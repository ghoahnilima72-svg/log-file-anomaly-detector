# Log File Anomaly Detector

A small Python command-line project that scans unstructured system log text, finds
`ERROR` and `CRITICAL` tags, counts them, and reports their locations.

## Features

- Case-insensitive detection of `ERROR` and `CRITICAL`.
- Reports total counts and each match's line and column.
- Supports plain-text and JSON reports.
- Reads UTF-8 log files and includes a sample log.
- Uses only the Python standard library.
- Includes automated unit tests.

## Requirements

- Python 3.9 or newer
- No third-party packages required

## Project structure

```text
log-file-anomaly-detector/
├── log_anomaly_detector/
│   ├── __init__.py
│   ├── analyzer.py
│   └── cli.py
├── sample_logs/
│   └── system.log
├── tests/
│   └── test_analyzer.py
├── .gitignore
├── LICENSE
├── README.md
└── pyproject.toml
```

## Run the detector

From the project root:

```bash
python -m log_anomaly_detector.cli sample_logs/system.log
```

Output JSON instead:

```bash
python -m log_anomaly_detector.cli sample_logs/system.log --format json
```

Save a report to a file:

```bash
python -m log_anomaly_detector.cli sample_logs/system.log --format json --output report.json
```

Show command help:

```bash
python -m log_anomaly_detector.cli --help
```

## Example output

```text
LOG FILE ANOMALY REPORT
File: sample_logs/system.log
------------------------------------------------------------
ERROR occurrences:    3
CRITICAL occurrences: 2
Total flags:          5

MATCH LOCATIONS
------------------------------------------------------------
Line  Column  Tag       Context
1     35      ERROR     2026-01-10 09:15:22 [ERROR] ...
...
```

The exact context and locations depend on the input file. Matching is
case-insensitive, but the report displays the tag in uppercase.

## Run tests

```bash
python -m unittest discover -s tests -v
```

## How it works

The analyzer uses a regular expression with word boundaries to find the
standalone words `ERROR` and `CRITICAL`. It then walks through the text while
tracking line and column positions. This avoids counting strings such as
`ERROR_CODE` as a complete `ERROR` tag.

## Upload this project to GitHub

1. Sign in to GitHub and create a **new repository** named
   `log-file-anomaly-detector`. Do not initialize it with a README if you plan
   to push this project as-is.
2. Extract the downloaded ZIP file.
3. Open a terminal in the extracted `log-file-anomaly-detector` folder.
4. Run the following commands (replace the URL with your repository URL):

```bash
git init
git add .
git commit -m "Initial commit: Log File Anomaly Detector"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/log-file-anomaly-detector.git
git push -u origin main
```

If Git asks you to authenticate, complete the sign-in flow in your browser or
use a GitHub personal access token when prompted. Never put a token directly
in your source code.

## Customization

Change `TAGS` in `log_anomaly_detector/analyzer.py` if you want to monitor
additional log levels such as `WARNING` or `DEBUG`.
