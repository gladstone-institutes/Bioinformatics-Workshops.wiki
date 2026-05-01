### Description
This three-session, hands-on workshop provides an introduction to a typical single-cell ATAC-seq analysis and focuses on the data analysis steps to address unique computational challenges before the downstream analysis. You’ll learn how to perform quality checks of raw data in the typical format provided by sequencing centers, how to process the data, perform dimensionality reduction for visualization, clustering and cell type annotation, generate a gene score matrix to identify cell types, perform motif and peak enrichment, differential chromatin accessibility analysis and jointly analyze multi-omic (expression and chromatin accessibility) data sets using ArchR.  

_Note: Attendance at all sessions is highly recommended. The subsequent sessions build upon the previous ones._

**Required experience:**
* Prior attendance at an scRNA-seq or bulk RNA-seq workshop, or experience with analysis of transcriptomics data
* Familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)  

### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop building upon the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with scRNA-seq or bulk RNA-seq is required. See introductory and intermediate workshops in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  

## Materials
_Note: The download materials for this workshop are huge. Please make sure you have **~10-15 GB of free space** on your computer before downloading these materials._
1. There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/jp8hssqtmdbbkaofyttnz/hands-on.zip?rlkey=9l5rp4xw8d6y7oc5zdfkz0rwo&dl=0).
2. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up. 
3. The zip file download should start. 
4. Unzip the zip file.  

## Pre-workshop Instructions
1. Install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)  
2. For Mac users, install the necessary [mandatory tools](https://mac.r-project.org/tools/) before proceeding with the installation of R packages.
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
install.packages("hdf5r")
install.packages('Seurat')
install.packages('tidyverse')
install.packages('patchwork')
install.packages('magrittr')
install.packages("Matrix", type = "source")
install.packages("irlba", type = "source")

require(devtools)
devtools::install_github("GreenleafLab/chromVARmotifs")
devtools::install_github("immunogenomics/presto") 
```  
_Note: If you see a warning about installing from source, respond with ‘y’ for yes_  
5. Restart RStudio.  
6. Open the “1_preprocess_scRNAseqdata.Rmd” file (download [here](https://www.dropbox.com/scl/fi/jp8hssqtmdbbkaofyttnz/hands-on.zip?rlkey=9l5rp4xw8d6y7oc5zdfkz0rwo&dl=0) as explained above) in RStudio.  
7. Press the Knit button.  
8. Repeat steps 6-7 for "2_create_arrow_files_scATACseqdata.Rmd".  
9. Install MACS using the instructions [here](https://macs3-project.github.io/MACS/docs/INSTALL.html). This step is _not required_ but good to have. If you face installation issues, please skip this step, you can use the default peak caller from ArchR.  
10. If you have access to Wynton, you can alternatively follow [these instructions](https://github.com/gladstone-institutes/Bioinformatics-Workshops/edit/master/intro-sc-atac-seq/wynton_launch_instructions.txt) to get ready to run the demo.  

If your installations were successful, RStudio will run all the steps and compile an HTML document - one for each of the 2 Rmd files that were knit. It may take some time to run through all the steps.