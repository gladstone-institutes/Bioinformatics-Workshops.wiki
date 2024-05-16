### Description
This three-session hands-on workshop will provide an introduction to a typical single-cell ATAC-seq protocol and focus on the data analysis steps to address unique computational challenges before the downstream analysis.
 
In the first two sessions (Part1) , you’ll learn how to perform quality checks of raw data in the typical format provided by sequencing centers, how to process the data, perform dimensionality reduction for visualization, clustering and cell type annotation, generate a gene score matrix to identify cell types, and perform motif and peak enrichment using ArchR. 

The third session (Part2) will include some additional advance analysis and an introduction to integrating single cell ATAC-seq data and single cell RNA-seq data.

_Note: Attendance in all three sessions is highly recommended. Each session builds upon prior sessions._

 
**Required experience:**
Prior attendance to scRNA-seq, bulk RNA-seq workshops or experience with analysis of transcriptomics data, as well as
familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)


### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop building upon the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with scRNA-seq or bulk RNA-seq is required. See introductory and intermediate workshops in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  

## Materials

The slides for Part1: Session 1 and 2 are [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-sc-atac-seq/Introduction%20to%20scATAC-seq%20data%20analysis%20with%20ArchR%20-%20May%2016%20-%2017.pdf).

1. There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/4q4y9cvskqxmk5zwktg6n/hands-on.zip?rlkey=1487j2s360uuvosoxgaqq89pb&dl=0).
2. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up. 
3. The zip file download should start. 
4. Unzip the zip file.

## Pre-workshop Instructions
1. Install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)
2. Install the packages required by ArchR:
```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("CNEr")

BiocManager::install("TFBSTools")

BiocManager::install("motifmatchr")

```
3. Install ArchR in RStudio using the instructions [here](https://www.archrproject.com//index.html).
4. Install the required packages in RStudio:
```
install.packages(c('Rcpp', 'RcppArmadillo', 'cowplot', 'Seurat', 'harmony'))

BiocManager::install("BSgenome.Hsapiens.UCSC.hg38")

install.packages('knitr', dependencies = TRUE)

require(devtools)

devtools::install_github("GreenleafLab/chromVARmotifs")

devtools::install_github("immunogenomics/presto")

# install ggplot2 version 3.4.4 
# newer versions of ggplot2 are not compatible with ArchR package
install_version("ggplot2", version = "3.4.4", repos = "http://cran.us.r-project.org") 

```
5. Restart RStudio.
6. Open the “ArchR_demo_1_create_arrow_files.Rmd” file (download [here](https://www.dropbox.com/scl/fi/4q4y9cvskqxmk5zwktg6n/hands-on.zip?rlkey=1487j2s360uuvosoxgaqq89pb&dl=0) as explained above) in RStudio.
7. Press the Knit button.
8. Install MACS using the instructions [here](https://github.com/macs3-project/MACS/blob/master/docs/INSTALL.md). This step is not required but good to have. If you face installation issues, please skip this step, you can use the default peak caller from ArchR.
9. If you have access to Wynton, you can alternatively follow [these instructions](https://github.com/gladstone-institutes/Bioinformatics-Workshops/edit/master/intro-sc-atac-seq/wynton_launch_instructions.txt) to get ready to run the demo.

Note: If you see a warning about installing from source, respond with ‘y’ for yes

If your installations were successful, RStudio will run all the steps and compile an HTML document that should look like the file named “ArchR_demo_1_create_arrow_files.html” in the workshop materials. It may take some time to run through all the steps.

