With the workflows and scripts provided on this repository, it is possible to build gene catalogues, functionally annotate those catalogues and then profile the genes, their functions and metagenome-assembled genomes (MAGs) across metagenomes and metatranscriptomes. However, the workflows and scripts can be used in different pipelines depending upon which data you have, e.g. metagenomes, metatranscriptomes and or MAGs.

To enable their ease of use, I have included clear guidelines on how to run different pipelines below.

## Pipeline 1: Metagenome-only analysis

This pipeline will begin from metagenome assemblies and result in profiling a gene catalogue across the metagenome samples used to build those assemblies.

### Step_1: Setup

a) Clone this github repository to a local directory. 

```
git clone https://github.com/tpriest0/Profiling_metagenomes_and_mags
```

b) Install snakemake (assuming you already have conda/mamba installed)

```
conda create -n snakemake_env
conda activate snakemake_env
conda install snakemake
```

b) Modify the config files of the two pipelines:

**scripts/gene_catalogue_pipeline/contig.yaml**: modify the input and outputs paths to match your set up.
```
WORKING_DIR: "" #This will serve as the output directory
WORKFLOW_DIR: "path/to/gene_catalog_pipeline" # This should be the path to the gene_catalogue_pipeline workflow directory obtained from this repository
SAMPLE_NAMES: "" # A file containing the list of metagenomic sample names to apply the workflow too. Note that the contig files must be names as SAMPLE_NAME.fa
CONTIGS_DIR: "" # Path to the directory containing the metagenomic contig files
OUT_PREFIX: "" # Output prefix to append to filenames (i.e. a project name)
```
**scripts/gene_coverage_pipeline/config.yaml**: modify the input and outputs paths to match your set up.
```
WORKING_DIR: "" # Output directory - note that if you plan to run this workflow on both metagenomes and metatranscriptomes, then I would suggest to set this to e.g. 'MG_analysis' for your metagenome samples and then change to 'MT_analysis' for your metatranscriptome samples
WORKFLOW_DIR: "" # Path to this directory (gene_coverage_pipeline directory)
SAMPLE_NAMES: "" # File containing list of sample names
READ_DIR: "" # Path to directory containing the R1 and R2 metagenomic reads used to build the assemblies. Note that these files must be named SAMPLE_NAME_1.fa.gz and SAMPLE_NAME_2.fa.gz
OUT_PREFIX: "" # Prefix for output files (i.e. project name)
```

### Step 2: Run gene catalogue construction pipeline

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

### Step 3: Run the gene coverage pipeline

Perform a dry run of the [gene_coverage_pipeline.smk](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/gene_coverage_pipeline.smk) workflow to ensure that everything is set up correctly, using the following code:

```
snakemake -n \
     -s scripts/gene_coverage_pipeline/gene_coverage_pipeline.smk \
     --configfile scripts/gene_coverage_pipeline/config.yaml \
     --profile scripts/gene_coverage_pipeline/profile/ \
     --use-conda 
```

Everything was green?

Then simply remove the '-n' flag and execute the full workflow.

### Step 4: Calculating normalised gene coverages

The last stage of the analysis is to calculate normalised coverages for gene catalogue representatives across all metagenome samples. This can be achieved using the [calc_norm_cov_and_exp-gene_catalog.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py) script, which will be located under the 'scripts/' directory.

Execute the script using the following code:

```
python calc_norm_cov_and_exp-gene_catalog.py \
     -g "OUTPUT_DIR"/coverage
     -o {output_directory}
     -p {output_prefix}
     -s "OUTPUT_DIR"/gene_catalog/scgs/COG_marker_to_gene_name_mapping.tsv
```

Replace "OUTPUT_DIR" in the arguments above with the output directory that you provided to the config.yaml file.

This script will produce two output tables:
{output_prefix}.MG_cov_normalised.tsv
{output_prefix}.MG_number_of_genomes_sequenced.tsv

## Pipeline 2: Metagenomes and metatranscriptomes but no MAGs

## Pipeline 3: Metagenomes and MAG analysis

## Pipeline 4: Metagenomes, metatranscriptomes and MAGs