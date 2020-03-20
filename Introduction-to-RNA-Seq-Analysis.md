### Description
Gene expression is central to cell biology. Disease pathways often involve changes in the expression levels of at least some genes. To quantify the expression levels, RNA-seq has become one of the most popular experimental methods. This hands-on workshop will provide an introduction to a typical bulk RNA-seq protocol and focus on the data analysis steps for recovering actionable insights. 

We will start with raw data in the typical format that is provided by sequencing centers. We will process it by trimming adapters, mapping trimmed reads to a reference genome, tallying gene-wise counts, and end with differential gene expression analysis. We will also look at various methods of quality control at each step, learn to interpret data formats such as FASTQ, BAM, and GFF, and discuss the relevant tools and technology. No prior RNA-seq experience is required. Bring your laptop and power adapter!

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). No prior experience required. No prerequisites.

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/intro-rna-seq/Intro_to_RNA-seq_data_analysis.zip?raw=true) to download the materials.

## Pre-workshop Instructions

This workshop utilizes the [Galaxy platform](https://usegalaxy.org/) for hands-on exercises. 

## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. The slide deck contains notes below each slide where you can find links to recommended reading material, including a link to get started with Galaxy. Each section contains relevant background on the tools/tech and describes files that should be used as input to tools on Galaxy. Please go through these step-by-step and read the suggested reading material.

2. The materials for this workshop focus on processing of raw reads to get the counts. The counts can be analyzed for differentially expressed genes, which can be subsequently used for identify pathways associated with biological conditions. The slide deck recommends a tutorial article by [Chen et al., 2016](https://f1000research.com/articles/5-1438/v2) for such analyses, which can performed in R. This article also describes how to process raw reads to get counts using R.

3. Refer to our workshop materials for [pathway analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki).

4. Refer to [materials from the UCSF library](https://github.com/UCSF-DSI/bulk_RNA_seq) for bulk RNA-seq analysis, which focuses on differential gene expression analysis. The library hosts its materials on the UCSF Collaborative Learning Environment, which you can visit by following a link in the description of their materials.



