### Description
The learning objectives for this workshop include: 1) How to go from a matrix of raw gene expression counts to differentially expressed genes. 2) How to analyze experimental designs that go beyond 2-group comparisons using edgeR’s generalized linear modeling capabilities. 3) Ways to test specific hypotheses using a joint model fit. Prerequisites: Previous experience programming in R and have taken the RNAseq Analysis in R workshop or similar courses. 

### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with R and pre-processing of RNA-Seq data is required. See introductory workshops:
 * [Introduction to RNA-Seq Analysis](../wiki/Introduction-to-RNA-Seq-Analysis)
 * [Introduction to R](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki/Introduction-to-R-for-Data-Analysis)

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/2025Oct_IntemediateRNAseq.zip) to download the materials and the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/%5BFall%202025%5D%20Intermediate%20RNA-seq%20data%20analysis%20using%20R.pdf).

We will be using the dataset and pipeline described in this [tutorial article by Chen et al.](https://f1000research.com/articles/5-1438/v2).

## Pre-workshop Instructions

Before the workshop, please make sure that you have [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/) installed on your laptops. Please also install the `statmod`, `edgeR`, `tidyverse`, `magrittr`, `org.Mm.eg.db` and `ggplot2` packages in R.
Follow this instructions:
1. Open Rstudio
2. Enter the commands below to install the required packages. 

install.packages("magrittr")

install.packages("pheatmap") 

install.packages("BiocManager")
BiocManager::install("edgeR")

BiocManager::install("org.Mm.eg.db")

install.packages("tidyverse")

install.packages("ggplot2")


3. Verify the correct installation uploading the library with library(package_name)


library(magrittr)

library(pheatmap)

library(edgeR)

library(org.Mm.eg.db)

library(tidyverse)

library(ggplot2)

## Online Learning

1. Refer to this [tutorial article by Chen et al.](https://f1000research.com/articles/5-1438/v2) for a step-by-guide.

2. Check out the [RNA-Seq Analysis with R Bioconductor module](https://courses.ucsf.edu/course/view.php?id=6137) in the UCSF library's Collaborative Learning Environment.