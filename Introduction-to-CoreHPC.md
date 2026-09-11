### Description
Are you reaching the limits of your laptop? Are you new to working on clusters and high performance computing (HPC)? New to CoreHPC, or migrating from Wynton? This workshop will start with basic definitions for computing in a cluster environment, including types of nodes, partitions and containers. We will cover how to access the cluster, transfer files, submit jobs and run analyses. By the end of this workshop you should be comfortable with...

 * Getting around CoreHPC
 * Transferring files to and from CoreHPC
 * Submitting jobs to the SLURM queue system
 * Launching pipelines
 * Finding available software modules and container resources
 * Building and running your own custom containers

### Learning Path
![Advanced](https://github.com/gladstone-institutes/Bioinformatics-Workshops/blob/master/images/advanced.png)&nbsp;&nbsp; This is an advanced workshop in the [Computer Skills series](Home#computer-skills-for-data-science). Prior experience with command line is required. See introductory workshop:
* [Introduction to unix command line](../wiki/Unix-Command-Line)

## Materials

- [Part 1 Slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Intro_to_CoreHPC_Part_1.html)
    -   [Part 1 PDF formatted slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Intro_to_CoreHPC_Part_1.html?print-pdf)
- [Part 2 Slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Intro_to_CoreHPC_Part_2.html)
    -   [Part 2 PDF formatted slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Intro_to_CoreHPC_Part_2.html?print-pdf)

### Reference guides

- [Building Containers on CoreHPC](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Containers_on_CoreHPC.html) - going from a conda environment to an Apptainer image, plus the Docker path for R/Bioconductor
- [Running Nextflow on CoreHPC](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Nextflow_on_CoreHPC.html) - nf-core pipelines with the SLURM executor, including copy-paste [config and launcher templates](https://github.com/gladstone-institutes/Bioinformatics-Workshops/tree/master/intro-to-corehpc/materials/nextflow)
- [Snakemake HPC Template](https://github.com/gladstone-institutes/snakemake-hpc-template) - a cookiecutter template for containerized Snakemake pipelines that run on your laptop with Docker or on CoreHPC with Apptainer and SLURM

### Moving from Wynton

This guide was made for Gladstone so there is content that is not applicable for UCSF users.

- [Wynton to CoreHPC Migration Slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Wynton_to_CoreHPC_Migration.html) - a side-by-side for existing Wynton users at Gladstone (SGE to SLURM, path changes, partition equivalents)
    -   [PDF formatted slides](https://gladstone-institutes.github.io/Bioinformatics-Workshops/Intro_to_CoreHPC/Wynton_to_CoreHPC_Migration.html?print-pdf)

## Pre-workshop Instructions

1. **Request a CoreHPC account.** Accounts are requested by PIs and lab directors on behalf of the people in their lab, so ask your PI to submit the request. Gladstone users should contact Gladstone IT to request an account. UCSF users should fill out the [CoreHPC support request form](https://tiny.ucsf.edu/Gethpc), or email CoreHPC@ucsf.edu.

**Note: UCSF-half accounts also require your lab to have an FAC storage share, or a submitted request for one, before onboarding. Request a share at https://tiny.ucsf.edu/getfac. Gladstone-half accounts use HIVE instead and do not need this.**

2. **Set up authentication.** You need a UCSF MyAccess account with DUO multi-factor authentication enrolled on your phone. This is the same login used for both halves of CoreHPC.

3. **To ensure that you can connect to CoreHPC during the workshop:**

-   Connect to the network for the half you plan to use. For the UCSF half, that is the UCSF network (UCSFwpa) or the UCSF VPN. For the Gladstone half, that is the Gladstone network (wired, Gladstone-MB, or the Ivanti VPN) on a Gladstone device. For additional information, please contact your IT department.
-   Log in ahead of time to confirm access. You reach a login node in two hops, through a bastion:

####  Gladstone:
```
ssh <username>@chpc-gs-bastion-vm1.corehpc.ucsf.edu
# Approve the DUO push on your phone
ssh chpc-gs-login-vm1
```
####  UCSF:
```
ssh <username>@chpc-ucsf-bastion-vm1.corehpc.ucsf.edu
# Approve the DUO push on your phone
ssh chpc-ucsf-login-vm1
```

**Note: which login node you connect through determines which half's compute and storage you get.**

## Online Learning
- CoreHPC documentation on the UCSF wiki (requires a UCSF email address, and the Gladstone or UCSF network/VPN to view):
    - [CoreHPC Access Primer](https://wiki.library.ucsf.edu/x/m2LwKg)
    - [CoreHPC Frequently Asked Questions](https://wiki.library.ucsf.edu/spaces/CHPC/pages/720396966/CoreHPC+Frequently+Asked+Questions+FAQ+)
- Gladstone users can contact Gladstone IT for help with access, HIVE shares, and networking
- Please see the slides for additional resources
