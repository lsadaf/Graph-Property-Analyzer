# Graph Property Analyzer

This project analyzes and visualizes graph-theoretic properties of several well-known graph families using **NetworkX** and **SageMath**.  
It computes structural measures such as connectivity, transitivity, diameter, average distance, and a custom path-based metric ℓ_max, then plots each graph.

---

## Features

- Generates and analyzes:
  - Hypercube (4D)
  - Complete Graph K_n
  - Random Bipartite Graph
  - Cycle Graph C_n
  - Prism Graph

- Computes:
  - Optimal connectivity (degree = node connectivity = edge connectivity)
  - Vertex transitivity (VT) and edge transitivity (ET)
  - Symmetry flag (VT ∧ ET)
  - Diameter and average shortest-path length
  - Custom metric ℓ_max

- Visualizes graphs with labeled nodes

---

## File Structure

- `Analyzer.ipynb` → Jupyter notebook containing all functions, analysis, and plots

---

## Requirements

- Python 3.9+
- Jupyter Notebook or JupyterLab
- Packages:
  - `networkx`
  - `matplotlib`
- SageMath (needed for `sage.graphs.graph.Graph`)

> If SageMath is not installed, comment out Sage-specific lines to still use NetworkX features.

---

## Installation

### 1. Create a virtual environment (recommended)

**Conda**
```
conda create -n graph-analyzer python=3.11 -y
conda activate graph-analyzer
```

**venv**
```
python -m venv .venv
```

### 2. Install dependencies
```
pip install networkx matplotlib jupyter
```

### 3. Install SageMath
Run the notebook with a Sage kernel or install SageMath system-wide.

---

## Usage

1. Launch Jupyter:
```
jupyter notebook
```

2. Open `Analyzer.ipynb`

3. Run all cells (`Kernel → Restart & Run All`)

Each graph will be analyzed, metrics printed, and plots displayed.

---

## Functions

- **`is_optimally_connectivity(graph)`** → Checks if min degree = node connectivity = edge connectivity  
- **`get_node_edge_dict(graph)`** → Converts NetworkX graph into Sage-compatible format  
- **`get_l_max(graph)`** → Calculates maximum ratio d(s,t) / (#shortest paths) across all pairs  
- **`check_graph_properties(G, title, pos=None)`** → Prints graph metrics and draws the graph  

---

## Example Graphs

- Hypercube (4D)  
- Complete Graph (n=8)  
- Random Bipartite Graph (3,5,10 edges)  
- Cycle Graph (n=10)  
- Prism Graph (n=6)  

---

## Output Metrics

- **OC**: Optimal connectivity  
- **VT / ET**: Vertex & edge transitivity  
- **Symmetry**: Both VT and ET true  
- **Diameter**: Maximum shortest-path length  
- **Average distance**: Mean shortest-path length  
- **L_max**: Bottleneck measure based on shortest-path count  

---
