### Description

This workshop will focus on the analysis of single-cell RNA-seq data starting from the raw counts matrices. You'll learn about quality control of the raw data, normalization, feature selection, dimensionality reduction, clustering, finding marker genes, and batch correction. You'll analyze data using R. 

**The discussions are organized in three sessions:**

* *Session 1*: Load the data, quality control, normalization, feature selection, dimensionality reduction.

* *Session 2*: Dimensionality reduction (continued), clustering, finding marker genes.

* *Session 3*: Advanced discussion on normalization, differential analysis, batch-correction, Q&A.


_Note: Attendance in all three sessions is highly recommended. Each session builds upon prior sessions._

**Required experience:**
- Familiarity with R and RStudio (e.g., reading in files, working with lists and dataframes)
- Some exposure to RNA-seq datasets

### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). Prior experience with RNA-Seq analysis is required. See introductory and intermediate workshops in the [RNA-Seq Analysis series](Home#rna-seq-analysis).

## Materials

1. The code and input data for the hands-on sessions can be downloaded [here](https://www.dropbox.com/scl/fi/xpz0silpx8to0wrlxdccz/scRNAseq_workshop_hands_on_materials.zip?rlkey=2oh5lafzrxsuc20kcxf7wzme9&dl=1).
2. Once the download completes, unzip the zip file and complete the pre-workshop instructions below.

## Pre-Workshop Instructions

Before the workshop, please complete the steps below to ensure a smooth experience during hands-on sessions. These steps might take **20–40 minutes**, as some packages may take a while to install.

1. **Install [R](https://www.r-project.org/) and [RStudio](https://docs.posit.co/ide/user/#direct-downloads-open-source)** (latest stable versions recommended).

2. **Install packages in RStudio**  
   Open RStudio and run each line below individually in the **Console**.  
   During installation, you may see prompts such as:
   - `Update all/some/none? [a/s/n]:` → type **a** and press Enter
   - `Do you want to install from sources the package which needs compilation? (Yes/no/cancel)` → type **y** and press Enter

   These are expected and not errors. Responding as mentioned above will continue the installation.

    ```r
    # ── CRAN packages ──
    install.packages("tidyverse")   # Data handling and visualization
    install.packages("Seurat")      # Single-cell RNA-seq analysis
    install.packages("sctransform") # Normalization
    install.packages("patchwork")   # Plot arrangement
    install.packages("future")      # Parallel processing of tasks
    install.packages("progressr")   # Progress bars for parallel processing
    install.packages("scCustomize") # Enhanced Seurat plotting
    install.packages("magrittr")
    install.packages("lme4")
    install.packages("gdata")

    # Verify Seurat version (must be 5.0 or higher)
    library(Seurat)
    packageVersion("Seurat")

    # ── Bioconductor packages ──
    if (!requireNamespace("BiocManager", quietly = TRUE))
        install.packages("BiocManager")
    BiocManager::install("glmGamPoi")
    BiocManager::install("muscat")
    if (!requireNamespace("SummarizedExperiment", quietly = TRUE))
        BiocManager::install("SummarizedExperiment")
    BiocManager::install("harmony")

    # BPCells is installed from r-universe instead of Bioconductor
    suppressWarnings(install.packages("BPCells", repos = c("https://bnprks.r-universe.dev", "https://r-project.org")))

    # Bioconductor dependencies required for the ssizeRNA package below
    BiocManager::install(c("Biobase", "edgeR", "limma", "qvalue"))

    # ssizeRNA CRAN package installed after the Bioconductor dependencies above
    install.packages("ssizeRNA", dependencies = TRUE)

    # ── GitHub packages ──  
    if (!requireNamespace("devtools", quietly = TRUE))
        install.packages("devtools")
    if (!requireNamespace("remotes", quietly = TRUE))  
        install.packages("remotes")
    if (!requireNamespace("pak", quietly = TRUE))
        install.packages("pak")
    pak::pak("gladstone-institutes/clustOpt")
    pak::pak("gladstone-institutes/LODopt")

    # Verify installations
    library(clustOpt)
    packageVersion("clustOpt")
    library(LODopt)
    packageVersion("LODopt")
    ```
    **Restart RStudio** after all packages above have installed successfully, before moving on to step 3.  
  
    If you encounter installation issues with **clustOpt** or **LODopt**, refer to the official troubleshooting guides:  
    - [clustOpt Installation Guide](https://gladstone-institutes.github.io/clustOpt/index.html#troubleshooting-installation)  
    - [LODopt Installation Guide](https://gladstone-institutes.github.io/LODopt/index.html#installation)  


3. **Download the hands-on materials**  
   Download [here](https://www.dropbox.com/scl/fi/xpz0silpx8to0wrlxdccz/scRNAseq_workshop_hands_on_materials.zip?rlkey=2oh5lafzrxsuc20kcxf7wzme9&dl=1) and unzip the folder.

4. **Verify your setup (IMPORTANT)**  
   For each file below, open it in RStudio and click the **Knit** button. If your packages installed correctly, RStudio will generate the corresponding HTML document. *Note: Knitting may take several minutes per file.*
   | File to open | Expected output |
   |---|---|
   | `session2/hands_on_component_session2.Rmd` | `session2/hands_on_component_output.html` |
   | `session3/homework_Session3.Rmd` | `session3/homework_Session3.html` |
   | `session3/Session3.Rmd` | `session3/Session3.html` |


### ✅ Tips

- Restart R (`Session → Restart R`) after installing all packages and before knitting, to ensure all dependencies load correctly.  
- If a package fails to install, copy the exact error message and email us before the workshop or bring it to the first workshop session. We will troubleshoot together.


## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. Download the materials for Sessions 1-3 as described above. Study the slide deck for a review of current practices in scRNA-seq analysis (Jan, 2023). 
2. Published [benchmarks](https://docs.google.com/document/d/1v7amOkxXTQLsuWLeSVxD6dLGydxgiv98VyFPbP9Xygk/edit) for different classes methods/analyses on single-cell RNA-seq data. 

