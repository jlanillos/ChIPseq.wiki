Apply MACS2 over the sample BED files (sample1.bes and sample2.bed) including the control file (control.bed) after the alignment:

`macs2 callpeak -t sample1.bed -c control.bed -f BED -g hs --outdir ../Javi/data.. -n sample1_MACS2`

_Kept by default: [--keep-dup KEEPDUPLICATES][--buffer-size BUFFER_SIZE][-B] [--verbose VERBOSE]                         [--SPMR] [-s TSIZE] [--bw BW] [-m MFOLD MFOLD] [--fix-bimodal][--nomodel] [--shift SHIFT] [--extsize EXTSIZE][-q QVALUE | -p PVALUE] [--to-large] [--ratio RATIO] [--down-sample] [--seed SEED] [--nolambda][--slocal SMALLLOCAL] [--llocal LARGELOCAL] [--broad][--broad-cutoff BROADCUTOFF] [--call-summits]_


The output:

What´s next?

