#### (1) Ensure Nextflow was installed successfully by running ```nextflow -v```

Expected Output:
```
nextflow version <CURRENT VERSION>
```
The exact version of Nextflow returned will differ from installation to installation.  It is important that the command execute successfully and a version number is returned.

#### (2) Check that you are in the directory where the TOSTADAS repository was installed by running ```pwd```
Expected Output:
```
/path/to/working/directory/tostadas
```
This is the default directory set in ``` nextflow.config```  for the provided test input files.


#### (3) Run one of the following nextflow commands to execute the scripts with default parameters and the local run environment: 

```bash
# for virus reads
nextflow run main.nf -profile test,conda --virus
# for bacterial reads
nextflow run main.nf -profile test,conda --bacteria 
```

The outputs of the pipeline will appear in the ```test_output``` folder within the project directory. You can specify an output directory in the config file or by supplying a path to the ```--output_dir``` flag in your ```nextflow run``` command.


#### (4) Change the ```submission_config``` parameter within ```{taxon}_test_params.config``` to the location of your personal submission config file. Note that we provide a virus and bacterial test config depending on the use case.

:exclamation: You must have your personal submission configuration file set up before running the default parameters for the pipeline and/or if you plan on using sample submission at all. More information on setting this up can be found here: [More Information on Submission](https://github.com/CDCgov/tostadas/wiki/4.-Profile-Options-&-Input-Files#45-more-information-on-submission)

#### (5) Pipeline Execution Examples 
The input parameters can be modified to perform actions such as: 
- choose which sub-workflows to execute and provide the required input files for each sub-workflow
- modify the envinroment of the run
- provide required input files 

To see examples on how to run the pipeline and understand the various use-cases of running the Tostadas pipeline, please refer to the  [How to Run](https://github.com/CDCgov/tostadas/wiki/8.-Running-the-Pipeline#81-how-to-run) page. 