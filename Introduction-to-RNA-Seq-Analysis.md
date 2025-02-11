### Description
Gene expression is central to cell biology. Disease pathways often involve changes in the expression levels of at least some genes. RNA-seq has become one of the most popular experimental methods to quantify gene expression levels. This 2-day hands-on workshop will provide an introduction to a typical bulk RNA-seq protocol and focus on the data analysis steps for recovering actionable insights.

You’ll learn how to perform quality check of the raw data in the typical format provided by sequencing centers, process it by trimming adapters, map trimmed reads to a reference genome, and tally gene-wise counts. You’ll learn to analyze high-throughput data using docker, learn about various methods of quality control at each step, and interpret data formats such as FASTQ, BAM, and GFF. No prior RNA-seq experience is required.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the [RNA-Seq Analysis series](Home#rna-seq-analysis). No prior experience required. No prerequisites.

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/intro-rna-seq/Intro_to_RNA-seq_data_analysis.zip?raw=true) to download the materials.

## Pre-workshop instructions
1. Download and install Docker Desktop from [**the official website**](https://www.docker.com/products/docker-desktop/).

2. **macOS/Linux setup instructions:**
   * Open the Docker Dekstop and make sure it is running (signing in is not required).
   * Open a new terminal window and run the below commands:
     ```
     # the below command will print out the docker version if docker is running
     docker --version

     # get the docker image from https://hub.docker.com/r/nfcore/rnaseq/
     # we will be using this image for all the analyses
     docker pull nfcore/rnaseq 

     # check if the docker image was downloaded successfully
     docker images
     ```

3. **Windows setup instructions:**
   * Open the Docker Dekstop and make sure it is running (signing in is not required). If Docker Desktop gives a pop-up that it requires a newer WSL kernel version, open a new command prompt window and run the below command and then, restart Docker Desktop.
 	   `$ wsl --update`	   
   * Open a new command prompt window (as described [here](https://www.lifewire.com/how-to-open-command-prompt-2618089)) and run the below commands:
     ```
     # the below command will print out the docker version if docker is running
     docker --version

     # get the docker image from https://hub.docker.com/r/nfcore/rnaseq/
     # we will be using this image for all the analyses
     docker pull nfcore/rnaseq 

     # check if the docker image was downloaded successfully
     docker images
     ```

## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. Download the materials [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/intro-rna-seq/Intro_to_RNA-seq_data_analysis.zip?raw=true) and unzip the contents. 

2. Inside the downloaded folder is a slide deck that contains notes below each slide where you can find links to recommended reading material. 

3. Each section contains relevant background on the tools/tech and describes files that should be used as input to the tools. Please go through these step-by-step and read the suggested reading material.

## Additional materials after completion

Refer to our workshop materials for [pathway analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki) and [materials from the UCSF library](https://github.com/UCSF-DSI/bulk_RNA_seq) for bulk RNA-seq analysis, which focuses on differential gene expression analysis. The library hosts its materials on the UCSF Collaborative Learning Environment, which you can visit by following a link in the description of their materials.



