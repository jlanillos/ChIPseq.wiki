Among the various peak finders (PyPeaks, Peak Finder, MACS2, QuEST, E-Range, PeakSeq, SISSRS...), one of the msot popular ones is MACS2, also available in UPPMAX.

Apply MACS2 over the sample BED files (sample1.bed and sample2.bed) including the control file (control.bed) after the alignment (it also accepts BAM files):

`macs2 callpeak -t sample1.bed -c control.bed -f BED -g hs --outdir ../Javi/data.. -n sample1_MACS2`

_Kept by default: [--keep-dup KEEPDUPLICATES][--buffer-size BUFFER_SIZE][-B] [--verbose VERBOSE]                         [--SPMR] [-s TSIZE] [--bw BW] [-m MFOLD MFOLD] [--fix-bimodal][--nomodel] [--shift SHIFT] [--extsize EXTSIZE][-q QVALUE | -p PVALUE] [--to-large] [--ratio RATIO] [--down-sample] [--seed SEED] [--nolambda][--slocal SMALLLOCAL] [--llocal LARGELOCAL] [--broad][--broad-cutoff BROADCUTOFF] [--call-summits]_


OUTPUT= bed files with the information of the peaks found (useful for annotations later), xls with each estimated peaks and the FDR.

What´s next?

Time to use a software to annotate the peaks found. 