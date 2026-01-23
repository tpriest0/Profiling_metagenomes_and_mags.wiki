If you have already processed your data using the two snakemake workflows encapsulated under this repository, you can now use the resulting information to estimate normalised coverages of gene catalogue representatives, protein functions and metagenome-assembled genomes (MAGs).

To calculate normalised coverages, there are three python scripts provided in the [scripts directory](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts) of this repository. On this wiki, I will provide an overview of what those scripts do and how to use them for your data. Note that you have to of already run the two snakemake workflows provided on this repository in order to use the associated scripts.

Important:

The term 'normalised' can mean lots of different things and it can be approached in different ways. The approach that we use here is:

* Estimate the number of genomes sequenced in each metagenomic/metatranscriptomic sample based on the mean/median coverage of 40 single-copy marker genes.
* Use the number of genomes sequenced to normalise coverages across genes, functions and MAGs. This results in estimates of 'Coverage_per_cell/genome' for genes and functions and 'Proportion_of_cells/genomes' for MAGs. 

## Calculate normalised coverage of gene catalogue representatives

The first script provided here will calculate the 'Coverage_per_cell/genome' of each gene catalogue representative as well as the number of genomes sequenced in each sample.

This information is estimated as follows:

1. Estimate the number of genomes/cells sequenced based on the Median_coverage_per_kbp of 40 single-copy marker genes
2. Estimate the Coverage_per_cell/genome of each gene catalogue representative by normalising its Median_coverage_per_kbp by the estimated number of genomes sequenced

If you have run the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow on both metagenomes and metatranscriptomes, then the script can calculate the above information for all metagenome and metatranscriptome samples as well as calculate an expression profile.

Expression of each gene catalogue representative is estimated as:
1. log2(Coverage_per_cell_MetaG/Coverage_per_cell_MetaT): i.e, expression is determined by taking the log2 after normalising the transcription by the gene copy number.

**Dependencies**

The script requires that you have already run the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow.

**Using the script**

Script: [calc_norm_cov_and_exp-gene_catalog.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py)

Requirements:
```
python
numpy
pandas
```

Inputs to the script:

1. `-g | --metag_dir [optional]`: directory containing one table per metagenome sample with information on the coverage of each gene catalogue representative. This directory is stored under 'OUTPUT_DIR/coverage/' where 'OUTPUT_DIR' refers to the output directory that you specified in the config.yaml file for the 'gene_coverage_pipeline' workflow. 
2. `-t | --metat_dir`: directory containing one table per metatranscriptome sample with information on the coverage of each gene catalogue representative.
3. `-n | --name_mapping [optional]`: two-column tab-delimited table that maps metagenomic sample names to metatranscriptome sample names (columns labelled as MetaG_sample, MetaT_sample)
4. `-o | --output_dir`: directory to store output coverage files
5. `-p | --output_prefix`: prefix used for output coverage files
6. `-s | --scgs_list`: table that maps gene catalogue representative name to single-copy marker gene. This file is produced by the 'gene_catalogue_pipeline' and is located at 'OUTPUT_DIR/gene_catalog/COG_marker_to_gene_name_mapping.tsv' where OUTPUT_DIR refers to the output directory specified in the workflow config.yaml.
7. `--threads`: number of threads to use for parallel processing

Important information:

The minimal input to the script, is the 'metag_dir', the 'scgs_list' and the output-associated arguments. The 'metat_dir' and associated 'name_mapping' are optional flags.

Script output:
* OUTPUT_PREFIX.genes.reps.MG_cov_normalised.tsv
* OUTPUT_PREFIX.MG_number_of_cells_sequenced.tsv
* OUTPUT_PREFIX.genes.reps.MT_cov_normalised.tsv [only if --metat_dir and --name_mapping arguments were provided]
* OUTPUT_PREFIX.genes.reps.expression_profile.tsv [only if --metat_dir and --name_mapping arguments were provided]

## Calculate normalised coverage of MAGs

The second script provided here will calculate the normalised coverage of MAGs in each sample. MAG coverage is expressed as 'Proportion_of_cells/genomes', i.e how many of the sequenced genomes are attributed to each MAG. As the script will also incorporate information on 'Unbinned' single-copy marker genes, the total of each sample is equal to 1, enabling you to see how well the recovered MAGs capture the sequenced community. 

This information is estimated as follows:

1. Estimate the number of cells/genomes sequenced based on the Median_coverage_per_kbp of 40 single-copy marker genes
2. Estimate the proportion of cells/genomes that are attributed to each MAG by taking the median coverage of each MAGs single-copy marker genes and normalising this by the estimated number of cells/genomes. 

If you have run the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow on both metagenomes and metatranscriptomes, then the script can calculate the above information for all metagenome and metatranscriptome samples as well as calculate an expression profile.

Expression of each MAG is estimated as:
1. log2(Median coverage per kbp of MAG-encoded single-copy marker genes in metagenome/Median coverage per kbp of MAG-encoded single-copy marker genes in metatranscriptome): i.e, expression is determined by taking the log2 after normalising the transcription by the copy number.

**Dependencies**

The script requires that you have already run the:

* [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow.
* [calc_norm_cov_and_exp-gene_catalog.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py) (script described above).

**Using the script**

Script: [calc_norm_cov_and_exp-mags.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-mags.py)

Requirements:
```
python
numpy
pandas
```

Inputs to the script:

1. `-g | --metag_cov`: Table containing normalised coverages of gene catalogue representatives across metagenome samples. This table is located at 'OUTPUT_DIR/OUTPUT_PREFIX.genes.reps.MT_cov_normalised.tsv' where the OUTPUT_DIR and OUTPUT_PREFIX are the strings you provided to the script above. 
2. `-t | --metat_cov [optional]`: Table containing normalised coverages of gene catalogue representatives across metatranscriptome samples. This table is located at 'OUTPUT_DIR/OUTPUT_PREFIX.genes.reps.MT_cov_normalised.tsv' where the OUTPUT_DIR and OUTPUT_PREFIX are the strings you provided to the script above. 
3. `-n | --name_mapping [optional]`: two-column tab-delimited table that maps metagenomic sample names to metatranscriptome sample names (columns labelled as MetaG_sample, MetaT_sample)
4. `-m | --gene_to_mag_mapping [optional]`: tab-delimited table that maps gene catalogue representative names to MAG names or to Unbinned. This is rp
4. `-o | --output_dir`: directory to store output coverage files
5. `-p | --output_prefix`: prefix used for output coverage files
6. `-s | --scgs_list`: table that maps gene catalogue representative name to single-copy marker gene. This file is produced by the 'gene_catalogue_pipeline' and is located at 'OUTPUT_DIR/gene_catalog/COG_marker_to_gene_name_mapping.tsv' where OUTPUT_DIR refers to the output directory specified in the workflow config.yaml.
7. `--threads`: number of threads to use for parallel processing

Important information:

The minimal input to the script, is the 'metag_cov', 'scgs_list', 'gene_to_mag_mapping' and the output-associated arguments. The 'metat_cov ' and associated 'name_mapping' are optional flags.

Script output:
* OUTPUT_PREFIX.mags.MG_cov_normalised.tsv
* OUTPUT_PREFIX.mags.MT_cov_normalised.tsv [only if --metat_cov and --name_mapping arguments were provided]
* OUTPUT_PREFIX.mags.expression_profile.tsv [only if --metat_cov and --name_mapping arguments were provided]

## Calculate normalised coverage of protein functions

The third script provided here will calculate the normalised coverage of protein functions in each sample. Functions are defined by the user in an input table (see more below). Optionally, the script can also calculate expression profiles (if metatranscriptomes were analysed) and the proportion of each function in each sample attributed to by each MAG (if MAGs have been analysed using the above scripts) - see below for more information.

This information is estimated as follows:

1. Estimate the number of cells/genomes sequenced based on the Median_coverage_per_kbp of 40 single-copy marker genes
2. Estimate the coverage per cell/genome of each function, i.e. a coverage_per_cell of >1 would indicate that there are more copies of a given function in the community than there are genomes.  

If you have run the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow on both metagenomes and metatranscriptomes, then the script can calculate the above information for all metagenome and metatranscriptome samples as well as calculate an expression profile.

If you have also analysed your MAGs with the scripts described above, then this script will also calculate the proportion of the function within each community attributed to each MAG, as well as provide an expression profile for MAG-encoded functions.

Expression of each function is estimated as:
1. log2(Metagenome_coverage_per_cell of function/Metatranscriptome_coverage_per_cell): i.e, expression is determined by taking the log2 after normalising the transcription by the copy number.

**Dependencies**

The script requires that you have already run the:

* [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline) snakemake workflow.
* [calc_norm_cov_and_exp-gene_catalog.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py) (script described above).
* If you would like MAGs to also be functionally profiled, then - [calc_norm_cov_and_exp-mags.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-gene_catalog.py) (script described above).

**Using the script**

Script: [calc_norm_cov_and_exp-functions.py](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/calc_norm_cov_and_exp-functions.py)

Requirements:
```
python
numpy
pandas
```

Inputs to the script:

1. `-g | --metag_cov`: Table containing normalised coverages of gene catalogue representatives across metagenome samples. This table is located at 'OUTPUT_DIR/OUTPUT_PREFIX.genes.reps.MT_cov_normalised.tsv' where the OUTPUT_DIR and OUTPUT_PREFIX are the strings you provided to the script above. 
2. `-t | --metat_cov [optional]`: Table containing normalised coverages of gene catalogue representatives across metatranscriptome samples. This table is located at 'OUTPUT_DIR/OUTPUT_PREFIX.genes.reps.MT_cov_normalised.tsv' where the OUTPUT_DIR and OUTPUT_PREFIX are the strings you provided to the script above. 
3. `-a | --annotations`: Table containing information on the functional prediction for each gene catalogue representative. This table must contain the columns: 'Gene_name' and 'Annotation'.
3. `-n | --name_mapping [optional]`: two-column tab-delimited table that maps metagenomic sample names to metatranscriptome sample names (columns labelled as MetaG_sample, MetaT_sample)
4. `-m | --gene_to_mag_mapping [optional]`: tab-delimited table that maps gene catalogue representative names to MAG names or to Unbinned. This is rp
4. `-o | --output_dir`: directory to store output coverage files
5. `-p | --output_prefix`: prefix used for output coverage files
6. `-s | --scgs_list`: table that maps gene catalogue representative name to single-copy marker gene. This file is produced by the 'gene_catalogue_pipeline' and is located at 'OUTPUT_DIR/gene_catalog/COG_marker_to_gene_name_mapping.tsv' where OUTPUT_DIR refers to the output directory specified in the workflow config.yaml.
7. `--threads`: number of threads to use for parallel processing

Important information:

The minimal input to the script, is the 'metag_cov', 'scgs_list', 'annotation' and the output-associated arguments. The 'metat_cov', 'name_mapping', 'gene_to_mag_mapping' are optional flags.

Script output:
* OUTPUT_PREFIX.functions.MG_cov_normalised.tsv
* OUTPUT_PREFIX.functions.MT_cov_normalised.tsv [only if --metat_cov and --name_mapping arguments were provided]
* OUTPUT_PREFIX.functions.expression_profile.tsv [only if --metat_cov and --name_mapping arguments were provided]
* OUTPUT_PREFIX.mags.functions.MG_cov_normalised.tsv [only if --gene_to_mag_mapping was provided]
* OUTPUT_PREFIX.mags.functions.MT_cov_normalised.tsv [only if --gene_to_mag_mapping and --metat_cov and --name_mapping were provided]
* OUTPUT_PREFIX.mags.functions.expression_profile.tsv [only if --gene_to_mag_mapping and --metat_cov and --name_mapping were provided]

