Gromacs_Urea_MD_HPC

This repository contains a Jupyter Notebook workflow for running protein molecular dynamics (MD) simulations in 8 M urea with GROMACS 2024.4.

The included example uses the nuclear receptor 3PRG structure to demonstrate:

Defining urea force fields and preparing topology

Adding the desired number of urea molecules and generating urea.pdb

Solvating the protein in water

Adding ions to neutralize the system

Energy minimization

NVT & NPT equilibration

Production MD run

Although designed for ACCRE (Vanderbilt University HPC cluster),
this workflow can be easily adapted to any HPC cluster or even a local GROMACS installation.

Would you like me to also add a small note under Usage explaining that users should interactively enter the number of urea molecules (e.g., 850) when prompted, so they know what to expect?

You said:
wriote readme
ChatGPT said:

Got it — here’s a clean, polished, and professional README incorporating everything we’ve discussed:

Gromacs_Solvated_MD_HPC

This repository contains a Jupyter Notebook workflow for running protein molecular dynamics (MD) simulations in 8 M urea using GROMACS 2024.4.

The included example uses the nuclear receptor 3PRG structure to demonstrate:

Defining urea force fields and preparing the topology

Adding the desired number of urea molecules and generating urea.pdb

Solvating the protein in water

Adding ions to neutralize the system

Energy minimization

NVT & NPT equilibration

Production MD run

Although designed for ACCRE (Vanderbilt University HPC cluster),
this workflow can be easily adapted to any HPC cluster or even a local GROMACS installation.

📂 Contents

Protein_Solvated_MD_Workflow.ipynb – Main Jupyter Notebook workflow

3PRG_model.pdb – Example input protein structure

Auto-generated .mdp files and SLURM job scripts for simulation runs

🖥️ Requirements

GROMACS 2024.4 (or compatible version)

SLURM workload manager (for HPC runs)

Python 3 + Jupyter Notebook

Important:
This notebook uses the GROMACS modules available on ACCRE, but you can easily adapt it to:

Other HPC systems – edit the module load lines to match your cluster’s GROMACS version

Systems without modules – source GROMACS manually:

source /path/to/gromacs/bin/GMXRC


Local machines – run the notebook interactively with your own GROMACS installation

🚀 Usage

Clone or download the repository

git clone https://github.com/<your-username>/Gromacs_Solvated_MD_HPC.git
cd Gromacs_Solvated_MD_HPC


Open the Jupyter Notebook

jupyter notebook Protein_Solvated_MD_Workflow.ipynb


Follow the step-by-step workflow

Define and include urea force field parameters

Run the interactive script to specify the number of urea molecules
(If you used 850 molecules in earlier steps, enter 850 when prompted)

Proceed through solvation, ion addition, minimization, equilibration, and production run

Submit jobs to SLURM
The notebook automatically generates SLURM job scripts that you can submit with:

sbatch job_script.slurm
