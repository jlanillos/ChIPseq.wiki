Flip columns in a tab delimited file with awk:

`awk ' { t = $3; $3 = $4; $4 = t; print; } ' flipping2 > flipping3`

Add "chr" to the first (or other column):

`awk '{print "chr"$0}' file.in > file.out`

Print specific columns: 

`awk '{print $1,$2,$3,$4,$5,$7}' file`