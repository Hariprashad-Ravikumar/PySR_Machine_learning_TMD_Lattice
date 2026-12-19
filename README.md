# PySR symbolic regression for lattice TMD amplitudes

Jupyter notebooks that use [PySR](https://github.com/MilesCranmer/PySR) symbolic regression to search for closed-form expressions that fit lattice QCD TMD amplitudes (A2B and A12B), for each staple length $\eta$ and across all $\eta$.

## Files

- `PySR/*.ipynb`: the notebooks. `pysr_demo.ipynb` is a PySR tutorial notebook.
- `PySR/outputs/`: saved PySR runs (hall-of-fame CSV files and checkpoints).

The notebooks read the amplitude data from HDF5 files that are not in this repository. The [Sivers_TMD_Lattice_Analysis_Mathematica_PySR](https://github.com/Hariprashad-Ravikumar/Sivers_TMD_Lattice_Analysis_Mathematica_PySR) repository has a `PySR/` folder with the same notebooks and further runs.
