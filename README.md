# Tigecycline Molecular Dynamics Simulation Study

This repository is organized into the main stages of a tigecycline molecular-dynamics project.

## Folder structure

- `01_Molecular_Preparation/` — tigecycline structure and coordinate files.
- `02_Parameterization/` — Antechamber/AM1-BCC-related files and molecular force-field setup.
- `03_LAMMPS_Simulation/` — LAMMPS system, force-field settings and simulation input.
- `04_Results/` — available simulation-monitoring plots.

## Computational workflow

Tigecycline structure preparation → parameterization → solvated molecular-system construction → LAMMPS NPT simulation setup → monitoring of temperature, total energy and box volume.

## Scope

Only files that are useful for documenting the project are included. Incomplete LAMMPS log files, generated `output_ttree` folders, and the non-informative RDF output are intentionally excluded.
