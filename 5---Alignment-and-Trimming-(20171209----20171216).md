During these days, due to time contrains, I focused on the alignment step, especially interested on **Bowtie2**

Downloaded Reference genome GRCh38, available at: [NCBI](ftp://ftp.ncbi.nlm.nih.gov/genomes/). It will be the common reference that all team members will use.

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

The results look consistent and I will compare with my colleagues to finally decide that this is the aligner for this project.

**BWA (ask in class some errors)**

Error: fail to produce .fai and .pac not found

**Accomplished:**

- Indexing of the reference using bowtie2
- Control sample: aligned
- Sample 1 and 2: running alignment
- Constructing bash scripts to run a whole pipeline

**STAR**

(for RNA-Seq, in case we need it) --> we finally did not include RNAseq analysis on the project due to time constrains.

STAR workflow consists of 2 steps (basic):

Generating genome indexes files and annotations (GTF file), from which STAR generate genome indexes that are utilized in the 2nd (mapping) step.

Alignments reads to the genome Supply the genome files generated in the 1st step, as well as the RNA-seq in FASTA or FASTQ files. Output files: alignments (SAM/BAM), mapping summary statistics, splice junctions, unmapped reads, signal (wiggle) tracks etc.

Mapping is controlled by a variety of input parameters (options).

CONCLUSION: Bowtie2 has been working since the beginning with the available data and it is the chosen aligner by the group. Ask for BWA errors. STAR would be used in case we analyzed RNA seq too.

**TRIMMING THE DATA**

After a group meeting on Friday 15th of December, we have found several issues regarding the quality of the data:

We found the sequence of the indexed adapters that each specific sample has. Also, we have found out that these indexes were removed from the data after sequencing. Thus, we do not have to worry about them.

FastaQC files: the ones that I analyzed do not contain adapter contamination. However, my colleagues found adapter contamination in their file when they ran FastQC (see multiQC report). We will use TrimGalore to trim the data.

--> adapter seq:

Solution for the contaminated:
trim_galore -a ${adapter2} -q 20 --stringency 5 --length 20 -o ${output} ${input}

Observations in my data

After alignment, some "trimming" is recommendable (if not mandatory) for the output SAM file. These are the steps I performed (and we all will include in all files):

SAM --> BAM format --> filter unmapped reads (BAM) --> sort and remove duplicates (BAM)

The size reduction when removing duplicates and unmapped reads is significant. Also, I observed that this "trimming" steps reduced the size of the second replicate data by half after duplicates removal, meaning that this experiment contained so many PCR bias.

I have used PicardsTools and Mark/Remove Duplicate*:

"The main purpose of removing duplicates is to mitigate the effects of PCR amplification bias introduced during library construction" PicardTools Note: read carefully the input BAM file specifications

java -jar picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt
