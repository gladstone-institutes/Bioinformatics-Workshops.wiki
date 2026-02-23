### Description
The learning objectives for this workshop include 1) how to analyze RNA-seq data from raw gene counts, 2) how to model complex experimental designs and testing hypotheses to draw biological conclusions and 3) how to use generalized linear models implemented in R package edgeR.


### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). 

Prior experience with R and pre-processing of RNA-Seq data is required. See introductory workshops:
 * [Introduction to RNA-Seq Analysis](../wiki/Introduction-to-RNA-Seq-Analysis)
 * [Introduction to R](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki/Introduction-to-R-for-Data-Analysis)

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/2026Feb_IntemediateRNAseq.zip) to download the materials and the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/%5BSpring%202026%5D%20RNA-Seq%20II_%20Differential%20Gene%20Expression%20Analysis%20Using%20R.pdf).

We will be using the dataset and pipeline described in this [tutorial article by Chen et al.](https://f1000research.com/articles/5-1438/v2).

## Pre-workshop Instructions

Before the workshop, please make sure that you have [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/) installed on your laptops. Please also install the `statmod`, `pheatmap`, `edgeR`, `tidyverse`, `magrittr`, `org.Mm.eg.db` and `ggplot2` packages in R.
Follow this instructions:
1. Open Rstudio
2. Enter the commands below to install the required packages. 

install.packages("magrittr")

install.packages("statmod")

install.packages("pheatmap") 

install.packages("BiocManager")
BiocManager::install("edgeR")

BiocManager::install("org.Mm.eg.db")

install.packages("tidyverse")

install.packages("ggplot2")


3. Verify the correct installation uploading the library with library(package_name)


library(magrittr)

library(statmod)

library(pheatmap)

library(edgeR)

library(org.Mm.eg.db)

library(tidyverse)

library(ggplot2)

