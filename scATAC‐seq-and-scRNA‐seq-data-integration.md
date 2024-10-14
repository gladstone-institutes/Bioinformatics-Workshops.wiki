### Description
This hands-on workshop will provide an introduction to integrating single-cell ATAC-seq data and single-cell RNA-seq data.

 
**Required experience:**
1. Prior attendance to scRNA-seq, bulk RNA-seq workshops or experience with analysis of transcriptomics data
1. Prior attendance at the [Introduction to scATAC-seq data analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki/Introduction-to-scATAC%E2%80%90seq-data-analysis) workshop, or experience with analysis of scATAC-seq data
1. Familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)


### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop building upon the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with scRNA-seq or bulk RNA-seq is required. See introductory and intermediate workshops in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  


## Materials
Note: The download materials for this workshop are huge. Please make sure you have ~10-15 GB of free space on your computer before downloading these materials.
1. There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/088v2hhpv0b050ee9unjw/hands-on.zip?rlkey=2k50r84yzw3vqc1u2p2wsb15l&dl=0).
2. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up. 
3. The zip file download should start. 
4. Unzip the zip file.

## Pre-workshop Instructions
1. Install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)
2. Install ArchR in RStudio using the instructions [here](https://www.archrproject.com//index.html).
3. Install the required packages in RStudio:
```
BiocManager::install(version = "3.19", force=TRUE)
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
# install ggplot2 version 3.4.4 newer versions of ggplot2 are not compatible with ArchR package
install_version("ggplot2", version = "3.4.4", repos = "http://cran.us.r-project.org") 
```
4. Restart RStudio.
5. Open the “1_preprocess_scRNAseqdata.Rmd” file (download [here](https://www.dropbox.com/scl/fi/088v2hhpv0b050ee9unjw/hands-on.zip?rlkey=2k50r84yzw3vqc1u2p2wsb15l&dl=0) as explained above) in RStudio.
6. Press the Knit button.
7. Repeat steps 5-6 for "2_create_arrow_files_scATACseqdata.Rmd" and "3_ArchR_analysis_scATACseqdata.Rmd".

Note: If you see a warning about installing from source, respond with ‘y’ for yes

If your installations were successful, RStudio will run all the steps and compile an HTML document - one for each of the 3 Rmd files that were knit. It may take some time to run through all the steps.
