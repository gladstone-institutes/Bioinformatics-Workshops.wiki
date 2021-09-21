### Description
The high-level language of R is considered one of the most powerful languages for quantitative analysis, statistics, and graphics. This workshop is designed for folks who have some experience in using R and are looking to take their R skills to the next level. We shall learn how to generate high-quality and publication-ready data visualizations using using R packages (such as ggplot2). A beginner-level knowledge of R is required. Bring your laptop with R and RStudio installed.

### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/intermediate.png)&nbsp;&nbsp; This is an intermediate workshop in the [R Scripting series](Home#data-analysis-using-r). Prior experience with R is required. See introductory workshop:
 * [Introduction to R for data analysis](../wiki/Introduction-to-R-for-Data-Analysis) 

## Materials

Click [here](https://github.com/gladstone-institutes/Bioinformatics-Workshops/raw/master/intermediate-r-data-visualization/Visualization_with_ggplot2.zip) to download the workshop materials.

## Pre-workshop Instructions

1. Install [R](https://www.r-project.org/) and [RStudio](https://rstudio.com/products/rstudio/) on your laptops.
2. Install [tidyverse](https://www.tidyverse.org/packages/) package in RStudio:
```
install.packages("tidyverse")
library(tidyverse)
```
3. Install the [reshape2] (https://github.com/hadley/reshape/tree/v1.4.4) package in RStudio:
```
install.packages("reshape2")
library(reshape2)
```
4. Install the [cowplot] (https://wilkelab.org/cowplot/) package in RStudio:
```
install.packages("cowplot")
library(cowplot)
```
5. Install the [gplots] (https://github.com/talgalili/gplots) package in RStudio:
```
install.packages("gplots")
library(gplots)
```

## Online Learning

1. See Chapter 3 of [R for Data Science](https://r4ds.had.co.nz/) book

2. [R Bootcamp](https://r-bootcamp.netlify.com/) is a “gentle and gradual introduction to manipulating and visualizing data in R using the tidyverse suite of packages”. Read more about it [here](https://education.rstudio.com/blog/2020/03/r-bootcamp/).

3. Check out this [short tutorial by Data Carpentry](https://datacarpentry.org/R-ecology-lesson/04-visualization-ggplot2.html)