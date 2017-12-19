After a group meeting on Friday 15th of December, we have found several issues regarding the quality of the data:

- We found the sequence of the indexed adapters that each specific sample has. Also, we have found out that these indexes were removed from the data after sequencing. Thus, we do not have to worry about them.

- FastaQC files: the ones that I analyzed do not contain adapter contamination. However, my colleagues found adapter contamination in their file when they ran FastQC. We will use TrimGalore to trim the data.

--> adapter seq: 

- Solution for the contaminated:

`trim_galore -a ${adapter2}  -q 20 --stringency 5 --length 20 -o ${output} ${input}`



