# LogTool - Log Files Analyzer

Version: 1.0
Author: MAZEN (MAZEN9904@github.com)
License: MIT

## Overview

LogTool is a Python-based command-line utility designed to analyze log files efficiently.
It provides multiple features including:

Counting lines, words, and characters in a log file.

Extracting the timeline (first and last log entry).

Listing all users or processes that appear in the logs.

Detecting unique dates in the log file.

Separating log entries into individual files.

Packaging the tool as a .deb file for easy installation and system-wide usage.

The tool is designed to handle logs from various Linux systems, with flexibility for different usernames, services, and date formats.


# Installation (.deb Package)
## Download the .deb package from GitHub or build it yourself:
```
sudo dpkg -i logtool_deb.deb
```
## Optional: Fix missing dependencies:
```
sudo apt-get install -f
```
## The tool will be installed in /usr/local/bin/ and can be run directly from anywhere:
```
logtool -f <file name> -<>
logtool <If you do not generate a file, the tool will create the file itself by importing it from the system.> -<>
```


# Project Structure
logtool_deb/
├── DEBIAN/
│   └── control           # Package metadata
└── usr/
    └── local/
        └── logtool       # Python script (tool)

DEBIAN/control: Contains package information for .deb installation.
usr/local/logtool: The main Python script. After installation, it can be executed system-wide.

# Features

## 1- View file content info
```
logtool -f <logfile> -w
```
Displays the number of lines, words, and characters in the log file (using wc).


## 2- Extract timeline
```
logtool -f <logfile> -t
```
Shows the first and last date in the log file.


## 3- List users
```
logtool -f <logfile> -u
```
Extracts all users present in the log entries.


## 4- List operating system services
```
logtool -f <logfile> -os
```
Shows all services that started or ran in the system from the log file.


## 5- Unique dates
```
logtool -f <logfile> -ut
```
Lists all unique dates in the log file. Case-insensitive input is supported.


## 6- Separate logs by month/day
```
logtool -f <logfile> -sl
```
Splits log entries into separate files based on the month.



# Development Notes

Written in Python 3.
Uses argparse for argument parsing.
Uses regex for flexible log parsing.
Compatible with any Linux username and log formats like systemd logs.
Packaged as .deb for easy deployment.



# Contributing

Contributions, bug reports, and feature requests are welcome via GitHub.
Please fork the repository, make your changes, and submit a pull request.


# License

 MIT License © MAZEN
