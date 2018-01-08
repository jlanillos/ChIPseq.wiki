I have been trying many ways to make HOMER findMotifs scripts to work, but I repeatedly get an error of reading the reference genome that I cannot fix.

So, I have decided to explore other approaches. 

I found EXTREME, which can help to find the enriched motifs. For this tool, I need a file containing the FASTA sequences of the peaks found. So, as now I have the BED file specifying the peaks, I could use a tool to convert BED file coordinates into their corresponding FASTA sequences:

`bedtools getfasta [OPTIONS] -fi <input FASTA> -bed <BED/GFF/VCF>`

IMPORTANT: The headers in the input FASTA file must exactly match the chromosome column in the BED file. So, it is necessary a bit of command line to change the headers name:

1) Find the header lines, copy them into a new file and remove the symbol ">":
`grep ">" all_chr_ref_GRCh38.p11.fa | cut -c 2- > header_replacements.txt`
2) Use any programming language or command lines to add the new names you wish (list OLD \t NEW)




[Github - uci-cbcl/EXTREME ](https://github.com/uci-cbcl/EXTREME)

Literature:

[https://www.ncbi.nlm.nih.gov/pubmed/24532725](https://www.ncbi.nlm.nih.gov/pubmed/24532725)