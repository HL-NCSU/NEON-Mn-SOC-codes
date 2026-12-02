
## Data source

Soil physical and chemical properties from the NEON Distributed Initial
Characterization product (DP1.10047.001), 47 terrestrial sites.

## Repository structure

scripts/
├── 01_load_packages                
├── 02_load_data                   
├── 03_prepare_data                 
├── 04_table1_correlations         
├── 05_table2_horizon_r             
├── 06_figure1_map                
├── 07_figure2_scatter, Fe/Al/Mn/pH-SOC             
├── 08_figure3_Fe/Al-SOC horizon   
├── 09_figure4_Mn-SOC horizon
├── 10_figure5_Mn-SOC slope
├── 11_figure6_Mn quartiles-SOC
├── 12_figure7_MnKCl-SOC site level
├── 13_figure8_Mean clay content
└── 14_export_data       

## How to run

Run scripts in numerical order from the project root directory.

## Requirements

R version 4.5.2 with: dplyr, tidyr, purrr, ggplot2, cowplot, sf, maps, ragg.
