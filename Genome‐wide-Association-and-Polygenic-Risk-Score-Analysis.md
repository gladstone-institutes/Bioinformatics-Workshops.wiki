### _**Note:**_ This workshop is currently not offered by the Bioinformatics core.

### Description 

After the human reference genome release, genome wide association studies (GWAS) have been performed to quantify the statistical association between common genetic variation and disease outcomes or quantitative traits, risk factors for diseases.
Thousands of single nucleotide polymorphisms (SNPs) associated with hundreds of risk factors and diseases have been published, but the biological mechanisms underlying most of the diseases are still unknown. 

Are the identified variants actually causing the disease?
What is the impact of the environment vs genetics in risk for diseases? 
What is the biological function of the variants mapping to the non-coding regions of the genome?
Is it possible to predict the individual population-wide disease risk?

These are some of the challenges of the Post-GWAS Era that we will discuss during this two-day workshop. The sessions will alternate foundational concepts of genomics and population genetics and practical analyses using genetic tools to perform genome-wide linear and logistic models, and to visualize the results using a Manhattan and quantile-quantile plots using online resources and R.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the Computational Genomics series. No prior experience is required. Understanding of simple statistical and genetics concepts and bash/R basics is required.

### Outline
Day1: Genetic concepts and demo I: genotypes QC, population stratification and visualization.

Day2: Methodology concepts and demo II: GWAS for qt and binary traits, visualization and PRS estimation.

### Materials
The slides are [here](https://www.dropbox.com/scl/fi/o9bo200s6mc4c7xj0zc7t/Workshop-GWAS-and-polygenic-risk-score-2023.pdf?rlkey=8qxt79zwd3odp3jnu8lwz7ixr&dl=0).

There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/qr9s1a8hq4bpmncweqam3/handson_plink.zip?rlkey=lpzakkmv17q4buusoouyb1xd5&dl=0).

1. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up.
2. The zip file download should start.
3. Unzip the zip folder (handson_plink ~900 Mb).
4. Please move the handson_plink/ folder to Desktop or to a preferred location

The folder include scripts and input files the we will be using in both session:

Day 1: step01 and step02

Day2: step03 through step06

### Pre-workshop instructions
The demo will use PLINK2 command line and simple R scripts.

Please note that the hands-ons part has only been tested on macs or linux machines.

Please install [PLINK2](https://www.cog-genomics.org/plink/2.0/) on your laptop 
1. Download the version based on your OS from 'binary downloads' session - column 'Development (21 Nov)'
2. Double click on the zip folder 
3. Right-click on the unzipped executable file 'plink2' - if asked about opening an app from an unidentified developer, please click 'open'.
4. Please copy plink2 executable file to ~/Desktop/handson_plink/ (or preferred location) 
5. Open your terminal and type ./plink2 to verify the correct installation

Please install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)
1. Open Rstudio
2. Install the package required:
```
install.packages("qqman")
```
3. Verify the qqman installation
```
library("qqman")
```
No error/warning message returned
