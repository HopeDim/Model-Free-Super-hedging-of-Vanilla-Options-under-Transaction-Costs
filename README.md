# Super-Hedging Strategies for Vanilla Options

Numerical analysis of super-hedging strategies for European vanilla options under proportional transaction costs, based on the model-free approach from the paper [*Computation of the Super-Hedging Strategies for Vanilla Options with Transaction Costs*](https://hal.science/hal-05626560) (Lepinette & Omrani, 2026).

The analysis covers one-step and multi-step models across ATM, ITM, and OTM moneyness states.

---

## Files

```
├── Payoff_function_study_copie.ipynb   # Main notebook
├── Payoff_function_study_copie.md      # Markdown export (viewable on GitHub)
└── Backward_forward_functions.py       # ⚠️ Private module (not included)
```

> **Note:** The core logic (backward recursion, strategy computation) is in the private module `Backward_forward_functions.py`, not included here. The notebook is provided for transparency but **cannot be run** without it.

---

## Notebook Overview

<details>
<summary>Click to expand</summary>

### 0. Setup

```python
import numpy as np, pandas as pd, matplotlib.pyplot as plt, seaborn as sns
from tqdm import tqdm
import Backward_forward_functions as bff
```

---

### 1. One-Step Model

**Baseline ATM call** (α=0.95, β=1.04, κ=0.002, S₀=100, K=100) → price = **2.31111111**

**Feasibility regions** (α=0.97, β=1.02, κ=0.002):

| | ATM (K=100) | ITM | OTM |
|---|---|---|---|
| **Call** (K = 100 / 90 / 110) | p* = 1.28 | p* = 10.20 | p* = 0.00 |
| **Put** (K = 100 / 110 / 90)  | p* = 1.32 | p* = 10.20 | p* = 0.00 |

![ATM Call](Payoff_function_study%20copie_files/Payoff_function_study%20copie_5_1.png)
![ITM Call](Payoff_function_study%20copie_files/Payoff_function_study%20copie_5_2.png)
![OTM Call](Payoff_function_study%20copie_files/Payoff_function_study%20copie_5_3.png)
![ATM Put](Payoff_function_study%20copie_files/Payoff_function_study%20copie_7_1.png)
![ITM Put](Payoff_function_study%20copie_files/Payoff_function_study%20copie_7_2.png)
![OTM Put](Payoff_function_study%20copie_files/Payoff_function_study%20copie_7_3.png)

---

### 2. Multi-Step Model (M = 5)

Parameters: α=0.94, β=1.03, κ=0.002, K=100, S₀=100. Computes backward value functions and forward admissible strategy intervals [φ_l, φ_h] for both call and put.

![Call strategies](Payoff_function_study%20copie_files/Payoff_function_study%20copie_8_1.png)
![Call backward](Payoff_function_study%20copie_files/Payoff_function_study%20copie_8_2.png)
![Put strategies](Payoff_function_study%20copie_files/Payoff_function_study%20copie_10_1.png)
![Put backward](Payoff_function_study%20copie_files/Payoff_function_study%20copie_10_2.png)

---

### 3. Asymptotic Behavior

As uncertainty grows (αᵢ → 0, βᵢ → ∞ over N=1000 steps), the super-hedging price V₀ converges to:
- **Call:** buy-and-hold limit S₀(1+κ) = 100.2
- **Put:** strike price K = 120

![Alpha/Beta](Payoff_function_study%20copie_files/Payoff_function_study%20copie_12_1.png)
![Call convergence](Payoff_function_study%20copie_files/Payoff_function_study%20copie_13_3.png)
![Put convergence](Payoff_function_study%20copie_files/Payoff_function_study%20copie_14_2.png)

</details>

---

## Citation

```bibtex
@article{Lepinette-Omrani-2026,
  title  = {Computation of the Super-Hedging Strategies for Vanilla Options with Transaction Costs},
  author = {Lepinette, Emmanuel and Omrani, Amal},
  year   = {2026},
  note   = {Preprint},
  url    = {https://hal.science/hal-05626560}
}
```

`````
