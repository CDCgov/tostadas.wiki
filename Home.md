# TOSTADAS &#8594; <span style="color:blue"><u>**T**</u></span>oolkit for <span style="color:blue"><u>**O**</u></span>pen <span style="color:blue"><u>**S**</u></span>equence <span style="color:blue"><u>**T**</u></span>riage, <span style="color:blue"><u>**A**</u></span>nnotation and <span style="color:blue"><u>**DA**</u></span>tabase <span style="color:blue"><u>**S**</u></span>ubmission :dna: :computer:

## PATHOGEN ANNOTATION AND SUBMISSION PIPELINE

<!-- [![GitHub Downloads](https://img.shields.io/github/downloads/CDCgov/tostadas/total.svg?style=social&logo=github&label=Download)](https://github.com/CDCgov/tostadas/releases) -->
[![Nextflow](https://img.shields.io/badge/nextflow%20DSL2-%E2%89%A521.10.3-23aa62.svg?labelColor=000000)](https://www.nextflow.io/) [![run with conda](http://img.shields.io/badge/run%20with-conda-3EB049?labelColor=000000&logo=anaconda)](https://docs.conda.io/en/latest/) [![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/) [![run with singularity](https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000)](https://sylabs.io/docs/)

## Overview
TOSTADAS is a tool designed to fulfill common sequence submission use cases. The tool runs three sub-processes: 

1. Metadata Validation – This workflow checks if metadata conforms to NCBI standards and matches the input .fasta file
2. Gene Annotation – This workflow runs gene annotation on input fasta-formatted genomes using one of four sub-workflows: Repeatmasker, Liftoff, VADR or BAKTA
3. Submission – This workflow generates the necessary files and information for submission to SRA. Optionally, you can submit fastq files and metadata without performing gene annotation.   

The pipeline execution allows users to choose which sub-workflows and portions of the pipeline to run using various run-time and workflow parameters. 

## Pipeline Summary
### 1. Metadata Validation
The validation workflow checks if metadata conforms to NCBI standards and matches the input fasta file. 

Recently, we have added the ability to pass in the names of custom metadata fields, in order to carry out a variety of checks and modifications. You have the ability to specify check/modifcation properties for each custom field within a .JSON file and consists of the following:
* Name of samples to apply checks/mods
* Data type check and potential casting
* Populated vs empty check
* Replacement for empty values
* New name for field 

The script also splits a multi-sample xlsx file into a separate .tsv file for each individual.

A comprehensive guide for custom metadata fields can be found here: [Custom Metadata Guide](https://github.com/CDCgov/tostadas/blob/8c2523a13d80d7829b88b20e6b08af336f5d9356/docs/custom_metadata_guide.md)

### 2. Gene Annotation

Currently, consists of three annotation options:
* (1) Liftoff 
    * The liftoff workflow annotates input fasta-formatted genomes and produces accompanying gff and genbank tbl files. The input includes the reference genome fasta, reference gff, single-sample fasta files, and metadata in .xlsx format. The [Liftoff](https://github.com/agshumate/Liftoff) workflow was brought over and integrated from the Liftoff tool, responsible for accurately mapping annotations for assembled genomes. We recently integrated [RepeatMaster](https://www.repeatmasker.org/) into this workflow, and the updated workflow used RepeatMasker to annotate repeats, and Liftoff to annotate functional regions, then combines the GFF outputs. RepeatMasker was added to support variola in addition to MPOX. Be sure to specifiy the correct database in the params for this option.
* (2) VADR
    * The VADR workflow annotates input fasta-formatted genomes and generates gff / tbl files. The inputs into this workflow are your single-sample fasta files, metadata in .xlsx format, and reference information for the pathogen genome which is included within [this repository](https://github.com/CDCgov/tostadas/tree/master/vadr_files/mpxv-models). Find out more at the [VADR GitHub Repo](https://github.com/ncbi/vadr).
* (3) Bakta
    * The Bakta workflow annotates input fasta-formatted bacterial genomes & plasmids and generates gff / tbl files. The inputs into this workflow are single-sample fasta files, metadata in .xlsx format, and optionally a reference database used for annotation (found [here](https://zenodo.org/records/7669534)). Bakta is an existing bacterial annotation tool that was integrated into the pipeline. You can find more information about this tool at the following link: [Bakta Git Repo](https://github.com/CDCgov/tostadas/tree/master#gene-annotation).

### 3. Submission 
Submission workflow generates the necessary files for Genbank submission, generates a BioSample ID, then optionally uploads Fastq files via FTP to SRA. This workflow was adapted from [SeqSender](https://github.com/CDCgov/seqsender) public database submission pipeline.