GREAT predicts functions of cis-regulatory regions. Cis-regulatory regions can be identified via both experimental methods (e.g. ChIP-seq) and by computational methods (e.g. comparative genomics). For more see our Nature Biotech Paper.

**The last update was in 2015**

[http://bejerano.stanford.edu/papers/GREAT.pdf](http://bejerano.stanford.edu/papers/GREAT.pdf)

- Run with a BED input file:

To prepare the input bed file for GREAT, I copied all peaks from the MACS2 xls output file of the sample (only the chromosome, peak begin position, peak end position and peak ID, in that order. And added ‘chr’ to the chromosome column) into a txt file.

That txt file serves as input file for GREAT (submitted to the platform); however, GREAT sometimes gives an errors. The two kind of errors that I had to fix on the input file were:

-Add ‘chr’ to the first column (the chromosome number column)
-Remove some regions that do not match with the chromosome number in GREAT (this is caused because the reference genome is not as updated as the one we had, so there are some regions out of bounds, which might be an issue). For this, I made a it of file processing, using python and commands from the terminal. 

If all goes well, some GO terms will be included in the poster presentation.