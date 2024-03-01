## Overview

TOSTADAS is a tool for simplifying and automating routine sequence submission processes.  TOSTADAS will perform batch processing of your fasta or fastq files, validating metadata and preparing submission files for you.  TOSTADAS can even use open source tools to annotate your sequence data and prepare annotated submissions.  Currently, TOSTADAS supports submission preparation for National Center for Biotechnology Information (NCBI) GenBank and Short Read Archive (SRA) databases, with support for GISAID submissions planned soon.

TOSTADAS breaks the submission process into three optional and independently configurable stages:

1. Metadata Validation – TOSTADAS checks that metadata conforms to NCBI standards and executes custom user rules, allowing you to customize field naming, missing data handling, and other metadata manipulation functions.
2. Gene Annotation – TOSTADAS offers optional gene annotation for both viral and bacterial sequences. Users can select from three configurable annotation pipelines to ensure high quality gene and functional annotations.
3. Submission – TOSTADAS can request BioSample IDs and generate the necessary submission files for NCBI GenBank or SRA.  In some cases, TOSTADAS can even complete the submission process on its own.

## Pipeline Summary
### Metadata Validation
The validation workflow checks that user provided metadata conforms to NCBI standards and matches the input data file(s). Metadata for all samples is provided in a single Excel (xlsx) file [(example file](https://github.com/CDCgov/tostadas/blob/dev/assets/metadata_template.xlsx)).

TOSTADAS can accept custom metadata fields specific to a users' pathogen, sample type, or workflow. Additionally, TOSTADAS offers powerful validation tools for user-created fields, allowing users to specify which samples to apply rules to, replace empty values with user specified replacements, rename existing fields and other operations. These features can be enabled with the validate_custom_fields parameter. Custom fields can be specified using the custom_fields_file parameter.

A full guide to using custom metadata fields can be found here: [Custom Metadata Guide](https://github.com/CDCgov/tostadas/blob/457242fb15973f69cb3578367317a8b5e7c619f7/docs/custom_metadata_guide.md)

### Gene Annotation

All annotation workflows require single sample fasta input files.  Input fasta files can contain multiple contigs or chromosomes, but all sequences in the file must come from the same specimen.  Annotation workflows produce a general feature format file (gff3) and NCBI feature table (tbl) compatible with NCBI submission requirements. 

The files required for GenBank submission will be stored in the `test_output/submission_outputs/<sample_name>/submission_files/GENBANK/` directory. You can find information on how to submit these files to NCBI [here.](https://submit.ncbi.nlm.nih.gov/) 

TOSTADAS offers three optional annotation options:

1. RepeatMasker and Liftoff
   * The [RepeatMasker](https://www.repeatmasker.org/) and [Liftoff](https://github.com/agshumate/Liftoff) workflow annotates fasta-formatted sequences based upon a provided reference and annotation file. This workflow was optimized for variola genome annotation and may require modification for other pathogens. This workflow runs RepeatMasker to annotate repeat motifs, followed by Liftoff to annotate functional regions. These results are combined into a single feature file (gff3). The Liftoff annotation workflow requires a reference genome (fasta), reference feature gff, single sample fasta files, and metadata in Excel .xlsx format. 
2. VADR
   * The VADR workflow annotates fasta-formatted viral genomes using RefSeq annotation from a set of homologous reference models. This workflow requires single sample fasta files, metadata in .xlsx format, and reference information for the pathogen genome. TOSTADAS comes packaged with support for [monkeypox (mpxv) annotation](https://github.com/CDCgov/tostadas/tree/master/vadr_files/mpxv-models). You can find information on other supported pathogens at the [VADR GitHub Repository](https://github.com/ncbi/vadr).
3. Bakta
   * The [Bakta](https://github.com/CDCgov/tostadas/tree/master#gene-annotation) workflow annotates fasta-formatted bacterial genomes & plasmids using the Bakta software. This workflow requires single sample fasta files, metadata in .xlsx format, and a reference database for annotation (found [here](https://zenodo.org/records/7669534)).

### Submission

The TOSTADAS submission workflow generates the necessary files for Genbank submission, requests a BioSample ID, and optionally uploads Fastq files via FTP to SRA. This workflow was adapted from the [SeqSender](https://github.com/CDCgov/seqsender) public database submission pipeline.