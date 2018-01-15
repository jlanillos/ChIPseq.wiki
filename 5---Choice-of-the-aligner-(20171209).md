Today, I worked on alignment using **Bowtie2**

Downloaded Reference genome GRCh38, available at: [NCBI](ftp://ftp.ncbi.nlm.nih.gov/genomes/)

My two big choices for indexing of the reference genome and data alignment are:

- BWA

- Bowtie 2 (this will be chosen as a common aligner for the group in this project)

**Bowtie2**

Bowtie2 can build indexing files and then alignment:

`# Bowtie2 indexing:`
`bowtie2-build <reference genome.fa/fasta/fq> <name for the .bt2 output files>`

`# Bowtie2 alignment:`
`bowtie2 -x <.bt2 files location> -U <input FASTA to align> -S <output SAM file>`

Tutorial:

[https://github.com/seqan/slimm/wiki/Example-bowtie2](https://github.com/seqan/slimm/wiki/Example-bowtie2)


One summary example from Bowtie2 of the Control sample (control_bowtie2.sam):

_28226691 reads; of these:_
  _28226691 (100.00%) were unpaired; of these:_
    _167414 (0.59%) aligned 0 times_
    _19309898 (68.41%) aligned exactly 1 time_
    _8749379 (31.00%) aligned >1 times_
_**99.41% overall alignment rate**_


Now, I am considering to use **PicardsTools** and *Mark/Remove Duplicate**:

_"The main purpose of removing duplicates is to mitigate the effects of PCR amplification bias introduced during library construction"_
[PicardTools](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates)
Note: read carefully the input BAM file specifications

`java -jar picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt`

**BWA (ask in class some errors)**

Error: fail to produce .fai and .pac not found

**Accomplished:**

- Indexing of the reference using bowtie2
- Control sample: aligned
- Sample 1 and 2: running alignment
- Constructing bash scripts to run a whole pipeline

**STAR**

(for RNA-Seq, in case we need it)

STAR workflow consists of 2 steps (basic):

Generating genome indexes files and annotations (GTF file), from which STAR generate genome indexes that are utilized in the 2nd (mapping) step.

Alignments reads to the genome Supply the genome files generated in the 1st step, as well as the RNA-seq in FASTA or FASTQ files. Output files: alignments (SAM/BAM), mapping summary statistics, splice junctions, unmapped reads, signal (wiggle) tracks etc.

Mapping is controlled by a variety of input parameters (options).



CONCLUSION: Bowtie2 has been working since the beginning with the available data and it is the chosen aligner by the group. Ask for BWA errors. STAR would be used in case we analyzed RNA seq too.