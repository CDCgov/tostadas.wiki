## Running the Pipeline

### How to Run:
The typical command to run the pipeline based on your custom parameters defined/saved in the standard_params.config (more information about profiles and parameter sets below) and created conda environment is as follows:

```bash
nextflow run main.nf -profile standard,conda
``` 
OR with the parameters specified in the .json/.yaml files with the following command:

```bash
nextflow run main.nf -profile standard,conda --<param name> <param value>
```

Other options for the run environment include ```docker``` and ```singularity```. These options can be used simply by replacing the second profile option: 
```bash
nextflow run main.nf -profile standard,<docker or singularity>
```

Either one of the above commands will launch the nextflow pipeline and show the progress of the subworkflow:process and checks looking similar to below depending on the entrypoint specified. 

```bash
N E X T F L O W  ~  version 22.10.0
Launching `main.nf` [festering_spence] DSL2 - revision: 3441f714f2
executor >  local (7)
[e5/9dbcbc] process > VALIDATE_PARAMS                                  [100%] 1 of 1 âœ”
[53/a833be] process > CLEANUP_FILES                                    [100%] 1 of 1 âœ”
[e4/a50c97] process > with_submission:METADATA_VALIDATION (1)          [100%] 1 of 1 âœ”
[81/badd3b] process > with_submission:LIFTOFF (1)                      [100%] 1 of 1 âœ”
[d7/16d16a] process > with_submission:RUN_SUBMISSION:SUBMISSION (1)    [100%] 1 of 1 âœ”
[3c/8c7ba4] process > with_submission:RUN_SUBMISSION:GET_WAIT_TIME (1) [100%] 1 of 1 âœ”
[13/85f6f3] process > with_submission:RUN_SUBMISSION:WAIT (1)          [  0%] 0 of 1
[-        ] process > with_submission:RUN_SUBMISSION:UPDATE_SUBMISSION -
USING CONDA

````
** NOTE: The default wait time between initial submission and updating the submitted samples is three minutes or 180 seconds per sample. To override this default calculation, you can modify the submission_wait_time parameter within your config or through the command line (in terms of seconds):
 
 ```bash
nextflow run main.nf -profile <param set>,<env> --submission_wait_time 360
 ```
 
Outputs will be generated in the nf_test_results folder (if running the test parameter set) unless otherwise specified in your standard_params.config file as output_dir param. 