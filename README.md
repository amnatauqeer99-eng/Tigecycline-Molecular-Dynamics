# Tigecycline Molecular Dynamics Simulation

## Overview

This project presents a molecular dynamics simulation study of **tigecycline**, a glycylcycline-class antibiotic, using a classical molecular mechanics workflow.

The project covers the preparation and parameterization of the tigecycline molecule, construction of a solvated molecular system, and molecular dynamics simulation using **LAMMPS**.

The workflow combines molecular structure preparation, force-field parameterization, explicit water solvation, and trajectory/system-level analysis.

---

## Computational Workflow

```text
Tigecycline Structure
        │
        ▼
Molecular Preparation
        │
        ▼
GAFF / Antechamber Parameterization
        │
        ▼
TIP3P Water Solvation
        │
        ▼
LAMMPS System Construction
        │
        ▼
Molecular Dynamics Simulation
        │
        ▼
Thermodynamic Analysis
        │
        ├── Temperature
        ├── Total Energy
        └── Box Volume
```

---

## Software & Methods

| Component             | Method / Software                |
| --------------------- | -------------------------------- |
| Molecular preparation | MOL2 / PDB / SDF formats         |
| Parameterization      | AmberTools / Antechamber         |
| Force field           | GAFF                             |
| Partial charges       | Antechamber / AM1-BCC workflow   |
| Water model           | TIP3P                            |
| System construction   | Moltemplate                      |
| Molecular dynamics    | LAMMPS                           |
| Analysis              | Python / plotted simulation data |

---

## 1. Molecular Preparation

The tigecycline molecular structure was prepared in several commonly used molecular formats for downstream simulation and parameterization.

The preparation directory contains:

* `.mol2` molecular structure
* `.pdb` coordinate representation
* `.sdf` structure-data representation
* Raw MOL2 structure
* Tigecycline coordinate data
* Water coordinate data

These files provide the molecular starting point for force-field parameterization and simulation-system construction.

---

## 2. Force-Field Parameterization

Tigecycline was parameterized using the **General Amber Force Field (GAFF)** workflow.

**Antechamber** was used for molecular atom typing and parameter preparation, while the associated SQM calculation files were used during the charge/parameterization workflow.

The parameterization directory contains:

* Antechamber command information
* Atom-type definitions
* SQM input/output
* Tigecycline Moltemplate definition
* TIP3P water definition
* Complete system template

---

## 3. Solvated System Construction

The molecular system was constructed using a combination of tigecycline force-field parameters and the **TIP3P water model**.

The resulting system files were prepared for execution with LAMMPS.

This stage connects the molecular parameterization workflow to the molecular dynamics simulation.

---

## 4. Molecular Dynamics Simulation

The simulation was performed using **LAMMPS**.

The simulation directory contains:

```text
run.in
system.data
system.in.init
system.in.settings
```

These files define the molecular system, force-field parameters, simulation settings, and execution workflow.

---

# Results

## Temperature Equilibration

![Temperature equilibration](04_results/temperature_equilibration.png)

The temperature profile was monitored to evaluate the thermal behavior of the simulated system and assess whether the system approached a stable temperature regime during equilibration.

---

## Total Energy

![Total energy](04_results/total_energy_vs_step.png)

The total energy was monitored throughout the simulation as an indicator of the energetic behavior and stability of the molecular system.

A stable energy profile is an important diagnostic when evaluating the behavior of an MD simulation.

---

## Simulation Box Volume

![Box volume](04_results/box_volume_vs_step.png)

The simulation-cell volume was monitored during the simulation to assess changes in the dimensions of the solvated system.

Together with temperature and energy, box-volume behavior provides useful information about the equilibration and thermodynamic behavior of the system.

---

# Key Computational Skills Demonstrated

This project demonstrates practical experience with:

* Molecular structure preparation
* Molecular mechanics force fields
* GAFF parameterization
* Antechamber
* SQM calculations
* TIP3P explicit-solvent modeling
* Moltemplate system construction
* LAMMPS molecular dynamics
* Simulation input preparation
* Thermodynamic trajectory analysis
* Scientific visualization
* Computational chemistry workflow organization

---

# Project Structure

```text
Tigecycline-Molecular-Dynamics/
│
├── README.md
├── .gitignore
│
├── 01_molecular_preparation/
│   ├── tigecycline.mol2
│   ├── tigecycline.pdb
│   ├── tigecycline.sdf
│   ├── tigecycline_raw.mol2
│   ├── tyg-coord.csv
│   └── water-coord.csv
│
├── 02_parameterization/
│   ├── ATOMTYPE.INF
│   ├── antechamber_command
│   ├── sqm.in
│   ├── sqm.out
│   ├── system.lt
│   ├── tigecycline.lt
│   └── tip3p_2004.lt
│
├── 03_lammps_simulation/
│   ├── run.in
│   ├── system.data
│   ├── system.in.init
│   └── system.in.settings
│
└── 04_results/
    ├── box_volume_vs_step.png
    ├── temperature_equilibration.png
    └── total_energy_vs_step.png
```

---

# Limitations

This repository documents the computational workflow and available simulation results. It does not claim to represent a complete production-scale molecular dynamics study.

The available results are primarily focused on temperature, total energy, and simulation-box volume. Additional analyses such as RMSD, RMSF, radius of gyration, radial distribution functions, hydrogen bonding, and diffusion analysis would provide further characterization of the simulated system if the corresponding trajectory data are available.

---

# Future Analysis

Potential extensions of this project include:

* RMSD analysis
* RMSF analysis
* Radius of gyration
* Radial distribution functions (RDF)
* Hydrogen-bond analysis
* Mean squared displacement (MSD)
* Diffusion analysis
* Structural clustering
* Additional trajectory visualization

---

## Author

**Amna Tauqeer**

Computational Chemistry | Molecular Simulation

---

## Project Type

**Computational Chemistry / Molecular Dynamics / Drug Discovery**

This project was developed as part of practical training in molecular simulation and computational chemistry.
