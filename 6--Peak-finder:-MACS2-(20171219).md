Among the various peak finders (PyPeaks, Peak Finder, MACS2, QuEST, E-Range, PeakSeq, SISSRS...), one of the most popular ones is MACS2, also available in UPPMAX.

Apply MACS2 over the sample BED files (sample1.bed and sample2.bed) including the control file (control.bed) after the alignment (it also accepts BAM files):

`macs2 callpeak -t sample1.bed -c control.bed -f BED -g hs --outdir ../Javi/data.. -n sample1_MACS2`

_Kept by default: [--keep-dup KEEPDUPLICATES][--buffer-size BUFFER_SIZE][-B] [--verbose VERBOSE]                         [--SPMR] [-s TSIZE] [--bw BW] [-m MFOLD MFOLD] [--fix-bimodal][--nomodel] [--shift SHIFT] [--extsize EXTSIZE][-q QVALUE | -p PVALUE] [--to-large] [--ratio RATIO] [--down-sample] [--seed SEED] [--nolambda][--slocal SMALLLOCAL] [--llocal LARGELOCAL] [--broad][--broad-cutoff BROADCUTOFF] [--call-summits]_


OUTPUT= bed files with the information of the peaks found (useful for annotations later), xls with each estimated peaks and the FDR.

*NOTE: Removing redundant reads.* 

_"Overamplification of ChIP-DNA by PCR may cause the same original DNA fragment to be sequenced repeatedly, especially at a high sequencing depth...removing these redundant reads can yield more reliable peak calls for downstream analysis...MACS removes redundant reads based on a user-specified parameter without changing the input files containing the mapped ChIP-seq reads and control reads...By default, MACS retains no more than one read per genomic location..."_ Nature Protocols 7, 1728–1740 (2012) doi:10.1038/nprot.2012.101


*NOTE*:

Also tried samtools merge with the two input BAM files for MACS in order to run both of them together at once. 
Also changed the maximum FDR allowed: macs ... -q 0.01 (default is 0.05)

**Some numbers**

MACS2 have found more than 20,000 peaks in both samples. This can make sense since my samples are ER alpha chip seq data; ER alpha is highly expressed in the cell lines we were using and thus, we can expect to find such a big amount of peaks. Having 20,000 peaks do not mean that there is a regulation of 20,000 genomic elements, since some peaks can appear in a large region that belongs to the proximity of one single gene or promoter (for example).