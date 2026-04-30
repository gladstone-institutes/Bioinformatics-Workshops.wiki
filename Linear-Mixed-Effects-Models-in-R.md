### Description
We commonly work on experiments involving repeated measures. Examples include responses measured in cellular assays where the repeated measures may occur over multiple experimental batches, multiple plates, multiple wells within a plate etc. Data derived from behavior of mice assayed over consecutive trials would be another example of experiments involving repeated measures. The distinctions between biological and technical replicates become less clear in these scenarios. Standard statistical tests like t-tests, ANOVA are not applicable. Instead it requires the use of more sophisticated approaches, such as Linear Mixed Effect Modeling.

In this course, we will go over the motivation for the use of these models, the underlying description and assumptions behind them, example scenarios and code using R. 

We will also introduce a package [RMeDPower2](https://gladstone-institutes.github.io/RMeDPower2/index.html). This is an R package that provides complete functionality to analyse data coming from repeated measures experiments, i.e., where one has repeated measures from the same biological/independent units or samples. RMeDPower2 helps test the modeling assumptions one makes, identify outlier observations, outlier units at different levels of the design, estimates statistical power or perform sample size calculations, estimate parameters of interest and also to visualize the association being tested. The functionality is limited to testing associations of one predictor (continuous or categorical, e.g., disease status or brain pathology) along with one another covariate (e.g., gender status) in the context of hierarchical or crossed experimental designs.

### Materials
We will go over these [Session 1 slides](https://www.dropbox.com/scl/fi/9jlotdqhk8uudd2tihlzf/intro-linear-mixed-effects-models.pptx?rlkey=l43901o14dh75490byvu7zsv5&dl=1) and [Session 3 slides](https://www.dropbox.com/scl/fi/sroeni3flb1uty5nhhy1d/pipeline-for-mixed-effects-models-in-R.pptx?rlkey=hhv4zay4y15xz9ssjbowtbela&dl=1) during this workshop. The code used to fit the various linear mixed effects models discussed in the slides is in this [Session 2 RMarkdown file](https://www.dropbox.com/scl/fi/dwd7mjq90mv3ygp517ltq/LMM.Rmd?rlkey=hjk39e5ojvz3cw9cfmr92ofj6&dl=1) and the corresponding [Session 2 "knitted" html version](https://www.dropbox.com/scl/fi/f7li73uf2lifsubwp6c7u/LMM.html?rlkey=m1brf5tygdakiyfo0vukp7s7w&dl=1) is here. The code to demo the use of RMeDPower2 is in this [Session 3 RMarkdown file](https://www.dropbox.com/scl/fi/c3cw5ljjhvhd9uw4hlp5n/Illustrate_RMeDPower2.Rmd?rlkey=u6w9yip25jycgbig2rcky9fqm&dl=1).

### Required installations
 ```r
    # ── CRAN packages ──
    install.packages("lattice")   # to generate specific plots
    install.packages("ggplot2")   # for general plotting
    install.packages("dplyr")     # for data frame manipulation
    install.packages("magrittr")  # for data frame manipulation
    install.packages("lme4")      # workhorse implementation of mixed models
    install.packages("devtools"). # for installation of RMeDPower2

    # ── github packages ──
    devtools::install_github('gladstone-institutes/RMeDPower2', build_vignettes=TRUE)
```
### Other Resources
Our core led the development of an R package, RMeDPower2. The functions we developed are based on linear mixed effects models. This is the [website](https://gladstone-institutes.github.io/RMeDPower2/index.html) describing the tool. The package can be installed using the instructions provided on the the README page of the github repo linked to above. RMeDPower2 is an R package that provides complete functionality to analyse data coming from repeated measures experiments, i.e., where one has repeated measures from the same biological/independent units or samples. RMeDPower2 helps test the modeling assumptions one makes, identify outlier observations, outlier units at different levels of the design, estimates statistical power or perform sample size calculations, estimate parameters of interest and also to visualize the association being tested. The functionality is limited to testing associations of one predictor (continuous or categorical, e.g., disease status or brain pathology) along with one another covariate (e.g., gender status) in the context of hierarchical or crossed experimental designs.Please feel free to use this package in your own work and give us feedback, ask questions etc.