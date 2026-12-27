<h1 align="center">Hi, I'm Aryan 👋</h1>
<h3 align="center">Computational Materials Science | Algorithm Development | Semiconductor Material Simulation</h3>
<p align="center">
<a href="https://www.linkedin.com/in/aryan-ac-in/"><img src="https://img.shields.io/badge/LinkedIn-4338ca?style=for-the-badge" alt="LinkedIn"></a>
<a href="https://aryan-mat-research.github.io/aryan/"><img src="https://img.shields.io/badge/Website-0f766e?style=for-the-badge" alt="Website"></a>
<a href="mailto:niamtaryan@gmail.com"><img src="https://img.shields.io/badge/Email-b45309?style=for-the-badge" alt="Email"></a>
</p>
 
## 👤 About Me
> I am a 2026 mechanical engineering graduate and PhD applicant focused on developing algorithms, computational methods and materials simulations for two-dimensional semiconductors (TMDCs). My goal is to understand their physical properties and to develop simulations that reveal them faster and at lower computational cost.
>
> My methods include first-principles modelling (DFT, AIMD), molecular dynamics (LAMMPS), stochastic modelling (KMC), finite element analysis (FEA), quantum algorithms for materials simulation (VQE), scientific machine learning and high-performance computing (HPC). I am also studying spiking neural network algorithms.
 
## Future Research Map
```mermaid
flowchart TB
  Q["Predict the structure, growth and properties of 2D TMDCs<br/>at lower computational cost"]
  subgraph E["1. Electronic scale"]
    D["DFT and AIMD<br/>energies, forces, barriers"]
    V["VQE<br/>small correlated fragments"]:::explore
  end
  subgraph L["2. Learned models (algorithm core)"]
    M["Scientific ML<br/>interatomic potentials"]
    S["Spiking neural networks<br/>low-cost surrogates"]:::explore
  end
  subgraph A["3. Atomistic and kinetic scale (algorithm core)"]
    MD["Molecular dynamics<br/>LAMMPS"]
    K["Kinetic Monte Carlo<br/>growth kinetics"]
  end
  subgraph C["4. Continuum scale"]
    F["FEA<br/>strain and mechanical response"]
  end
  Q --> E
  D -->|training data| M
  V -.->|benchmarks| D
  M -->|forces| MD
  S -.->|compare accuracy and cost| M
  MD -->|events| K
  D -->|barriers| K
  K -->|morphology| F
  D -->|elastic constants| F
  H["HPC: parallel algorithms across all scales"]
  C --- H
  classDef explore stroke-dasharray:6 4,stroke-width:2px
%%{init: {
  "flowchart": {
    "nodeSpacing": 15,
    "rankSpacing": 18,
    "padding": 4,
    "useMaxWidth": true
  },
  "themeVariables": {
    "fontSize": "10px"
  }
}}%%
  
```

 
## 🎯 Research Interests
| | |
|---|---|
| Computational materials science and atomistic modelling | First-principles methods (DFT, AIMD) |
| Molecular dynamics (LAMMPS) | KMC and stochastic modelling of growth |
| 2D semiconductors and TMDCs | Scientific ML and physics-informed modelling |
| Quantum computing and VQE for materials | |
 
## 🔬 Research Experience
 
<details open>
<summary><b>🟣 Project Assistant, Advanced Electron Devices Lab, IIT Hyderabad</b> (June 2026 – Present)</summary>
 
*Electrical Engineering · Advisor: Prof. Dr. Shubhadeep Bhattacharjee*
**Computational Modelling of 2D Semiconductor Growth and Materials Transformation**
- **First principles:** structural relaxation, atomic configurations and disorder in α-MoO₃ with DFT.
- **Atomistic simulation:** melt–quench MD for amorphous MoO₃; radial distribution functions, bond lengths, angles, coordination and local bonding.
- **Incorporation and migration:** S and Se on MoO₃(010) via relaxation, reaction energies and NEB.
- **KMC:** MoS₂ and MoSe₂ nucleation, island expansion and edge-dependent growth, with differential evolution and ensemble runs compared against experiments.
- **Experimental growth:** TMDCs on patterned substrates; CVD of MoS₂, MoSe₂, WS₂ and WSe₂.
 
`DFT` `AIMD` `MD` `Melt–quench` `NEB` `KMC` `Quantum ESPRESSO` `LAMMPS` `Python` `NumPy` `SciPy` `Matplotlib`
</details>
 
<details>
<summary><b>🟢 Undergraduate Research Assistant, NIAMT Ranchi</b> (Oct 2024 – May 2026)</summary>
 
*Advisor: Prof. H. Vignesh Babu*
**Kinetic Modelling and Experiments: Pb²⁺ Adsorption on Fe₃O₄@ZnO Nanocomposites**
- Built mean-field ODE and Gillespie KMC models of adsorption dynamics.
- Fitted rate constants with ensemble simulations and least squares.
- Applied pseudo-first/second-order kinetics and Langmuir and Freundlich isotherms.
- Compared ODE, KMC and experimental data.
- Synthesised Fe₃O₄, ZnO and Fe₃O₄@ZnO, including L-cysteine variants, by precipitation and hydrothermal methods.
- Ran batch adsorption and measured Pb²⁺ by atomic absorption spectroscopy.
 
`Python` `NumPy` `SciPy`
</details>
 
<details>
<summary><b>🟠 Summer Research Intern, IIT Gandhinagar</b> (June – July 2025)</summary>
 
*Advisor: Prof. Dr. Biswajit Mondal*
**NiAg@Cu Foam Electrodes for HMF Oxidation**
- Fabricated electrodes by electroless Ag deposition and potentiostatic Ni(OH)₂ electrodeposition.
- Studied alkaline HMF electro-oxidation by cyclic voltammetry and scan-rate analysis.
- Compared NiAg@Cu, NiCu, AgCu and bare Cu electrodes.
- Characterised morphology, composition, phases and surface chemistry (FESEM, EDS, XRD, XPS).
</details>
 
<details>
<summary><b>🔵 Research Intern, Myongji University, South Korea</b> (Feb – May 2025)</summary>
 
*Supervisor: Prof. Dr. Sanyul Ha*
**Computational Contact Mechanics: Mortar-Based FEM**
- Studied mortar-based segment-to-segment formulations for large-deformation, frictional contact.
- Examined contact locking and discontinuous force transfer in node-to-segment methods.
- Studied displacement, strain, stress and force residuals in a 1D finite element example.
</details>
 
<details>
<summary><b>🟤 Research Intern, Abu Dhabi University, UAE</b> (Sep – Dec 2024)</summary>
 
*Supervisor: Prof. Dr. Dinu Thomas*
**Auxetic Materials and Finite Element Analysis**
- Simulated re-entrant honeycombs under compression in ANSYS Workbench.
- Built geometries and meshes and set boundary conditions.
- Analysed total deformation and maximum principal elastic strain.
</details>
 
<details>
<summary><b>🟡 Summer Research Intern, IIT Bhilai</b> (June – July 2024)</summary>
 
*Advisor: Prof. Dr. Uday Raj*
**Metal–Organic Framework Coatings**
- Synthesised ZIF-8, ZIF-67, Cu-BTC, Cu-BDC and UiO-66 derivatives (solution, layer-by-layer, solvothermal).
- Coated cellulose/bamboo fabrics and aluminium by dip and spin coating.
- Studied phases and crystallinity by powder XRD.
- Measured coating loading and water retention gravimetrically.
</details>
 
<details>
<summary><b>⚪ Research Intern, IIIT Dharwad</b> (Mar – May 2024)</summary>
 
*Supervisor: Prof. Dr. Sunil C. K.*
**Amur Tiger Re-Identification with Transformers**
- Studied ViT, MGN and NFormer architectures on the ATRW dataset.
- Explored augmentation: resizing, flipping, colour transforms, normalisation, random erasing.
- Explored a ViT implementation and metrics (mAP, Top-1, Top-5).
 
`Python` `OpenCV` `Google Colab`
</details>
 
## 💻 Academic and Computational Projects
 
### 🌀 Quantum Simulation for Molecules and Materials (2026 – Present, independent)
- PySCF + Qiskit workflow for molecular electronic Hamiltonians.
- Classical reference calculations and electronic configurations.
- Active-space reduction, fermion-to-qubit mapping and VQE.
- Excitation-based ansätze and energy convergence against classical references.
 
### 🧊 Schwarz Primitive TPMS Lattices (B.Tech major project, Jan – May 2026, grade A+)
*Supervisor: Dr. Aruna Thakur*
- Implicit Fourier level-set geometry; 3×3×3 lattice at 9.4% relative density (voxelisation, Marching Cubes).
- B-Rep/STEP reconstruction with a hex-dominant/tetrahedral mesh.
- Compression from 0–30 N: structural steel, Ti-6Al-4V, magnesium alloy.
- Von Mises stress, deformation, apparent Young's modulus, mesh convergence and Gibson–Ashby validation.
 
<!-- HIDDEN UNTIL CONFIRMED. Delete this line and the closing marker only if you ran these simulations yourself.
### Gas Adsorption and Diffusion in Bio-MOF-11 (B.Tech semester project, Aug – Nov 2025)
*Supervisor: Dr. Aruna Thakur*
- GCMC simulations of single and binary adsorption of CO₂, CH₄ and H₂ across pressures.
- Isotherms, gas loading and selectivity at different compositions.
- Equilibrium MD self-diffusivities under different loadings.
- Preferential CO₂ adsorption, faster H₂ diffusion than CO₂, anisotropic transport.
-->
 
## 🧰 Technical Skills
| Area | Skills |
|---|---|
| Programming | Python, NumPy, SciPy, Matplotlib, C++ |
| First principles and atomistic | Quantum ESPRESSO, DFT, AIMD, NEB, LAMMPS, MD |
| Stochastic and molecular | KMC, Gillespie algorithm |
| Quantum | PySCF, Qiskit, Qiskit Aer, VQE |
| Computing | Linux, HPC, SLURM, Git, GitHub |
| Experimental | CVD, Raman, AFM, FESEM, XPS, XRD, EDS |
 
## 🌱 Currently Exploring
- **Scientific ML:** physics-informed and data-driven materials simulation.
- **ML interatomic potentials:** MACE and NequIP.
- **Graph neural networks:** atomic structures and interactions.
- **Accelerated simulation:** enhanced sampling, accelerated MD, multiscale modelling.
- **Quantum algorithms:** variational approaches to electronic structure.
- **Neuromorphic algorithms:** learning in spiking neural networks.
 
## 🎓 Education
**B.Tech in Mechanical Engineering**, National Institute of Advanced Manufacturing Technology, Ranchi (2026)
 
## 🤝 Connect
[niamtaryan@gmail.com](mailto:niamtaryan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aryan-ac-in/) · [Website](https://aryan-mat-research.github.io/aryan/)
 
<p align="center"><i>Developing computational methods to understand and simulate semiconductor materials.</i></p>
 
