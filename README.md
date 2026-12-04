# LogLens - find all your log problems fast

LogLens is a Python script you run in a terminal that summarizes logs and find problems in your files more efficiently. It counts rows by the label: `INFO`, `WARN`, or `ERROR`.

## Requirements and things

Use Python 3.10 or newer. To check your version, run `python --version` in a terminal. Compatible with Windows, macOS, and Linux.

## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You can run the script from this folder without installing extra packages or setting up a separate pipeline.

## Using the program

Run the following command after you have found the folder that contains the csv file to be scanned:

Follow the format: `loglens --input mylog.csv --severity error`

Ex. `python loglens.py --file data/sample_logs.csv --level ERROR`
Expected output:

```text
Records matching ERROR: 2
```
This means the sample file already has 2 `ERROR`. LogLens counts them and leaves the file unchanged. It does not diagnose or fix the errors. However, it is helpful for the debugging process. 

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. 
