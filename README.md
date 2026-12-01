# Steepest Descent Optimization — 3D Visualization in Python

## Overview

This repository contains a Python implementation and 3D visualization of the **Steepest Descent Method** using exact line search to minimize a two-variable quadratic prediction error function.

> **Course Context:** Created as part of **Assignment 3** for the **Computational Mathematics & Optimization (`BMA301TC1`)** course during the **3rd Semester of B.E. in Computer Science & Engineering (Artificial Intelligence & Machine Learning)**, Academic Year 2026–27.

---

## Problem Statement

An IT engineer wants to minimize the prediction error of a linear regression model. The objective function is given by:

$$f(x_1, x_2) = 6x_1^2 + 2x_2^2 - x_1 - 6x_2x_1 - 2x_2$$

Using the **Steepest Descent Method**:
1. Consider the initial point as $(0, 0)$.
2. Perform **five iterations** to find the approximate minimum point.
3. Develop a Python program to implement the algorithm and display the values of $x$, $y$, and the function value at each iteration.
4. Display the graph of the optimal solution.

---

## Output Iteration Values

| Iteration ($k$) | $x$ ($x_1$) | $y$ ($x_2$) | Step Size ($\alpha_k$) | $f(x, y)$ |
| :---: | :---: | :---: | :---: | :---: |
| **0** | `0.000000` | `0.000000` | — | `0.00000000` |
| **1** | `1.250000` | `2.500000` | `1.250000` | `-3.12500000` |
| **2** | `1.315789` | `2.467105` | `0.065789` | `-3.16611842` |
| **3** | `1.332237` | `2.500000` | `1.250000` | `-3.16665945` |
| **4** | `1.333102` | `2.499567` | `0.065789` | `-3.16666657` |
| **5** | `1.333319` | `2.500000` | `1.250000` | `-3.16666667` |

* **Approximate Minimum (Iteration 5):** `(1.333319, 2.500000)` | $f = -3.16666667$
* **Exact Analytical Minimum:** $\left(\frac{4}{3}, \frac{5}{2}\right) \approx$ `(1.333333, 2.500000)` | $f = -\frac{19}{6} \approx -3.16666667$

---

## Optimal Solution Graph

![Steepest Descent 3D Optimization Dashboard](steepest_descent_3d_assignment.png)

The dashboard shows the 3D quadratic loss surface with the steepest descent path, a zoomed-in 2D valley view of iterations 1 through 5, and the loss convergence curve.

---

## How to View the Interactive 3D Graph Locally

GitHub displays the notebook and graph as static images. To click, drag, and rotate the 3D surface interactively on your own machine:

1. Make sure you have Python with `numpy` and `matplotlib` installed (`pip install numpy matplotlib`).
2. **Option 1 (Run as a Python script — easiest for interactive 3D):** Open [`steepest_descent_optimization.ipynb`](steepest_descent_optimization.ipynb), copy the Python code into a local `.py` file on your PC (e.g., `steepest_descent.py`), and run:
   ```bash
   python steepest_descent.py
   ```
3. **Option 2 (Run the Jupyter Notebook locally):** Download `steepest_descent_optimization.ipynb`, open it in Jupyter Notebook / VS Code on your PC, add `%matplotlib qt` (or `%matplotlib tk`) at the top of the code cell, and run the cell to launch the interactive 3D window.

---

## Author

**Dileep M Shastri**  
3rd Semester, B.E. CSE (AIML)  
[GitHub](https://github.com/dileepmshastri200) | [LinkedIn](https://www.linkedin.com/in/dileepmshastri/)