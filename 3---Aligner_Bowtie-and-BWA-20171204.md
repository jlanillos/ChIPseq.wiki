Today, I will be exploring and running the chosen sequencer aligners: **Bowtie and BWA**

**BOWTIE2 (I like this option, continue with it next day)**

bowtie2 takes a Bowtie 2 index and a set of sequencing read files and outputs a set of alignments in SAM format.

RUN:

`__bowtie2 [options]* -x <bt2-idx> {-1 <m1> -2 <m2> | **-U <r>** | --interleaved <i>} [-S <sam>]__`
I think I should choose -U <r> because we have unpaired reads.

Tutorial:

`https://github.com/seqan/slimm/wiki/Example-bowtie2`


**BWA (ask in class some errors)**

Error: fail to produce .fai and .pac not found

**STAR**

_(for RNA-Seq, in case we need it)_

STAR workflow consists of 2 steps (basic):

1. Generating genome indexes files and annotations (GTF file), from which STAR generate genome indexes that are utilized in the 2nd (mapping) step. 

2. Alignments reads to the genome
Supply the genome files generated in the 1st step, as well as the RNA-seq in FASTA or FASTQ files. 
Output files: alignments (SAM/BAM), mapping summary statistics, splice junctions, unmapped reads, signal (wiggle) tracks etc. 

Mapping is controlled by a variety of input parameters (options).

CONCLUSION: Bowtie2 has been working since the beginning with the available data and it is the chosen aligner by the group. Ask for BWA errors. STAR would be used in case we analyzed RNA seq too.