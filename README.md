# Molecular Docking of Acetylcholinesterase (AChE)

This project focuses on performing molecular docking of a ligand with Acetylcholinesterase (AChE) using AutoDock to evaluate binding affinity and structural stability. The docking results were further analyzed using RMSD and visualized in PyMOL.

---

##  Objective

To investigate the binding interaction between a ligand and Acetylcholinesterase (AChE) through molecular docking and evaluate the stability of the complex using RMSD analysis.

---

##  Tools & Software

- AutoDock 4
- AutoGrid
- PyMOL
- GROMACS (for further MD preparation)

---

##  Methodology

1. Protein preparation (removal of water molecules, addition of hydrogens)
2. Ligand preparation and conversion to PDBQT format
3. Grid box generation using AutoGrid
4. Molecular docking using AutoDock
5. Selection of best docking pose based on binding energy
6. Structural alignment and RMSD calculation using PyMOL

---

##  Results

- **Best Binding Energy:** -11.46 kcal/mol  
- **RMSD:** 0.777 Å  

---

##  Files Description

- `Clean_AChE.pdb` → Prepared protein structure  
- `ligand.pdbqt` → Ligand file  
- `dock_conf*.pdbqt` → Docking conformations  
- `dock.dlg` → Docking log file  
- `best_pose.pdb` → Best docking pose  
- `Reference_Ligand.pdb` → Reference structure  

---

##  Key Insights

- Strong binding affinity observed between ligand and AChE  
- Low RMSD indicates stable binding conformation  
- Docking results support potential inhibitory interaction  

---

## Future Work

- Perform Molecular Dynamics (MD) simulation  
- Binding free energy calculation (MM-PBSA)  
- Comparative docking with multiple ligands  

---

##  Author

Sara Nadeem  
MSc Computational Biology | Bioinformatics  
