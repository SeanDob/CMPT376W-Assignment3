# How to install LogLens and use it

These instructions assume you are familiar with a command line terminal, CSV files, and can unzip .zip files.

## What you will need

* Python 3.10 or newer
* A network connection to download LogLens
* A file containing logs


## Installing the program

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

## Problems and help

If you encounter a ```"file not found"``` error, check that the command contains the correct path and file name. 


If you are unable to find a solution for your error, open a public GitHub issue with the following for assistance:
- A description of the problem
- A minimal example of the CSV that is <ins>sanitized</ins> *(no personal, sensitive, or otherwise private information)*
