# Gromacs_Urea_MD_HPC

This repository contains a **Jupyter Notebook workflow** for running **protein molecular dynamics (MD) simulations in 8 M urea** using **GROMACS 2024.4**.  

---

## 🧪 Overview  

This workflow demonstrates how to prepare and simulate a protein system in the presence of urea.  
Using the **nuclear receptor 3PRG structure** as an example, it covers:  

- **Defining urea force fields** and preparing the topology  
- **Adding urea molecules** and generating `urea.pdb`  
- **Solvating the protein** in water  
- **Adding ions** to neutralize the system  
- **Energy minimization**  
- **NVT & NPT equilibration**  
- **Production MD run**  

Although designed for **ACCRE (Vanderbilt University HPC cluster)**,  
the workflow can be easily adapted to **other HPC clusters** or even a **local GROMACS installation**.  

---

## 📂 Repository Contents  

- **Urea_Protein_Solvated_MD_Workflow.ipynb** – Main Jupyter Notebook workflow  
- **3PRG_model.pdb** – Example protein structure  
- Auto-generated `.mdp` parameter files  
- Auto-generated SLURM job scripts for HPC submission  

---

## 🖥️ Requirements  

- **GROMACS 2024.4** (or a compatible version)  
- **SLURM workload manager** (for HPC runs)  
- **Python 3 + Jupyter Notebook**  

> **Important:**  
> - On ACCRE, the notebook loads the required GROMACS modules automatically.  
> - On other systems, adjust the `module load` lines to match your environment.  
> - If modules are not available, manually source GROMACS:  
>   ```bash
>   source /path/to/gromacs/bin/GMXRC
>   ```  

---

## 🚀 Usage  

1. **Clone or download the repository**  
   ```bash
   git clone https://github.com/<your-username>/Gromacs_Solvated_MD_HPC.git
   cd Gromacs_Solvated_MD_HPC
