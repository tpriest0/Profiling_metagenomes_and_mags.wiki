If you have already processed your data using the two snakemake workflows encapsulated under this repository, you can now use the resulting information to estimate normalised coverages of gene catalogue representatives, protein functions and metagenome-assembled genomes (MAGs).

To calculate normalised coverages, there are three python scripts provided in the [scripts directory](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts) of this repository. On this wiki, I will provide an overview of what those scripts do and how to use them for your data. Note that you have to of already run the two snakemake workflows provided on this repository in order to use the associated scripts.

Important:

The term 'normalised' can mean lots of different things and it can be approached in different ways. The approach that we use here is:

* Estimate the number of genomes sequenced in each metagenomic/metatranscriptomic sample based on the mean/median coverage of 40 single-copy marker genes.
* Use the number of genomes sequenced to normalise coverages across genes, functions and MAGs. This results in estimates of 'Coverage_per_cell/genome' for genes and functions and 'Proportion_of_cells/genomes' for MAGs. 

## Calculate normalised coverage of gene catalogue representatives

To calculate the 'Coverage_per_cell/genome' of each gene catalogue representative, we perform the following operations:

1. Estimate the number of genomes/cells sequenced based on the Median_coverage_per_kbp of 40 single-copy marker genes
2. Estimate the Coverage_per_cell/genome of each gene catalogue representative by normalising its Median_coverage_per_kbp by the estimated number of genomes sequenced

Script: [calc_norm_cov_and_exp-gene_catalog.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py)

Requirements:
```
python
numpy
pandas
```

Code:
```
python calc_norm_cov_and_exp-gene_catalog.py \
     -g "Directory containing coverages of 
```

## Calculate normalised coverage of MAGs


## Calculate normalised coverage of protein functions
