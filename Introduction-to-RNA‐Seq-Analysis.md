### Description
RNA-seq provides powerful insights into gene expression and cellular processes. Unlock the full potential of your RNA-seq data in this introductory, hands-on 3-session workshop covering a typical bulk RNA-seq workflow, from processing raw sequencing reads to identifying differentially expressed genes and interpreting their biological significance.  

In the first two sessions, you'll learn how to perform a quality check of raw data in the formats provided by sequencing centers, trim adapters, map reads to a reference genome, and tally gene-wise counts. In session 3, you'll then bring those counts into R to model complex experimental designs and test hypotheses using edgeR's generalized linear models to extract real biological meaning from your data.

### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate-level workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  

**Prerequisites for demo**: Participants should be comfortable running commands on the **Unix** command line and have prior experience with **R**.

## Materials
**Sessions I & II**
* [Slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-rna-seq/%5BSpring%202026%5D%20Introduction%20to%20RNA-seq%20analysis%20Workshop.pptx)
* [Hands-on materials](https://www.dropbox.com/scl/fi/t6hpshe59tkc933essal3/Fall_2026_IntroRNAseq_handson_Session_I-II.zip?rlkey=42fsy0e8l3dn38wa89azrtkyv&dl=0)  

**Session III**  
* Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/2026Feb_IntemediateRNAseq.zip) to download the materials and the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intermediate-r-rna-seq/%5BSpring%202026%5D%20RNA-Seq%20II_%20Differential%20Gene%20Expression%20Analysis%20Using%20R.pdf).
* We will be using the dataset and pipeline described in this [tutorial article by Chen et al.](https://f1000research.com/articles/5-1438/v2).

## Pre-Workshop Instructions

Please complete the following steps **before** the workshop.

### Sessions I & II

Follow the [setup guide](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/00_setup.html) before the workshop. In short, you will:

1. Install Docker Desktop
2. Verify the installation
3. Pull the workshop image
4. Download the [workshop data files](https://www.dropbox.com/scl/fi/t6hpshe59tkc933essal3/Fall_2026_IntroRNAseq_handson_Session_I-II.zip?rlkey=42fsy0e8l3dn38wa89azrtkyv&dl=0) and note their folder location

See the guide for OS-specific instructions and troubleshooting. 

### Session III
Before the workshop, please make sure that you have [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/) installed on your laptops. Please also install the `statmod`, `pheatmap`, `edgeR`, `tidyverse`, `magrittr`, `org.Mm.eg.db` and `ggplot2` packages in R.
Follow this instructions:
1. Open Rstudio
2. Enter the commands below to install the required packages. 
```r
install.packages("magrittr")
install.packages("statmod")
install.packages("pheatmap") 
install.packages("BiocManager")
BiocManager::install("edgeR")
BiocManager::install("org.Mm.eg.db")
install.packages("tidyverse")
install.packages("ggplot2")
```

3. Verify the correct installation uploading the library with library(package_name)
```r
library(magrittr)
library(statmod)
library(pheatmap)
library(edgeR)
library(org.Mm.eg.db)
library(tidyverse)
library(ggplot2)
```


## Additional preparation materials 
- During the workshop, we will focus on bulk RNA‑seq data analysis using fastq files as the starting point. We will not cover library preparation and sequencing. If you want background on these topics, please review this [slide deck](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-rna-seq/Library_preparation_slides.pptx) and this [Illumina RNA‑seq playlist](https://youtube.com/playlist?list=PLKRu7cmBQlaiQncJ1JA5y5ddgF81U0oOr).
- Familiarity with Unix is required for the demo. If you are not familiar with Unix, please watch the [recording](https://www.dropbox.com/scl/fo/m5bbadyqi6iic98i576or/AGomtYeXDBahXTj06CsN1hI) of our Intro to Unix workshop.


## Troubleshooting
See the [Troubleshooting section](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/00_setup.html#troubleshooting) of the setup guide.
 
## Online Learning
You can access these materials remotely at any time and go through them at your own pace.
Here's how:

1. Download the [data files](https://www.dropbox.com/scl/fi/t6hpshe59tkc933essal3/Fall_2026_IntroRNAseq_handson_Session_I-II.zip?rlkey=42fsy0e8l3dn38wa89azrtkyv&dl=0) and unzip the contents.
2. Follow the [Workshop guide](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/index.html) step by step. Each page explains the background on the tools and files used, with copy-paste-ready commands.
3. The [Slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-rna-seq/%5BSpring%202026%5D%20Introduction%20to%20RNA-seq%20analysis%20Workshop.pptx) contain notes below each slide with links to recommended reading material.


## Additional materials after completion

Refer to our workshop materials for [pathway analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki) and [materials from the UCSF library](https://github.com/UCSF-DSI/bulk_RNA_seq) for bulk RNA-seq analysis, which focuses on differential gene expression analysis. The library hosts its materials on the UCSF Collaborative Learning Environment, which you can visit by following a link in the description of their materials.

