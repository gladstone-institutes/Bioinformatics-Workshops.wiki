# Description
The use of gene set or pathway enrichment methods is ubiquitous among those attempting to assign functional or mechanistic significance to results from high-throughput assays like RNA-sequencing. This workshop will focus on the theory behind some of these methods and also on the interpretation of the associated results. Even though different methods will be illustrated using R code, the emphasis will be more so on the understanding the background and assumptions and less on the actual implementation of the methods in R. There are other workshops conducted by the Bioinformatics Core focused on the implementation of these methods and the visualization of the associated results.

## Learning Path

This is an intermediate workshop in both the Biostats series and the Pathway Analysis series. The demos session will be conducted in R. The participants will be expected to have a basic understanding of statistics and experimental design, awareness of high-dimensional assays like RNA-seq, Mass Spectrometry etc., and also some familiarity with R code. 

## Material

All the material can be downloaded here in one [folder](https://www.dropbox.com/s/4t6lvhgwpwvqa98/Stats_Enrich_Analyses_Materials_August_2021.zip?dl=0). Note, the files in the folder will be up-to-date. The material consists of

1. [Slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/Stats_Enrich_Analyses.pptx) which the instructor will go over.
2. A [R markdown file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/Illustration_of_Enrichment_Analyses.Rmd) describing the implementation of the different methods starting from raw count data.
3. A [html file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/Illustration_of_Enrichment_Analyses.html) with the output produced after "knitting" the above R markdown file.
4. A [RDS file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/bladder_cancer_tcga_summarized_experiment.rds) that stores the SummarizedExperiment object with raw read count data from an RNA-seq experiment
5. A [RDS file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/bladder_cancer_tcga_summarized_experiment_w_de_results.rds) that stores a list of SummarizedExperiment objects. This list has only one element made up of the object referred to above. Additional information for the differential expression analyses are added to this object.
6. A [RData file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/statistics-enrichment-analysis/databases.RData) with information on three gene set databases - [Gene Ontology](http://geneontology.org), [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) and [PFOCR](https://gladstone-bioinformatics.shinyapps.io/shiny-25years/).
7. A [folder](https://github.com/gladstone-institutes/Bioinformatics-Workshops/tree/master/statistics-enrichment-analysis/association_results) with the results from all association analyses (gene expression, gene set/pathway association using each of 6 different methods).

## Pre-workshop instructions

Participants interested in running the code in the provided R markdown file will need to have [R]() on their computer and have/install the following R packages - [tidyverse](https://www.tidyverse.org), [magrittr](https://magrittr.tidyverse.org), [rSEA](https://cran.r-project.org/web/packages/rSEA/index.html) and the following [Bioconductor](https://bioconductor.org) packages - [clusterProfiler](https://bioconductor.org/packages/release/bioc/html/clusterProfiler.html),  [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html), [EnhancedVolcano](https://bioconductor.org/packages/release/bioc/html/EnhancedVolcano.html),  [SAFE](https://bioconductor.org/packages/release/bioc/html/safe.html),  [PADOG](https://bioconductor.org/packages/release/bioc/html/PADOG.html),  [GSEABenchmarkeR](https://bioconductor.org/packages/release/bioc/html/GSEABenchmarkeR.html). *Note:* Participants are not expected to run the code during the session though of course they are welcome to do so. 
