<h1 align="center">Hi, I'm Aryan 👋</h1>
<h3 align="center">Computational Materials Science | Algorithm Development | Semiconductor Material Simulation</h3>
<p align="center">
<a href="https://www.linkedin.com/in/aryan-ac-in/"><img src="https://img.shields.io/badge/LinkedIn-4338ca?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://aryan-mat-research.github.io/aryan/"><img src="https://img.shields.io/badge/Website-0f766e?style=for-the-badge" alt="Website"></a>
<a href="mailto:niamtaryan@gmail.com"><img src="https://img.shields.io/badge/Email-b45309?style=for-the-badge" alt="Email"></a>
</p>
 
# 🧑‍💻 About Me

#### I am 2026 mechanical engineering graduate and PhD applicant, currently working at IIT Hyderabad.

* 🧮 **Research interests:** computational algorithms for faster, accurate materials simulation, applied to 2D semiconductors (TMDCs)
* ⚙️ **Methods:** DFT, AIMD, molecular dynamics, KMC, FEA and VQE
* 🚀 **Currently exploring:** scientific machine learning, spiking neural networks and HPC

---
## 🎯 PhD Goal

I want to develop algorithms that connect quantum-mechanical calculations, atomistic simulation and machine learning, to predict the behaviour of 2D semiconductors at larger length scales and longer timescales.

## Research Map
```mermaid
%%{init: {"themeVariables": {"fontSize": "24px"}, "flowchart": {"nodeSpacing": 15, "rankSpacing": 15, "padding": 4}}}%%
flowchart LR
  subgraph E["1. Electronic"]
    D["DFT and AIMD<br/>energies, forces,<br/>barriers"]
    V["VQE<br/>small<br/>fragments"]:::explore
  end
  subgraph L["2. Learned models (core)"]
    M["Scientific ML<br/>potentials"]
    S["Spiking<br/>neural nets"]:::explore
  end
  subgraph A["3. Atomistic + kinetic (core)"]
    MD["MD<br/>LAMMPS"]
    K["Kinetic<br/>Monte Carlo"]
  end
  subgraph C["4. Continuum"]
    F["FEA<br/>strain and<br/>mechanics"]
  end
  D -->|training<br/>data| M
  V -.->|bench-<br/>marks| D
  M -->|forces| MD
  S -.->|compare| M
  MD -->|events| K
  D -->|barriers| K
  K -->|morphology| F
  D -->|elastic<br/>constants| F
  classDef explore stroke-dasharray:6 4,stroke-width:2px
```
### 🧪 Research Experience

| Period | Position | Research focus |
|:---:|:---|:---|
| ![Jun 2026 – Present](https://img.shields.io/badge/Jun_2026_–_Present-6d28d9?style=flat-square) | **IIT Hyderabad**<br><sub>Project Assistant</sub> | ⚛️ DFT and KMC studies of 2D semiconductor growth; CVD |
| ![Oct 2024 – May 2026](https://img.shields.io/badge/Oct_2024_–_May_2026-047857?style=flat-square) | **NIAMT Ranchi**<br><sub>Undergraduate Research Assistant</sub> | 📈 ODE and KMC modelling of Pb²⁺ adsorption |
| ![Jun – Jul 2025](https://img.shields.io/badge/Jun_–_Jul_2025-c2410c?style=flat-square) | **IIT Gandhinagar**<br><sub>Summer Research Intern</sub> | ⚡ NiAg@Cu electrodes for HMF oxidation |
| ![Feb – May 2025](https://img.shields.io/badge/Feb_–_May_2025-1d4ed8?style=flat-square) | **Myongji University, South Korea**<br><sub>Research Intern</sub> | ⚙️ Introduction to mortar-based contact mechanics |
| ![Sep – Dec 2024](https://img.shields.io/badge/Sep_–_Dec_2024-9f1239?style=flat-square) | **Abu Dhabi University, UAE**<br><sub>Research Intern</sub> | 📐 Finite element analysis of auxetic structures |
| ![Jun – Jul 2024](https://img.shields.io/badge/Jun_–_Jul_2024-a16207?style=flat-square) | **IIT Bhilai**<br><sub>Summer Research Intern</sub> | 🧱 Metal–organic framework coatings |
| ![Mar – May 2024](https://img.shields.io/badge/Mar_–_May_2024-475569?style=flat-square) | **IIIT Dharwad**<br><sub>Research Intern</sub> | 👁️ Study of Vision Transformers for re-identification |

---

### 💻 Projects

| Project | Summary |
|:---|:---|
| 🌀 **Quantum Simulation**<br><sub>Independent · 2026 – Present</sub> | VQE workflow for molecular systems using PySCF and Qiskit |
| 🧊 **TPMS Lattice Structures**<br><sub>B.Tech major project · 2026 · A+</sub> | Geometry generation and finite element compression analysis |
| 🧪 **Gas Adsorption in Bio-MOF-11**<br><sub>B.Tech semester project · 2025</sub> | Study of GCMC and molecular dynamics analysis using published data |
 
---
 
### ⚙️ Tech Stack
 
`Density functional theory (DFT)` · `AIMD` · `Molecular dynamics (MD)` · `Kinetic Monte Carlo` · `Quantum ESPRESSO` · `LAMMPS` · `PySCF` · `Qiskit` · `Python` · `NumPy` · `SciPy` · `C++` · `Linux` · `SLURM` · `Git`
 
`2D semiconductors` · `Crystal growth` · `Multiscale modelling` · `FEA` · `CVD` · `Raman` · `AFM` · `FESEM` · `XPS` · `XRD` · `EDS`
 
*Currently exploring:* `MACE` · `NequIP` · `Graph neural networks` · `Spiking neural networks` · `HPC`
 
---
 
### 🎓 Education
 
**B.Tech in Mechanical Engineering**, 2026
 
