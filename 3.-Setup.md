## Setup

### Repository Setup

Before cloning, check if the following applies to you:
* CDC user with access to the Monkeypox group on Gitlab
* Require access to available submission config files

Then, follow the cloning instructions outlined here: [cdc_configs_access](docs/cdc_configs_access.md)

Otherwise, proceed with cloning the repo to your local machine: 
```bash
git clone https://github.com/CDCgov/tostadas.git
```

### Environment Setup 
Based on whether or not you are a CDC user and running on Scicomp servers, the setup steps will differ. 

If you are not running the pipeline on CDC HPC, then perform steps directly below: ([Non-CDC Setup](#non-cdc-setup)), else if you are running on Scicomp servers then proceed to the setup steps under [Scicomp Setup](#scicomp-setup)

#### Non-CDC Setup:

The following steps are for running the pipeline in a non-CDC environment.

If you want to create the full-conda environment needed to run the pipeline outside of Nextflow (enables you to run individual python scripts), then proceed with **steps 1-5** below. 

If you simply want to run the pipeline using Nextflow only (this will be most users), then you would simply create an empty conda environment (skip **step 3** but perform **steps 1-2 and steps 4-5**):
```bash
conda create --name tostadas
```
Nextflow will handle environment creation and you would only need to install the nextflow package locally vs the entire environment.

#### (1) Install Mamba:
```bash
curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh
bash Mambaforge-$(uname)-$(uname -m).sh -b -p $HOME/mambaforge
```

#### (2) Add Mamba to PATH:
```bash
export PATH="$HOME/mambaforge/bin:$PATH"
```

#### (3) Now you can create the conda environment and install the dependencies set in your environment.yml:   
```bash
mamba env create -n tostadas -f environment.yml   
```

#### (4) After the environment is created activate the environment. Always make sure to activate the environment with each new session.
```bash
source activate tostadas
```
** NOTE: You can check which environment is active by running the following conda command: ```conda env list```  . The active environment will be denoted with an asterisk ```*```

#### (5) Install Nextflow:

You need the Nextflow package to actually run the pipeline and have two options for installing it:

(5a) Using Mamba and the Bioconda Channel:
```bash
mamba install -c bioconda nextflow
```
(5b) Externally to mamba environment following the instructions here: [Nextflow Install](https://www.nextflow.io/docs/latest/getstarted.html)

#### Scicomp Setup:

The following steps are for running the pipeline on Scicomp at the CDC.

If you want to create the full-conda environment needed to run the pipeline outside of Nextflow (enables you to run individual python scripts), then proceed with the steps listed below [here](#1-activate-the-miniconda-module). 

If you simply want to run the pipeline using Nextflow only (this will be most users), then you would simply initialize the nextflow module (skip all steps below):
```bash
ml nextflow
```

#### (1) Activate the miniconda module:
```bash
ml miniconda3
```

#### (2) Create conda environment using mamba:
```bash
mamba env create -n tostadas -f environment.yml   
```

#### (3) Activate the conda environment:
```bash
conda activate tostadas   
```

#### (4) Install Nextflow:

You need the Nextflow package to actually run the pipeline and can install it in the following manner:

Using mamba and the bioconda channel:
```bash
mamba install -c bioconda nextflow
```