# Stochastic Restaurant Queue Simulation

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![LaTeX](https://img.shields.io/badge/LaTeX-Document-green.svg)

## About the Project

This project presents a comprehensive **stochastic simulation study** of a multi-product restaurant queueing system. Using discrete event simulation, we optimize restaurant operations by balancing profitability, customer satisfaction, wait times, and food freshness across three distinct meal types with stochastic customer arrivals.

The simulation models real-world operational constraints:
- **Stochastic Demand**: Poisson customer arrivals with probabilistic meal preferences (Type 1: 70%, Type 2: 21%, Type 3: 9%)
- **Production Constraints**: Parallel kitchen lines with multiple cooks per meal type
- **Inventory & Perishability**: Pre-cooked meals with 60-minute freshness windows
- **Customer Psychology**: Finite patience thresholds (μ=12 min, σ=3 min) with random walkouts
- **Financial Trade-offs**: Labor costs (with skill premiums for faster cooks), inventory holding costs, and capacity costs

The system is modeled as a **multi-server queue (M/D/c) with inventory**, where stability requires traffic intensity ρ < 1.

## Key Findings

### Optimal Configuration: "Lean and Fast" Strategy (Grid-1297)

After evaluating **6,480 parameter combinations** through exhaustive grid search, the optimal configuration emerged:

| Metric | Value |
|--------|-------|
| **Net Profit** | **$6,111** |
| **Customer Satisfaction** | **82.8%** |
| **Average Wait Time** | **5.05 minutes** |
| **Utility Score** | **77.84/100** |
| **System Utilization** | **93.3%** (ρ = 0.933) |

**Configuration Details:**
- **Cooks**: 3 (Type 1), 1 (Type 2), 1 (Type 3)
- **Prep Time**: 2.0 minutes (high-speed cooks with skill premium)
- **Initial Stock**: (50, 50, 30) units

### Strategic Insights

1. **High Utilization Efficiency**: Operating at 93.3% utilization maximizes profit while maintaining acceptable satisfaction, though the system is vulnerable to stochastic variation.

2. **Skill Premium Pays Off**: Investing in faster cooks (2.0 min prep time) with higher wages is more profitable than hiring more slower cooks. The marginal gain in throughput outweighs the marginal cost of labor.

3. **Pareto Frontier Analysis**: The optimal configuration lies at the "knee" of the profit-satisfaction curve, representing the maximum profit achievable before satisfaction collapses.

4. **Trade-off with "Brute Force" Strategy**: The runner-up (Grid-4240) uses 5 slower cooks (τ=3.0) achieving 89.5% satisfaction and 3.45 min wait time, but the massive payroll burden reduces profit to $4,433.

### Adaptive Policies Across Demand Levels

| Scenario | Demand (λ) | Optimal Config | Profit | Satisfaction | Strategy |
|----------|------------|----------------|--------|--------------|----------|
| **Breakfast** | 1.0 | c=(2,1,1), τ=3.0 | ~$2,800 | 94% | Cost Minimization |
| **Standard** | 2.0 | c=(3,1,1), τ=2.0 | ~$6,100 | 83% | Efficiency (High speed, lean staff) |
| **Lunch** | 3.0 | c=(5,2,1), τ=2.0 | ~$8,500 | 79% | Throughput Maximization |

## Visual Results

### Pareto Frontier: Profit vs Satisfaction Trade-off

![Pareto Frontier](images/Satisfaction%20vs%20Profit.png)

This visualization reveals the efficiency frontier, showing how Grid-1297 (optimal) balances maximum profit while maintaining acceptable satisfaction, compared to Grid-4240 (high-service/low-margin alternative).

### Utility Score Comparison

![Utility Scores](images/Utility%20Score%20Comparison.png)

The optimal configuration (Grid-1297) achieves the highest utility score by dominating the profit component while remaining competitive on satisfaction metrics.

### Net Profit Analysis

![Net Profit](images/Net%20Profit%20Comparison.png)

Grid-1297 outperforms high-capacity models by nearly **$1,700** over the simulation horizon, demonstrating the profitability of the "Lean and Fast" approach.

## Project Structure

```
.
├── notebooks/
│   └── Restaurant_Queue_Simulation.ipynb  # Main simulation notebook
├── docs/
│   ├── simulation_report.pdf              # Full academic report (PDF)
│   └── simulation_report.tex              # LaTeX source code
├── images/                                # Generated visualizations
│   ├── Utility Score Comparison.png
│   ├── Satisfaction vs Profit.png
│   ├── Net Profit Comparison.png
│   └── ... (additional charts)
├── requirements.txt                       # Python dependencies
├── .gitignore                            # Git ignore rules
└── README.md                              # This file
```

## How to Reproduce

### Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone the repository:**
```bash
git clone <repository-url>
cd "Stochastic Models"
```

2. **Create a virtual environment (recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

### Running the Simulation

1. **Launch Jupyter Notebook:**
```bash
jupyter notebook
```

2. **Open the simulation notebook:**
   - Navigate to `notebooks/Restaurant_Queue_Simulation.ipynb`

3. **Execute all cells:**
   - The simulation performs a grid search over 6,480 parameter combinations
   - Each configuration is evaluated with multiple runs for statistical robustness
   - Visualizations are automatically saved to the `images/` folder

**Note:** The full simulation may take several minutes to complete due to the exhaustive grid search.

## Mathematical Model

The system is modeled as a **multi-server queue (M/D/c) with inventory**:

### Traffic Intensity
$$\rho = \frac{\lambda \cdot p_i}{c \cdot \mu}$$

Where stability requires **ρ < 1**. If ρ ≥ 1, the queue grows infinitely.

### Utility Function
$$U = w_1 \cdot S_{\pi} + w_2 \cdot S_{\text{sat}} + w_3 \cdot S_{\text{wait}} + w_4 \cdot S_{\text{fresh}}$$

With weights: **w₁=0.4** (profit), **w₂=0.35** (satisfaction), **w₃=0.15** (wait time), **w₄=0.10** (freshness)

### Net Profit
$$\pi = \sum_{\text{sales}} (\text{Price}) - \sum_{\text{produced}} (\text{PrepCost}) - (\text{LaborCost}) - (\text{InvCost}) - (\text{CapCost})$$

**Key insight:** Labor cost includes a skill premium where Wage ∝ 1/PrepTime.

## Report

The full academic report with detailed analysis, mathematical derivations, and comprehensive visualizations is available in the `docs/` folder:

- **PDF Report**: [`docs/simulation_report.pdf`](docs/simulation_report.pdf) - Complete formatted report
- **LaTeX Source**: [`docs/simulation_report.tex`](docs/simulation_report.tex) - Source code for the report

## Key Features

- ✅ **Discrete Event Simulation**: Event-driven simulation of customer arrivals and service completions
- ✅ **Grid Search Optimization**: Exhaustive search over 6,480 parameter combinations
- ✅ **Statistical Analysis**: 95% confidence intervals from multiple simulation runs (50 runs per configuration)
- ✅ **Queueing Theory Validation**: Theoretical vs. simulated wait time comparisons using Erlang C formula
- ✅ **Comprehensive Visualizations**: 10+ charts including utility scores, satisfaction rates, profit analysis, and Pareto frontiers

## Authors

**Rinat Amankos, Sanzhar Turganbek, Baiseiit Yessenbay**

*IE232 OR: Stochastic Models, Mini-project*

## License

This project is for academic purposes.
