This page describes the workflow to build a non-redundant gene catalogue from metagenome-assembled contigs.

The workflow described on this page is encapsulated under a single snakemake workflow, available here - [gene_catalog_pipeline](url).
The workflow expects a list of assembled contigs file as an input.

## Step 1: Predict genes on contigs

Genes are predicted on contigs through a python wrapper script that uses the [Pyrodigal-GV](https://github.com/althonos/pyrodigal-gv) tool. 

Script:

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

Following the construction of the non-redundant gene catalogue, the [FetchMGs](https://github.com/motu-tool/FetchMGs) tool is used to identify 40 single-copy marker genes that can be used to estimate the number of genomes sequenced. This not only enables comparisons of the number of genomes in each metagenome, but also will serve as a normalisation factor for estimating coverages of genes and functions.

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

At this stage, any number of tools and databases can be used to annotate the functions of the gene catalogue representatives. Doing so will enable the profiling of protein functions across communities in relation to the number of genomes sequenced (see XXXX).

A typical approach here is to annotate genes against the KEGG and PFAM databases, which can be done using the following code (assuming the correct databases and tools are installed and available).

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

 