Flip columns in a tab delimited file with awk:

`awk ' { t = $3; $3 = $4; $4 = t; print; } ' flipping2 > flipping3`