This page describes the workflow to build a non-redundant gene catalogue from metagenome-assembled contigs.

The workflow described on this page is encapsulated under a single snakemake workflow, available here - [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/tree/main/scripts/gene_coverage_pipeline).

Specifically, the workflow encompasses the following steps (explained in more detail further below):
1. Align reads to gene catalogue representatives
2. Filter read alignments
3. Calculate coverage of gene catalogue representatives

## SETUP

Note that this workflow is designed to follow on from the [gene_catalogue_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_catalogue_pipeline/) workflow - a detailed wiki for that workflow can be found in the navigation bar on the right or [here](https://github.com/tpriest0/Profiling_metagenomes_and_mags/wiki/Constructing-gene-catalogue).

In order to use this snakemake workflow for your analysis, you will need to ensure that you have cloned this github repository. The snakemake workflow and all of the associated scripts and conda environments are contained within the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/) directory. 

Before using the snakemake workflow, you will need to modify the paths to your files in the [config file](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/config.yaml).

In addition, you may need to adjust the [profile config](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/profile/config.yaml) file, which controls job submissions. Currently, the profile config file is set up to use slurm to submit jobs. If you also use slurm on your system, then you likely will not need to change anything in this file. The resources provided to each job are specified in the rules of the snakemake workflow, but they are generally kept very modest to prevent any problems.

## Step 1: Align reads to gene catalogue representatives

In the first stage of the analysis, paired-end reads from metagenomes (and optionally metatranscriptomes) are aligned to the gene catalogue representatives using [bwa mem](https://github.com/lh3/bwa) followed by processing of the alignments with [samtools](https://github.com/samtools/).

Code used:
```
bwa mem \
     -a \
     -t {threads} \
     {gene catalogue reps} \
     {reads_r1} {reads_r2} | \
samtools view \
     -@ {threads} \
     -bh \
     > {output_bam}
```

## Step 2: Filter aligned reads

Before using the aligned read information for downstream processing, we first apply several criteria to ensure that we only retain information from high-quality read alignments.

Specifically, we only retain read-reference mappings that meet the following criteria:

1. Sequence identity >= 95%
2. Horizontal coverage of the read >= 80%

To achieve this, we use custom AWK code to filter alignments based on information stored in the header tags of the bam file, followed by sorting with samtools. The output remains in bam format.

Code used:
```
samtools view \
     -@ {threads} \
     -h {input_bam} 2>> {log} | \
        awk 'BEGIN{{OFS="\\t"}}
             /^@/ {{print; next}}
             {{
                 cigar=$6; nm=0; aln=0;

                 # extract NM:i tag (edit distance)
                 for(i=12;i<=NF;i++) if($i ~ /^NM:i:/) {{nm=substr($i,6); break}}

                 # sum all M operations in CIGAR as aligned length
                 tmp=cigar;
                 while (match(tmp, /[0-9]+M/)) {{
                     mlen=substr(tmp,RSTART,RLENGTH-1);
                     aln+=mlen;
                     tmp=substr(tmp,RSTART+RLENGTH);
                 }}

                 # read length from SEQ field
                 qlen=length($10);

                 if (aln>0 && qlen>0) {{
                     pid = 1 - nm/aln;       # identity
                     cov = aln/qlen;         # fraction of read aligned
                     if (pid >= 0.95 && cov >= 0.80) print;
                 }}
             }}' 2>> {log} | \
        samtools view -@ {threads} -bh - 2>> {log} | \
        samtools sort -@ {threads} -o {output_bam} - 2>> {log}

# Index the resulting bam file
samtools index -@ {threads} {output_bam}

```

## Step 3: Calculate length-normalised coverage of gene catalogue representatives

Following the filtering of read alignments, the next step is to calculate the coverage of each gene catalogue representative in each sample.

To achieve this, we first use `samtools coverage` command, which generates a number of coverage statistics from a bam file. Command:

```
samtools coverage -d 0 --ff UNMAP,QCFAIL,DUP "$INPUT_BAM" -o "$SAMTOOLS_COVERAGE_TABLE"
```

Parameters:
-d 0 = this is used to ensure that zero-covered positions are also included in the calculations
--ff UNMAP,QCFAIL,DUP = here we manually specify the flags to consider, to ensure that secondary alignments are also considered in the calculations (i.e. removing the flag 'SECONDARY' that is included by default)

This produces a table that contains the following information:

reference = gene name
startpos & endpos = these represent the gene length
covbases = number of bases covered by aligned reads
coverage = horizontal coverage of gene
meandepth = mean depth per base
meanbaseq & meanmapq = information on the mean quality of the bases and alignments

We subsequently reformat this table and calculate a standardised length-normalised coverage of gene, specifically to calculate a mean depth per kbp. Doing so places the depth (vertical coverages) from differently sized genes into the same scale, enabling fair cross-gene comparisons.

This is achieved using custom awk code:

```
awk 'BEGIN{{OFS="\\t"}}
   NR==1 {{print "Gene","Gene_length","Num_bases_covered","Prop_bases_covered","Mean_depth","Mean_depth_per_kbp"; next}}
   {{gene_length=$3-$2+1; print $1,gene_length,$5,$6,$7,$7*(1000/gene_length)}}' \
   "$SAMTOOLS_COVERAGE_TABLE" > "$OUTPUT_COVERAGE_TABLE"
```

## Step 4: Calculate genome copy number normalised coverage of gene catalogue representatives

In the final step of the workflow, we estimate the number of genomes sequenced per sample and subsequently calculate a genome-normalised coverage of each gene, i.e. how many copies of the gene were observed per microbial genome. This metric normalises for differences in sequencing depth across samples and represents the final coverage metric used for all downstream analysis.

This is achieved in the following way:

* Filter coverage table to only consider genes with >=95% of horizontal coverage
* Calculate the total length-normalised coverage of each single copy marker gene
* Calculate the mean coverage across all single copy marker genes = this becomes our proxy for the number of genomes sequenced (Number_genomes_sequence)
* Normalise the gene coverage by the Number_of_genomes_sequenced

These steps are simultaneously achieved using a single piece of custom awk code (see the rule 'normalise_coverage_by_scgs' in the [gene_coverage_pipeline](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/gene_coverage_pipeline.smk) workflow).

IMPORTANT:

Note that the script uses a horizontal coverage threshold to determine whether a gene is present or not. Based on empirical assessments across a large number of different metagenomic datasets, we determined that a horizontal coverage threshold of 95% provides a conservative threshold for determining a gene cluster is present in a sample.