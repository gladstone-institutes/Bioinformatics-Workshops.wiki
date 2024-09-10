### Description
Why do we perform experiments? What conclusions would we like to be able to draw from these experiments? Who are we trying to convince? How does the “magic” of statistics help us reach conclusions? 

As we attempt to make discoveries, we test new hypotheses using experimental data and hope that a skeptical and discerning person would start to believe the claims we make. Hypothesis testing, a branch of statistics, is a step we can rely on to bolster our claims. 

In this 2-day workshop you will gain a fundamental understanding of common hypothesis-testing concepts and terms, such as null hypothesis, alternative hypothesis, type I error, type II error, p-value, and power.


No background in statistics is required.

### Learning Path
![Novice](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/novice.png)&nbsp;&nbsp; This is an introductory workshop in the [Biostats series](Home#statistics-for-biologists) . No prior experience required. No prerequisites.

## Materials

* [Stats and HT presentation](https://www.dropbox.com/scl/fi/kvcc9rbm5nreq2anx9y2m/IntroStatsExpDesignHT.pptx?rlkey=bp5ako60qhcn0sxjdtziv63jk&dl=1) and [Experimental design presentations](https://www.dropbox.com/scl/fi/q2cwdtht7karl9ze2z72o/Intro-to-experimental-design-and-HT-Session-I_II-September-2024.pdf?rlkey=0va5q6qgpsnff8sex5aarnmro&dl=0): We will go over these slides during this workshop.
* [Code to go over](https://www.dropbox.com/scl/fi/4ba9eiu5fyhxncwzf7kiw/IntroStatsExpDesignHT.Rmd?rlkey=zkcoc7va7qw9io76sp6aaae7n&dl=1): We will work through this code during the workshop.
* [Code output](https://www.dropbox.com/scl/fi/4asaj2tey6dl3bqroosx0/IntroStatsExpDesignHT.html?rlkey=l26uy3vp62cgvmnn0u5wqhiqj&dl=1): The output of the above code is generated in this file.
* [Primer on testing](https://www.dropbox.com/s/aaa2pqa7v91j4rh/MuckeLabStatisticsPrimer_2019.docx?dl=0): This is a word document detailing a flowchart guiding you towards simple hypothesis tests. This was prepared with Lennart Mucke and his lab.


## Pre-workshop Instructions
Please download the materials for this workshop
Please open Rstudio and install the following R packages copying and pasting the following commands:

install.packages("dplyr")

install.packages("onewaytests")

install.packages("pwr")

install.packages("ggplot2")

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

1. Go over the [slides](https://github.com/gladstone-institutes/Bioinformatics-Workshops/tree/master/intro-experimental-design-hypothesis-testing/Sept2024).
2. Work through the code in the R markdown [file](https://www.dropbox.com/s/gqh2cji5nqb0s67/IntroStatsExpDesignHT_011723_demo_day3.Rmd?dl=0). You should be able to open it using [RStudio](https://rstudio.com/products/rstudio/) installed on your computer. You will need to install the dplyr, onewaytests, pwr, ggplot2, multtest packages to be able to run all the lines of the code. Please refer to the workshop instructions above.
3. As and when you need to test different hypotheses in your research and need guidance, try and consult the [primer](https://www.dropbox.com/s/aaa2pqa7v91j4rh/MuckeLabStatisticsPrimer_2019.docx?dl=0)
3. Email [Reuben](mailto:reuben.thomas@gladstone.ucsf.edu) or [Michela](mailto:michela.traglia@gladstone.ucsf.edu) if you have any questions.