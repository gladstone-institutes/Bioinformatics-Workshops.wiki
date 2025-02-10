### Description
Gene expression is central to cell biology. Disease pathways often involve changes in the expression levels of at least some genes. RNA-seq has become one of the most popular experimental methods to quantify gene expression levels. This 2-day hands-on workshop will provide an introduction to a typical bulk RNA-seq protocol and focus on the data analysis steps for recovering actionable insights.

You’ll learn how to perform quality check of the raw data in the typical format provided by sequencing centers, process it by trimming adapters, map trimmed reads to a reference genome, and tally gene-wise counts. You’ll learn to analyze high-throughput data using docker, learn about various methods of quality control at each step, and interpret data formats such as FASTQ, BAM, and GFF. No prior RNA-seq experience is required.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). No prior experience required. No prerequisites.

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/intro-rna-seq/Intro_to_RNA-seq_data_analysis.zip?raw=true) to download the materials.

## Pre-workshop instructions

To ensure a smooth hands-on experience, please install the following tools before the workshop. These tools will allow you to perform quality control, trimming, alignment, and gene quantification.

**Required Software**
1. FastQC – Quality control tool for high-throughput sequencing data
2. Cutadapt – Trimming adapters and low-quality sequences
3. HISAT2 (version 2.1.0) – Read alignment program for RNA-seq data
4. FeatureCounts – Assigning sequence reads to genomic features

**Installation Steps**
1. FastQC (Quality Control)
   * 🔗 Download & Installation: [https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc](https://www.bioinformatics.babraham.ac.uk/projects/download.html#fastqc)
   * Important Notes for FastQC Installation
     * Download the zipped version (not an installer) for your operating system.
     * This ensures you can run FastQC from the command line in non-interactive mode (required for the workshop).
     * The fastqc wrapper script must be executable.
   * After Installation:
     * Linux/macOS:
       `#Unzip the downloaded file, open the terminal and navigate to the FastQC directory:
       cd /path/to/FastQC
       #Make the script executable:
       chmod +x fastqc
       #Run a test to ensure it works non-interactively:
       ./fastqc --help`
       
Windows:

Unzip the downloaded FastQC folder.
Open PowerShell and navigate to the folder:
powershell
Copy
Edit
cd C:\Path\To\FastQC
Run FastQC in command-line mode:
powershell
Copy
Edit
java -jar fastqc example.fastq.gz
Verify installation by running:
powershell
Copy
Edit
fastqc --help

## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. Download the materials [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/intro-rna-seq/Intro_to_RNA-seq_data_analysis.zip?raw=true) and unzip the contents. 

2. Inside the downloaded folder is a slide deck that contains notes below each slide where you can find links to recommended reading material. 

3. Each section contains relevant background on the tools/tech and describes files that should be used as input to the tools. Please go through these step-by-step and read the suggested reading material.

## Additional materials after completion

Refer to our workshop materials for [pathway analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki) and [materials from the UCSF library](https://github.com/UCSF-DSI/bulk_RNA_seq) for bulk RNA-seq analysis, which focuses on differential gene expression analysis. The library hosts its materials on the UCSF Collaborative Learning Environment, which you can visit by following a link in the description of their materials.



