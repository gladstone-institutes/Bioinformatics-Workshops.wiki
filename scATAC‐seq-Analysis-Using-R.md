### Description
This three-session, hands-on workshop provides an introduction to a typical single-cell ATAC-seq analysis and focuses on the data analysis steps to address unique computational challenges before the downstream analysis. You'll learn how to perform quality checks of raw data in the typical format provided by sequencing centers, how to process the data, perform dimensionality reduction for visualization, clustering and cell type annotation, generate a gene score matrix to identify cell types, perform motif and peak enrichment, differential chromatin accessibility analysis and jointly analyze multi-omic (expression and chromatin accessibility) data sets using ArchR.  

_Note: Attendance at all sessions is highly recommended. The subsequent sessions build upon the previous ones._

**Required experience:**
* Prior attendance at an scRNA-seq or bulk RNA-seq workshop, or experience with analysis of transcriptomics data
* Familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)  

### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop building upon the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with scRNA-seq or bulk RNA-seq is required. See introductory and intermediate workshops in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  

## Materials
_Note: The download file is ~1-2 GB. However, running the workshop materials will generate additional files and the total disk usage can grow to **10-15 GB or more**. Please make sure you have sufficient free space on your computer before getting started._
1. There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/nuv5xw0a1eie5gmo1me78/scATACseq_workshop_hands_on_materials.zip?rlkey=a5yy0yngx97huwjz94zbp5lmv&st=8w6votq1&dl=0).
2. Open the link, press the download button (usually on the top right corner), and select "Direct Download" if a menu pops up.
3. The zip file download should start.
4. Unzip the zip file. You should have a folder called `scATACseq_workshop_hands_on_materials` containing a `data/` subfolder and 4 `.Rmd` files.  

## Slides
Please download the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/sc-atac-seq-analysis-using-r/%5BSPRING%202026%5D%20scATAC-seq%20Analysis%20Using%20R%20(May%2011-12%2C%202025).pdf) for the three sessions.

## Pre-Workshop Instructions
1. Install [R](https://www.r-project.org/) and [RStudio](https://posit.co/products/open-source/rstudio/).
2. **Mac users only:** Install the necessary [mandatory tools](https://mac.r-project.org/tools/) before proceeding with the R package installations below.
3. Install the packages required by ArchR:
    ```r
    if (!require("BiocManager", quietly = TRUE))
        install.packages("BiocManager")
    BiocManager::install("CNEr")
    BiocManager::install("TFBSTools")
    BiocManager::install("motifmatchr")
    ```
4. Install ArchR following the instructions [here](https://www.archrproject.com//index.html).
5. Install the remaining required packages:
    ```r
    install.packages(c("Rcpp", "RcppArmadillo", "cowplot", "harmony", "hdf5r",
                       "tidyverse", "patchwork", "magrittr", "ggplot2"))

    install.packages("Seurat")
    install.packages('knitr', dependencies = TRUE)
    install.packages("Matrix", type = "source")
    install.packages("irlba", type = "source")

    BiocManager::install("BSgenome.Hsapiens.UCSC.hg38")
    BiocManager::install("glmGamPoi")

    require(devtools)
    devtools::install_github("GreenleafLab/chromVARmotifs")
    devtools::install_github("immunogenomics/presto")
    ```
    > _Note: If prompted about installing from source, enter `y` (yes)._
6. Restart RStudio.
7. Download and unzip the workshop materials as described in the [Materials](#materials) section above.
8. Open `1_preprocess_scRNAseqdata.Rmd` in RStudio and click **Knit**.
9. Open `2_create_arrow_files_scATACseqdata.Rmd` in RStudio and click **Knit**.  

> _If your installations were successful, knitting each Rmd will run all the steps and generate an HTML report, one for each of the 2 Rmd files. This may take some time. Steps 8 and 9 are especially time-consuming (10-20 minutes each). Please make sure to complete all steps before the workshop._  

> _If you run into any issues, check the [known issues and resolutions](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/sc-atac-seq-analysis-using-r/ArchR_demo_issues_and_resolutions.txt) document._

#### Optional Steps
10. Install MACS3 following the instructions [here](https://macs3-project.github.io/MACS/docs/INSTALL.html). If you run into issues, skip this step. You can use ArchR's built-in peak caller instead.
11. *(Wynton users only)* If you have access to Wynton, you can alternatively follow [these instructions](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/sc-atac-seq-analysis-using-r/wynton_launch_instructions.txt) to get ready to run the demo.