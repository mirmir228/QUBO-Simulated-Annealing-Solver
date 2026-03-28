# ⚛️ High-Performance QUBO Solver (Simulated Annealing)

### 📌 Overview
This repository contains a high-performance Python implementation of a **QUBO (Quadratic Unconstrained Binary Optimization)** solver. The algorithm is designed to find the minimum energy state of a quadratic form within a strict time constraint (under 10 seconds), making it suitable for competitive programming and quantum computing benchmarks.

### 🚀 Key Features
* **Time-Critical Optimization:** Features a dynamic time-management loop to ensure the best possible solution is returned within the 9.5-second execution window.
* **Sparse Matrix Support:** Uses `scipy.sparse` to efficiently handle large-scale matrices, reducing memory overhead and speeding up computations for sparse problem sets.
* **Adaptive Hyperparameters:** The solver automatically adjusts its temperature schedule (`T0`, `alpha`) and relaxation parameters (`lam`) based on the input matrix size ($N \le 1000$ to $N > 5000$).
* **Hybrid Approach:** Combines continuous relaxation (using sigmoid activation) with discrete state checks to escape local minima.

### 🛠 Tech Stack
- **Python 3.x**
- **NumPy:** For vectorized matrix operations.
- **SciPy:** For CSR (Compressed Sparse Row) matrix optimizations.

### 🧬 How it Works
The solver minimizes the energy function:
$$E(x) = x^T Q x$$
where $x \in \{0, 1\}^n$ and $Q$ is the input matrix. It utilizes a gradient-based approach with a sigmoid-like probabilistic update rule, effectively simulating a quantum or thermal annealing process.
