This page describes the workflow to build a non-redundant gene catalogue from metagenome-assembled contigs.

The workflow described on this page is encapsulated under a single snakemake workflow, available here - [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline).

Specifically, the workflow encompasses the following steps (explained in more detail further below):
1. Align reads to gene catalogue representatives
2. Filter read alignments
3. Calculate coverage of gene catalogue representatives

## SETUP

Note that this workflow is designed to follow on from the [gene_catalogue_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/) workflow - information on the workflow is available [here](https://github.com/tpriest0/Profiling_metagenomes_and_mags/wiki/Profiling-a-gene-catalogue).

In order to use the snakemake workflow for your analysis, you will need to first clone this github repository. The snakemake workflow and all of the associated scripts and conda environments are contained within the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/) directory. 

Before using the snakemake workflow, you will need to modify the paths to your files in the [config file](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/config.yaml).

In addition, you may need to adjust the [profile config](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/profile/config.yaml) file, which controls job submissions. Currently, the profile config file is set up to use slurm to submit jobs. If you also use slurm on your system, then you likely will not need to change anything in this file. The resources provided to each job are specified in the rules of the snakemake workflow, but they are generally kept very modest to prevent any problems.

## Step 1:

## Step 2:

## Step 3: