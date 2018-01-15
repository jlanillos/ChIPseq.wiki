**After a group meeting on Friday 15th of December**, we have found several issues regarding the quality of the data:

- We found the sequence of the indexed adapters that each specific sample has. Also, we have found out that these indexes were removed from the data after sequencing. Thus, we do not have to worry about them.

- FastaQC files: the ones that I analyzed do not contain adapter contamination. However, my colleagues found adapter contamination in their file when they ran FastQC (see multiQC report). We will use TrimGalore to trim the data.

--> adapter seq: 

- Solution for the contaminated:

`trim_galore -a ${adapter2}  -q 20 --stringency 5 --length 20 -o ${output} ${input}`



*Observations in my data*

After alignment, some "trimming" is recommendable (if not mandatory) for the output SAM file. These are the steps I performed (and we all will include in all files):

SAM --> BAM format --> filter unmapped reads (BAM) --> sort and remove duplicates (BAM)

The size reduction when removing duplicates and unmapped reads is significant. Also, I observed that this "trimming" steps reduced the size of the second replicate data by half after duplicates removal, meaning that this experiment contained so many PCR bias.


I have used **PicardsTools** and *Mark/Remove Duplicate**:

_"The main purpose of removing duplicates is to mitigate the effects of PCR amplification bias introduced during library construction"_
[PicardTools](http://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates)
Note: read carefully the input BAM file specifications

`java -jar picard.jar MarkDuplicates I=input.bam O=marked_duplicates.bam M=marked_dup_metrics.txt`


