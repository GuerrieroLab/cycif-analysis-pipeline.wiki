# Image Analysis Workflow

This wiki provides a step-by-step guide for multiplexed image analysis, from raw imaging data to spatial and phenotypic analysis using a modular computational workflow.

The pipeline integrates the following tools:

- [MCMICRO](https://mcmicro.org/) for image pre-processing and quantification
- [OMERO](https://www.openmicroscopy.org/omero/) for ROI selection and annotation
- [Gater](https://github.com/labsyspharm/Gater) for cell-level gating and quality control
- [CycifAnalyzeR](https://github.com/kenichi-shimada/CycifAnalyzeR) for downstream spatial and quantitative analysis in R

---
## 🔁 Workflow Overview

### [[1. Run MCMICRO]]
Run MCMICRO to perform image stitching, illumination correction, segmentation, and quantification. The output includes single-cell intensity tables from various compartments (e.g., nuclear, cytoplasmic, membrane).

### [[2. ROI Annotation in OMERO]]
Use OMERO to define and export regions of interest (ROIs), aligning them with segmentation outputs from MCMICRO. These ROIs restrict analysis to biologically relevant areas.

### [[3. Perform gating with Gater]]
Use Gater for interactive, marker-based gating to assign cell types and export gated cell masks. This step supports manual calling of cells expressing individual markers.

### [[4. Merge Quantification Tables and Gates]]
Merge multi-compartment quantification outputs and apply thresholding to clean segmentation artifacts and exclude poor-quality cells.

### [[5. Spatial and Quantitative Analysis with CycifAnalyzeR]]
Compile gated data into CycifStack objects and analyze them using CycifAnalyzeR. This includes cell type validation, local density estimation, spatial pattern analysis, and statistical modeling.

### 6. Iterative QC
- [[6. Iterative QC/Review Quantification and Update ROIs]]

---

For step-by-step instructions and examples, explore the individual wiki pages linked above.
