# Inventory Clustering for Technological Imputation via K-Means 

## 📖 Project Overview


This repository contains an end-to-end data science workflow designed to segment pig production units and impute missing technological data. By combining statistical preprocessing, advanced clustering, and stratified matching, this framework ensures that missing values are replaced using donor profiles with similar inventory sizes and technological characteristics, successfully preserving the structural heterogeneity of the population. Rather than applying a generic global imputation, this analysis addresses data gaps through highly localized subpopulation profiles, providing a mathematically sound and operationally realistic methodology for handling missing information in agricultural microdata.

## 🌍 Language Versions

To ensure accessibility, the code and documentation for this project are available in two languages:


•	For the English version: Grouping_K-Means_and_tecnologies_imputation_ENGg file.

•	For the Spanish version: Grouping_K-Means_and_tecnologies_imputation_ESP file.

🛠️ Tech Stack & Libraries

•	Language: R

•	Data Manipulation & Pipeline: tidyverse (dplyr, readr)

•	Statistical Modeling & Clustering: stats (K-Means), cluster

•	Visualization: ggplot2


## 🔬 Key Methodological Steps


•	Skewness Mitigation: Applied a logarithmic transformation to the highly right-skewed inventory variable (CP112) to compress extreme values and stabilize variance across production units using a standard log1p approach: log(CP112 + 1).

•	Scale Equalization: Implemented Z-score standardization on the transformed variables to eliminate measurement scale effects, ensuring equal weight during distance calculations by subtracting the mean and dividing by the standard deviation.

•	Optimal Partition Selection: Evaluated the ideal number of clusters (K) by simultaneously analyzing internal cohesion and group separation via the Silhouette Method. This was complemented by the Elbow Method using Within-Cluster Sum of Squares (WSS) to identify the point of diminishing returns.

•	Local Minima Prevention: Executed the K-Means algorithm using K=2, fixing a random seed and utilizing multiple random initializations (nstart = 20) to guarantee stability and reproducibility.

•	Outlier-Aware Profile Extraction: Integrated technical review metadata to isolate "NOT DETECTED AS OUTLIER" records, calculating unbiased baseline descriptive statistics (mean, median, and quartiles) and technological adoption proportions via indicator functions.

•	Stratified Mode Imputation: Subdivided clusters by inventory deciles to establish homogeneous donor pools. Missing attributes for "UNJUSTIFIED" records were replaced using the stratum-specific statistical mode (the most frequent value within that specific cluster and decile bracket).

## 📊 Results & Conclusions

•	Mathematical Consistency: The silhouette index plot showed that the highest average coefficient is obtained when K=2. Consistently, the elbow plot evidenced a substantial drop in WSS at K=2 followed by marginal gains, confirming a mathematically robust partition.

•	Structural Validation: The two-cluster solution successfully isolated production units with lower stocks and lower technological intensity from those characterized by large-scale inventories and high technological adoption.

•	Imputation Integrity: By restricting the donor selection to specific cluster-decile brackets, the framework prevents demographic distortion, ensuring that imputed technological variables (CP141) strictly reflect the operational reality of similar production units.



