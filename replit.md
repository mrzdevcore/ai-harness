# hack-apr

## Overview
A benchmarking platform for evaluating LLM-based code generation systems for the Polars library. The system clones participant repositories, sets up their environment, and evaluates generated Python/Polars code against benchmark datasets.

## Tech Stack
- **Language**: Python 3.12
- **Web Framework**: FastAPI + Uvicorn
- **Package Manager**: uv
- **Data Processing**: Polars
- **Other**: Plotly, Requests, Pydantic

## Project Structure
- `main.py` - FastAPI app with benchmark orchestration endpoints (`/run-repo`, `/submit_final`)
- `helpers.py` - Utilities for resource monitoring (RAM/GPU), code execution
- `questions.py` - Benchmark question loader
- `generate_dataset.py` - Synthetic Parquet dataset generator
- `data/` - Benchmark JSON files (select, filters, joins, aggregations, window functions, full pipeline)
- `pyproject.toml` / `uv.lock` - Dependency management

## Running the App
```bash
uv run uvicorn main:app --host 0.0.0.0 --port 5000
```

## Workflow
- **Start application**: `uv run uvicorn main:app --host 0.0.0.0 --port 5000` (port 5000, webview)

## Key Configuration
- Workspace root: `/workspace`
- Lock file for benchmark runs: `/workspace/tmp/benchmark.lock`
- Submit final secret: configured in `main.py`
