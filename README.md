<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Wind Turbine Blade Optimization (@TheComputationalCore)                    -->
<!--  Physics-Informed ML Surrogate & Digital Twin Structural Analysis           -->
<!--  Dual-Theme Vector Architecture (Auto-adapts to Dark & Light Mode)          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assests/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assests/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Wind Turbine Blade Optimization — Physics-Informed ML Surrogate & Digital Twin" />
</picture>

<p align="center">
  <a href="https://github.com/TheComputationalCore/WindTurbineBladeOptimization/actions/workflows/python-app.yml">
    <img src="https://github.com/TheComputationalCore/WindTurbineBladeOptimization/actions/workflows/python-app.yml/badge.svg?branch=main" alt="CI Build Status" />
  </a>
</p>

<p align="center">
  <a href="https://windturbinebladeoptimization.onrender.com"><strong>🌐 Live Digital Twin App</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/TECHNICAL_REPORT.md"><strong>📘 Technical Report</strong></a>
  &nbsp;·&nbsp;
  <code>Python 3.10</code>
  &nbsp;·&nbsp;
  <code>RandomForestRegressor</code>
  &nbsp;·&nbsp;
  <code>Black Formatted</code>
  &nbsp;·&nbsp;
  <a href="LICENSE"><code>MIT License</code></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assests/ticker-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assests/ticker-light.svg" />
    <img src="assets/ticker-dark.svg" width="880" alt="Animated Structural Surrogate Ticker" />
  </picture>
</p>

<p align="center">
  <em>Physics-informed machine learning surrogate system predicting <strong>structural deformation, Von Mises stress, strain, factor of safety, fatigue life, and cumulative damage</strong> of composite wind turbine blades—operationalizing ANSYS finite element simulation workflows into real-time digital twin inference.</em>
</p>

> [!NOTE]
> **Live Cloud Deployment:** Accessible at [`windturbinebladeoptimization.onrender.com`](https://windturbinebladeoptimization.onrender.com). Hosted on Render's free tier—initial requests after idle periods may take **~30 seconds** while the container spins up.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  ENGINEERING OVERVIEW & ANSYS ORIGIN                                        -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🌬️ Executive Overview & Engineering Provenance

Full-scale 3D Finite Element Analysis (FEA) of wind turbine blades under coupled aerodynamic pressure, centrifugal loading, and cyclic fatigue is computationally expensive for real-time design exploration or digital twin telemetry.

Grounded in my undergraduate mechanical engineering research—**"Analysis of Wind Turbine Blade Using ANSYS Software"**—this platform replaces iterative solver bottlenecks with a modular **Multi-Output Random Forest Surrogate Pipeline**:

* **Physics-Constrained Synthetic Data Engine (`data_generation.py`):** Generates deterministic, seeded (`--seed 42`) structural datasets capturing coupled load, pressure, vibration, and material response across `5,000` design points.
* **Multi-Target Structural Surrogate (`train.py`):** Trains and serializes (`joblib`) Random Forest regressors predicting six coupled structural integrity metrics simultaneously.
* **Automated Scientific Diagnostic Suite (`visualization.py`):** Generates high-resolution statistical and engineering validation plots (distributions, correlation matrices, feature importances, parity curves, and residual histograms) under `reports/figures/`.
* **Interactive Digital Twin Web Application (`app.py`):** Delivers real-time structural predictions and safety evaluations via a responsive Flask interface.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SURROGATE PIPELINE & STRUCTURAL TARGETS                                    -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## ⚙️ Surrogate Modeling Architecture

```mermaid
flowchart LR
    ANSYS[ANSYS Structural Mechanics<br/>Domain Priors] --> GEN[Synthetic Data Engine<br/>data_generation.py]
    GEN --> CSV[(synthetic_data/<br/>N = 5,000, seed = 42)]
    CSV --> TRAIN[Multi-Output RF Training<br/>train.py]
    TRAIN --> MODEL[(models/<br/>joblib artifacts)]
    TRAIN --> VIZ[Scientific Plotting Suite<br/>visualization.py]
    VIZ --> FIGS[reports/figures/<br/>6 Diagnostic Charts]
    MODEL --> FLASK[Flask Digital Twin App<br/>app.py]
    FLASK --> UI[Interactive Browser UI<br/>6 Structural Outputs]
```

### Predicted Structural & Fatigue Targets

| Target Variable | Physical Domain | Engineering Significance |
| :--- | :--- | :--- |
| **Deformation ($\delta$)** | Structural Stiffness | Tip and spanwise deflection under aerodynamic pressure; governs tower clearance constraints. |
| **Stress ($\sigma$)** | Material Strength | Peak Von Mises / bending stress concentration near the blade root transition zone. |
| **Strain ($\varepsilon$)** | Elastic Response | Local material elongation relative to composite/alloy yield limits. |
| **Factor of Safety ($FoS$)** | Design Margin | Ratio of allowable material strength to peak operational stress ($FoS > 1.0$ required). |
| **Fatigue Life ($N_f$)** | Cyclic Durability | Estimated load cycles to crack initiation under fluctuating wind shear and gust spectra. |
| **Damage Index ($D$)** | Cumulative Degradation | Miner's rule cumulative fatigue damage fraction ($D \ge 1.0$ indicates failure threshold). |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  INTERFACE WALKTHROUGH (ALL 3 SCREENSHOTS)                                  -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🖥 Digital Twin Application Showcase

<table>
  <tr>
    <td width="33.3%" align="center" valign="top">
      <strong>🏠 Digital Twin Dashboard</strong><br />
      <sub>System overview &amp; operational workspace</sub><br /><br />
      <img src="screenshots/dashboard.png" alt="Dashboard" width="100%" />
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>🔢 Blade Load &amp; Geometry Input</strong><br />
      <sub>Interactive parameter entry form</sub><br /><br />
      <img src="screenshots/enter_input.png" alt="Input Form" width="100%" />
    </td>
    <td width="33.3%" align="center" valign="top">
      <strong>📊 Multi-Target Structural Output</strong><br />
      <sub>Real-time deformation, stress &amp; fatigue readout</sub><br /><br />
      <img src="screenshots/result.png" alt="Prediction Output" width="100%" />
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SCIENTIFIC VISUALIZATION SUITE (ALL 6 GENERATED PLOTS)                     -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 📊 Scientific Visualization & Validation Suite

All diagnostic charts are automatically generated into `reports/figures/` via `python -m src.windturbine.visualization`:

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Input Feature Distributions</strong><br />
      <sub>Sampling coverage across aerodynamic &amp; material parameters</sub><br /><br />
      <img src="reports/figures/input_distributions.png" alt="Input distributions" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Multi-Variable Correlation Heatmap</strong><br />
      <sub>Coupled physical dependencies across inputs &amp; responses</sub><br /><br />
      <img src="reports/figures/correlation_heatmap.png" alt="Correlation heatmap" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Engineering Scatter Relationships</strong><br />
      <sub>Non-linear structural response trajectories</sub><br /><br />
      <img src="reports/figures/scatter_relations.png" alt="Scatter relationships" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Tree-Based Feature Importance</strong><br />
      <sub>Dominant physical drivers of blade stress &amp; fatigue</sub><br /><br />
      <img src="reports/figures/feature_importance.png" alt="Feature importance" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>Actual vs. Predicted Parity Curves</strong><br />
      <sub>Surrogate accuracy across structural targets</sub><br /><br />
      <img src="reports/figures/actual_vs_predicted.png" alt="Actual vs Predicted" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Residual Error Histograms</strong><br />
      <sub>Zero-centered error distribution &amp; variance diagnostics</sub><br /><br />
      <img src="reports/figures/residual_histograms.png" alt="Residual histograms" width="100%" />
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  TECHNOLOGY STACK & REPOSITORY ARCHITECTURE                                 -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧰 Technology Stack

| Layer / Domain | Technology & Tooling |
| :--- | :--- |
| **Core Language & Runtime** | Python 3.10 |
| **Machine Learning & Numerics** | scikit-learn (`RandomForestRegressor`), NumPy, Pandas, `joblib` |
| **Scientific Visualization** | Matplotlib, Seaborn |
| **Web Serving & Frontend** | Flask, HTML5 / CSS3 |
| **Quality Assurance & CI** | `pytest`, `black` code formatting, GitHub Actions (`python-app.yml`) |
| **Cloud Hosting** | Render.com |

## 📁 Repository Architecture

```text
WindTurbineBladeOptimization/
├── .github/workflows/
│   └── python-app.yml              # Automated pytest & code quality CI pipeline
├── assets/
│   ├── banner-dark.svg             # Animated dark-mode rotor & FEA stress banner
│   ├── banner-light.svg            # Animated light-mode rotor & FEA stress banner
│   ├── ticker-dark.svg             # Animated dark-mode capability ticker
│   └── ticker-light.svg            # Animated light-mode capability ticker
├── docs/
│   └── TECHNICAL_REPORT.md         # Full engineering & ML surrogate report
├── models/                         # Serialized Random Forest joblib artifacts
├── reports/
│   └── figures/                    # Auto-generated scientific validation charts
├── screenshots/
│   ├── dashboard.png               # Digital twin home dashboard
│   ├── enter_input.png             # Structural parameter input form
│   └── result.png                  # Multi-target prediction results view
├── src/
│   └── windturbine/
│       ├── data_generation.py      # Seeded physics-informed dataset generator
│       ├── train.py                # Model training, evaluation & serialization
│       ├── visualization.py        # Automated 6-chart diagnostic plotting suite
│       └── app.py                  # Flask web server & inference routes
├── synthetic_data/                 # Generated CSV datasets
├── tests/                          # Automated unit & integration test suite
├── requirements.txt                # Python runtime dependencies
└── LICENSE                         # MIT License
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  REPRODUCE & RUN LOCALLY                                                    -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🧪 Local Setup & Reproducible Execution

### 1. Clone & Configure Virtual Environment

```bash
git clone [https://github.com/TheComputationalCore/WindTurbineBladeOptimization.git](https://github.com/TheComputationalCore/WindTurbineBladeOptimization.git)
cd WindTurbineBladeOptimization

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Execute End-to-End Surrogate Pipeline

```bash
# 1. Generate deterministic structural dataset (5,000 samples, seed 42)
python -m src.windturbine.data_generation --n 5000 --seed 42

# 2. Train and serialize multi-output Random Forest models
python -m src.windturbine.train

# 3. Generate all 6 scientific validation plots under reports/figures/
python -m src.windturbine.visualization

# 4. Launch the Flask digital twin web application
python -m src.windturbine.app
```

### 3. Run Automated Test Suite

```bash
pytest -q
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  PROVENANCE, AUTHOR & LICENSE                                               -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🎓 Engineering Provenance & Acknowledgements

This system is inspired by and directly extends my undergraduate mechanical engineering research project, **"Analysis of Wind Turbine Blade Using ANSYS Software"**, bridging classical finite element structural mechanics with modern machine learning surrogate modeling for rapid engineering iteration.

---

<p align="center">
  <strong>MIT License</strong> © 2025–2026 <a href="https://github.com/TheComputationalCore"><strong>Dinesh Chandra (@TheComputationalCore)</strong></a> · <a href="https://www.youtube.com/@TheComputationalCore">YouTube</a><br />
  <sub>AI × Simulation × Digital Twins × Computational Engineering</sub>
</p>
