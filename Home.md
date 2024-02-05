# TOSTADAS &#8594; <span style="color:blue"><u>**T**</u></span>oolkit for <span style="color:blue"><u>**O**</u></span>pen <span style="color:blue"><u>**S**</u></span>equence <span style="color:blue"><u>**T**</u></span>riage, <span style="color:blue"><u>**A**</u></span>nnotation and <span style="color:blue"><u>**DA**</u></span>tabase <span style="color:blue"><u>**S**</u></span>ubmission :dna: :computer:

## PATHOGEN ANNOTATION AND SUBMISSION PIPELINE

<!-- [![GitHub Downloads](https://img.shields.io/github/downloads/CDCgov/tostadas/total.svg?style=social&logo=github&label=Download)](https://github.com/CDCgov/tostadas/releases) -->
[![Nextflow](https://img.shields.io/badge/nextflow%20DSL2-%E2%89%A521.10.3-23aa62.svg?labelColor=000000)](https://www.nextflow.io/) [![run with conda](http://img.shields.io/badge/run%20with-conda-3EB049?labelColor=000000&logo=anaconda)](https://docs.conda.io/en/latest/) [![run with docker](https://img.shields.io/badge/run%20with-docker-0db7ed?labelColor=000000&logo=docker)](https://www.docker.com/) [![run with singularity](https://img.shields.io/badge/run%20with-singularity-1d355c.svg?labelColor=000000)](https://sylabs.io/docs/)

## Overview
 TOSTADAS is designed to fulfill common sequence submission use cases. The tool runs three sub-processes: 
1. Metadata Validation – This workflow checks if metadata conforms to NCBI standards and matches the input .fasta file
2. Gene Annotation – This workflow runs gene annotation on input fasta-formatted genomes using one of four sub-workflows: Repeatmasker and, Liftoff, VADR or BAKTA
3. Submission – This workflow generates the necessary files and information for submission to NCBI. Optionally, you can submit fastq files and metadata without performing gene annotation.   

TOSTADAS is flexible, allowing you to choose which portions of the pipeline to run and which to skip.  

 The current distribution has been tested with Pox virus sequences as well as some bacteria. Ongoing development aims to make the pipeline pathogen agnostic.



### 1.1 Metadata Validation
The validation workflow checks that user provided metadata conforms to NCBI standards and matches the input data file(s). To allow for easy multi-sample submission, TOSTADAS can split a multi-sample Excel (xlsx) file into separate tab delimited files (tsv) for each individual sample.
TOSTADAS can accept custom metadata fields specific to a users' pathogen, sample type, or workflow. Additionally, TOSTADAS offers powerful validation tools for user- created fields, allowing users to specify which samples to apply rules to, replace empty values with user specified replacements, rename existing fields and other operations.
These features can be enabled with the `validate_custom_fields` parameter. Custom fields can be specified using the `custom_fields_file` parameter.  

A full guide to using  custom metadata fields can be found here: [Custom Metadata Guide](https://github.com/CDCgov/tostadas/blob/8c2523a13d80d7829b88b20e6b08af336f5d9356/docs/custom_metadata_guide.md)

### 1.2 Gene Annotation

TOSTADAS offers three optional annotation options:
1. RepeatMasker and Liftoff 
    * The RepeatMasker and Liftoff workflow annotates input fasta-formatted sequences based upon a provided reference and annotation file.  This workflow was optimized for variola genome annotation and may require modification for other pathogens. This workflow runs [RepeatMaskter](https://www.repeatmasker.org/) to annotate repeat motifs, followed by [Liftoff](https://github.com/agshumate/Liftoff)  to annotate functional regions. These results are combined into a single feature file (gff). 
The Liftoff annotation workflow requires a reference genome (fasta), reference feature gff, single-sample fasta files, and metadata in Excel .xlsx format.  Be sure to specifiy the correct database in the params for this option.

    [RepeatMasker and Liftoff Example](Link) 

2. VADR
    * The VADR workflow annotates  fasta-formatted viral genomes using RefSeq annotation from a set of homologous reference models. This workflow requires single-samplesingle sample fasta files,, metadata in .xlsx format, and reference information for the pathogen genome. TOSTADAS comes packaged with support for [monkeypox (mpxv) annotation](https://github.com/CDCgov/tostadas/tree/master/vadr_files/mpxv-models). You can find information on other supported pathogens at  the [VADR GitHub Repository](https://github.com/ncbi/vadr).

    [VADR Example](Link) 
3. Bakta
    * The Bakta workflow annotates fasta-formatted bacterial genomes & plasmids using the [Bakta](https://github.com/CDCgov/tostadas/tree/master#gene-annotation) software. This workflow requires single-sample fasta files, metadata in .xlsx format, and  optional reference database for annotation (found [here](https://zenodo.org/records/7669534)). 

    [BAKTA Example](Link) 

All annotation workflows produce a general feature format file (gff3) and NCBI feature table (tbl)  compatible with NCBI submission requirements.
### 1.3 Submission 
The TOSTADAS Submission workflow generates the necessary files for Genbank submission,  a BioSample ID, then optionally uploads Fastq files via FTP to SRA. This workflow was adapted from [SeqSender](https://github.com/CDCgov/seqsender) public database submission pipeline.