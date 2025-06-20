# Merge Quantification Tables and Gates

## multi-compartment quantification outputs and apply thresholding to clean segmentation artifacts and exclude poor-quality cells.

## Merge Quantification Tables
```R
columns_from_cyto <- c("HER2")
columns_from_nuclei <- c("ER", "PR", "AR", "Ki67", "p53")

cell[columns_from_cyto]   <- cyto[columns_from_cyto]
cell[columns_from_nuclei] <- nuclei[columns_from_nuclei]
```
After merging, gating thresholds are updated for each compartment using format_gates.R:

```R
columns_from_cell   <- c("CD163","CD68","PD1","PDL1")
columns_from_cyto   <- c("HER2")
columns_from_nuclei <- c("ER", "PR", "AR", "Ki67", "p53")
```
## Merge gates
```R
...
gt_combined <- rbind(gt_combined, gt_cell_rows)   # cellRing gates
gt_combined <- rbind(gt_combined, gt_cyto_rows)   # cytoRing gates
gt_combined <- rbind(gt_combined, gt_nuc_rows)    # nucleiRing gates
```
These prepared files are then loaded into Gater. The README notes that Gater was launched on the O2 cluster, where marker distributions were visualized to refine gating thresholds, and final CSVs were saved.
