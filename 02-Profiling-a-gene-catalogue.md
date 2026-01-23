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

## Step 3:

The bam file containing filtered read alignments is subsequently processed using a custom python script available [here](https://github.com/tpriest0/Profiling_metagenomes_and_mags/blob/main/scripts/gene_coverage_pipeline/calc_gene_coverage_from_bam.py).

The python script performs the following operations:

Use 'samtools depth' to generate a bedgraph file, which contains information on the coverage (number of reads aligned) across each base pair of each reference sequence.

It then calculates the following information for each gene catalogue representative:

1. Horizontal coverage: proportion of bases in the reference gene covered by reads

2. Total bases aligned: total number of bases (from reads) aligned to each reference gene

3. Total bases aligned per kbp: same as above, but normalised per kbp (based on reference gene length)

And for those genes that exhibit a horizontal coverage of >=50% (see 'IMPORTANT' section below), it then also calculates:

4. Mean coverage at 95th percentile: mean coverage across the reference gene after within the 95th percentile of per-based coverage values (i.e. removes top 5% of coverages)

5. Mean coverage at 95% percentile per kbp: same as above, but normalised per kbp (based on reference gene length)

6. Median coverage: median coverage not considering zero coverage positions

7. Median coverage per kbp: same as above, but normalised per kbp (based on reference gene length)

IMPORTANT:

Note that the script uses a horizontal coverage threshold to determine whether a gene is present or not. The coverage metrics, e.g. mean and median coverage, are only calculated for genes that are present. By default, the script uses a horizontal coverage threshold of 95%, but this can be set by the user with the flag '--hcov_threshold INT', where INT represents a value between 0-1.

In addition, the user can also modify the percentile of coverages considered for the mean coverage calculates through the flag '--winsor-p INT', where INT represents a value between 0-100.

These flags can be added in the call to the script in the 'bam_to_coverage' rule of the snakemake workflow.