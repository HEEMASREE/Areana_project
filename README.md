# Personal Finance Manager (CLI)

[![Python](https://img.shields.io/badge/python-3.8%2B-blue)](#)
[![Tests](https://img.shields.io/badge/tests-pytest-green)](#)

Personal Finance Manager is a small, object-oriented Python CLI app to track expenses, save them in CSV, backup/restore data, and generate simple reports.

## Features
- Add/view/search expenses
- CSV persistence
- Category & monthly summary
- Report export (text)
- Backup & restore
- Optional charts (matplotlib) and analysis (pandas)
- Unit tests + GitHub Actions CI config

## Quick start
```bash
# clone repo (or download zip)
python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
# source venv/bin/activate

pip install -r requirements.txt
python main.py
```

## Run tests
```bash
pip install pytest
pytest -q
```

## Project Structure
See `src/` for source modules, `data/` for sample data, `reports/` for report outputs and generated charts.

## Notes
- Charts are optional: matplotlib and pandas are optional dependencies.
- The app is CLI-first; consider adding a GUI or web frontend as an extension.
