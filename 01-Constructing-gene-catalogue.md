This page describes the workflow to build a non-redundant gene catalogue from metagenome-assembled contigs.

The workflow described on this page is encapsulated under a single snakemake workflow, available here - [gene_catalog_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_catalogue_pipeline).

Specifically, the workflow encompasses the following steps (explained in more detail further below):
1. Predict genes on metagenomic contigs
2. Combine gene sequences from all metagenomic samples into a single file
3. Cluster genes at 95% nucleotide identity
4. Identify and extract single-copy marker genes
5. Annotate the functions of gene catalogue representatives (note that this step isn't incorporated into the automated snakemake workflow)

## SETUP

In order to use the snakemake workflow for your analysis, you will need to first clone this github repository. The snakemake workflow and all of the associated scripts and conda environments are contained within the 'gene_catalogue_pipeline' directory. 

Before using the snakemake workflow, you will need to modify the paths to your files in the [config file](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/config.yaml).

In addition, you may need to adjust the [profile config](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/profile/config.yaml) file, which controls job submissions. Currently, the profile config file is set up to use slurm to submit jobs. If you also use slurm on your system, then you likely will not need to change anything in this file. The resources provided to each job are specified in the rules of the snakemake workflow, but they are generally kept very modest to prevent any problems.

## Step 1: Predict genes

Genes are predicted on contigs through a python wrapper script that uses the [Pyrodigal-GV](https://github.com/althonos/pyrodigal-gv) tool. Pyrodigal GV is a more computationally efficient version of the original Prodigal tool and also includes additional codon tables specific to giant viruses.

Script: [predict_genes_chunked.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/predict_genes_chunked.py)

Code used to call script:
```
python {params.input_script} \
     -i {input.contigs} \
     -a {output.genes_aa} \
     -n {output.genes_nt} \
     -g {output.genes_gff} \
     -s {output.genes_stats} \
     -t {threads}
```

Output:
The script produces the following outputs:
1. Gene sequences in amino acid format
2. Gene sequences in nucleotide format
3. Gene predictions in GFF format
4. A tab-delimited table providing the key pieces of information about the genes and how they were predicted.

## Step 2: Combined gene sequences from all metagenome samples

After the prediction of gene sequences from each metagenome sample, the resulting nucleotide and amino acid sequences are combined into a single file. This operation is undertaken using the 'cat' command.

## Step 3: Cluster genes

The gene sequences are clustered into non-redundant groups at a threshold of 95% sequence identity over 90% of the shorter sequence length using the 'easy-linclust' approach of [MMSeqs2](https://github.com/soedinglab/MMseqs2).

Code:
```
mmseqs easy-linclust \
     {params.all_nt} \
     {params.out_prefix} \
     {params.gene_catalog_dir}/temp \
     --min-seq-id 0.95 \
     -c 0.9 \
     --threads {threads} \
     --split-memory-limit 40G
```

## Step 4: Identify single-copy marker genes to estimate the number of genomes sequenced

Following the construction of the non-redundant gene catalogue, the [FetchMGs](https://github.com/motu-tool/FetchMGs) tool is used to identify 40 single-copy marker genes that can be used to estimate the number of genomes sequenced. This not only enables comparisons of the number of genomes sequenced across different metagenome samples, but also will serve as a normalisation factor for estimating coverages of genes, functions and metagenome-assembled genomes.

Code:
```
fetchMGs extraction \
     {params.reps_aa} \
     gene \
     {params.scgs_dir} \
     -d {params.reps_nt} \
     -t {threads}
```

## Step 5: Functional annotation of the gene catalogue

At this stage, any number of tools and databases can be used to annotate the functions of the gene catalogue representatives. The functions can then be later profile communities in relation to the number of genomes sequenced (see XXXX).

The annotations that are typically performed with this workflow and for which scripts and code are providing include the KEGG and PFAM database. 

### KEGG annotation ###

Annotations against the KEGG database are best achieved using the [kofam_scan](https://github.com/takaram/kofam_scan) tool. Once installed (can be achieved easily using conda) and the database is downloaded, annotations can be performed using the following code:

```
exec_annotation \
     -p "LOCATION_OF_KEGG_PROFILES_DIRECTORY" \
     -k "LOCATION_OF_THE_KO_LIST_FILE" \
     --cpu "$SLURM_CPUS_PER_TASK" \
     -f detail-tsv \
     --tmp-dir "$TEMP_DIR" \
     -o "$OUTPUT_TABLE" \
     "$INPUT_GENES"
```

### PFAM annotation ###

Genes are annotated against the PFAM database using HMMSearch from the [HMMER](https://github.com/EddyRivasLab/hmmer) tool, with the Pfam-A.hmm file as a reference (available for download on the InterPro website [here](https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/)).

The HMMSearch is performed using a python wrapper script:

Script: 

Code to call script:

```
python "$SCRIPTS_DIR/hmm_search.py" \
     -i "$INPUT_GENES" \
     -r "$INPUT_HMM" \
     -o "$WORKING_DIR" \
     -p "$OUTPUT_PREFIX" \
     -t "$SLURM_CPUS_PER_TASK"
```

Output:
The script will produce the domain and full sequence hits tables as is normally produced by the HMMSearch tool, but it will also determine the best hit for each sequence based on e-value and bitscore and produce a table containing these hits (along with the relevant information about the match to the reference).

 