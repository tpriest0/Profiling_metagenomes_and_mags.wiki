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