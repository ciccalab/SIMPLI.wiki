# Installation

## Dependencies
* [Singularity](https://sylabs.io/singularity/)
* [Nextflow](https://www.nextflow.io/)

SIMPLI relies on Nextflow DSL2 syntax and requires nextflow >= 20.07.1

## Installation
1. Install Singularity and add it to $PATH:
    
    [How to install singularity.](https://sylabs.io/guides/3.7/admin-guide/installation.html)

2. Install Nextflow and add it to $PATH:
    
    [How to install nextflow.](https://www.nextflow.io/docs/latest/getstarted.html#installation)
3. Clone the SIMPLI repository to the desired folder:
    
   `git clone https://github.com/ciccalab/SIMPLI.git PATH_TO_DESIRED_FOLDER`

In alternative, the most recent version of SIMPLI be downloaded and run from directly from this repository with:

  `nextflow run https://github.com/ciccalab/SIMPLI [COMMAND_LINE_ARGUMENTS] [NEXTFLOW_OPTIONS]`

See the Nextflow documentation for more [details](https://www.nextflow.io/docs/latest/sharing.html). 


## SIMPLI in HPC environments
SIMPLI can be run in High Performance Computing (HPC) environments using Nextflow to automatically manage job submission. See the [run page](https://github.com/ciccalab/SIMPLI/wiki/Run#simpli-in-hpc-environments) for details on the available profiles.

## Test
An example workflow can be run as a test with:

`nextflow main.nf -profile test`
From the directory SIMPLI is installed in.

See the [example analysis page](https://github.com/ciccalab/SIMPLI/wiki/Example-analysis) for more details.