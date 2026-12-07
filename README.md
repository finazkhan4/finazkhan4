## Finaz Khan

Computational chemist. I work on how molecules and materials behave at interfaces, using
atomistic simulation and free-energy methods, and I publish independently.

### What I work on

- **Graphene oxide interfaces** — how the placement and charge of oxygen functional groups,
  rather than the overall oxidation level, decides where an oxidized carbon surface binds
- **Phosphonium ionic liquids and their composites** — ion pairing, pH dependence, and the
  free-energy cost of moving an ion from water onto a loaded surface
- **Ion–oxyanion association in brine** — force-field calibration against compiled association
  constants, as the basis for desalination membrane models

### Methods

| | |
|---|---|
| Molecular dynamics | OpenMM, LAMMPS, GAFF2/TIP3P, ReaxFF for reactive systems |
| Free energies | Umbrella sampling with MBAR, potentials of mean force, block-bootstrap uncertainties |
| Convergence testing | Two-start protocols and stationarity criteria — separating *agrees with reference data* from *converged* |
| Structure-based | HADDOCK, AutoDock Vina, MM/GBSA rescoring, restraint-driven interface docking |
| Electronic structure | GFN2-xTB with implicit solvation, for charges and geometries |
| Tooling | Python, NumPy/SciPy, pandas, ParmEd, AmberTools; GPU workflows on Colab and Kaggle |

### A note on what I care about in method work

Most of my recent effort has gone into the difference between a number and a *converged*
number. A single simulation can reproduce an experimental reference and still be wrong by two
log units once the barrier is sampled from both sides — so I report what each test can and
cannot establish, rather than reporting agreement as evidence of convergence.

### Elsewhere

- Google Scholar — https://scholar.google.com/citations?user=7MeHB2sAAAAJ
- ORCID — https://orcid.org/0000-0002-8502-468X
- Zenodo (data and analysis code) — https://doi.org/10.5281/zenodo.24943595

### Currently

Building out public versions of the simulation and analysis pipelines behind my recent work:
umbrella sampling with MBAR, batch docking campaigns, and the convergence tests above. Adding
cheminformatics and machine-learning layers (RDKit, QSAR with honest validation) on top of the
physics-based side.
