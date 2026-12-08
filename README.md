# The Cultivation Resistance Atlas (CRAtlas)

[![R](https://img.shields.io/badge/R-4.5+-blue.svg)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**The Cultivation Resistance Atlas** is a metaculturomics machine learning framework designed to predict the "unculturability" of human microbiome bacteria. By integrating multi-body-site metagenomics, genomic metadata, and Random Forest classification, this pipeline computes a **Cultivation Resistance Score (CRS)** to prioritize targets for future culturomics experiments.

## 📊 Key Findings
*   Trained on **22,584 metagenomes** across 6 body sites.
*   Model achieves a True Out-Of-Bag (OOB) **AUC of 0.795**.
*   **16S gene completeness** and **genome streamlining** are the primary genomic drivers of unculturability.
*   The oral cavity harbors the highest fraction of uncultured abundance (38.0%).

## 📂 Repository Structure
*   `scripts/`: The complete R pipeline (Steps 00 to 13).
*   `data/`: Ignored in this repo. To reproduce, download data using `curatedMetagenomicData`, UHGG, and NCBI Assembly (see methods).
*   `outputs/`: Generated figures (Figure 1-4) and tables (Table 1).

## 🚀 Reproducibility
To reproduce the analysis, clone this repository and run the scripts in numerical order:

1. `scripts/00_setup.R` (Environment initialization)
2. `scripts/01_acquire_cmd.R` (Fetch `curatedMetagenomicData`)
3. `scripts/02a_species_filter.R` (Taxonomic filtering)
4. `scripts/03b_ncbi_labels.R` (Generate ground-truth labels)
5. `scripts/04b_complete_features.R` (Merge UHGG & NCBI features)
6. `scripts/05_machine_learning.R` (Train baseline Random Forest)
7. `scripts/07_functional_features.R` (Train final model with 16S/tRNA)
8. `scripts/13_full_final_outputs_fixed.R` (Generate full figures/tables)

## 📜 Data Sources
1. **Metagenomes:** `curatedMetagenomicData` (Bioconductor)
2. **Genomic Features:** UHGG (Unified Human Gastrointestinal Genome) v3.0
3. **Culturability Ground Truth:** NCBI Assembly database & UHGG metadata.

## ✍️ Citation
*(To be updated upon publication)*