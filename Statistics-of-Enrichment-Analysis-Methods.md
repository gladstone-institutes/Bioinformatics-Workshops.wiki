# Description
The use of gene set or pathway enrichment methods is ubiquitous among those attempting to assign functional or mechanistic significance to results from high-throughput assays like RNA-sequencing. This workshop will focus on the theory behind some of these methods and also on the interpretation of the associated results. Even though different methods will be illustrated using R code, the emphasis will be more so on the understanding the background and assumptions and less on the actual implementation of the methods in R. There are other workshops conducted by the Bioinformatics Core focused on the implementation of these methods and the visualization of the associated results.

## Learning Path

![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate workshop in both the Biostats series and the Pathway Analysis series. The demos session will be conducted in R. The participants will be expected to have a basic understanding of statistics and experimental design, awareness of high-dimensional assays like RNA-seq, Mass Spectrometry etc., and also some familiarity with R code. 

## Material

All the material can be downloaded here in one [folder](https://www.dropbox.com/sh/z76jqluqkit2o2u/AAAQUFChyJcijQXX9v1uxcbNa?dl=0). Note, the files in the folder will be up-to-date. The material consists of

1. [Slides](https://www.dropbox.com/s/zpnp0ebmd2ras75/Stats_Enrich_Analyses.pptx?dl=0) which the instructor will go over.
2. A [R markdown file](https://www.dropbox.com/s/3lq5eb2tj2m3nup/Illustration_of_Enrichment_Analyses.Rmd?dl=0) describing the implementation of the different methods starting from raw count data.
3. A [html file](https://www.dropbox.com/s/ol0h5m1cmx0jh32/Illustration_of_Enrichment_Analyses.html?dl=0) with the output produced after "knitting" the above R markdown file.
4. A [RDS file](https://www.dropbox.com/s/qg65l8pb2c2v67w/bladder_cancer_tcga_summarized_experiment.rds?dl=0) that stores the SummarizedExperiment object with raw read count data from an RNA-seq experiment
5. A [RDS file](https://www.dropbox.com/s/i1agxwjdf2wf7kk/bladder_cancer_tcga_summarized_experiment_w_de_results.rds?dl=0) that stores a list of SummarizedExperiment objects. This list has only one element made up of the object referred to above. Additional information for the differential expression analyses are added to this object.
6. A [RData file](https://www.dropbox.com/s/1mytgt4esnl7qm7/databases.RData?dl=0) with information on three gene set databases - [Gene Ontology](http://geneontology.org), [WikiPathways](https://www.wikipathways.org/index.php/WikiPathways) and [PFOCR](https://gladstone-bioinformatics.shinyapps.io/shiny-25years/).
7. A [folder](https://www.dropbox.com/sh/ng9w29ipja4x28j/AAAif5zws90ZaSqvvjsq7wGYa?dl=0) with the results from all association analyses (gene expression, gene set/pathway association using each of 6 different methods).
8. A [decision flow-chart](https://www.dropbox.com/s/0cz2zxp9den60rk/Enrichment%20Analyses%20Flowchart.pdf?dl=0) guiding the choice of the right method to use for your own enrichment analyses. This will probably make sense only after you go over the material or attend the workshop.

## Pre-workshop instructions

Participants interested in running the code in the provided R markdown file will need to have [R]() on their computer and have/install the following R packages - [tidyverse](https://www.tidyverse.org), [magrittr](https://magrittr.tidyverse.org), [rSEA](https://cran.r-project.org/web/packages/rSEA/index.html) and the following [Bioconductor](https://bioconductor.org) packages - [clusterProfiler](https://bioconductor.org/packages/release/bioc/html/clusterProfiler.html),  [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html), [EnhancedVolcano](https://bioconductor.org/packages/release/bioc/html/EnhancedVolcano.html),  [SAFE](https://bioconductor.org/packages/release/bioc/html/safe.html),  [PADOG](https://bioconductor.org/packages/release/bioc/html/PADOG.html),  [GSEABenchmarkeR](https://bioconductor.org/packages/release/bioc/html/GSEABenchmarkeR.html). *Note:* Participants are not expected to run the code during the session though of course they are welcome to do so. 
