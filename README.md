# LogLens - count your log problems fast

LogLens is a command-line Python script for counting records in a CSV log file. It is useful for quickly counting the number of ```INFO```, ```WARN```, and ```ERROR``` logs within a CSV log file. LogLens runs locally and is read-only, so files never get changed or leave your computer.

## Requirements

- Python 3.10 or newer
- An internet connection to download LogLens
- A CSV log file
- Basic understanding of CSV files


## Installation
From the main branch of the repository:

1. Press on the green "Code" button
2. Press "Download ZIP" at the bottom of the menu
3. Unzip it to a folder

*See [docs/INSTALL.md](docs/INSTALL.md) for the full installation instructions*


## Using LogLens

1. Using a CSV file from your computer, move it into LogLens's data folder 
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

2. Ensure that the CSV file's column headers are named exactly ```timestamp```, ```level```, and ```message```. ***This is important***.

3. Run the following command, replacing the placeholders ```<your_file>``` with the name of your file and ```<level>``` with ```INFO```, ```WARN```, or ```ERROR```:
   
   `python loglens.py --file data/<your_file>.csv --level <level>`

The script will read your CSV log file, count the number of ```INFO```, ```WARN```, and ```ERROR``` logs, and print them once finished. 
The software scans your log file, and counts the number of each log level. You will see a number once it is finished. 


## Input format

The input file must be a CSV file and use column headers which are named ***exactly*** ```timestamp```, ```level```, and ```message```.

Please reference this file: [data/sample_logs.csv](/data/sample_logs.csv) as an example.

## Frequently Asked Quetions (FAQ)

### How do I fix a ```"file not found"``` error?
If you encounter a ```"file not found"``` error, check that the command contains the correct path and file name, and try again.

### I have a different problem, what do I do?
If you are unable to find a solution for your error, open a public GitHub issue with the following for assistance:
- A description of the problem
- A minimal example of the CSV that is <ins>sanitized</ins> *(no personal, sensitive, or otherwise private information)*
