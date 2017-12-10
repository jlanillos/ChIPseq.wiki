Downloaded Reference genome GRCh89, available at: [NCBI](ftp://ftp.ncbi.nlm.nih.gov/genomes/)

My two big choices for indexing of the reference genome and data alignment are:

- BWA (pending)

- Bowtie 2

For this aligner, I downloaded the latest ref genome (GRCH38) from the Reg Genome Browser website.

Bowtie2 can build indexing files and then alignment:

`# Bowtie2 indexing:`
`bowtie2-build <reference genome.fa/fasta/fq> <name for the .bt2 output files>`

`# Bowtie2 alignment:`
`bowtie2 -x <.bt2 files location> -U <input FASTA to align> -S <output SAM file>`

Now, I am considering to use **PicardsTools** and *Mark/Remove Duplicate**:


[PicardTools](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates)
Note: read carefully the input BAM file specifications

`java -jar picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt`
