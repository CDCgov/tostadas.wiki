## Environment Setup 

#### (1) Clone the repository: 
Clone the tostadas repository to your working environment by following the instructions found here: [cdc_configs_access](https://github.com/CDCgov/tostadas/blob/master/docs/cdc_configs_access.md)

#### (2) Load the Nextflow module: 
Initialize the nextflow module by running the following command: 

```bash
ml nextflow
```

#### (3) Ensure that Nextflow is available by running ```nextflow -v```

Expected Output:
```
nextflow version <CURRENT VERSION>
```

#### (4) Update the default submissions config file with your NCBI username and password, and run one of the following nextflow commands to execute the scripts with default parameters and the local run environment: 

```bash
# update this config file (you don't have to use vim)
vim bin/config_files/default_config.yaml
# for virus reads
nextflow run main.nf -profile test,<singularity/docker/conda> --virus
# for bacterial reads
nextflow run main.nf -profile test,<singularity/docker/conda> --bacteria 
```

The outputs of the pipeline will appear in the ```test_output``` folder within the project directory. You can specify an output directory in the config file or by supplying a path to the ```--output_dir``` flag in your ```nextflow run``` command.

