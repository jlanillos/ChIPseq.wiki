Here, I listed some commands that I have been using extensively during the whole project to modify easily the format of the files and make them compatible from one tool to another. For example, the peak file output from MACS2 must be modified accordingly to be accepted as input by HOMER.

Flip columns in a tab delimited file with awk:

`awk ' { t = $3; $3 = $4; $4 = t; print; } ' flipping2 > flipping3`

Add "chr" to the first (or other column):

`awk '{print "chr"$0}' file.in > file.out`

Print specific columns: 

`awk '{print $1,$2,$3,$4,$5,$7}' file`

Print a new column the "+" strand direction:

`awk '{print $0, "\t+"}' sample1_xls_input_GREAT.bed > tt`

Delete lines in file A present in file B (to preparet GREAT non-matching lines):

`grep -Fvxf B.file A.file > out.file`
(Python script created to clean the error message from GREAT, extract the error regions and create file B containing the lines to delete)

Eliminate first line of a file:

`sed 1d file.txt > file.txt`

Add an extra column with a +:

`sed -i "s/$/\t+/"`