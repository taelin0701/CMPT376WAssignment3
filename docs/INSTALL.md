# How to install LogLens and use it

These instructions are for everyone. They should work the same way on every machine, so read through them and do what they say.

## Things you need

* LogLens requires Python 3.10 or newer. Open a terminal and run for version check:

```bash
python --version
```

* You can run the script directly without installing packages with `pip` 

## Getting the program

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Make sure you are in the right place in the terminal, because you will need that later. Once everything is done, you can install it.

Run this command:

pip install loglens

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. The sample file is inside the `data` folder. Its path from the repository root is [data/sample_logs.csv](../data/sample_logs.csv). LogLens reads the file locally, leaves it unchanged, and sends no log data outside your computer.


## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Contact us if there are problems not specified in the documents or further questions.
