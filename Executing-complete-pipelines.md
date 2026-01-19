With the workflows and scripts provided on this repository, it is possible to build gene catalogues, functionally annotate those catalogues and then profile the genes, their functions and metagenome-assembled genomes (MAGs) across metagenomes and metatranscriptomes. However, the workflows and scripts can be used in different pipelines depending upon which data you have, e.g. metagenomes, metatranscriptomes and or MAGs.

To enable their ease of use, I have included clear guidelines on how to run different pipelines below.

## Pipeline 1: Metagenome-only analysis

This pipeline will begin from metagenome assemblies and result in profiling a gene catalogue across the metagenome samples used to build those assemblies.

### Step_1:

Clone this github repository to a local directory. 

Make sure to have snakemake installed (can be installed through a conda environment).

### Step 2:

Modify the config.yaml file within the 'scripts/gene_catalogue_pipeline/' directory to contain the relevant input and output paths for your analysis.

### Step 3:

Perform a dry run of the [gene_catalogue_pipeline.smk](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/gene_catalogue_pipeline.smk) workflow to ensure that everything is set up correctly, using the following code:

```
snakemake -n \
     -s scripts/gene_catalogue_pipeline/gene_catalog_pipeline.smk \
     --configfile scripts/gene_catalogue_pipeline/config.yaml \
     --profile scripts/gene_catalogue_pipeline/profile/ \
     --use-conda 
```

Everything was green?

Then simply remove the '-n' flag and execute the full workflow.

### Step 4:

Modify the config.yaml file within the 'scripts/gene_coverage_pipeline/' directory to contain the relevant input and output paths for your analysis. 

Note:
* 'WORKING_DIR' should be the same as that specified for the first pipeline.
* 'GENE_CATALOG_DIR' - should be set to the directory where the gene catalogue was created from the first pipeline (equivalent to WORKING_DIR/gene_catalog)


Or alternatively, extract the files contained under the 
In order to use the snakemake workflow for your analysis, you will need to first clone this github repository. The snakemake workflow and all of the associated scripts and conda environments are contained within the 'gene_catalogue_pipeline' directory. 

Before using the snakemake workflow, you will need to modify the paths to your files in the [config file](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/config.yaml).

In addition, you may need to adjust the [profile config](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/profile/config.yaml) file, which controls job submissions. Currently, the profile config file is set up to use slurm to submit jobs. If you also use slurm on your system, then you likely will not need to change anything in this file. The resources provided to each job are specified in the rules of the snakemake workflow, but they are generally kept very modest to prevent any problems.


## Pipeline 2: Metagenomes and metatranscriptomes but no MAGs

## Pipeline 3: Metagenomes and MAG analysis

## Pipeline 4: Metagenomes, metatranscriptomes and MAGs