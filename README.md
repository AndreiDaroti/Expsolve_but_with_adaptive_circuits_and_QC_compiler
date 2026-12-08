# expsolve spin-circuit companion

An independently installable research companion to [Pranav Singh's expsolve](https://github.com/brownadder/expsolve), developed by Andrei Daroti for forward simulation of finite-dimensional spin Hamiltonians and optional Qiskit circuit construction.

This is a standalone extension repository, not an official expsolve release. Pranav's original implementation is not redistributed here. The extension was initially published in [AndreiDaroti/expsolve](https://github.com/AndreiDaroti/expsolve/tree/main/extensions/spin_circuits) and is being continued here with explicit migration commits.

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
