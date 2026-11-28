# Project Title (TBD)

> One-sentence pitch: what problem this solves and for whom.

## 1. Problem
- **User / decision:**
- **Target variable:**
- **Success metric & baseline:**

## 2. Data
- Sources, licence, time span, update frequency.

## 3. Approach
- Pipeline overview (add architecture diagram in `docs/`).

## 4. Results
- Headline metric vs baseline, key charts.

## 5. Limitations & next steps

## Repo structure
```
data/        raw/ interim/ processed/ external/   (not tracked by git)
notebooks/   numbered notebooks, one purpose each
src/         reusable pipeline code imported by notebooks
tests/       pytest tests
configs/     YAML configs (paths, params)
models/      saved model artefacts (not tracked)
reports/     figures and write-ups
docs/        blueprint, decision log, diagrams
```

## Setup
```bash
python -m venv .venv && source .venv/bin/activate   # or: uv venv
pip install -r requirements.txt
```
