<div align="center">

# Spruce Budworm & Balsam Fir Forest Outbreak Dynamics

**Bifurcation Analysis, Fast–Slow Simulation, Management Scenarios, and Comparison with Field Observations**

[![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Radau%20Implicit%20ODE-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![LaTeX](https://img.shields.io/badge/LaTeX-Report%20%26%20Beamer-008080?style=flat-square&logo=latex&logoColor=white)](report/main.tex)
[![Dataset](https://img.shields.io/badge/Dryad%20DOI-10.5061%2Fdryad.t175g-40B5A4?style=flat-square)](https://doi.org/10.5061/dryad.t175g)
[![Checks](https://img.shields.io/badge/Notebook%20checks-10%2F10-2EA44F?style=flat-square)](source/spruce_budworm_simulation.ipynb)
[![Institution](https://img.shields.io/badge/VNU--HUS-Applied%20Mathematics-0A4D8C?style=flat-square)](https://hus.vnu.edu.vn/)

<p>
  <a href="#01--project-overview">01 Overview</a> •
  <a href="#02--research-methodology">02 Methodology</a> •
  <a href="#03--experiments--results">03 Results</a> •
  <a href="#04--quick-start">04 Quick Start</a> •
  <a href="#05--dataset">05 Dataset</a> •
  <a href="#06--project-structure">06 Structure</a> •
  <a href="#07--team--references">07 Team &amp; References</a>
</p>

</div>

---

<table>
  <tr>
    <td align="center" width="25%"><strong>47.95 yr</strong><br/><sub>Mean Gap Between Simulated Peaks</sub></td>
    <td align="center" width="25%"><strong>181.6×</strong><br/><sub>Smaller B/S Deviation with Radau in the Solver Test</sub></td>
    <td align="center" width="25%"><strong>0.6616 larvae/branch</strong><br/><sub>Peak in the 5% Thinning Scenario</sub></td>
    <td align="center" width="25%"><strong>98.6–99.7% drop</strong><br/><sub>Selected Dryad Decline Segments</sub></td>
  </tr>
</table>

---

## 01 · Project Overview

This applied mathematics project studies how eastern spruce budworm (*Choristoneura fumiferana*) outbreaks develop and subside in balsam fir (*Abies balsamea*) forests. The simulations build on [Ludwig, Jones & Holling (1978)](docs/ludwig.pdf) and compare selected declines with field observations from New Brunswick, Canada. [Royama et al. dataset](https://doi.org/10.5061/dryad.t175g)

### Core Research Objectives

1. **Qualitative Fast-Variable Analysis:** Derive non-dimensional equilibria, linear stability conditions, saddle-node fold curves, the cusp catastrophe point, and hysteresis loops for budworm density under Holling Type III avian predation.
2. **Slow Forest–Foliage Coupling:** Integrate budworm dynamics with branch surface area and foliage energy reserves to compare forest outcomes and simulate repeated outbreaks. The high-density energy approximation gives the reference boundary $M = 0.2500$.
3. **Management Scenarios:** Compare an untreated run, a fixed spraying window, and two thinning rates using the same initial forest state.
4. **Field Comparison:** Process five Dryad workbooks for three forest plots (`1981–1993`) and compare selected field declines with the first simulated outbreak.

### Three-Level Modeling Progression

| Level | Information Basis | Role in This Study |
| :--- | :--- | :--- |
| **Level I** | Qualitative ecological mechanisms | Formulate ODE structure, fast–slow timescale separation, equilibria, and cusp catastrophe geometry |
| **Level II** | Expert biological order-of-magnitude bounds | Estimate plausible ranges for dimensionless groups $(Q, R, M)$ and verify bistability |
| **Level III** | Empirical New Brunswick field & simulator parameters | Run numerical experiments, compare interventions, and put simulated and observed densities on a common scale |

---

## 02 · Research Methodology

### Fast–Slow Feedback Architecture

Because budworm intrinsic growth ($r_B = 1.5200\text{ year}^{-1}$) operates **16× faster** than forest branch regrowth ($r_S = 0.0950\text{ year}^{-1}$), the ecosystem naturally splits into one fast variable ($B$) and two slow forest state variables ($S, E$):

```mermaid
flowchart LR
    B["Fast Variable: Budworm B(t)<br/>(larvae/acre)"]
    S["Slow Variable: Branch Area S(t)<br/>(branches/acre)"]
    E["Slow Variable: Foliage Energy E(t)<br/>(dimensionless, 0..1)"]
    P["Avian Predation<br/>Holling Type III"]
    C1["Spraying Control<br/>-h(t) B"]
    C2["Thinning Control<br/>-u_S S"]

    S -->|"Expands carrying capacity K_B & alpha"| B
    E -->|"Sustains branch growth & foliage quality"| S
    B -->|"Defoliation depletes reserve (-P B/S)"| E
    P -->|"Saturating predation at low/mid density"| B
    C1 -.->|"Suppresses B short-term"| B
    C2 -.->|"Keeps S below critical S_up"| S
```

### Mathematical Formulation

#### 1. Non-Dimensional Fast Budworm Model (Fixed Forest State)

Scaling budworm density by $\mu = B/\alpha$ and time by $\tau = (\beta/\alpha)t$ reduces the fast subsystem to two dimensionless control parameters, $R = \alpha r_B/\beta$ and $Q = K_B/\alpha$:

$$\frac{d\mu}{d\tau} = R\mu\left(1 - \frac{\mu}{Q}\right) - \frac{\mu^2}{1 + \mu^2}$$

Saddle-node fold curves are parameterized for $\mu > 1$ by:

$$Q(\mu) = \frac{2\mu^3}{\mu^2 - 1}, \qquad R(\mu) = \frac{2\mu^3}{(1 + \mu^2)^2}, \qquad (Q_{\text{cusp}}, R_{\text{cusp}}) = \left(3\sqrt{3},\; \frac{3\sqrt{3}}{8}\right) \approx (5.1962,\; 0.6495).$$

#### 2. Coupled Fast–Slow $(B, S, E)$ System with Management Controls

The baseline coupled ODE system incorporating insecticide mortality $h(t)$ and proportional branch thinning $u_S$ is:

$$\begin{aligned}
\frac{dB}{dt} &= r_B B\left(1 - \frac{B}{K'S}\right) - \beta\frac{B^2}{(\alpha'S)^2 + B^2} - h(t)B, \\
\frac{dS}{dt} &= r_S S\left(1 - \frac{S K_E}{E K_S}\right) - u_S S, \\
\frac{dE}{dt} &= r_E E\left(1 - \frac{E}{K_E}\right) - P\frac{B}{S}.
\end{aligned}$$

To simulate continuous multi-decade regeneration without hitting $E \le 0$, the extended system introduces a foliage-depletion factor $f(E) = \dfrac{E^2}{T_E^2 + E^2}$ into $K_B(S, E) = K'S f(E)$, $\alpha(S, E) = \alpha'S f(E)$, and foliage consumption $P'(B/S)f(E)$, preserving constant $Q = K'/\alpha'$ while allowing $R(S, E) = \dfrac{\alpha' r_B}{\beta} S f(E)$ to sweep across both fold thresholds.

#### 3. Key Analytical Thresholds (Level III Parameters)

| Derived Metric | Formula | Level III Value | Ecological Meaning |
| :--- | :--- | :---: | :--- |
| Carrying-capacity ratio $Q$ | $K' / \alpha'$ | `301.8018` | Far above $Q_{\text{cusp}} = 5.1962 \implies$ strong hysteresis |
| Stress ratio $M$ | $P K' / (r_E K_E)$ | `0.7101` | Above the high-density energy-balance reference of $0.2500$ |
| Upper / lower fold thresholds | $R_{\text{up}},\; R_{\text{down}}$ | `0.5017` / `0.0133` | Hysteresis band width `0.4884` |
| Outbreak branch threshold $S_{\text{up}}$ | $R_{\text{up}}\beta / (\alpha' r_B)$ | `12,844.9077 branches/acre` | Untreated fast-subsystem threshold at `50.4910%` of $K_S$ |
| Critical thinning rate $u_{S,\text{crit}}$ | $r_S(1 - S_{\text{up}}/K_S)$ | `0.0470 year⁻¹` | Theoretical rate that places the branch-area equilibrium at $S_{\text{up}}$ when $E=K_E$ |

> **Numerical Integration Choice:** The coupled scenarios use SciPy's 5th-order implicit Runge–Kutta solver **`Radau`** (`rtol=1e-7`, `atol=1e-9`) with terminal event detection at $E = 0.0100$ for the single-cohort baseline model. Against a tight reference (`rtol=1e-9`, `atol=1e-11`), `Radau` gives smaller maximum deviations in this scenario. For $B/S$, the deviations are `8.4258e-07` with Radau and `1.5304e-04` with RK45.

---

## 03 · Experiments & Results

All simulations and statistical diagnostics are executed end-to-end inside [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb), producing **7 experiment figures at 300 DPI** and **8 quantitative CSV tables** standardized to 4 decimal places.

### Visual Highlights

<table>
  <tr>
    <td align="center" width="50%">
      <img src="source/outputs/figures/basins_of_attraction.png" alt="Dual Basins of Attraction" width="100%"/><br/>
      <sub><strong>Fig. 1 — Dual Basins of Attraction (R = 0.5, Q = 10):</strong> The zero-density trajectory remains at zero. Six positive starting densities approach the low or high equilibrium.</sub>
    </td>
    <td align="center" width="50%">
      <img src="source/outputs/figures/numerical_hysteresis_loop.png" alt="Dynamic Hysteresis Loop" width="100%"/><br/>
      <sub><strong>Fig. 2 — Dynamic Hysteresis Verification:</strong> At Q = 10, the rising and falling sweeps pass μ = 2.5 at R = 0.5835 and 0.3555, respectively.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="source/outputs/figures/forest_budworm_time_series.png" alt="3D Time Series around M = 0.25" width="100%"/><br/>
      <sub><strong>Fig. 3 — Survival vs. Collapse Regimes:</strong> Coexistence for M = 0.2003 vs. collapse at years 27.49 and 41.76 for M = 0.7101.</sub>
    </td>
    <td align="center" width="50%">
      <img src="source/outputs/figures/outbreak_cycle_phase_portrait.png" alt="Outbreak Cycle and Phase Portrait" width="100%"/><br/>
      <sub><strong>Fig. 4 — Repeated Outbreaks:</strong> Each marked peak follows an upward crossing of R and precedes a downward crossing. The mean observed gap is 47.9500 years.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="source/outputs/figures/management_scenarios_comparison.png" alt="Management Interventions Comparison" width="100%"/><br/>
      <sub><strong>Fig. 5 — Control Policy Stress Test:</strong> The spraying run reaches the foliage stop later. The 5% thinning run stays below the untreated branch-area threshold over 70 years.</sub>
    </td>
    <td align="center" width="50%">
      <img src="source/outputs/figures/model_vs_dryad_validation.png" alt="Comparison of simulated and observed declines" width="100%"/><br/>
      <sub><strong>Fig. 6 — Dryad Comparison:</strong> The selected field starts exceed the first simulated peak (165.5817 individuals/m² of branch surface). The normalized curves compare the pace of decline.</sub>
    </td>
  </tr>
</table>

### Management Strategy Comparison (70-Year Horizon, Level III $M = 0.7101$)

| Management Strategy | End Year | Peak $B/S$ (`larvae/branch`) | Max $S$ (`branches/acre`) | Final $E$ | Outcome |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **No intervention** ($h = 0,\; u_S = 0$) | `27.4946` | `406.8602` | `18,334.4855` | `0.0100` | Forest collapse |
| **Insecticide spraying** ($h = 1.1000\text{ yr}^{-1}$, yr 24–44) | `46.7378` | `407.4922` | `19,696.7274` | `0.0100` | Forest collapse (`2.74 yr` post-stop) |
| **Light thinning** ($u_S = 0.0300 < u_{S,\text{crit}}$) | `45.0987` | `394.2866` | `14,926.4988` | `0.0100` | Delayed forest collapse |
| **Threshold thinning** ($u_S = 0.0500 > u_{S,\text{crit}}$) | `70.0000` | `0.6616` | `11,345.9573` | `0.9986` | Reaches year 70 |

The four runs share the same initial state and stop if foliage energy reaches $E=0.01$. Under the selected spraying schedule, this happens 2.7378 years after spraying ends. The 5% thinning scenario remains below the untreated branch-area threshold, with $E=0.9986$ at the end of the 70-year simulation.

### Comparison with Dryad Field Plots (`1981–1993`)

| Field Series | Years | Density at Selected Start (`individuals/m²`) | Final Density (`individuals/m²`) | Collapse Drop (`%`) | Shape MAE | Shape RMSE | $\log_{10}$ RMSE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Plot 1 (`1985–1989`)** | `5` | `993.3800` | `2.9600` | `99.7020%` | `0.1017` | `0.1293` | `0.7977` |
| **Plot 2 (`1986–1990`)** | `5` | `203.8800` | `1.5600` | `99.2348%` | `0.1031` | `0.1209` | `0.7903` |
| **Plot 3 (`1991–1993`)** | `3` | `298.7000` | `4.1900` | `98.5973%` | `0.1745` | `0.2338` | `0.6052` |

<details>
<summary><strong>View the 10 notebook checks</strong></summary>

| # | Verification Module | Status | Key Verified Metric |
| :-: | :--- | :-: | :--- |
| 1 | 1D equilibria & derivative stability ($R=0.5, Q=10$) | `PASS` | $\max\|f(\mu^*)\| = 2.4425 \times 10^{-15}$ |
| 2 | Dual basins of attraction (7 initial densities) | `PASS` | Maximum endpoint deviation $= 2.6645 \times 10^{-15}$ |
| 3 | Bifurcation thresholds & cusp coordinates | `PASS` | $Q=10$: $R_{\text{down}}=0.3840,\; R_{\text{up}}=0.5595$ |
| 4 | Dynamic ODE hysteresis sweep | `PASS` | Crosses $\mu=2.5$ at $R=0.5835$ on the way up and $0.3555$ on the way down |
| 5 | Stiff ODE solver benchmark (`RK45` vs. `Radau`) | `PASS` | `Radau` deviation from reference on $B/S$ is `8.4258e-07` |
| 6 | Baseline regimes around $M = 0.2500$ | `PASS` | Coexistence ($M=0.2003$) vs. collapse yr `27.49` / `41.76` |
| 7 | Three peaks in the extended 130-year simulation | `PASS` | All three peaks follow the expected crossing order. Mean gap `47.9500 yr` |
| 8 | 4-policy control stress test (spraying & thinning) | `PASS` | Threshold thinning sustains $B/S \le 0.6616,\; E = 0.9986$ |
| 9 | Raw Dryad Excel ETL pipeline (5 workbooks) | `PASS` | 21 density records + 17 mortality records exported cleanly |
| 10 | Alignment and difference calculations for observed declines | `PASS` | Three aligned segments. Observed declines range from `98.5973%` to `99.7020%` |

</details>

The last two checks confirm that the Dryad data were processed and the comparison metrics could be calculated. The magnitude and shape differences in the table describe the fit over the selected intervals.

> For complete CSV schemas, column definitions, and descriptions of all generated figures, see [`source/README.md`](source/README.md).

---

## 04 · Quick Start

### Prerequisites

- **Python `3.14`** with `venv` and `pip` (tested on 3.14.4)
- **TeX Live** (`pdflatex`, `latexmk`, `biber`) *(optional, only required to compile the LaTeX report or slides)*

### 1. Clone and Set Up the Python Environment

```bash
git clone git@github.com:vutiendat2302/spruce_budworm.git
cd spruce_budworm

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r source/requirements.txt
```

Pinned dependencies in [`source/requirements.txt`](source/requirements.txt): `numpy==2.5.5`, `scipy==1.18.1`, `pandas==3.1.1`, `matplotlib==3.11.2`, `openpyxl==3.1.5`, `ipykernel==7.4.0`.

### 2. Run the Simulation Notebook

1. Open [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb) in **VS Code** or **Jupyter Lab**.
2. Select the project virtual environment kernel: **`.venv/bin/python`**.
3. Click **Run All**.

The notebook automatically resolves paths whether launched from the repository root or inside `source/`, reads all 5 raw Excel workbooks in `source/data/raw/`, regenerates the **2 processed datasets**, **8 quantitative tables**, and **7 300-DPI experiment figures**, and summarizes which checks met their criteria in section 2.10.

### 3. Build the LaTeX Report & Presentation *(Optional)*

```bash
# Compile full technical report -> report/build/main.pdf
(cd report && latexmk -pdf -outdir=build main.tex)

# Compile Beamer presentation -> slide/build/main.pdf
(cd slide && latexmk -pdf -outdir=build main.tex)
```

---

## 05 · Dataset

Empirical observations are sourced from the 14-year spruce budworm population study in New Brunswick, Canada published by **Royama et al. (2017)** on the **Dryad Digital Repository** ([DOI: 10.5061/dryad.t175g](https://doi.org/10.5061/dryad.t175g)).

### Raw Excel Workbooks (`source/data/raw/` — Read-Only)

| File | Coverage | Measured Ecological Quantities |
| :--- | :--- | :--- |
| `NumericalData_Fig2.xlsx` | Plot 1 (`1981–1989`) | Seasonal postdiapause-to-pupal-exuviae series and egg densities (`individuals / m² branch`) |
| `NumericalData_Fig3.xlsx` | Plot 2 (`1986–1991`), Plot 3 (`1988–1993`) | Seasonal postdiapause-to-pupal-exuviae series and egg densities across collapse plots |
| `NumericalData_Fig11.xlsx` | Plot 1 (`1981–1988`) | Realized seasonal survivorship curves (`%` of initial cohort) |
| `NumericalData_Fig12.xlsx` | Plot 2 (`1986–1988`), Plot 3 (`1988–1993`) | Realized seasonal survivorship curves for Plots 2 & 3 |
| `NumericalData_Fig15.xlsx` | Plots 1–3 (`1985–1992`) | Separate survivorship under **parasitism** and **disease** |

### Cleaning Protocol & Unit Harmonization

- **Automated ETL (`source/data/processed/`):** Multi-row headers are parsed programmatically without altering raw files. Postdiapause larval series are strictly separated from egg counts to generate [`dryad_annual_density.csv`](source/data/processed/dryad_annual_density.csv) (`21` plot-year records) and [`dryad_mortality_summary.csv`](source/data/processed/dryad_mortality_summary.csv) (`17` plot-year records).
- **Branch-area conversion.** Ludwig et al. (1978, p. 326) use about $0.9290$ m² of surface area per standard branch. Dividing $B/S$ by this area gives the first simulated peak of **165.5817 individuals/m²**. The converted capacity parameter $K'$ is **360.5912 individuals/m²**.
- **Scope of the comparison.** Year 0 is 1985, 1986, and 1991 for Plots 1–3, respectively. The Plot 3 starting year captures a local peak before the selected decline. Models and observations are aligned at year 0 to compare relative density. The model retains about 16% of its peak at year 4, while Plots 1 and 2 retain under 1%. The laboratory and cause-specific series provide additional context about survival and mortality mechanisms. [Royama et al. dataset and usage notes](https://doi.org/10.5061/dryad.t175g)

---

## 06 · Project Structure

```text
spruce_budworm/
├── README.md                                        # Executive project showcase (this file)
├── .gitignore                                       # Rules excluding .venv/, LaTeX builds, temp/OS files
├── docs/                                            # Reference literature & experimental design specs
│   ├── ke_hoach_thuc_nghiem_spruce_budworm.md       # Testing & validation protocol aligned with Report §2.3
│   ├── ludwig.pdf                                   # Original Ludwig, Jones & Holling (1978) paper
│   └── *.pdf                                        # Supporting ecological & budworm dynamics literature
├── report/                                          # LaTeX source for the formal academic report
│   ├── main.tex                                     # Root document configuration, title page & ToC
│   ├── symbols.tex                                  # Nomenclature, abbreviations & technical glossary
│   ├── reference.bib / reference.tex                # BibLaTeX bibliography (IEEE style)
│   ├── chapters/                                    # Modular chapter files (Ch. 1, §2.1–2.3, Ch. 3)
│   └── pictures/                                    # Report figures (background & qualitative analysis)
├── slide/                                           # LaTeX Beamer source for presentation slides
│   ├── main.tex                                     # Presentation root document
│   ├── introduction.tex, step1.tex .. step5.tex     # Modular slide decks
│   └── images/                                      # Presentation visual assets
└── source/                                          # Reproducible simulation, data & results workspace
    ├── README.md                                    # Detailed technical documentation (schemas & figures)
    ├── requirements.txt                             # Pinned Python package versions
    ├── spruce_budworm_simulation.ipynb              # Qualitative figures, numerical experiments, and field comparison
    ├── data/
    │   ├── raw/                                     # 5 original Dryad Excel workbooks (read-only)
    │   └── processed/                               # 2 cleaned CSV tables (4-decimal standard)
    └── outputs/
        ├── tables/                                  # 8 quantitative verification & simulation CSVs
        └── figures/                                 # 7 experiment figures at 300 DPI
```

| Directory | Primary Responsibility | Key Entry Point |
| :--- | :--- | :--- |
| [`source/`](source/) | All numerical modeling, Dryad ETL, CSV tables, and 300 DPI plots | [`source/spruce_budworm_simulation.ipynb`](source/spruce_budworm_simulation.ipynb) & [`source/README.md`](source/README.md) |
| [`report/`](report/) | Modular Vietnamese LaTeX academic report (Chapters 1–3) | [`report/main.tex`](report/main.tex) |
| [`slide/`](slide/) | Modular LaTeX Beamer defense presentation | [`slide/main.tex`](slide/main.tex) |
| [`docs/`](docs/) | Primary papers (Ludwig 1978, etc.) and experimental testing plan | [`docs/ke_hoach_thuc_nghiem_spruce_budworm.md`](docs/ke_hoach_thuc_nghiem_spruce_budworm.md) |

---

## 07 · Team & References

### Research Team

**Course:** Applied Mathematical Modeling

**Institution:** Faculty of Mathematics, Mechanics and Informatics — VNU University of Science (HUS), Hanoi

| # | Member | Student ID | Primary Scope |
| :-: | :--- | :---: | :--- |
| 1 | **Vũ Tiến Đạt** | `23000111` | Chapter 1 (Overview), §2.1 (Fast Budworm Qualitative Analysis & Bifurcation), Simulation & Validation Pipeline |
| 2 | **Lê Thành Công** | `23000100` | §2.2 (Slow Forest–Foliage Dynamics, Nullclines & Jacobian Stability Analysis) |
| 3 | **Phạm Thu Huyền** | `23000126` | §2.3 (Numerical ODE Simulation, Phase Cycles & Control Intervention Evaluation) |

### Academic References

1. **Ludwig, D., Jones, D. D., & Holling, C. S. (1978).** *Qualitative Analysis of Insect Outbreak Systems: The Spruce Budworm and Forest.* Journal of Animal Ecology, 47(1), 315–332. [https://doi.org/10.2307/3939](https://doi.org/10.2307/3939)
2. **Royama, T., Eveleigh, E. S., Morin, J. R. B., Pollock, S. J., McCarthy, P. C., McDougall, G. A., & Lucarotti, C. J. (2017).** *Mechanisms underlying spruce budworm outbreak processes as elucidated by a 14-year study in New Brunswick, Canada.* Ecological Monographs, 87(4), 600–631. Dataset: Dryad Digital Repository, [https://doi.org/10.5061/dryad.t175g](https://doi.org/10.5061/dryad.t175g)
3. **Morris, R. F. (1963).** *The Dynamics of Epidemic Spruce Budworm Populations.* Memoirs of the Entomological Society of Canada, 95(S31), 1–332.
4. **Strogatz, S. H. (2015).** *Nonlinear Dynamics and Chaos: With Applications to Physics, Biology, Chemistry, and Engineering* (2nd ed.). Westview Press.
5. **COSEWIC (2016).** *COSEWIC Assessment and Status Report on the Evening Grosbeak in Canada.* Committee on the Status of Endangered Wildlife in Canada.
6. **Natural Resources Canada (2024).** *Spruce Budworm.* [https://natural-resources.canada.ca/forest-forestry/insects-disturbances/spruce-budworm](https://natural-resources.canada.ca/forest-forestry/insects-disturbances/spruce-budworm)
