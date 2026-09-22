### Description
RNA-seq provides powerful insights into gene expression and cellular processes. Unlock the full potential of your RNA-seq data in this introductory, hands-on 3-session workshop covering a typical bulk RNA-seq workflow, from processing raw sequencing reads to identifying differentially expressed genes and interpreting their biological significance.  

In the first two sessions, you'll learn how to perform a quality check of raw data in the formats provided by sequencing centers, trim adapters, map reads to a reference genome, and tally gene-wise counts. In session III, you'll then bring those counts into R to model complex experimental designs and test hypotheses using edgeR's generalized linear models to extract real biological meaning from your data.

### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate-level workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis).  

**Prerequisites for demo**: Participants should be comfortable running commands on the **Unix** command line and have prior experience with **R**.

## Materials
* [Slides](https://www.dropbox.com/scl/fi/ftcdy5n0o0xmjllc1sgsw/Fall-2026-Introduction-to-RNA-seq-analysis.pptx?rlkey=j5i1avlix7s12t4xgdqe32pyx&dl=0)
* Sessions I & II: [Hands-on materials](https://www.dropbox.com/scl/fi/t6hpshe59tkc933essal3/Fall_2026_IntroRNAseq_handson_Session_I-II.zip?rlkey=42fsy0e8l3dn38wa89azrtkyv&dl=0)
* Session III: [Hands-on materials](https://www.dropbox.com/scl/fi/cjxa8qwby75vfli1wr1sx/Fall_2026_IntroRNAseq_handson_Session_III.zip?rlkey=pvc8mb5qn3hs6a7yqrcx5p57f&dl=0)
* [Workshop guide](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/index.html): step-by-step setup and analysis commands for all three sessions
* We will be using the dataset and pipeline described in the [tutorial article by Chen et al.](https://f1000research.com/articles/5-1438/v2) for session III. 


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

Follow the [setup guide](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/03_setup_session3.html) before the workshop. In short, you will:

1. Install R and RStudio
2. Install the required R packages (`magrittr`, `statmod`, `pheatmap`, `BiocManager`, `edgeR`, `org.Mm.eg.db`, `tidyverse`, `ggplot2`)
3. Verify the installation
4. Download the [Session III materials](https://www.dropbox.com/scl/fi/cjxa8qwby75vfli1wr1sx/Fall_2026_IntroRNAseq_handson_Session_III.zip?rlkey=pvc8mb5qn3hs6a7yqrcx5p57f&dl=0)

See the guide for full installation steps and troubleshooting.


## Additional preparation materials 
- During the workshop, we will focus on bulk RNA‑seq data analysis using fastq files as the starting point. We will not cover library preparation and sequencing. If you want background on these topics, please review this [slide deck](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-rna-seq/Library_preparation_slides.pptx) and this [Illumina RNA‑seq playlist](https://youtube.com/playlist?list=PLKRu7cmBQlaiQncJ1JA5y5ddgF81U0oOr).
- Familiarity with Unix is required for the demo. If you are not familiar with Unix, please watch the [recording](https://www.dropbox.com/scl/fo/m5bbadyqi6iic98i576or/AGomtYeXDBahXTj06CsN1hI) of our Intro to Unix workshop.


## Troubleshooting

* Sessions I & II (Docker): see the [Troubleshooting section](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/00_setup.html#troubleshooting) of the setup guide.
* Session III (R/RStudio): see the [Troubleshooting section](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/04_differential_expression.html#troubleshooting) of the Session III guide.

## Online Learning
You can access these materials remotely at any time and go through them at your own pace.
Here's how:

1. Download the data files for [Sessions I & II](https://www.dropbox.com/scl/fi/t6hpshe59tkc933essal3/Fall_2026_IntroRNAseq_handson_Session_I-II.zip?rlkey=42fsy0e8l3dn38wa89azrtkyv&dl=0) and [Session III](https://www.dropbox.com/scl/fi/cjxa8qwby75vfli1wr1sx/Fall_2026_IntroRNAseq_handson_Session_III.zip?rlkey=pvc8mb5qn3hs6a7yqrcx5p57f&dl=0) and unzip the contents.
2. Follow the [Workshop guide](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_RNAseq/index.html) step by step. Each page explains the background on the tools and files used, with copy-paste-ready commands.
3. The [Slides](https://www.dropbox.com/scl/fi/ftcdy5n0o0xmjllc1sgsw/Fall-2026-Introduction-to-RNA-seq-analysis.pptx?rlkey=j5i1avlix7s12t4xgdqe32pyx&dl=0) contain notes below each slide with links to recommended reading material.


## Additional materials after completion

Refer to our workshop materials for [pathway analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki) and [materials from the UCSF library](https://github.com/UCSF-DSI/bulk_RNA_seq) for bulk RNA-seq analysis, which focuses on differential gene expression analysis. The library hosts its materials on the UCSF Collaborative Learning Environment, which you can visit by following a link in the description of their materials.
