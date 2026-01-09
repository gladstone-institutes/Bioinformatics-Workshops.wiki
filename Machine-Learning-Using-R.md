### Description
Machine learning is becoming increasingly important, not only in data science, but also in bioinformatics. Machine learning gives you the opportunity to find hidden patterns in your data and draw predictive conclusions. In this workshop, you’ll learn key machine learning concepts and approaches, and get hands-on practice with simple examples.


You’ll be introduced to topics including:
* Supervised and unsupervised machine learning
* Training data and test data sets
* Bias and variance
* Cross validation
* Performance evaluation

The hands-on practice will focus on the algorithms:
* K-means clustering (unsupervised)
* Random forest (supervised)

**Prior experience with R is required.** See introductory workshop:[Introduction to R for data analysis](https://github.com/gladstone-institutes/Bioinformatics-Workshops/wiki/Introduction-to-R-for-Data-Analysis)

---

### Learning Path
![Intermediate](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/intermediate.png)&nbsp;&nbsp; 

---

### Materials
_Coming soon ..._

---

### Pre-Workshop Instructions
Before the workshop, please ensure that R and RStudio are installed, and all required packages are set up. Completing these steps will ensure a smooth experience during the hands-on sessions.

**Setup Instructions**
1. Before the workshop, please install the following software on your laptop:
   a. **R** (version 4.0 or higher): [https://www.r-project.org/](https://www.r-project.org/)
   b. **RStudio** (free Desktop version): [https://posit.co/download/rstudio-desktop/](https://posit.co/download/rstudio-desktop/)

2. **Install Required R Packages**
    Open RStudio and run the following commands in the console to install all required packages:
    ```
    # Core packages
    install.packages("tidyverse")      # Data manipulation and visualization
    install.packages("skimr")          # Summary statistics
    install.packages("naniar")         # Missing data visualization

    # Machine learning packages
    install.packages("caret")          # ML framework and model training
    install.packages("randomForest")   # Random Forest algorithm

    # Clustering packages
    install.packages("cluster")        # Clustering algorithms
    install.packages("factoextra")     # Clustering visualization
    ```
    If prompted to install from source, type 'y' to confirm

3. **Verify installations:**
   After installation, verify that all packages load correctly by running:
    ```
    # Load all packages to check for errors
    library(tidyverse)
    library(skimr)
    library(naniar)
    library(caret)
    library(randomForest)
    library(cluster)
    library(factoextra)
    ```
    If all packages load without errors, you're ready!

If you see any errors, please try reinstalling the problematic package or reach out to us before the workshop.

---

### Troubleshooting

- **If `caret` installation fails**, you may need to install an additional dependency:
    ```
    install.packages("e1071")
    ```
- **On Mac/Linux**, some packages may require system libraries. If you encounter compilation errors, please contact us.

- **Behind a firewall?** If package installation fails due to network issues, try setting a different CRAN mirror:
    ```
    install.packages("tidyverse", repos = "https://cloud.r-project.org")
    ```

---

### ✅ Tips

- Restart R after installing multiple packages to ensure all dependencies load correctly.
- If a package fails to install, copy the exact error message and email us before the workshop or bring it to the first session. We will troubleshoot together.
