# A Primer on Uncertainty Quantification in Machine Learning and Finance

Course materials for an introduction to uncertainty quantification (UQ), with a
particular focus on machine learning and quantitative finance. The repository
combines a slide deck with three guided Python workshops that move from modelling
assumptions to practical uncertainty-aware decisions.

The course is designed for students and practitioners who are comfortable with
basic probability, finance and Python. Its central idea is that a model should not
only produce a prediction: it should also communicate what is known, what is
uncertain and how that uncertainty affects a decision.

## Course content

The [slide deck](slides/uq_workshop_upc.pdf) introduces:

- the nature and sources of uncertainty;
- foundations and common methods for uncertainty quantification;
- uncertainty in machine-learning models;
- applications to forecasting, risk and derivative pricing;
- evidence theory as an alternative framework for representing partial belief,
  conflict and ignorance.

The practical component contains three self-contained workshops. They use
synthetic data generated inside the notebooks, so no datasets or API keys are
required.

| Workshop | Main topics |
| --- | --- |
| [1. GARCH and conformal prediction](workshops/01_garch_conformal.ipynb) | GARCH(1,1) volatility forecasts, fixed and rolling conformal intervals, adaptive conformal inference and market-regime changes. |
| [2. Uncertain volatility](workshops/02_uncertain_volatility.ipynb) | Bull call spreads, Black--Scholes pricing, parameter uncertainty and robust bounds from the uncertain-volatility model. |
| [3. Evidence theory in finance](workshops/03_evidence_theory_finance.ipynb) | Financial-distress classification, model ensembles, Dempster--Shafer combination, belief and plausibility, conflict, ignorance and abstention. |

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── slides/
│   ├── uq_workshop_upc.pdf       # Ready-to-use presentation
│   ├── uq_workshop_upc.tex       # Beamer source
│   └── assets/                   # Images and institutional logos
├── workshops/
│   ├── 01_garch_conformal.ipynb
│   ├── 02_uncertain_volatility.ipynb
│   └── 03_evidence_theory_finance.ipynb
└── LICENSE
```

## Getting started

Python 3.11 or newer is recommended; the current environment has been validated
with Python 3.14.7. Create an isolated environment from the repository root and
install the pinned dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On Windows, activate the environment with `.venv\Scripts\activate` instead.

Start JupyterLab and open the notebooks in numerical order:

```bash
jupyter lab workshops
```

Every notebook already includes its expected outputs. To reproduce the results,
restart the kernel and run all cells from top to bottom. Fixed random seeds are
used where simulations or model fitting require randomness.

## Rebuilding the slides

The compiled PDF is included, so a LaTeX installation is only needed when editing
the presentation. With a TeX distribution that includes Beamer and `latexmk`:

```bash
cd slides
latexmk -pdf uq_workshop_upc.tex
```

LaTeX's temporary build files are ignored by Git; the source, assets and compiled
PDF remain versioned course material.

## Extending the course

The current layout separates teaching material by purpose: presentation sources
belong in `slides/`, while executable exercises belong in `workshops/`. When a
workshop gains external data or shared Python utilities, place those in dedicated
`data/` or `src/` directories and document the change here. Add any new direct
Python dependency to `requirements.txt`.

## License

This project is distributed under the [MIT License](LICENSE).
