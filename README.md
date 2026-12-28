
# PCIe LZ4 Validation

Python-based integration testing, correctness validation, stress testing, and performance benchmarking for the PCIe LZ4 accelerator.

## Requirements

- Python 3.12 or later

## Setup

Create and activate a virtual environment:

    python3 -m venv .venv
    source .venv/bin/activate

Install development dependencies:

    python -m pip install -r requirements-dev.txt

## Run Tests

    python -m pytest

## Run Lint

    ruff check .

## Project Structure

- `tests/` – Python tests
- `requirements-dev.txt` – Pinned development dependencies
- `pyproject.toml` – Pytest and Ruff configuration
