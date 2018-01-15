HOMER is a very useful set of tools written in Perl that mainly can be used as peak finder as MACS2, it can annotate genomic elements related to the peaks found and discover known and de novo motifs. In this project, we will mainly use the annotation and motifs finding tools.


**INSTALL HOMER**

[http://homer.ucsd.edu/homer/introduction/install.html](http://homer.ucsd.edu/homer/introduction/install.html)
[http://homer.ucsd.edu/homer/introduction/install.html#anaconda](http://homer.ucsd.edu/homer/introduction/install.html#anaconda) (I use conda)
* Also install Samtools, bcftools and htstools: 
[http://www.htslib.org/download/](http://www.htslib.org/download/)


_conda install wget samtools r-essentials bioconductor-deseq2 bioconductor-edger_

**REFERENCE GENOME**

Homer has many genomes (hg17, hg18, hg38 hg19...) available. As for our project, we are using the reference genome GRCh38.p11, before running the main script, load the genome (make sure that the bin folder with the scripts are included in the PATH):

`export PATH=$PATH:/Users/javierlanillos/Desktop/HOMER/bin`
`export PATH=/Users/javierlanillos/Desktop/HOMER/bin:$PATH`


`perl configureHomer.pl -install hg38`


We want to do two things. On the one hand, annotate the genomic regions that our peaks correspond to. On the other hand, find motifs that could be related to the specific transcription factor (ERB).

**IMPORTANT** Make sure that the BED file of HOMER format input file is correct, double checking that it is TAB delimited. Otherwise, you will get an error saying that 0 peaks are found and there will be no results in the output file.


**PEAK ANNOTATION**

`export PATH=$PATH:/path/to/homer/scripts/bin`

`cd /path/to/homer/scripts/bin`

`annotatePeaks.pl <peak/BED file> <genome>   > <output file>`

It is very important that the peak/BED file gets the right format. Please, read "valid input files" section [here](http://homer.ucsd.edu/homer/ngs/annotation.html)


**MOTIF FINDING**

- Set the output BED file from MACS2 into the correct format. You can do it in the terminal line or in an Excel file: [Acceptable formats for HOMER](http://homer.ucsd.edu/homer/ngs/peakMotifs.html)

`export PATH=$PATH:/path/to/homer/scripts/bin`

`cd /path/to/homer/scripts/bin`

`perl findMotifsGenome.pl /Users/.../path/to/peaks_HOMER.txt hg38 OutDir/`

OUTPUT

-homerMotifs.motifs<#> : these are the output files from the de novo motif finding, separated by motif length, and represent separate runs of the algorithm.

-homerMotifs.all.motifs : Simply the concatenated file composed of all the homerMotifs.motifs<#> files.

-motifFindingParameters.txt : command used to execute findMotifsGenome.pl

-knownResults.txt : text file containing statistics about known motif enrichment (open in EXCEL).

-seq.autonorm.tsv : autonormalization statistics for lower-order oligo normalization.

-homerResults.html : formatted output of de novo motif finding (sequence LOGOs, pvalue and other stats).