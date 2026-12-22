# Computational results: Exact solution method for the multi-resource healthcare districting problem

This repository contains the detailed computational results of the paper

> P. Castillo, S. Elloumi, F. Quezada, V. Bucarey, S. Dávila-Gálvez. *Exact solution method for the multi-resource healthcare districting problem: balancing primary and secondary resource allocation.*

It reports the results of every configuration used in the paper, instance by instance, together with summary tables, including results by β and for each combination of enhancements.

## Instances

The 135 random instances come from **15 distinct graphs**: 5 graphs for each number of territorial units |V| ∈ {36, 54, 72}. Each graph is solved for |Q| ∈ {4, 6, 8} districts and β ∈ {0, 0.5, 1}, so the three values of β share the same graph and data. All runs use a time limit of 3600 seconds.

## Configurations

| Name | Description |
|---|---|
| DSF, MTZ, MCF | Formulation solved directly with Gurobi, without enhancements |
| +Props1-2 | Symmetry-breaking constraints of Propositions 1–2 |
| +S | Symmetry-breaking constraints of Propositions 1–3 |
| +F | Center fixing (Algorithm 1) |
| +H | Heuristic (Algorithm 3) used as initial solution |
| AFF, CF | Adapted asymmetric flow and cut formulations of Miyazawa et al. (2021), with Propositions 1–2 |

## Summary tables

Unless stated otherwise, *Time* and *#Nodes* are averages over the instances solved to optimality, *Gap* is the average optimality gap over the instances with a feasible solution, and a dash (–) means that no instance was solved to optimality. For configurations with the heuristic (+H), *Time* includes the running time of the heuristic.

### 1. Formulations without enhancements (Table 3)

| \|V\| | \|Q\| | MTZ Time | MTZ #opt | DSF Time | DSF #opt | MCF Time | MCF #opt |
|---|---|---|---|---|---|---|---|
| 36 | 4 | 2,230 | 4 | 2,089 | 7 | – | 0 |
| 36 | 6 | 1,723 | 10 | 1,854 | 7 | 2,704 | 1 |
| 36 | 8 | 1,703 | 3 | 1,284 | 3 | 371 | 1 |
| 54 | 4 | – | 0 | 2,938 | 1 | – | 0 |
| 54 | 6 | 1,919 | 5 | 3,021 | 2 | – | 0 |
| 54 | 8 | 1,162 | 1 | 2,119 | 1 | – | 0 |
| 72 | 4 | – | 0 | 1,869 | 3 | 3,275 | 1 |
| 72 | 6 | – | 0 | – | 0 | – | 0 |
| 72 | 8 | – | 0 | – | 0 | – | 0 |
| Total |  |  | 23/135 |  | 24/135 |  | 3/135 |

### 2. Formulations with all enhancements (Table 4)

| \|V\| | \|Q\| | MTZ+S+F+H Time | MTZ+S+F+H #opt | DSF+S+F+H Time | DSF+S+F+H #opt | MCF+S+F+H Time | MCF+S+F+H #opt |
|---|---|---|---|---|---|---|---|
| 36 | 4 | 414 | 15 | 246 | 15 | 1,920 | 13 |
| 36 | 6 | 6 | 15 | 8 | 15 | 44 | 15 |
| 36 | 8 | 1 | 15 | 2 | 15 | 9 | 15 |
| 54 | 4 | 1,048 | 8 | 614 | 12 | 2,102 | 4 |
| 54 | 6 | 10 | 15 | 13 | 15 | 116 | 15 |
| 54 | 8 | 7 | 15 | 5 | 15 | 25 | 15 |
| 72 | 4 | 162 | 8 | 596 | 10 | 2,297 | 4 |
| 72 | 6 | 14 | 15 | 13 | 15 | 78 | 15 |
| 72 | 8 | 5 | 15 | 5 | 15 | 16 | 15 |
| Total |  |  | 121/135 |  | 127/135 |  | 111/135 |

### 3. Ablation of the enhancements on DSF (Figure 3 and Table 5)

| Configuration | #opt | Time (s) | #Nodes | Gap (%) | Best time (s) |
|---|---|---|---|---|---|
| DSF | 24/135 | 2,006.6 | 70,683 | 20.90 | 514.2 |
| DSF+Props1-2 | 125/135 | 107.4 | 10,282 | 0.09 | 129.1 |
| DSF+S | 124/135 | 121.4 | 6,236 | 0.09 | 189.0 |
| DSF+F | 123/135 | 249.0 | 22,655 | 0.10 | 165.4 |
| DSF+H | 27/135 | 1,374.9 | 33,828 | 19.49 | 314.1 |
| DSF+S+F | 127/135 | 160.3 | 8,148 | 0.07 | 138.1 |
| DSF+S+F+H | 127/135 | 139.3 | 9,037 | 0.06 | 141.1 |

*Best time* is the average time at which the branch-and-bound finds its best solution, over all 135 instances; it does not include the running time of the heuristic.

### 4. Results by β

Formulations without and with all enhancements:

| Configuration | β=0 #opt | β=0 Time | β=0 #Nodes | β=0.5 #opt | β=0.5 Time | β=0.5 #Nodes | β=1 #opt | β=1 Time | β=1 #Nodes |
|---|---|---|---|---|---|---|---|---|---|
| MTZ | 6/45 | 1,614.5 | 166,784 | 7/45 | 2,573.7 | 320,853 | 10/45 | 1,431.1 | 54,871 |
| DSF | 11/45 | 1,966.5 | 62,572 | 3/45 | 2,082.9 | 62,849 | 10/45 | 2,027.8 | 81,956 |
| MCF | 1/45 | 3,275.1 | 11 | 0/45 | – | – | 2/45 | 1,537.5 | 6,652 |
| MTZ+S+F+H | 44/45 | 136.8 | 16,683 | 38/45 | 149.7 | 6,390 | 39/45 | 123.4 | 8,082 |
| DSF+S+F+H | 45/45 | 53.8 | 4,218 | 40/45 | 199.6 | 6,924 | 42/45 | 173.5 | 16,214 |
| MCF+S+F+H | 40/45 | 523.6 | 4,464 | 35/45 | 294.1 | 2,784 | 36/45 | 434.1 | 3,611 |

Enhancements on DSF:

| Configuration | β=0 #opt | β=0 Time | β=0 #Nodes | β=0.5 #opt | β=0.5 Time | β=0.5 #Nodes | β=1 #opt | β=1 Time | β=1 #Nodes |
|---|---|---|---|---|---|---|---|---|---|
| DSF | 11/45 | 1,966.5 | 62,572 | 3/45 | 2,082.9 | 62,849 | 10/45 | 2,027.8 | 81,956 |
| DSF+Props1-2 | 45/45 | 84.9 | 9,864 | 39/45 | 115.5 | 7,420 | 41/45 | 124.5 | 13,464 |
| DSF+S | 45/45 | 83.0 | 5,830 | 39/45 | 163.7 | 5,353 | 40/45 | 123.4 | 7,553 |
| DSF+F | 44/45 | 204.0 | 28,544 | 39/45 | 262.7 | 10,838 | 40/45 | 285.1 | 27,698 |
| DSF+H | 12/45 | 1,110.1 | 27,179 | 4/45 | 2,018.6 | 82,971 | 11/45 | 1,429.7 | 23,211 |
| DSF+S+F | 45/45 | 139.5 | 9,999 | 39/45 | 157.2 | 4,923 | 43/45 | 185.0 | 9,135 |
| DSF+S+F+H | 45/45 | 53.8 | 4,218 | 40/45 | 199.6 | 6,924 | 42/45 | 173.5 | 16,214 |

Each β value corresponds to 45 instances.

### 5. Comparison with the formulations of Miyazawa et al. (2021) (Table 8)

| Configuration | #opt | Time (s) | #Nodes | Gap (%) | Best time (s) |
|---|---|---|---|---|---|
| DSF+Props1-2 | 125/135 | 107.4 | 10,282 | 0.09 | 129.1 |
| AFF | 14/135 | 1,531.3 | 28,182 | 16.31 | 1,441.8 |
| CF | 90/135 | 262.3 | 808 | 1.26 | 603.8 |

By β:

| Configuration | β=0 #opt | β=0 Time | β=0 #Nodes | β=0.5 #opt | β=0.5 Time | β=0.5 #Nodes | β=1 #opt | β=1 Time | β=1 #Nodes |
|---|---|---|---|---|---|---|---|---|---|
| DSF+Props1-2 | 45/45 | 84.9 | 9,864 | 39/45 | 115.5 | 7,420 | 41/45 | 124.5 | 13,464 |
| AFF | 9/45 | 1,369.4 | 18,831 | 1/45 | 1,798.9 | 19,461 | 4/45 | 1,828.8 | 51,404 |
| CF | 31/45 | 447.4 | 1,395 | 29/45 | 253.3 | 765 | 30/45 | 79.6 | 242 |

### 6. Time to the best solution: DSF versus DSF+H (Section 5.2)

| Method | #opt | Avg. time to best (s) | Median (s) |
|---|---|---|---|
| DSF | 24/135 | 514.2 | 153.0 |
| DSF+H | 27/135 | 358.4 | 73.6 |

For DSF+H, the time to the best solution is the running time of the heuristic plus the time at which the branch-and-bound finds its best solution. In DSF+H, the subproblems of the heuristic are solved with DSF without symmetry-breaking constraints and center fixing, with a time limit of 360 seconds. DSF+H reaches its best solution faster than DSF in 82 of the 135 instances. Its best solution is better than that of DSF in 15 instances, equal in 113 and worse in 7.

### 7. Heuristic (Figure 4)

| Instances | Optimal (gap 0 vs BKS) | Gap ≤ 20% | Time < 10 s | Max time (s) |
|---|---|---|---|---|
| 135 | 32.6% | 83.7% | 73.3% | 107.3 |

Results of the heuristic within the enhanced DSF (time limit of 100 seconds). The gap is computed as 100 (z_H − z_BKS)/z_BKS, where z_H is the heuristic value and z_BKS the best known solution.

### 8. Integrality gap (Figure 5)

| beta | Average (%) | Median (%) | Min (%) | Max (%) |
|---|---|---|---|---|
| 0 | 6.44 | 4.37 | 0.00 | 24.80 |
| 0.5 | 26.69 | 27.83 | 0.33 | 59.57 |
| 1 | 54.19 | 75.98 | 0.00 | 95.88 |

The integrality gap is computed as 100 (z* − LB_avg)/z*, where LB_avg is the optimal value of the continuous relaxation of DSF (`Relax_value` in `1_formulations/DSF.csv`) and z* is the best solution found (`Best_ub` in `1_formulations/DSF_enhanced.csv`). The LP bound with center fixing (Relax_value in DSF_fixing.csv) is larger than LB_avg in 38 of the 135 instances; over these instances, the median fraction of the gap closed, 100 (LB_F − LB_avg)/(z* − LB_avg), is 18.5%.

### 9. Aggregated single-attribute surrogate, β = 0.5 (Table 6)

| \|V\| | \|Q\| | η^p multi | η^s multi | η^p aggregated | η^s aggregated | Difference (%) |
|---|---|---|---|---|---|---|
| 36 | 4 | 1,293.8 | 105.4 | 1,733.4 | 462.0 | 57.2 |
| 36 | 6 | 995.0 | 254.2 | 1,151.2 | 435.8 | 27.1 |
| 36 | 8 | 861.2 | 443.4 | 1,006.4 | 573.0 | 22.5 |
| 54 | 4 | 1,896.8 | 176.0 | 2,548.8 | 725.2 | 57.6 |
| 54 | 6 | 1,405.6 | 660.4 | 1,777.2 | 943.8 | 31.6 |
| 54 | 8 | 1,265.8 | 629.8 | 1,384.6 | 938.2 | 22.8 |
| 72 | 4 | 2,428.8 | 154.2 | 3,089.6 | 726.0 | 48.3 |
| 72 | 6 | 1,841.4 | 371.0 | 2,158.2 | 719.0 | 30.3 |
| 72 | 8 | 1,588.0 | 759.8 | 1,842.4 | 916.6 | 18.9 |
| Average |  | 1,508.5 | 394.9 | 1,854.6 | 715.5 | 35.2 |

The solutions of the surrogate are evaluated under objective (2a). Difference is computed as 100 (z_agg − z*)/z*.

### 10. Sensitivity analysis on D_max and α (Table 7)

| Configuration | Feasible | Time (s) | Gap (%) | #opt | In paper |
|---|---|---|---|---|---|
| Dmax c=2.5 | 135/135 | 30.8 | 0.00 | 135/135 | yes |
| Dmax c=3.5 | 135/135 | 1,538.5 | 1.22 | 98/135 | yes |
| alpha x 0.5 | 120/135 | 447.4 | 0.09 | 111/120 | no |
| alpha x 0.75 | 132/135 | 423.9 | 0.08 | 122/132 | yes |
| alpha x 1.25 | 135/135 | 341.4 | 0.08 | 126/135 | yes |
| alpha x 1.5 | 135/135 | 366.8 | 0.07 | 128/135 | no |

All runs use DSF+S+F. *Feasible* is the number of instances that are not infeasible under the given configuration; Time, Gap and #opt are computed over these instances. The configurations α × 0.5 and α × 1.5 are not reported in the paper.

## Files

| File | Content | Used in |
|---|---|---|
| `1_formulations/DSF.csv` | DSF solved directly with Gurobi (no enhancements) | Table 3, Fig. 3 (DSF) |
| `1_formulations/MTZ.csv` | MTZ solved directly with Gurobi | Table 3 |
| `1_formulations/MCF.csv` | MCF solved directly with Gurobi | Table 3 |
| `1_formulations/DSF_enhanced.csv` | DSF with all enhancements (Props 1-3, center fixing, heuristic) | Table 4, Fig. 3 (DSF+S+F+H), Fig. 5 |
| `1_formulations/MTZ_enhanced.csv` | MTZ with all enhancements | Table 4 |
| `1_formulations/MCF_enhanced.csv` | MCF with all enhancements | Table 4 |
| `2_enhancements_DSF/DSF_props1-2.csv` | DSF + Propositions 1-2 | Tables 5 and 8 |
| `2_enhancements_DSF/DSF_props1-3.csv` | DSF + Propositions 1-3 (DSF+S) | Table 5, Fig. 3 (DSF+S) |
| `2_enhancements_DSF/DSF_fixing.csv` | DSF + center fixing (DSF+F) | Fig. 3 (DSF+F) |
| `2_enhancements_DSF/DSF_props1-3_fixing.csv` | DSF + Propositions 1-3 + center fixing (DSF+S+F) | Baseline of Table 7 |
| `2_enhancements_DSF/DSF_heuristic.csv` | DSF + heuristic (DSF+H) | Fig. 3 (DSF+H), time to best solution |
| `3_heuristic/heuristic_in_DSF_H.csv` | Heuristic run inside DSF+H (subproblems with DSF, 360 s limit) | Time to best solution (Section 5.2) |
| `3_heuristic/heuristic_in_DSF_enhanced.csv` | Heuristic run inside enhanced DSF (100 s limit) | Fig. 4, Table 4 |
| `3_heuristic/heuristic_in_MTZ_enhanced.csv` | Heuristic run inside enhanced MTZ | Table 4 |
| `3_heuristic/heuristic_in_MCF_enhanced.csv` | Heuristic run inside enhanced MCF | Table 4 |
| `4_benchmark/AFF_props1-2.csv` | Adapted asymmetric flow formulation of Miyazawa et al. (2021) + Props 1-2 | Table 8 |
| `4_benchmark/CF_props1-2.csv` | Adapted cut formulation of Miyazawa et al. (2021) + Props 1-2 | Table 8 |
| `5_aggregated_surrogate/aggregated_runs.csv` | Aggregated single-attribute surrogate solved for beta = 0.5 | Table 6 |
| `5_aggregated_surrogate/imbalances_multi_vs_aggregated.csv` | Primary and secondary imbalances of both models under objective (2a) | Table 6 |
| `6_sensitivity/Dmax_2.5.csv` | DSF+S+F with Dmax c=2.5 | Table 7 |
| `6_sensitivity/Dmax_3.5.csv` | DSF+S+F with Dmax c=3.5 | Table 7 |
| `6_sensitivity/alpha_0.5.csv` | DSF+S+F with alpha x 0.5 | Not reported in the paper |
| `6_sensitivity/alpha_0.75.csv` | DSF+S+F with alpha x 0.75 | Table 7 |
| `6_sensitivity/alpha_1.25.csv` | DSF+S+F with alpha x 1.25 | Table 7 |
| `6_sensitivity/alpha_1.5.csv` | DSF+S+F with alpha x 1.5 | Not reported in the paper |

### Columns of the branch-and-bound files

| Column | Description |
|---|---|
| Instance | Graph identifier (1–5) for the given number of territorial units |
| V, Q, beta | Number of territorial units, number of districts and value of β |
| Best_ub, Best_lb | Best upper and lower bounds at the end of the run |
| Gap_opt | Optimality gap (%), 100 (Best_ub − Best_lb)/Best_ub |
| Relax_value | Optimal value of the continuous relaxation of the configuration |
| Gap_int | 100 (Best_ub − Relax_value)/Best_ub (%) |
| Total_Time | Running time of the heuristic plus branch-and-bound time (s), only for configurations with +H |
| Time | Branch-and-bound time (s) |
| Nodes | Number of explored branch-and-bound nodes |
| Root_lb, Root_ub | Best bound and best incumbent value at the first callback of the root node (Gurobi `MIPNODE_OBJBND` and `MIPNODE_OBJBST`); Root_ub is empty when no incumbent was available |
| Best_sol, Best_nodes, Best_time | Best solution found, and node and time (s) at which it was found |
| opt | 1 if the instance was solved to optimality, 0 otherwise |
| eta_p, eta_s | Primary and secondary imbalances of the best solution (when available) |
| Status | `infeasible` when the instance is infeasible (sensitivity files only) |

An empty cell means that the value is not available, for instance when no feasible solution was found within the time limit.

### Columns of the heuristic files

| Column | Description |
|---|---|
| Nodes_in_Lq | Total number of nodes in the lists L_q |
| Heuristic_sol | Value of the heuristic solution |
| LB_sol, Gap_milp | Lower bound and gap (%) of the MILP solved within the heuristic |
| Time | Running time of the heuristic (s) |
| BKS, Gap_BKS | Best known solution and gap (%) of the heuristic with respect to it |

### Columns of the aggregated surrogate files

| Column | Description |
|---|---|
| Best_ub_agg, Best_lb_agg | Bounds of the surrogate model |
| Obj_2a_agg | Value of the surrogate solution evaluated under objective (2a) |
| Obj_2a_multi | Value of the best solution of the multi-resource model |
| eta_p_*, eta_s_* | Primary and secondary imbalances of each model |
| Difference_pct | 100 (Obj_2a_agg − Obj_2a_multi)/Obj_2a_multi |

The code and instances are in the folders `Codes/` and `Instances/` of this repository. The folder `excel/` contains the same results in their original Excel format.
