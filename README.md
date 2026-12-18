# SBEG201 Final Project – P10: Industrial Retort, Rack Geometry and Product Lethality
Team: <number> · Members: <names + GitHub handles>

**Research question:** Does rack geometry change minimum product F0, not just medium-temperature uniformity?

- Physics: 1D cylinder conduction driven by each measured local temperature, F0 = ∫10^((T−121.1)/10) dt
- ML: Gaussian-process map of the F0 field with uncertainty
- Split: by complete runs (plus leave-one-rack-design-out)

## Setup
```bash
pip install -r requirements.txt && pip install -e .
pytest -q                      # automated solver test (must pass, error < 2 %)
python scripts/make_figures.py # reproduces figures into figures/
```
Data: see `data/README.md`. Report and IEEE manuscript PDFs go in `docs/`.

## Structure
`src/retort/` solver, lethality, data loader · `tests/` · `notebooks/` ML + analysis · `scripts/` figure reproduction · `docs/` PDFs

## AI-tool disclosure
(State how AI assistants were used, as required.)
## Citations
Dataset DOI 10.17632/drrk66bhk9.1 · Datta, Heat and Mass Transfer: A Biological Context, 2nd ed.
