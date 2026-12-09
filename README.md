# expsolve spin-circuit companion

An independently installable research companion to [Pranav Singh's expsolve](https://github.com/brownadder/expsolve), developed by Andrei Daroti for forward simulation of finite-dimensional spin Hamiltonians and optional Qiskit circuit construction.

This is a standalone extension repository, not an official expsolve release. Pranav's original implementation is not redistributed here. The extension was initially published in [AndreiDaroti/expsolve](https://github.com/AndreiDaroti/expsolve/tree/main/extensions/spin_circuits) and is being continued here with explicit migration commits.

## Executed example: adaptive two-spin dynamics

The [adaptive dynamics notebook](extensions/spin_circuits/notebooks/validation_09_adaptive_dynamics.ipynb) includes fresh saved plots and numerical outputs from a complete clean-kernel run on **9 December 2026**, including its Qiskit checks.

![Adaptive state populations compared with SciPy DOP853, and accumulated phase-aligned state error](extensions/spin_circuits/assets/adaptive_diagnostics.png)

![Accepted splitting method at each interval and local estimate relative to the acceptance threshold](extensions/spin_circuits/assets/adaptive_solver_selection.png)

For this driven two-spin example, 32 intervals select Lie–Trotter 3 times, Strang 27 times, and CF42 with Yoshida-4 twice. Final phase-aligned state distance against SciPy DOP853 is approximately **2.02 × 10⁻⁴**. The local disagreement estimate used for acceptance is distinct from this accumulated error and is not a rigorous global error bound. Qiskit results are ideal circuit simulations, not hardware measurements.

The brute-force and split-step notebooks carry explicit partial-execution labels: their static sections passed, while their long driven three-spin sections have not been fully rerun. See the [validation report](extensions/spin_circuits/docs/validation_report.md) for exact scope.

## Installation

```bash
cd extensions/spin_circuits
python -m pip install -e '.[test]'
python -m pytest
```

For optional circuits, notebook tools and reference-library integration, use `python -m pip install -e '.[validation,test]'` instead.

See the [extension README](extensions/spin_circuits/README.md) for methods, examples and limitations. The retained directory layout keeps the extension and its packaging separate from repository-level publication tooling.

## Attribution and licensing

See [sources and attribution](extensions/spin_circuits/docs/attribution.md) and the retained [MaQnus MIT license](extensions/spin_circuits/docs/LICENSE-MaQnus.txt). These notices describe the sources and the scope of their licenses; retaining them does not assign a new project-wide license to all contributions.

This is small-system research software. Ideal circuit simulation does not establish a quantum speedup or hardware performance. Local adaptive disagreement estimates are heuristic, not rigorous global error guarantees.
