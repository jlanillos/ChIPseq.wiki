My two big choices for indexing of the reference genome and data alignment are:

- BWA
I tried BWA with the already available indexed ref genome from the Lab 2 (GRCh37.fa). So, I could skip the indexing builder part.
Also, I performed conversion of the output .sai, .bam files into sam files, using samtools.
The three fasta files (control, sample 1 and sample 2) are aligned using BWA.

- Bowtie 2



