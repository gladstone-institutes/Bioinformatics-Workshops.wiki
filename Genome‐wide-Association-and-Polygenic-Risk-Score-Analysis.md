### Description 

After the human reference genome release, genome wide association studies (GWAS) have been performed to quantify the statistical association between common genetic variation and disease outcomes or quantitative traits, risk factors for diseases.
Thousands of single nucleotide polymorphisms (SNPs) associated with hundreds of risk factors and diseases have been published, but the biological mechanisms underlying most of the diseases are still unknown. 

Are the identified variants actually causing the disease?
What is the impact of the environment vs genetics in risk for diseases? 
What is the biological function of the variants mapping to the non-coding regions of the genome?
Is it possible to predict the individual population-wide disease risk?

These are some of the challenges of the Post-GWAS Era that we will discuss during this two-day workshop. The sessions will alternate foundational concepts of genomics and population genetics and practical analyses using genetic tools to perform genome-wide linear and logistic models, and to visualize the results using a Manhattan and quantile-quantile plots using online resources and R.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the Computational Genomics series. No prior experience is required. Understanding of simple statistical and genetics concepts and R basics is required.

### Materials
There is a zip file with code and data at [this link](https://www.dropbox.com/scl/fi/nvzbrv636sa5ssk1qn5gj/handson_plink.zip?rlkey=iuppwgdr5zhis2apmksy2l5ce&dl=0).

1. Open the link, press the download button (usually on the top right corner), and select “Direct Download” if a menu pops up.
2. The zip file download should start.
3. Unzip the zip file (~900 Mb).

### Pre-workshop instructions
Please install [PLINK2](https://www.cog-genomics.org/plink/2.0/) on your laptop 
1. Download the version from 'binary downloads' session - column 'Development (30 Oct)'
2. Double click on the zip folder
3. Click on the unzipped file 'plink2' and click open 

Please install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/)
1. Open Rstudio
2. Install the package required:
```
install.packages("qqman")

```
