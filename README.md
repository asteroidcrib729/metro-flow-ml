# Metro-Flow-ML

[![CI](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/codeql.yml/badge.svg)](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/codeql.yml)
[![Dependency Security](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/dependency-security.yml/badge.svg)](https://github.com/asteroidcrib729/metro-flow-ml/actions/workflows/dependency-security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

ML-based hourly traffic volume forecasting, interactive geospatial congestion
visualization, and FastAPI REST inference for **I-94 Westbound
(Minneapolis-St. Paul, MN)** using **XGBoost**, **Folium**, `ipywidgets`, and
**FastAPI**.

- **Interactive Map Preview:**
  [Open `visualizations/traffic_map_view.html` in HTMLPreview](https://htmlpreview.github.io/?https://github.com/asteroidcrib729/metro-flow-ml/blob/main/visualizations/traffic_map_view.html)

## Model Benchmarks & Visual Previews

| Metric / Artifact | Verified Result | Details |
| :--- | :--- | :--- |
| **Test $R^2$ Score** | **`96.54%`** (`0.9654`) | `80/20` holdout split (`38,549` train / `9,638` test) |
| **Test RMSE** | **`372` vehicles/hr** | Target range `0 - 7,280` vehicles/hr |
| **Test MAE** | **`218` vehicles/hr** | Deterministic `XGBRegressor` (`n_estimators=1000`, `lr=0.05`) |
| **Cleaned Records** | **`48,187` rows x `12` cols** | `17` exact duplicates removed; `61` holiday / `13,700` weekend rows |
| **Automated Tests** | **`7/7` passing (`unittest`)** | Schema invariants, model R² check, PNG/HTML deliverables, configs |

### Model Evaluation & Feature Importances

![Model Evaluation: Actual vs Predicted and XGBoost Feature Importances](visualizations/model_evaluation.png)

### Interactive Corridor Congestion Map (I-94 Westbound)

![Interactive Corridor Congestion Map Preview](visualizations/traffic_map_preview.png)

> Peak midday Monday simulation (`12:00`, Clear): **Node A (Huron Blvd)** =
> `4,840` (`RED`), **Node B (I-35W Interchange)** = `5,040` (`RED`),
> **Node C (Lowry Hill Tunnel)** = `5,340` (`RED`).

### Traffic Volume Distribution & Hourly Rush-Hour Profile

![Hourly Traffic Volume Distribution](visualizations/traffic_volume_distribution.png)

![Hourly Traffic Volume Profile by Hour of Day](visualizations/hourly_traffic_pattern.png)

## Feature Engineering & Architecture

- **Dataset (`dataset/Metro_Interstate_Traffic_Volume.csv`):** `48,204` raw
  hourly records (`2012-10-02` to `2018-09-30`) from the
  [UCI Metro Interstate Traffic Volume](https://archive.ics.uci.edu/dataset/492/metro+interstate+traffic+volume)
  dataset, loaded with `keep_default_na=False` so literal `"None"` holiday
  entries are preserved accurately.
- **Engineered Features (`11` inputs -> `traffic_volume`):**
  - **Temporal:** `hour` (`0-23`), `month` (`1-12`), `day_of_week` (`0-6`),
    `year`, `is_weekend` (`0/1`), `is_holiday` (`0/1`).
  - **Weather:** `temp` (Kelvin), `rain_1h`, `snow_1h`, `clouds_all`, and
    deterministic `LabelEncoder` `weather_code` (`Clear=0`, `Clouds=1`, ...,
    `Thunderstorm=10`).
- **Pipeline Deliverables:**
  - `metro-flow-ml.ipynb` — End-to-end EDA, feature engineering, XGBoost
    training, `ipywidgets` + Folium dashboard, and FastAPI endpoint.
  - `dataset/traffic_data_cleaned.csv` — Cleaned training table (`48,187 x 12`).
  - `model/traffic_xgboost_model.pkl` — Serialized `XGBRegressor` artifact.
  - `visualizations/` — Exported `.png` figures and `traffic_map_view.html`
    (`Esri.WorldTopoMap` tiles + `280px` popups).
  - `tests/test_project.py` — Automated validation suite (`unittest`).

## Quick Start & API Usage

1. **Install dependencies (Python `3.14.7`):**

   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

2. **Run lint, type checks, and verification tests:**

   ```bash
   ruff check .
   pyrefly check
   python -m unittest discover -s tests -v
   ```

3. **Run the notebook or FastAPI service:**
   - Open `metro-flow-ml.ipynb` with the **Python 3.14.7** kernel and click
     **Run All** to regenerate datasets, model, charts, and the Folium map.
   - To start the REST API (`POST /api/predict-traffic`), set
     `RUN_API_SERVER = True` in the final cell (binds to `127.0.0.1:8000` with
     Pydantic v2 validation).

<details>
<summary>IDE, Python 3.14.7, Pyrefly &amp; Ruff Configuration Details</summary>

- **`.python-version` & `pyproject.toml`:** Pins Python `3.14.7`
  (`requires-python = ">=3.14.7,<3.15"`), core runtime packages, typing stubs
  (`pandas-stubs`, `types-requests`, `types-seaborn`), and `[tool.ruff]` rules.
- **`requirements.txt`:** Uses flexible lower/upper SemVer and CalVer bounds
  frozen from global Python `3.14.7`.
- **`pyrefly.toml`:** Configures `project-includes = ["**/*.py*", "**/*.ipynb"]`
  against the global Python `3.14.7` interpreter and site-packages. Update
  `python-interpreter-path` and `site-package-path` if running on another host,
  or inspect with `pyrefly dump-config`.
- **`.vscode/settings.json` & `.vscode/extensions.json`:** Connects VS Code /
  Antigravity to the system Python `3.14.7` interpreter (`ms-python.python:system`),
  disables Pylance in favor of bundled Pyrefly with notebook sync, configures
  Ruff, and filters unrelated local Jupyter kernels.
- **Standalone Jupyter UI (optional):** Run `python -m pip install notebook`
  followed by `python -m notebook metro-flow-ml.ipynb` if launching outside VS
  Code.

</details>

## Security & Repository Governance

- **Security Policy:** See [SECURITY.md](SECURITY.md) for private
  vulnerability reporting and disclosure timelines.
- **Automated Security Workflows:**
  - `.github/workflows/codeql.yml` — CodeQL static analysis (`python`,
    `actions`)
  - `.github/workflows/code-scanning.yml` — Ruff security (`S`) & Bandit SARIF
    uploads
  - `.github/workflows/dependency-security.yml` — `pip-audit` CVE scanning &
    PR Dependency Review
  - `.github/workflows/security-review.yml` — `zizmor` workflow audit, Bandit
    review, and governance checks
  - `.github/workflows/secret-scanning.yml` — Full-history Gitleaks secret
    scanning
  - `.github/dependabot.yml` — Weekly automated `pip` and `github-actions`
    updates
- **Contributing & Standards:** See [CONTRIBUTING.md](CONTRIBUTING.md),
  [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and `.editorconfig`.

## License

This project is licensed under the [MIT License](LICENSE).
