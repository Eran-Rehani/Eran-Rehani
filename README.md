<div align="center">

# Eran Rehani

**Computational Physics · Hebrew University of Jerusalem**

Physics B.Sc. student (graduating January 2027). I write simulations from first principles — Barnes–Hut tree codes, Monte Carlo, molecular dynamics, numerical quantum mechanics — analyse the output in Python, and validate it against exact or analytical results before I believe it.

[![Email](https://img.shields.io/badge/email-eran.rehani@mail.huji.ac.il-blue?style=flat&logo=gmail&logoColor=white)](mailto:eran.rehani@mail.huji.ac.il)
[![CV](https://img.shields.io/badge/CV-PDF-red?style=flat&logo=adobeacrobatreader&logoColor=white)](https://github.com/Eran-Rehani/cv/blob/main/CV_EN.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eran-rehani)

</div>

---

## Featured: Barnes–Hut N-body Solver

**[Eran-Rehani/nbody-solver](https://github.com/Eran-Rehani/nbody-solver)** — final project, Computational Physics 77315.

An octree Barnes–Hut gravity solver with adaptive RK4, used to run star-cluster simulations of 5,000 bodies over 20 Gyr. The point of the project is not that it runs — it is that every part of it is checked against a slower but exact calculation.

<table>
<tr>
<td width="50%"><img src="https://raw.githubusercontent.com/Eran-Rehani/nbody-solver/master/figures/fig_d_eps01.png" alt="Final density profiles with King fits for V = 65, 80, 95 km/s"></td>
<td width="50%"><img src="https://raw.githubusercontent.com/Eran-Rehani/nbody-solver/master/figures/fig_c_eps01.png" alt="Virial ratio versus time for V = 80 km/s"></td>
</tr>
<tr>
<td align="center"><sub>Final density profiles and King-model fits at three initial velocities</sub></td>
<td align="center"><sub>Virial ratio −2E<sub>k</sub>/E<sub>g</sub> over 20 Gyr, with and without escapers</sub></td>
</tr>
</table>

**What it does**

- **Tree forces, not pairwise:** octree with opening-angle control; `θ = 1.0` gives a relative L2 force error of **9.1×10⁻³** at ≈4× fewer interactions than direct summation, while `θ = 0.4` buys error down to **1.0×10⁻²** at roughly 3× the interaction cost — the measured price of opening the tree.
- **Adaptive RK4** with local step-size control and rejection.
- **Validated against O(N²):** the tree acceleration and potential are compared element-by-element with direct summation; a softened binary is integrated over two periods against its analytic Kepler period and separation; degenerate octree geometries (coincident particles, which break naive trees) are exercised explicitly.
- **Escapers handled, not ignored:** a body that leaves the box is retired, and the energy budget is reported both for the retained cluster and for the full system — the difference is the whole point (see below).
- **Diagnostics:** energy drift, virial ratio, King-profile fits with full covariance, convergence and opening-angle tables.
- **Reproducible:** fixed random seed; every figure in the 19-page report is redrawn from saved `.npz` states in seconds with `--redraw`, `--refit`, `--virial`; a `--quick` mode runs the full pipeline at N = 500 for sanity checks.
- **Optional Numba:** ≈20× faster tree walk, with a pure-Python path that computes the identical result (so the speed-up is verified, not assumed).

**The numerical result I am proudest of** is a negative one: the assignment's stated RK4 tolerance, ε = 0.1 box units = **133.2 kpc**, is larger than the simulated cluster. Measuring its cost gives energy drift of **48%** after 20 Gyr. Tightening the tolerance by 1000× to 0.1332 kpc drops the drift to **0.25%** with 15× more steps. Section 4 of the report documents this, Section 5 uses the tighter tolerance, and Appendix A nonetheless reports every requested output at the assigned value — so the work is both compliant with the brief and physically defensible.

At V = 80 km/s the cluster retains 4,833 of 5,000 bodies over 20 Gyr, ending at a virial ratio of **0.954** and an energy drift of **0.39%** once escapers are included (3.4% for the retained core alone).

Stack: **Python · NumPy · SciPy · Numba · Matplotlib** · validated against O(N²) reference and analytic orbits · [19-page report](https://github.com/Eran-Rehani/nbody-solver/blob/master/report.pdf) · [run instructions](https://github.com/Eran-Rehani/nbody-solver)

---

## Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat&logo=mathworks&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

**Libraries**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![Numba](https://img.shields.io/badge/Numba-00A3E0?style=flat&logo=numba&logoColor=white)

**Methods**

`adaptive ODE integration` · `tree / Barnes–Hut algorithms` · `Monte Carlo (Metropolis, heat-bath)` · `molecular dynamics` · `finite differences & Numerov` · `root finding` · `ODR fitting` · `error propagation` · `finite-size scaling`

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

---

## Simulation & Numerical Methods

| Project | Description | Stack |
|---------|-------------|-------|
| [Barnes–Hut N-body Solver](https://github.com/Eran-Rehani/nbody-solver) | Octree gravity solver with adaptive RK4; validated against direct O(N²) forces, an analytic binary orbit and degenerate octree geometries; energy/virial diagnostics and King-profile fits; 19-page report | Python · NumPy · SciPy · Numba |
| [2D Ising Model — Monte Carlo](https://github.com/Eran-Rehani/2D-Ising-Model-Monte-Carlo) | Heat-bath (Glauber) dynamics with Numba JIT; recovers the Onsager critical temperature and the exponents β, γ, ν by finite-size scaling | Python · Numba |
| [Hard-Disk Gas — Molecular Dynamics](https://github.com/Eran-Rehani/Hard-Disk-Gas-Molecular-Dynamics) | Exact event-driven MD for a 2D hard-disk gas; verifies Maxwell–Boltzmann and g(r) | Python · NumPy |
| [Numerical Schrödinger Solver](https://github.com/Eran-Rehani/Numerical-Schrodinger-Solver) | Finite differences and Numerov O(h⁴); convergence against the analytic hydrogen spectrum, Coulomb corrections, SCF for multi-electron atoms | Python · SciPy |
| [Computational Physics (77315)](https://github.com/Eran-Rehani/Computational-Physics-77315) | Floating-point stability, interpolation, integration and root-finding, applied to white dwarf structure | Python · Jupyter |
| [Einstein Solid — Monte Carlo](https://github.com/Eran-Rehani/Einstein-Solid-Monte-Carlo) | Microcanonical MC of two coupled Einstein solids; entropy and temperature from first principles | Python |
| [Capacitor Laplace Solver](https://github.com/Eran-Rehani/capacitor-laplace-solver) | Laplace equation for a parallel-plate capacitor by Gauss–Seidel relaxation in cylindrical coordinates | Python · Numba |

## Experimental Physics

| Project | Description | Stack |
|---------|-------------|-------|
| [Chaos & Nonlinear Dynamics](https://github.com/Eran-Rehani/Chaos-and-Nonlinear-Dynamics) | Drip-faucet bifurcation diagrams and RLD circuit chaos onset; Feigenbaum constant measured from the bifurcation diagram | Python · Matplotlib |
| [Brownian Motion Particle Tracking](https://github.com/Eran-Rehani/Brownian-Motion-Particle-Tracking) | OpenCV particle tracker with Stokes–Einstein diffusion analysis | Python · OpenCV |
| [Photoelasticity & Polarization](https://github.com/Eran-Rehani/Photoelasticity-Polarization-Lab) | ODR fitting of photoelastic fringe constants for PC and CF samples, plus Malus's law | Python · SciPy |
| [RLC Frequency Response](https://github.com/Eran-Rehani/RLC-solution-using-Fourier-transform) | Frequency-response fitting for series and inductively coupled RLC circuits | Python |
| [Lab Reports](https://github.com/Eran-Rehani/Lab-Reports) | Written reports for the experimental physics labs above | LaTeX |

## Notes

| Repository | Description |
|------------|-------------|
| [lecture-notes-huji](https://github.com/Eran-Rehani/lecture-notes-huji) | LaTeX lecture summaries, Year 3 Semester B |
| [physics-notes](https://github.com/Eran-Rehani/physics-notes) | Summaries and cheat sheets — mechanics, waves, probability, nonlinear dynamics |

---

<sub>Currently: finishing my B.Sc. (January 2027) and looking for a research assistantship or a student/junior scientific-software role in Jerusalem or the Tel Aviv area — part-time now, full-time from February 2027.</sub>
