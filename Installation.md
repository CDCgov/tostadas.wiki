## Environment Setup 

#### Dependencies: 
* Nextflow v. $\geqslant$ 21.01.03
* Compute environment (docker, singularity or conda) 

:exclamation: Note: If you are a CDC user, please follow the set-up instructions found on this page: [CDC User Guide](https://github.com/CDCgov/tostadas/wiki/CDC-User-Guide)

#### (1) Clone the repository to your local machine:  
```bash
git clone https://github.com/CDCgov/tostadas.git
cd tostadas
```
:exclamation: Note: If you have mamba or nextflow installed in your local environment, you may skip steps 2, 3 (mamba installation) and 6 (nextflow installation) accordingly. If you are using docker, skip steps 2 & 3 (mamba installation)

#### (2) Install mamba:
```bash
curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-$(uname)-$(uname -m).sh
bash Mambaforge-$(uname)-$(uname -m).sh -b -p $HOME/mambaforge
```

#### (3) Add mamba to PATH:
```bash
export PATH="$HOME/mambaforge/bin:$PATH"
```

#### (4) Create the conda environment: 

If you want to create the full-conda environment needed to run the pipeline outside of Nextflow (this enables you to run individual python scripts), then proceed with step **4a**. 

If you want to run the pipeline using nextflow only (this will be most users), proceed with step **4b**. Nextflow will handle environment creation and you would only need to install the nextflow package locally vs the entire environment.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(4a) Create the conda environment and install the dependencies set in your environment.yml:**   

```bash
cd tostadas
mamba env create -n tostadas -f environment.yml   
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(4b) Create an empty conda environment:**
```bash
conda create --name tostadas
```
This conda environment will be used to install Nextflow. 
#### (5) Activate the environment. 
```bash
conda activate tostadas
```
Verify which environment is active by running the following conda command: `conda env list`  . The active environment will be denoted with an asterisk `*`

#### (6) Install Nextflow using Use Mamba and the Bioconda Channel:

```bash
mamba install -c bioconda nextflow
```
:exclamation: Optionally, you may install nextflow without mamba by following the instructions found in the Nextflow Installation Documentaion Page: [Nextflow Install](https://www.nextflow.io/docs/latest/getstarted.html)

#### (7) Ensure Nextflow was installed successfully by running ```nextflow -v```

Expected output:
```
nextflow version <CURRENT VERSION>
```
The exact version of Nextflow returned will differ from installation to installation.  It is important that the command executes successfully, and a version number is returned.

#### (8) Update the default submissions config file with your NCBI username and password, and run one of the following nextflow commands to execute the scripts with default parameters and the local run environment: 

```bash
# update this config file (you don't have to use vim)
vim bin/config_files/default_config.yaml
# for virus reads
nextflow run main.nf -profile test,<singularity/docker/conda> --virus
# for bacterial reads
nextflow run main.nf -profile test,<singularity/docker/conda> --bacteria 
```

The outputs of the pipeline will appear in the ```test_output``` folder within the project directory. You can specify an output directory in the config file or by supplying a path to the ```--output_dir``` flag in your ```nextflow run``` command.
