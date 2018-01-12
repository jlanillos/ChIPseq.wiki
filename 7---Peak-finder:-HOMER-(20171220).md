
INSTALL HOMER, follow:

[http://homer.ucsd.edu/homer/introduction/install.html](http://homer.ucsd.edu/homer/introduction/install.html)
[http://homer.ucsd.edu/homer/introduction/install.html#anaconda](http://homer.ucsd.edu/homer/introduction/install.html#anaconda) (I use conda)
* Also install Samtools, bcftools and htstools: 
[http://www.htslib.org/download/](http://www.htslib.org/download/)


_conda install wget samtools r-essentials bioconductor-deseq2 bioconductor-edger_

Homer has many genomes (hg17, hg18, hg38 hg19...) available. As for our project, we are using the reference genome GRCh38.p11, before running the main script, load the genome (make sure that the bin folder with the scripts are included in the PATH):

`export PATH=$PATH:/Users/javierlanillos/Desktop/HOMER/bin`
`export PATH=/Users/javierlanillos/Desktop/HOMER/bin:$PATH`


`perl loadGenome.pl -name name_organism -org organism -fasta organism.fa -gff3 organism.gtf`

Annotation . Number of peaks . Total size (bp) . Log2 Enrichment

TTS . 1187960.0 . 385937377 . 0.952

Exon . 206407.0 . 103782181 . 0.321

Intergenic . 0.0 . 2664392994 . -22.412

Promoter . 4187937.0 . 353117156 . 2.897


`perl annotatePeaks.pl file.bed organism.fa -gff3 organism.gtf > output.txt`

`perl annotatePeaks.pl file.bed humanGRCH38p11 > output.txt`


MOTIF FINDING:

- Set the output BED file from MACS2 into the correct format. You can do it in the terminal line or in an Excel file: [Acceptable formats for HOMER](http://homer.ucsd.edu/homer/ngs/peakMotifs.html)


`findMotifsGenome.pl peaks.txt hg18r OutputDirectory -opt motif1.motif -len 30`

`perl findMotifsGenome.pl /Users/.../chipseqproj/MACS2/600peaks_merged.txt hg18 600RUN/ -size 200 -mask`
