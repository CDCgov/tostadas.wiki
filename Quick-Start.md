#### (1) Check that you are in the directory where the TOSTADAS repository was installed by running ```pwd```
Expected Output:
```
/path/to/working/directory/tostadas
```
This is the default directory set in ``` nextflow.config```  for the provided test input files.

#### (2) Change the ```submission_config``` parameter within ```{taxon}_test_params.config``` to the location of your personal submission config file. Note that we provide a virus and bacterial test config depending on the use case.

:exclamation: You must have your personal submission configuration file set up before running the default parameters for the pipeline and/or if you plan on using sample submission at all. More information on setting this up can be found here: [More Information on Submission](https://github.com/CDCgov/tostadas/wiki/4.-Profile-Options-&-Input-Files#45-more-information-on-submission)


#### (3) Pipeline Execution Examples 
The commandline input parameters can be modified to perform actions such as: 
- supply information such as pathogen type 
- choose which sub-workflows to execute and provide the required input files for each sub-workflow
- modify the envinroment of the run

A few examples describing different use-cases of the pipeline are described below. For more information on the parameters mentioned, please refer to the documentation found in the following pages: 

* [Profile Options and Input Files](https://github.com/CDCgov/tostadas/wiki/Profile-Options-&-Input-Files) 
* [Parameters](https://github.com/CDCgov/tostadas/wiki/7.-Parameters)

:exclamation: Note: For all use cases, the paths to the *required files* should be specified in the config file or the params.yaml file. 

#### Use Case 1: Running Annotation and Submission 
 
**1. Annotate viral assemblies and submit to SRA**

Required files: fastas, metadata file

```{bash}
nextflow run main.nf -profile <optional: test>,<singularity/docker/conda> --virus --sra --submission_wait_time 5
``` 

Breakdown: 

* `-profile`: 
    * This parameter is required. You may specify the profile and run-time environment here. 
    * The `test` profile will run the pipeline with a set of default configurations, optimized for testing. 
    * If `test` is not specified, the pipeline will run the *standard* profile by default
    * `singularity`, `docker` or `conda` can be provided as choices for the run-time environment 
* `--virus`: 
    * The pathogen type is specified as `virus`
* `--sra`: 
    * `sra` is specified as the database to submit to
* `--submission_wait_time`: 
    * This parameter is optional. Running the pipeline with default parameters will trigger a wait time equal to # of samples * 180 seconds. This default parameter can be overridden by supplying an integer value to the `submission_wait_time` parameter.

**2. Annotate bacterial assemblies and submit to Genbank**

Required files: fastas, metadata file

```{bash}
nextflow run main.nf -profile <test,standard>,<singularity,docker> --bacteria --genbank --submission_wait_time 5 
```
Breakdown: 

* `--bacteria`: 
    * The pathogen type is specified as `bacteria`
* `--genbank`: 
    * `genbank` is specified as the database to submit to

:exclamation: **Pre-requisite to submit to GenBank**: In order to submit to GenBank, the program `table2asn` must be executable in your local environment. Copy the program [table2asn](https://www.ncbi.nlm.nih.gov/genbank/table2asn/) to you tostadas/bin directory by running the following lines of code: 

```bash
cd ./tostadas/bin/
wget https://ftp.ncbi.nlm.nih.gov/asn1-converters/by_program/table2asn/linux64.table2asn.gz
gunzip linux64.table2asn.gz
mv linux64.table2asn table2asn
```