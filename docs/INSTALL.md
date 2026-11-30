# How to install LogLens and use it

These instructions assume you are familiar with a command line terminal and CSV files.

## Things you need

* Python 3.10 or newer
* A network connection to download LogLens
* A file containing logs

## Getting the program

From the main branch of the repository:
1. Press on the green "Code" button
2. Press "Download ZIP" at the bottom of the menu
3. Unzip it to a folder



## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

Using a CSV file from your computer, move it into LogLens's data folder 

```
LogLens/
├── data/                    <--- Move your CSV file(s) here
│   └── sample_logs.csv
├── docs/
│   ├── FACT_SHEET.md
│   └── INSTALL.md
├── README.md
├── REVISION_REPORT.md
└── loglens.py
```

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
