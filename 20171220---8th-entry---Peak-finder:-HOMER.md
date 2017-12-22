
INSTALL HOMER, follow:

[http://homer.ucsd.edu/homer/introduction/install.html](http://homer.ucsd.edu/homer/introduction/install.html)
[http://homer.ucsd.edu/homer/introduction/install.html#anaconda](http://homer.ucsd.edu/homer/introduction/install.html#anaconda) (I use conda)
* Also install Samtools, bcftools and htstools: 
[http://www.htslib.org/download/](http://www.htslib.org/download/)


_conda install wget samtools r-essentials bioconductor-deseq2 bioconductor-edger_

Homer has hg17, hg18 and hg19 available. As for our project, we are using the reference genome GRCh38.p11, before running the main script, load the genome (make sure that the bin folder with the scripts are included in the PATH):

`export PATH=/Users/javierlanillos/Desktop/HOMER/bin:$PATH`


`perl loadGenome.pl -name name_organism -org organism -fasta organism.fa -gff3 organism.gtf`

![](https://drive.google.com/open?id=19oecgl6oEaHwHOxvlLgb4RDccxD1sjvD)

`perl annotatePeaks.pl file.bed organism.fa -gff3 organism.gtf > output.txt`

