# Automation Scripts

A curated set of small, practical automation scripts for everyday work:
log parsing, simple validation, quick reporting, and utilities.

## What you'll find here
- `python/scripts/` — scripts that solve specific tasks
- `python/cli/` — optional CLI entry point (when scripts grow)
- `bash/` — lightweight shell helpers
- `examples/` — sample inputs/outputs for quick testing

## Quick Start (Python)
1. Create venv
2. Install deps
3. Run a script

```bash
python -m venv .venv
# Windows:
# .venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r python/requirements.txt
python python/scripts/parse_logs.py --help
