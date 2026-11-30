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


To run a check with the sample data, run the following command from the repository root:

```python loglens.py --file data/sample_logs.csv```

You can find the example data in [sample_logs.csv](data/sample_logs.csv)


## Using LogLens on your own files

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

Ensure that the CSV file's column headers are named exactly ```timestamp```, ```level```, and ```message```. ***This is important***.

Run the following command, replacing the placeholder ```<your_file>``` with the name of your file:
`python loglens.py --file data/<your_file>.csv --level error`. 

This will print results when the analysis is over. 

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
