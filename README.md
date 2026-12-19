# tablescopy

Little scripts that save a trip to the REPL.

The focus is on local files and clear output, not on covering every possible schema.

## Features

- Works on a single file or a directory
- Each command can be used independently

## Running it

Quick examples:

```text
$ python -m sheettrim raw.csv -o clean.csv
rows: 1204 -> 1187
wrote clean.csv
```

## Design notes

Commands print a short summary at the end and avoid writing unless the input parsed cleanly. That makes them safe to run on a folder while exploring.

## Why small scripts

A short script is easier to read and modify than a framework, especially for one-off data cleanup that might be repeated next month.
