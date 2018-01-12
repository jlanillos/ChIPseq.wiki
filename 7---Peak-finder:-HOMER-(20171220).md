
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

`perl annotatePeaks.pl file.bed organism.fa -gff3 organism.gtf > output.txt`

`perl annotatePeaks.pl file.bed humanGRCH38p11 > output.txt`


**MOTIF FINDING**

- Set the output BED file from MACS2 into the correct format. You can do it in the terminal line or in an Excel file: [Acceptable formats for HOMER](http://homer.ucsd.edu/homer/ngs/peakMotifs.html)


`perl findMotifsGenome.pl peaks.txt hg18r OutputDirectory -opt motif1.motif -len 30`

`perl findMotifsGenome.pl /Users/.../chipseqproj/MACS2/600peaks_merged.txt hg18 600RUN/ -size 200 -mask`
