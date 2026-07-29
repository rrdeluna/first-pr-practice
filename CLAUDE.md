# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

This is a tiny greeting utility used as a first-PR practice project. The entire codebase is a single script (`greet.py`) and one test file.

## Commands

Run the script:

```bash
python greet.py Ada
```

Run the test suite:

```bash
python -m unittest discover -s tests -t .
```

Run a single test:

```bash
python -m unittest tests.test_greet.TestGreet.test_greet_basic
```

## Architecture

- `greet.py` defines `greet(name)`, which returns a formatted greeting string, and a CLI entry point (`if __name__ == "__main__"`) that reads a single name argument from `sys.argv` and prints the greeting.
- `tests/test_greet.py` imports `greet` directly from `greet.py` (test discovery is run with the repo root on the path via `-t .`) and asserts on its return value.
