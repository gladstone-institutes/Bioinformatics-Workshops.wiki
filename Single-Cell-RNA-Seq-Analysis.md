### Description

This workshop will focus on the analysis of single-cell RNA-seq data starting from the raw counts matrices. You'll learn about quality control of the raw data, normalization, feature selection, dimensionality reduction, clustering, finding marker genes, trajectory analysis, and network analysis of single-cell datasets. You'll analyze data using R, except for the network analysis using Cytoscape. 

**The discussions are organized in four sessions:**

* *Session 1*: Load the data, quality control, normalization, feature selection, dimensionality reduction.

* *Session 2*: Dimensionality reduction (continued), clustering, finding marker genes.

* *Session 3*: Advanced discussion on normalization, differential analysis, and batch-correction.

* *Session 4*: Network analysis of single-cell data, trajectory analysis, Q&A.

_Note: Attendance in all four sessions is highly recommended. Each session builds upon prior sessions._

**Required experience:**
- Familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)
- Some exposure to RNA-seq datasets

### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with RNA-Seq analysis is required. See introductory and intermediate workshops:
 * [Introduction to RNA-Seq Analysis](../wiki/Introduction-to-RNA-Seq-Analysis)
 * [Intermediate RNA-Seq Analysis Using R](../wiki/Intermediate-R-RNA-Seq-Analysis) 

## Materials

#### Sessions 1-2: 
1. There is a zip file at [this link](https://www.dropbox.com/s/l1zv3pk2qi5ibay/Sessions_1-2.zip?dl=0). (Note: In future updates, the file at this link needs to be manually replaced.)
2. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up. 
3. Select “Save File” and press OK. 
4. Unzip the zip file.

#### Session 3
1. The slides for this session can be found [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/single-cell-analysis/Session_3/Sessions_3.pptx).
2. The Rmarkdown file along with the support data and R code can downloaded in this zip [file](https://www.dropbox.com/s/pidjkdd9bzu0al0/Session_3.zip?dl=0).
3. Follow the instructions above to unzip this file.

#### Session 4
1. Here are the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/single-cell-analysis/Session_4/scNetViz-Pico2020.pptx) we will be going through.
2. Here is the [Rmd file](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/single-cell-analysis/Session_4/use_case_1.Rmd) we will be running. _Download from your browser using File > Save Page As..._

## Pre-workshop Instructions

#### Sessions 1-2
1. Install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)
2. Install [tidyverse](https://www.tidyverse.org/packages/) in RStudio:

```
install.packages("tidyverse")
library(tidyverse)
```

3. Install [Seurat](https://satijalab.org/seurat/install.html#cran) in RStudio:
```
install.packages('Seurat')
library(Seurat)
```
Note: If you see a warning about installing from source, respond with ‘y’ for yes

4. Open the “hands_on_component.Rmd” file in RStudio.
5. Press the Knit button.

If your installations were successful, RStudio will run all the steps and compile an HTML document that should look like the file named “hands_on_component_output.html” in the workshop materials. It may take some time to run through all the steps.


#### Session 3
I am assuming you have installed R, RStudio, Seurat and tidyverse per previous session. If not then please follow the instructions above. Then install the packages indicated below. You should be able to knit the associated R markdown file now.
1. Install [muscat](http://www.bioconductor.org/packages/release/bioc/html/muscat.html) and [SummarizedExperiment](http://www.bioconductor.org/packages/release/bioc/html/SummarizedExperiment.html) in RStudio:
```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("muscat")
BiocManager::install("SummarizedExperiment")
```
2. Install the following R packages

```
install.packages('magrittr')

```

Note: If you see a warning about installing from source, respond with ‘y’ for yes

2. Open the “Session3.Rmd” file in RStudio.
3. Press the Knit button.

If your installations were successful, RStudio will run all the steps and compile an HTML document that should look like the file named “Session3.html” in the workshop materials. It may take some time to run through all the steps.


#### Session 4
1. Follow the [installation steps for Cytoscape and RCy3](https://cytoscape.org/cytoscape-tutorials/presentations/modules/prep-advanced-automation/index.html#/). Skip the steps for R and RStudio if you already have those installed and up-to-date.
2. Launch Cytoscape and then visit these two pages to install Cytoscape apps:
* https://apps.cytoscape.org/apps/scnetviz
* https://apps.cytoscape.org/apps/stringapp

## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. Download the materials for Sessions 1-2 as described above. Study the slide deck for a review of current practices in scRNA-seq analysis (Nov, 2020). 
2. More on materials for Sessions 1-2 to be added shortly.
3. Published [benchmarks](https://docs.google.com/document/d/1v7amOkxXTQLsuWLeSVxD6dLGydxgiv98VyFPbP9Xygk/edit) for different classes methods/analyses on single-cell RNA-seq data. 

