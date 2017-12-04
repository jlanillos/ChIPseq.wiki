Today, I will be exploring and running the chosen sequencer aligners: **Bowtie and STAR**

**STAR**

STAR workflow consists of 2 steps (basic):
1. Generating genome indexes files (see Section 2. Generating genome indexes. The user supplies the reference genome sequences (FASTA files) and annotations (GTF file), from which STAR generate genome indexes that are utilized in the 2nd (mapping) step. The genome indexes are saved to disk and need only be generated once for each
genome/annotation combination. 

Reference Genome used: 

2. Mapping reads to the genome
In this step user supplies the genome files generated in the 1st step, as well as the RNA-seq
reads (sequences) in the form of FASTA or FASTQ files. STAR maps the reads to the genome,
and writes several output files, such as alignments (SAM/BAM), mapping summary statistics,
splice junctions, unmapped reads, signal (wiggle) tracks etc. Output files are described in
Section 4. Output files. Mapping is controlled by a variety of input parameters (options) that
are described in brief in Section 8. Description of all options, and in more detail in Section 3.
Running mapping jobs.

**BOWTIE2**

bowtie2 takes a Bowtie 2 index and a set of sequencing read files and outputs a set of alignments in SAM format.

RUN:

`__bowtie2 [options]* -x <bt2-idx> {-1 <m1> -2 <m2> | **-U <r>** | --interleaved <i>} [-S <sam>]__`
I think I should choose -U <r> because we have un paired reads.


Tutorial:

`https://github.com/seqan/slimm/wiki/Example-bowtie2`

