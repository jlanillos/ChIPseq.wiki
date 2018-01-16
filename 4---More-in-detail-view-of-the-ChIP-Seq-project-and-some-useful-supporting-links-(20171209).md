Before moving to peak finder, very useful sources related to this specific project:

**Summary of the goal in this project**

It is known that Estrogen Receptor Beta (ERβ) expression is predominant in the colonic epithelium. Some in vivo and epidemiological studies indicate a tumor suppression effect of ERβ on colon cancer, whose binding sites are not very well characterized. We aim to find the peaks from ChIP seq data in both ER alpha and beta. First, ER alpha will help to confirm and validate the experiments since there are more extensive information in literature. Second, we will annotate the peaks for ER beta, find _de novo_ and known motifs and finally, extract some significant GO terms from a functional enrichment analysis.

**Estrogen Receptors**


Two forms of the estrogen receptor are encoded by different genes in humans: ESR1 and ESR2 (6th and 14th chr, respectively). Both ERs are widely distributed in several tissue types, but they show important differences in their expression patterns. ERs are cytoplasmic receptors in their non-ligand state although just little fraction is in the cytoplasm but in the nucleus.

The ERα: endometrium, ovarian stromal cells, hypothalamus, *breast cancer cells* and in epithelium of the efferent ducts (in males)
ERβ: in kidney, brain, ovarian granulosa cells, bone, heart, lungsprostate, intestinal mucosa, and endothelial cells.

PFAM entries (N-terminal):[http://pfam.xfam.org/family/PF02159](http://pfam.xfam.org/family/PF02159)

**Useful acronyms**

Estrogen Receptor Gene: ESR1 (a.k.a NR3A1) [(link)](https://en.wikipedia.org/wiki/Estrogen_receptor_alpha)
Colorectal Cancer: CRC [(link)](https://en.wikipedia.org/wiki/Colorectal_cancer)'
CISTROME: [http://cistrome.dfci.harvard.edu/NR_Cistrome/Cistrome.html](http://cistrome.dfci.harvard.edu/NR_Cistrome/Cistrome.html)

**Indexing reference genome and data alignment**

Ref Genome: [(link)](https://www.ncbi.nlm.nih.gov/grc/human)
Bowtie2 [(link)](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
Bwa [(link)](http://bio-bwa.sourceforge.net/bwa.shtml)
BED format [(link)](http://genome.ucsc.edu/FAQ/FAQformat#format1)


**Peak calling**

MACS2 [(link)](https://pypi.python.org/pypi/MACS2)
QuEST [(link)](http://www.nature.com.proxy.kib.ki.se/articles/nmeth.1246#supplementary-information)

**Motifs finding and Peak Annotation**

HOMER [(link)](http://homer.ucsd.edu/homer/)
EXTREME [(link)](https://github.com/uci-cbcl/EXTREME)

**Cistrome project**

[(Cistrome Cancer Link)](http://cistrome.org/CistromeCancer/)
**IMPORTANT (there is no much info about ER beta binding sites and not much found about CRC and this receptor in the literature)**
_It does not have info about ESR1 gene and CRC_
[(link)](http://cistrome.org/CistromeCancer/CancerTarget/#)
[(Cistrome Project main website)](http://cistrome.org/ap/root)


