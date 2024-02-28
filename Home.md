## Overview
  **T O S T A D A S**  
**T**oolkit for **O**pen **S**equence **T**riage, **A**nnotation, and **DA**tabase **S**ubmission  
  
A portable, open-source pipeline designed to streamline submission of pathogen genomic data to public repositories.  Reducing barriers to timely data submission increases the value of public repositories for both public health decision making and scientific research. TOSTADAS facilitates routine sequence submission by standardizing:  

1. Metadata Validation – confirm metadata meet NCBI standards and match provided sequence file(s).  
2. Genome Annotation – gene calling and feature annotation of assembled genomes using a selected algorithm: RepeatMasker and Liftoff (viral), VADR (viral), or BAKTA (bacterial).  
3. File submission – prepare necessary submission files and optional upload to NCBI via ftp.  

TOSTADAS is flexible, allowing you to choose which portions of the pipeline to run and which to skip. For example, you can submit .fastq files and metadata without performing gene annotation.   

 The current distribution has been tested with Poxvirus sequences as well as some bacteria. Ongoing development aims to make the pipeline pathogen agnostic.

## Pipeline Summary

### Metadata Validation
The validation workflow checks that user provided metadata conforms to NCBI standards and matches the input data file(s). To allow for easy multi-sample submission, TOSTADAS can split a multi-sample Excel (.xlsx) file into separate tab delimited files (.tsv) for each individual sample.

TOSTADAS can accept custom metadata fields specific to a users' pathogen, sample type, or workflow. Additionally, TOSTADAS offers powerful validation tools for user-created fields, allowing users to specify which samples to apply rules to, replace empty values with user specified replacements, rename existing fields and other operations.
These features can be enabled with the `validate_custom_fields` parameter. Custom fields can be specified using the `custom_fields_file` parameter.  

A full guide to using custom metadata fields can be found here: [Custom Metadata Guide](https://github.com/CDCgov/tostadas/blob/457242fb15973f69cb3578367317a8b5e7c619f7/docs/custom_metadata_guide.md)

### Gene Annotation

TOSTADAS offers three optional annotation options:
1. RepeatMasker and Liftoff 
    * The RepeatMasker and Liftoff workflow annotates fasta-formatted sequences based upon a provided reference and annotation file.  This workflow was optimized for variola genome annotation and may require modification for other pathogens. This workflow runs [RepeatMasker](https://www.repeatmasker.org/) to annotate repeat motifs, followed by [Liftoff](https://github.com/agshumate/Liftoff) to annotate functional regions. These results are combined into a single feature file (.gff3). The Liftoff annotation workflow requires a reference genome (.fasta), reference feature .gff, single sample .fasta files, and metadata in Excel .xlsx format.  Be sure to specify the correct database in the params for this option.

2. VADR
    * The VADR workflow annotates fasta-formatted viral genomes using RefSeq annotation from a set of homologous reference models. This workflow requires single sample fasta files, metadata in .xlsx format, and reference information for the pathogen genome. TOSTADAS comes packaged with support for [monkeypox (mpxv) annotation] (https://github.com/CDCgov/tostadas/tree/master/vadr_files/mpxv-models). You can find information on other supported pathogens at the [VADR GitHub Repository] (https://github.com/ncbi/vadr).

3. Bakta
    * The Bakta workflow annotates fasta-formatted bacterial genomes & plasmids using the [Bakta](https://github.com/CDCgov/tostadas/tree/master#gene-annotation) software. This workflow requires single sample .fasta files, metadata in .xlsx format, and a reference database for annotation (found [here](https://zenodo.org/records/7669534)). 

All annotation workflows produce a general feature format file (.gff3) and NCBI feature table (tbl)  compatible with NCBI submission requirements.

### Submission 
The TOSTADAS Submission workflow generates the necessary files for Genbank submission, a BioSample ID, then optionally uploads Fastq files via FTP to SRA. This workflow was adapted from the [SeqSender](https://github.com/CDCgov/seqsender) public database submission pipeline.
