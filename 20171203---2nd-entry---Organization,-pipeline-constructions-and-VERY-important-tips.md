    Today, I worked on the **data and project organization**, **data trimming** and **QC** and looking for info about **mapping and ChIP-seq analysis pipelines**:

**Data** 
- X Mb per fastq file. Analysis of 3 files (2 exp replicates + 1 control)
- New names for easier readability: control, sample1, sample2 (Find the actual names in SampleID.txt)
- hg19 and GRCh37 are the same: [https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.13/](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001405.13/)

**Reference Genome**
Source: [GRCh38.p11](https://www.ncbi.nlm.nih.gov/genome?LinkName=assembly_genome&from_uid=1132361)

**Data trimming and quality check**

- Trim Galore! I ran TrimGalore to trim the data. For HT sequencing data, quality control on the data is always recommended: poor qualities (affect mapping), avoid incorrect methylation calls, adapter contamination.

Link to installation: 

`wget "https://github.com/FelixKrueger/TrimGalore/archive/0.4.5.zip"`

Installation (available at UPPMAX): `module add TrimGalore`
Usage: (Read Doc for usage)

- FastQC and check the report: 
I checked the quality of the data by using FastQC, available at UPPMAX.
Installation --> _https://www.bioinformatics.babraham.ac.uk/projects/fastqc/INSTALL.txt_
Usage: ./fastqc file_location/file_name.fq. Output: html and .zip with report of the quality. (~1 min per file)
Installation in UPPMAX: `module add FastQC`

**Mapping software.**

Bowtie and Bowtie2 (STAR? I do not think so) (explore next day)

**Explore ChIP-seq data pipelines**

A) Nice description of the basic steps to analyze ChIP-Seq data (this is a way):


1. Step One, align your fastq reads to the genome using bowtie2 with default parameters:

Note: _"from Bowtie2 summary statistics...If alignment percentage is low (I'd say < 90% or 80%), something might be off with your data. This can be that your reads need adapter trimming...one thing you can do is check the quality of your fastq file using a program called FastQC: http://www.bioinformatics.babraham.ac.uk/projects/fastqc/"_

2. Step Two, filter your SAM file for nonuniquely aligned reads that have two or less mismatches:samtools

3. Step Three, convert your SAM file to a BAM file and sort it:

_"...it's a lot easier to work with these smaller binary BAM files than with the huge text SAM files."_

SAM> Convert to BAM >sort the BAM (by chromosome)

4. Step Four, remove potential PCR duplicates from your BAM file: samtools rmdup, PicardTools

_"...multiple reads map to the same location in the genome, **keep only one**. This removes all potential PCR duplicates..."_

We got the final BAM file  :)

5. Step Five, index your BAM file: samtools index

"...to load your BAM file in IGV browser or UCSC browser..."

6. Step Six: convert your BAM file into a BED file: bedtools bamtobed

_"...BED files are simple text, tab-delimited files defining genomic coordinates. BED files are bigger files but can be easier to analyze and manipulate..."_

7. Step Seven: call peaks with a peak finder: MACS2, QuEST, JAMM, HOMER...

Source:
[https://github.com/mahmoudibrahim/JAMM/wiki/ChIP-Seq-Alignment-and-Processing-Pipeline](https://github.com/mahmoudibrahim/JAMM/wiki/ChIP-Seq-Alignment-and-Processing-Pipeline)


B) Another ChIP-Seq Data Analysis Pipeline (another way):

_A ChIP-Seq Data Analysis Pipeline Based on Bioconductor Packages_
[link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5389943/)
_"...the standard ChIP-Seq data analysis process consists of a quality check (QC), mapping, peak calling, statistical analysis, annotation, and visualization...". A ChIP-Seq Data Analysis Pipeline Based on Bioconductor Packages. Seung-Jin Park, et al. Genomics Inform. 2017 Mar, doi:  10.5808/GI.2017.15.1.11. PMCID: PMC5389943_

**_VERY IMPORTANT CONSIDERATIONS when working with ChIP-Seq (very useful tips)_**
[http://biocluster.ucr.edu/~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html](http://biocluster.ucr.edu/~rkaundal/workshops/R_feb2016/ChIPseq/ChIPseq.html)