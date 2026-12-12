# Supplementary Materials for CLSP-SC Study

This repository contains supplementary materials for the paper:

> **“A comparison of formulations for the capacitated lot-sizing problem with setup carryover.”**

It provides detailed computational results for all benchmark instances, including upper and lower bounds, to facilitate reproducibility and independent validation of the reported results.

---

## Repository Structure

The repository is organized into two main folders:

### 1. `instances/`

This folder contains the benchmark instances used in our experiments.  
All instances were originally proposed by:

> Trigeiro et al. (1989)

---

### 2. `detailed_results/`

This folder contains detailed computational results and is composed of 12 subfolders.

#### 2.1 `CLSP/

Contains the results obtained by running the MILP formulation for CLSP with a time limit of **600 seconds**

#### 2.2 `MIP_015/`

Contains the results obtained by running the MILP formulation with a time limit of **15 seconds**.

#### 2.3 `MIP_030/`

Contains the results obtained by running the MILP formulation with a time limit of **30 seconds**.

#### 2.4 `MIP_060/`

Contains the results obtained by running the MILP formulation with a time limit of **60 seconds**.

#### 2.5 `MIP_120/`

Contains the results obtained by running the MILP formulation with a time limit of **120 seconds**.

#### 2.6 `MIP_240/`

Contains the results obtained by running the MILP formulation with a time limit of **240 seconds**.

#### 2.7 `MIP_480/`

Contains the results obtained by running the MILP formulation with a time limit of **480 seconds**.

#### 2.8 `MIP_600/`

Contains the results obtained by running the MILP formulation with a time limit of **600 seconds**.

#### 2.8 `MIP_600_Cuts_Disabled/`

Contains the results obtained by running the MILP formulation with a time limit of **600 seconds** with Gurobi Cuts Disabled.

#### 2.10 `MIP_3600/`

Contains the results obtained by running the MILP  for the best formulations with a time limit of **3600 seconds**.

#### 2.11 `Root_Node_Cuts_Disabled/`

Contains the results obtained by running the MILP formulation with a Root Node as a limit solution with Gurobi Cuts Disabled.

#### 2.12 `Root_Node_Cuts_Enabled/`

Contains the results obtained by running the MILP formulation with a Root Node as a limit solution with Gurobi Cuts Enabled.

Subfolders 2.2 through 2.12 are subdivided into 3 subfolders: `Facility_Location_Reformulation/` , `Shortest_Path_Reformulation/` and `Standard_Formulation/`.



All subfolders contain CSV files with the following columns:

| Column      | Description                |
|-------------|----------------------------|
| Instance    | Instance name              |
| LB          | Lower bound obtained       |
| UB          | Upper bound obtained       |
| status      | MIP solver status          |
| total_time  | Total CPU time (seconds)   |

---




---

## Reference

Trigeiro, W.W., Thomas, L.J., McClain, J.O.(1989).
*Capacitated lot sizing with setup times.* 
Management science 35(3), 353–366.