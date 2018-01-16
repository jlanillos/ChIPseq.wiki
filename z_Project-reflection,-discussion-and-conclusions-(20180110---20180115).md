_This entry describes, the use of different tools that has been concatenated in order to analyze ChIP-Seq data in this project, some summarized outputs from each of them, possible points to improve on this project relatd to the tools and specific limitations or drawbacks found. In addition, the summarized biological conclusions achieved during this project are included along the different tools._

**FastQC, TrimGalore, MultiQC**

Quality control is as important as any other step, as it helps to make sure that big amounts of data are suitable for the success of any analysis. In this case, sequencing data has been easy to assess with widely used tools such as FastQC and TrimGalore. Also, MultiQC has permitted to visualize all the samples involved in this project together.

One point that has not been done is **downsampling** of all the fastq files to the same number of million reads, because this type of normalization is necessary when comparing performance between different experiments; however, our goal was to find high quality peaks and make further studies on them, thus, we did not care about using the same number of million reads in all the samples as we do not desire to reduce the amount of data at any rate (of course, duplicates are removed, but the library complexity is the same after duplicates removal).

**BOWTIE2**

This aligner has been a suitable software, very easily implemented and the computational time is not extremely long. It also provides some statistics about the alignment, which must be read in order to guarantee a successful continuation towards further steps. My future interest would be to implement BWAmem instead, since it has also demonstrated that is very robust for Illumina sequencing data. 


While we were working on this project, a new release of the human genome reference (GRCh38.p12), so keeping track of the updates is very important. There would be minor changes and we have already chosen the previous (which was the newest at that time) version.

**MACS2**

Up to now, including MACS2, a script can be ran from the fastq files to the MACS2 peak output BED files without modifying any format. However, it is easy to modify these BED files and continue the analysis in the same script towards peak annotation and motifs finding, as only a couple of shell commands will save the day.

If the ChIPseq experiment was well performed, MACS2 parameters can be adjusted to be more strict than the default values, thus getting higher confident peaks. In this project, we have reduce the q value threshold to 0.01 to get filter out more peaks based on their FDR.

Due to lack of time, other peak finders have not been used to compare with the results from MACS2 in this project. However, QuEST and HOMER would be good choices. 

In brief about the result in MACS of my samples (ERalpha ChIPseq), MACS2 has found ~20,000 statistically significant peaks for both replicates, which suggests reproducibility of the data. Also, this number of peaks is quite high in comparison to other sample types; however, ERalpha is highly represented in MCF7 cell line and binds to multiple motifs, so the expected number of peaks found under the q_value threshold matches these findings.

** UCSC Genome Browser and SEQminer**

UCSC Genome Browser has helped to load and map the peaks found onto an annotated reference genome, so that this visualization tool is very complete and has allowed to show that some peaks are definitely found in strategic genomic loci such as promoter regions, which are annotated and the user can customized to visualize more or less information. (An example was included in the poster)

SEQminer has been used to build the heat maps representing all the peaks found in the promoter regions, which, in contrast to the control samples, they are very well defined. (included in the poster)

**HOMER**

At the end of each analysis, the output in the screen says something like "...if the analysis was successful, send a beer to...". I think that the authors have made good work and HOMER can be very useful algorithm and tool to process the peaks in order to annotate them and find motifs. So, we will send a deserved beer to the authors.

However, one thing that has challenged the use of HOMER is the documentation. I found the documentation not extremely user friendly; it is well written but for a beginner like me, it takes a while to get into it and was not very useful for solving problems (it took me a while until I fixed my errors). But overall, wonderful tool.

I have not found any more improvements that could be made to this part of the analysis but optimizing parameters like optimal window sizes or on the other hand, testing other ChIPseq analysis pipelines (cited in [here](https://github.com/jlanillos/ChIPseq/wiki/2---Info-about-the-data-and-ideas-about-a-ChIP-seq-analysis-pipeline-(20171203)) )

Regarding the results, HOMER has found known and well characterized binding motifs for the ERalpha ChIPseq samples, thus, validating the set of experiments. This validation provides a higher level of certainty on the motifs found in the ERbeta ChIPseq samples. 

In summary, some known binding motifs for ER family have been also found in ERbeta, which makes sense since ERalpha and beta are quite homologous proteins and the expectation is that their binding patterns should be similar. In addition, de novo motifs for ERbeta have been found, and the results are exciting, since some of the binding sites are related to some biological processes altered during cancer (no further details - unpublished data).

**GREAT: Functional Enrichment Analysis**

About this module of the analysis we have proposed, I must say that this could be the only part ran in GREAT platform (online) and not in a script, because the web interface and results presentation is very good as for trying to implement this in my own computer. GREAT receives as input file either a gene list or the peak regions identified, among other options). It searches in functional annotated databases for pathways that are enriched by the genes (or regions) identified in the input file and related those pathways with Gene Ontology (GO) annotated terms within one of the three possible categories.

Here, I would like to confirm that the results coming from the Functional Enrichment Analysis are meaningful with respect to the findings on the ER alpha and beta ChIPseq experiments. (Rajitha Indukuri helped us to understand this part much better)

The GO terms found in the three modalities (biological functions, disease analysis and pathways) matched with the targets of Estrogen Receptors and apparently, we got quite few of them. In the poster, we chose just a couple of terms from each modality and for the Estrogen Receptor Beta analysis, as it was the one of interest and ER alpha was only to validate. (no further details - unpublished data; for a better explanation, contact javi.lanillos@gmail.com)


**Further work**

- RNA sequencing for gene expression analysis to find up/down-regulated genes related to the identified ERbeta binding motifs.
- Complete this ChIPseq analysis workflow into a fully automatic pipeline.
- Study deeper into the functional enrichment analysis and find better updated tools or databases.