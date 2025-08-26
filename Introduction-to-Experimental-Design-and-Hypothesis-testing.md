### Description
Why do we perform experiments? What conclusions would we like to be able to draw from these experiments? Who are we trying to convince? How does the “magic” of statistics help us reach conclusions? 

As we attempt to make discoveries, we test new hypotheses using experimental data and hope that a skeptical and discerning person would start to believe the claims we make. Hypothesis testing, a branch of statistics, is a step we can rely on to bolster our claims. 

In this 2-day workshop you will gain a fundamental understanding of common hypothesis-testing concepts and terms, such as null hypothesis, alternative hypothesis, type I error, type II error, p-value, and power.


No background in statistics is required.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the [Biostats series](Home#statistics-for-biologists) . No prior experience required. No prerequisites.

## Materials

* [Stats and HT presentation](https://www.dropbox.com/scl/fi/bbby0v5cwhs6rxwkcnwa3/IntroStatsExpDesignHT.pptx?rlkey=lds3nt8uip8p0p5e7adiwfna8&dl=1) and [Experimental design presentations](https://github.com/gladstone-institutes/Bioinformatics-Workshops/tree/master/intro-experimental-design-hypothesis-testing/Feb2025): We will go over these slides during this workshop.
* [Code to go over](https://www.dropbox.com/scl/fi/bjfhdsudei2poscmpo8f1/IntroStatsExpDesignHT.Rmd?rlkey=l7cs6repghkv8as9ocygebq3d&dl=1): We will work through this code during the workshop.
* [Code output](https://www.dropbox.com/scl/fi/o7pg5b30pvedvurx48g1p/IntroStatsExpDesignHT.html?rlkey=4ajx8fig8k686iqdowkx75pwv&dl=1): The output of the above code is generated in this file.
* [Primer on testing](https://www.dropbox.com/s/aaa2pqa7v91j4rh/MuckeLabStatisticsPrimer_2019.docx?dl=0): This is a word document detailing a flowchart guiding you towards simple hypothesis tests. This was prepared with Lennart Mucke and his lab.
* Play around with your understanding of Type I and Type II error, p-value and statistical power using this [app](https://www.dropbox.com/scl/fi/fckfc477w866uq4qxuqml/app.r?rlkey=vnrf9s8wt99cama6cpaxqzqpv&dl=0). On your Rstudio console, type: runApp("~/Downloads/app.r"). Else, you can click the button "Run App" at the top of your RStudio session.


## Pre-workshop Instructions
Please download the materials for this workshop
Please open Rstudio and install the following R packages copying and pasting the following commands:

install.packages("dplyr")

install.packages("onewaytests")

install.packages("pwr")

install.packages("ggplot2")

install.packages("shiny")

if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("multtest")

Check if the installation was successful copying and pasting the following commands to upload the libraries in R:

library(dplyr)

library(onewaytests)

library(pwr)

library(ggplot2)

library(multtest)


## Online Learning
You can access these materials remotely at any time and go through them at your own pace. 
Here's how:

1. Go over the [slides](https://www.dropbox.com/scl/fi/bbby0v5cwhs6rxwkcnwa3/IntroStatsExpDesignHT.pptx?rlkey=lds3nt8uip8p0p5e7adiwfna8&dl=1).
2. Work through the code in the R markdown [file](https://www.dropbox.com/scl/fi/bjfhdsudei2poscmpo8f1/IntroStatsExpDesignHT.Rmd?rlkey=l7cs6repghkv8as9ocygebq3d&dl=1). You should be able to open it using [RStudio](https://rstudio.com/products/rstudio/) installed on your computer. You will need to install the dplyr, onewaytests, pwr, ggplot2, multtest packages to be able to run all the lines of the code. Please refer to the workshop instructions above.
3. As and when you need to test different hypotheses in your research and need guidance, try and consult the [primer](https://www.dropbox.com/s/aaa2pqa7v91j4rh/MuckeLabStatisticsPrimer_2019.docx?dl=0)
4. Play around with your understanding of Type I and Type II error, p-value and statistical power using this [app](https://www.dropbox.com/scl/fi/mjerllzluwinzgs57hlgl/sampling_distribution_app.r?rlkey=enp3babhgra5jws47efnhuui1&dl=1). On your Rstudio console, type: runApp("~/Downloads/app.r"), else you can click the button "Run App" at the top of your RStudio session.
5. Email [Reuben](mailto:reuben.thomas@gladstone.ucsf.edu) or [Michela](mailto:michela.traglia@gladstone.ucsf.edu) if you have any questions.