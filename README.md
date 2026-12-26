# JSON Cleaner & Validator CLI

A lightweight, zero-dependency Python command-line utility designed to format, validate, and strip null/empty values from large JSON payloads.

## Features
- **Fast Validation:** Quickly checks syntax errors in nested JSON files.
- **Auto-Minification & Pretty Print:** Switch between compact and readable formats.
- **Null Stripping:** Recursively removes empty strings, `null` values, and empty lists.

## Usage
```bash
python cleaner.py input.json --strip-nulls --pretty
```

## License
MIT License
