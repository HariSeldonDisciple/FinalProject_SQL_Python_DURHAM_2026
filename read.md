
# Final Project — SQL & Python (Durham University) — Master level

## Project abstract
This repository contains the deliverables for a Master-level final project combining SQL and Python analysis. The project documents data provenance, reproducible code for data preparation and analysis, and a polished presentation summarising methods, results, and implications.

## Repository structure
- `LICENSE` — project license.
- `read.md` — this file: project overview, reproducibility notes, and checklist.
- `CODE/` — analysis scripts, notebooks, and modular source code (recommended: `src/`, `notebooks/`, `run_project.py`).
- `DATA/` — raw and processed datasets with provenance and a `README.md` describing sources, access, and licenses.
- `Presentation/` — final slide deck(s), speaker notes, and high-resolution figures.

## Suggested contents (by folder)
- CODE/
	- `src/` — reusable modules and functions.
	- `notebooks/` — exploratory and reproducible notebooks (numbered for workflow: `01_`, `02_`).
	- `requirements.txt` or `environment.yml` — exact environment for reproduction.
	- `run_project.py` or `Makefile` — single-command reproducible pipeline to produce key outputs.
	- `tests/` — basic unit or integration tests for critical functions.
- DATA/
	- `raw/` — original untouched files.
	- `processed/` — cleaned, analysis-ready datasets.
	- `README.md` — data sources, licenses, and steps to regenerate processed data.
	- small sample dataset for public sharing if original data cannot be redistributed.
- Presentation/
	- final slide deck (`.pptx` and `.pdf`).
	- `talk_notes.md` or speaker notes.
	- export-ready figures in `figures/`.

## Reproducibility (recommended quick commands)
1. Create environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r CODE/requirements.txt
```

2. Run the pipeline to reproduce key figures/tables:

```bash
python CODE/run_project.py --output results/
```

Include exact commands above in this `read.md` once `requirements.txt` and `run_project.py` are added.

## Master-level presentation talking points
- Motivation: clear research question, relevance, and gap in the literature.
- Data: provenance, sampling, and ethical considerations.
- Methods: preprocessing pipeline, SQL queries used, analysis models, and validation approach.
- Results: concise numbers, key figures, and uncertainty quantification.
- Discussion: interpretation, limitations, and implications for practice/policy.
- Reproducibility: where to find code/data and how to run the analysis.

## Final checklist for Master quality
- Reproducible environment: `requirements.txt`/`environment.yml` and one reproducible command.
- Clean code: modular `src/`, documented functions, and minimal tests.
- Data transparency: `DATA/README.md` with provenance and licenses.
- Presentation polish: 10–12 slide narrative, speaker notes, and high-quality figures.
- Write-up: one-page abstract and a brief recommendation section.

## Contact
Author: (add name and Durham affiliation here)

