<p style="font-size: 0.9rem;font-style: italic;"><a href="https://collection.sciencemuseum.org.uk/objects/co146410">"Templates from Crick and Watson's DNA molecular model | Science Museum Group Collection"</a> is licensed under <a href="https://creativecommons.org/licenses/by-nc-sa/None/?ref=ccsearch&atype=html" style="margin-right: 5px;">CC BY-NC-SA NULL</a><a href="https://creativecommons.org/licenses/by-nc-sa/None/?ref=ccsearch&atype=html" target="_blank" rel="noopener noreferrer" style="display: inline-block;white-space: none;opacity: .7;margin-top: 2px;margin-left: 3px;height: 22px !important;"><img style="height: inherit;margin-right: 3px;display: inline-block;" src="https://ccsearch.creativecommons.org/static/img/cc_icon.svg" /><img style="height: inherit;margin-right: 3px;display: inline-block;" src="https://ccsearch.creativecommons.org/static/img/cc-by_icon.svg" /><img style="height: inherit;margin-right: 3px;display: inline-block;" src="https://ccsearch.creativecommons.org/static/img/cc-nc_icon.svg" /><img style="height: inherit;margin-right: 3px;display: inline-block;" src="https://ccsearch.creativecommons.org/static/img/cc-sa_icon.svg" /></a></p>

# Project overview
The aim of the following project is to recreate a previous bioinformatic study to get a further understanding of the workflow as well as getting more familiar with the data used in such research. The paper that this project will work on is [Zhang et al. 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9), where the group performed research on different fitness traits in a commensal bacteria *Enterococcus faecium* (*E. faecium*), in order to acquire further knowledge about how we, in the future, could attack the pathogenic properties of this bacterium. To do this they used a plethora of analytical tools and the combination of short (Illumina) and long (PacBio & Nanopore) reads. From this, they assembled their own genome and used expression data (RNA-seq) with the combination of transposon mutant library sequencing (Tn-seq) to infer the fitness of specific traits. Thus, in this project, we will follow the steps 

# Time frame
As for time plan, there is only so far one can prepare, the assessment of the output, for instance, can either go fast or quick. Below the approximated time for the processing is only displayed, as well as some preprocessing required for the Illumina reads. 

- Trimmomatic - 2 hours
- Spades - 2 hours
- Canu - 4.5 hours
- Quast - 10 min
- MUMerplot - 1.5 hours
- Prokka - 5 min
- BWA - 15-30 minutes (depending on the data input)
- Htseq - 10 min - 7 hours (depending on data input)

As for milestones for the project:

 | Week | Task |
 |:---:|:---:|
 | 14  | Project plan |                       
 | 15  | Genome Assembly + Genome annotation |
 | 17  | Comparative genomics |
 | 19  | RNA mapping |

# Data management plan
As for data management, I intend to follow a simplistic system as possible. Visualized below is different steps that will be taken during the project, and thus information about them will be saved accordingly. I will keep my data separated after their processing and before their processing, and the processing part - mostly done by scripts - will be notified in both lab notes as well as saved scripts in a script folder. The metadata of raw, trimmed and evaluated data will be kept in separate folders respectively, divided after their purpose in the project. For post-processing purposes the outcome of the processed data will be separated after purpose as well, and so will the output of the post analyses. 

![Data management plan](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/data_management.png)


# Chosen analysis and software to use
In the following section, the tools and their purpose in the above-mentioned article will be given.

## Genome assembly with PacBio reads.
Using the PacBio long reads data we don't use any quality checking tool, and the reason for this is that [Canu](https://canu.readthedocs.io/en/latest/) performs trimming for you. Canu is a de novo whole-genome shotgun assembler, replacing the Celera Assembler used in the paper (Celera Assembler is decommissioned at the time of this project). Following is some run of the required settings that will be used for Canu:
    
- Input is FASTA or FASTQ, uncompressed or compressed _Note: .zip is not supported, only .gz or .gzip_
- Approximate genome size, for a coverage determination, and tech used for read generation.

```shell
$ canu -p <assembly-prefix> -d <assembly-directory> genomeSize=<number>[g|m|k] -pacbio-corrected/raw # if corrected or raw from the start
```

Canu created a total of 8 contigs with an N50 of 2775239, and a total length of 3139009 bp. Some main differences here is that contigs are either one or many unitigs, where unitigs are a special kind of contigs with a high correlation to the read data. Scaffolds differ from contigs in that they are an overlapping region, which may include gaps and is made up of ordered and properly spaced contigs. Out of the report that Canu creates you are able to retrieve some information of how many reads that were trimmed, used and also some k-mer stats that could be used for assembly evaluation. Comparing this assembly to the papers, we are missing a total of 12 contigs, or 7 after that they removed contigs of low coverage and we would in total want 7 contigs, since _E. faecium_ has one chromosome and 6 plasmids. When it comes to kmer, it is all up to how Canu will build the graphs used for assembling, smaller k-mers leads to more possible graphs and also fewer errors but a slower assembly, and vice versa. Fortunately, we do not have any of the distrusting characters such as Y, K, B or N which would have meant that the base is either of uncertainty or a possible SNP. Different assembler performs better in some cases, for instance, Canu is great for genome assembly but some assemblers may be better in doing metagenomics or transcriptomics. 

### Correction of Canu assembly
Correction is needed on the contigs, this will be a multiple step process starting with alignment in [BWA](http://bio-bwa.sourceforge.net/), formatting, and sorting in [SAMtools](http://www.htslib.org/), and finally correction of contigs in [Pilon](https://github.com/broadinstitute/pilon/wiki). 

BWA will be run multiple times, and in all cases, there is first indexing of contigs, and then we run the alignment. In this case, we use Illumina reads for correction. This will produce valid contigs, that can be used for further analysis in coverage.

```shell
$ bwa index ref.fa # First, index the reference

$ bwa mem -M <ref.fa> <read1.fa> <read1.fa> > lane.sam # Map the assembly with illumina reads for later correction in SAMtoools/pilon.
```

- Coverage of both the acquired assembly will be measured with [SAMtools](http://www.htslib.org/) which is using short read alignments to the assembly created in the above BWA. SAMtools will report probable assembly and base-calling errors, which then can be corrected for. The SAM files are alignment files with locations and bases involved in the alignment, this is then converted into a binary format, called BAM, which takes up less memory.

```shell
# Format the alignments, find the format on the in file automatically by -S, b is output into bam file and -o
$ samtools view -Sb in.sam|in.bam|in.cram -o ~/home/user/out.bam
# Sort the alignment file before creating an index
$ samtools sort -O bam <input.bam> -o <lane_sorted.bam> -T </tmp/lane_temp> 
# Finally create an index. 
$ samtools index -b <input.bam> <out.index>
```



From this, we will correct our assembly by using Pilon. Pilon requires FASTA in files along with the alignment.BAM files created above in BWA.

```shell
$ pilon --genome genome.fasta --frags <frags.bam>
# --frags <frags.bam> for paired-end sequencing of DNA fragments, such as Illumina paired-end reads of fragment size <1000bp.
```

## Assembly evaluation
Visualize it in IGV, load Java, IGV, run IGV-node
To evaluate the assembly we are going to use both [QUAST](http://quast.sourceforge.net/) which includes [MUMmerplot](https://jmonlong.github.io/Hippocamplus/2017/09/19/mummerplots-with-ggplot2/) for visualizing the alignment.

The plan is to evaluate the assembly by itself in QUAST, and also compare the gathered assembly to the assembly created in the paper.

```shell 
$ module load bioinfo-tools
$ module load quast/4.5.4 
$ quast.py assembly -o /output_dir # Evaluate the contigs
$ quast.py -R reference_genome assembly # Evaluate the contigs compared to the reference genome. Note: Assembled genome from the paper
```

GC content, in 100 bp slices out of the contigs, is 37.79 %. N50 is 2,773,702, which is also the largest contig, covering the chromosome of _E. faecium_. The total number of contigs used for the assembly was 8, out of 8 gained. 

Length of assembled genome was 32 kbp shorter than reference genome taken from [Zhang et al. 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9). The GC content in the reference was 37.70 %, 12 misassembled blocks, and approximately 98 % coverage to the reference. 

By the looks of our alignment to the genome (see figure below) we can observe a misalignment of the chromosome. This could be due to the circular structure of the chromosome and the impact of this could have been worse if it would have affected the plasmids as well. However, it seems that this issue is solely affecting the chromosome, and thus we can accept that the start and end are different in the two assemblies. 

![Alignment of the assembly to reference taken from Zhang et al. 2017](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/DNA_assembly_alignment.png)

## Structural and functional annotation
For structural and functional analysis we will use [Prokka](http://www.vicbioinformatics.com/software.prokka.shtml), this data will be needed later on when we are going to perform differential expression analysis. 

```shell
$ module load bioinfo-tools
$ module load prokka/1.12-12547ca
$ prokka --outdir mydir --prefix mygenome contigs.fa
$
$ # Visualize the annotation in Artemis
$ art mydir/mygenome.gff
```

The annotation gained a total of 3044 possible coding sequences in our assembly. When comparing to the papers annotation we are missing 51 coding sequences and reasons to this is to determine. However, difficulties with assigning coding sequences is a common issue (see [Warren, Andrew S et al. 2010](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3098052/), they found that smaller coding proteins were hard to assign in common annotation tools). However, annotating Eukaryotic genomes is even trickier due to alternative splicing, and splicing in general, which would've probably resulted in even fever matches to previous annotation data. I gain a lot of hypothetical proteins, a total of 1292, which are proteins that are lacking annotation data. They are of course not of lesser interest, in fact, if they are highly expressed and seemed to be strongly correlated to a trait then one should do further studies in order to find out what these proteins are if they are real. 

If one were to go the extra step, a great way to make sure that your annotation is correct is to actually cross compare one annotation tool to another annotation tools or databases. There is software developed for this such as [Liu et al. 2013](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-14-172), which is made so that one does need to manually correct the whole annotation. This tool will look for similarities in order to increase the credibility of your annotation, and tell which genes it is uncertain of. 

## Synteny comparison with a closely related genome
Synteny comparison will be performed by comparing the assembled genome to the papers genome as well as to a public record of _E. hirae_. The comparison to the paper will tell us a bit more about how the assembly is different since we used another software. The comparison to _E. hirae_ could give us some insight into which genes that could be important for vancomycin resistance. I chose _E. hirae_ due to resistance for vancomycin has been proven by [Toosa, H et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3433965/) and is closely related to _E. faeciunm_([Naser et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1153757/)).

The synteny was performed in [Artemis Comparison Tools (ACT)](http://dx.doi.org/10.1093/bioinformatics/bti553). Without going any further into the analysis of the synteny (cannot be done without using more samples of other closely related species), we can say that our genome does compare better with the papers genome than the _E. hirae_. A lot of inversions are seen in the alignment which could be due to the shift in the starting sequence that we observed above in the MUMmerplot. The figures of synteny can be found [here](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Project_Data/Data_Rackham/Synteny_Comparison/Comparisons/).

## Reads preprocessing: Trimming + Quality Check
Before one does any kind of processing with reads, one should make sure to correct for the possible technical or biological errors that reside in the read data. We gained a lot of data already pre-trimmed, but for an example, we will here trim Illumina reads. As the title suggests, quality checking will be performed before and after the trimming process to observe possible changes in terms of quality. It is also possible that the reads are of very good quality (very rare cases) and thus we wouldn't need to trim the reads, except for removing the adapters.  

   - We use [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) in order to observe if there are any major issues with the data. FastQC will look through the fastq files, which contain firstly read sequence then an annotation of read-quality. If there are high uncertainties in the read data we might either misalign or in all disabling us from creating a correct assembly or mapping.

```shell 
$ zcat *fastq.gz | fastqc stdin:my_results --outdir=/some/special/dir
```

   - Run [Trimmomatic](http://www.usadellab.org/cms/index.php?page=trimmomatic) to cure the reads into higher quality. One needs to make sure that when trimming you won't remove data so that you are not able to complete an assembly, meaning that if a lot of the data is of low quality and we filter this away we might end up with missing in the end. There are some key options to use in Trimmomatic; Leading gives base quality to starting reads, Trailing gives base quality to ending reads, and sliding-window will create a spanning spectrum, of which the reads need to be of specific quality else the ones of only high quality are used. 

```shell
$ java -jar <"path to trimmomatic.jar"> PE [-threads <"threads] [-phred33 | -phred64] [-trimlog <"logFile">] ">] [-basein <"inputBase"> | <"input 1"> <"input 2">] [-baseout <"outputBase"> | <"unpaired output 1"> <"paired output 2"> <"unpaired output 2"> <"step 1">_)
```

The input for Trimmomatic will be a subset of the raw untrimmed reads from the paper, we will thus only be able to observe the difference in quality before and after trimming, but not do any comparison to the quality of the paper since they have all of the reads, thus giving a different pattern then the subset. 

![Major differences between before and after trimming, output from FastQC](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/trimming_analysis.png)

After trimming the number of reads went down from approximately 280k reads to slim 3k reads. We have now removed adapters from the reads and reduced sequence duplication. As seen in the figure above, there where some major differences seen in the sequence content(A, C), where nucleotide frequency peaks have been evened out. We also see that the observed GC-content now is better fitting the theoretical GC-content(B, D).

## RNA-Seq reads alignment against the assembled genome
To identify the genes expressed in the _E. faecium_, RNA-seq reads will be aligned using [BWA](http://bio-bwa.sourceforge.net/). The process will be the same for these reads as above DNA reads, since they are in cDNA format after Illumina processing, and as before quality and trimming are required before processing. Important here is that the assembly is indexed, and if not perform the indexing step(_bwa index <"assembly">_)

```shell
$ module load bioinfo-tools
$ module load load bwa/0.7.8
$ module load samtools/1.9
$ bwa mem -M <assembly> <read_1> <read_2> | samtools sort -o ~/path/to/output_dir # We parse it directly through samtools to make a storted file to be used in ht-seq
```

Mapping was successful, probably due to that the reads were sufficient and that we are working with prokaryotic gene material, meaning that splicing and intronic regions are of no greater worries. Now as we go further into differential expression we are going to use the fact that; reads aligning to a specific gene will mean that this gene is expressed if there are multiple reads to the same gene it means that it is even more expressed. We can thus calculate if a gene is either not expressed or expressed in a certain organism. 

## Differential expression analysis between rich medium and heat-inactivated serum conditions
Post BWA alignment differential expression is going to be calculated. This requires annotated data in combination with an analytical counting method. For this, we will be using [Prokka](http://www.vicbioinformatics.com/software.prokka.shtml) data gathered above. [HTSeq](https://academic.oup.com/bioinformatics/article/31/2/166/2366196) is then going to be used to count the expression data and from there we can start to draw conclusions in further analytical tools, such as [DESeq2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8) in R. 

```shell
$ module load bioinfo-tools
$ module load htseq/0.9.1
$ module load samtools/1.9
$ samtools view <alignment> | htseq-count -f bam -t CDS <alignment> <annotated_assembly> > <output_counts> 
```

![deseq2 canu assembly plots](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/deseq2_canu_assembly_plots.png)

We see that we get a clear cut paring of the two groups through the PCA(see A above). We get a PCA that can explain 99% of the variance and thus separate the two samples depending on the gene expression. From the Volcano plots (see B and C above) we see the log-2 fold change in expression between BH and Serum, compared to the overall mean of normalized counts. Red dots here indicate that with 90 % certainty there is a difference in the two samples. Since we are doing multiple testings on different variables DESeq2 decided to implement p-value adjustment to account for overflow in false positives. 

![deseq2 canu assembly top](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/deseq2_canu_assembly_top_diff.png)

The table above shows the top results of top 500 differentially expressed genes with an adjusted p-value. This p-value is adjusted by False Discovery Rate(FDR). In the result, we gained we find a lot of hypothetical proteins in the top. We do not find the purine gene cluster that they found in the paper, instead, we seem to have gained a lot of acetyl related proteins. This is due to the fact that the table is showing top p-values, which does not grade it on the difference in expression. 

For this, we are using clustering in R, extracting the top 20 varying expressions, log-transforming the data, and then cluster depending on medium and gene differential expression. 

```python
setwd("~/Genome_Analysis/data_local/gene_counts")
library("DESeq2")
library("regionReport")
library("genefilter")
library("pheatmap")

dirr <- "~/Genome_Analysis/data_local/gene_counts"

sampleFiles <- grep("ERR",list.files(dirr),value=TRUE)

growth_medium <- c('BH','BH','BH','SERUM','SERUM','SERUM')

sampleTable <- data.frame(sampleName = sampleFiles,
                          fileName = sampleFiles,
                          growth_medium = growth_medium)

ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = dirr,
                                       design = ~ growth_medium)


dds <- DESeq(ddsHTSeq)

# Create the report from the DESeq2 package, 

DESeq2Report(dds = dds, intgroup = "growth_medium")

# Since expression data is very variable in expression we will log transform it so that we get a proper heat map

rld <- rlog(dds)
resultsdds <- results(dds)

change_filter <- change_filter <- which(
                                        abs(resultsdds$log2FoldChange > 2) | 
                                        abs(resultsdds$log2FoldChange < 0.5)
                                        )

topVarGenes <- head(order(-rowVars(assay(rld))),20)
topVarGenes <- topVarGenes[(topVarGenes %in% change_filter)]

mat <- assay(rld)[ topVarGenes, ]
mat <- mat - rowMeans(mat)
df <- as.data.frame(colData(rld)[,"growth_medium"])
colnames(mat) <- c("BH1","BH2","BH3","Serum1","Serum2","Serum")
colnames(df) <- "Growth Medium"
rownames(df) <- colnames(mat)
pheatmap(mat, annotation_col=df)
```

![Gene clustering of BH vs Serum](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/gene_clustering_BH_vs_Serum.png)

By clustering the gene expression, after log-transforming the data (Some reads are very highly expressed, we want to make sure that a ten-fold change is normalized for the heat map clustering) we can, first of all, see that the genes, although picked for high variance, is lowly expressed in the BH medium and highly expressed in the serum medium. The pathogenicity cannot be determined without using functional experiments, and before going into further functional experiments one could use the Tn-seq data for possible fitness insight. 

## Correction of assembly with Nanopore and Illumina reads
Since we ended up with a somewhat incomplete assembly we are going to try completing the assembly with the help of Nanopore and Illumina reads. This can be done through [Spades](http://cabhttps://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/.spbu.ru/software/spades/), an assembler that allows for hybrid assemblies and is also able to use previously assembled contigs with either high or low confidentiality to them. We will then use the assembly we created above as guidance and use the supplemented Nanopore and Illumina reads. 

```shell
$ module load bioinfo-tools
$ module load spades/3.9.0
$ spades.py -1 <forwad_reads> -2 <reverse_reads> \
    --nanopore <file_name> \ 
    --untrusted-contigs <canu_contigs> \
    -o <output_dir> 
```

To make some evaluations I decided yo use Quast as we did above, once again by using the assembly from the paper as the reference.

### Evaluation of new assembly
The following data was extracted from the report created by Quast.

![spades assembly alignment to reference](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/spades_assembly_mummerplot.png)

By analysis of the MUMmerplot above we see that we again have some misassemblies occurring in our new assembly. In particular, we can see an inversion occurring in the region of 140k-225k mark. We do see a good overlap so the assembly can still complete the full 2.77 MB chromosome. The reason for this is very unclear, especially since the old assembly was used as a guiding contig and the contig covering the chromosome did not have an inversion in this section.  

![Icarus viewer alignment to reference comparison](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/canu_vs_spades_icarus_alignment.png)

In the figure above we see the two alignments of contigs created in Canu(A) and the combined assembly from Spades(B). In general, the Spades assembly seems to have; more correctly assembled contigs, fewer contigs, fewer gaps in the assembly than the Canu assembly. This indicates that the assembly that we now got is more complete.

![Summary of Quast report, comparison canu and spades](https://github.com/kethuth/Genome_Analysis_Karl_Nyren/blob/master/Genome_Analysis_Project/Figures/canu_vs_spades_report_rummary.png)

Above is a summary of the report that Quast creates. We can see that the spades assembly have fewer contigs than the Canu one, probably due to fewer gaps in the assembly. We can also see that the size of the largest contig is smaller in the spades assembly, however, the difference of 3000 bp does not carry that much of an impact if we look at the gaps in the alignment comparison above. We can also see that in our new assembly we have a closer estimation of the genome length since we were, in fact, missing parts in the previous assembly. When comparing GC content the new assembly is even closer than the old one, this in combination with a larger genome fraction (alignment of assembly contigs to reference contigs) indicates on a good comparison between the new assembly and the reference. Our largest alignment decreased in the new assembly, due to the inversion mentioned above, but in total, we gained alignment to the reference.
 
After completing a new alignment of the spades assembly, this time using bowtie2 instead of BWA for alignment (They used bowtie2 in the paper), and once again doing a genome annotation with prokka. From reading the annotation output we did, in this case, find all of the 3095 genes that they found in the paper, but we are still missing one of the carbohydrate uptake related genes called manY_2. We do find some of its related genes, such as manX, manZ, and manY, etc. but not the very gene that the group did further in vitro studies in on zebrafish strains. The reason for this is quite unclear since the localization of manY_2 is believed to be located in the region of the chromosome in between 1.760mbp and 1.1761 Mbps [Qin et al. 2012](https://www.ncbi.nlm.nih.gov/pubmed/22769602). This gene is located on the transversion we got on the Canu assembly, but we still find its relatives so this is probably not the cause. If one looks into the annotation created from this paper, we do see that the location of this gene is thought to be located at 700 kbp on the chromosome. We did align this perfectly to the reference genome assembly, and it is also this data we have used, not the strain used above in Qin et al., but we still do not find the manY_2 gene.

# Project conclusion
Throughout this project, I have been learning how to properly process and handle prokaryotic genome data. I have had to use second party software and taking care of error handling by myself. Enquiring further work experience and being even more comfortable with the genetic data could ease up both the workflow as well as gaining a better result in the end. For instance, when using FastQC, knowing how to properly correct the reads, or when evaluating your assembly knowing if you have to go back and create a new assembly, or if you are able to go further with your biological questions anyways. 

The final assembly ended up being longer than the reference assembly with a minor gap in plasmid one and four. By once again annotating the genome we got closer to papers number of CDS', now standing at 3095 whilst the paper had 3217. Understandably so, we do not have a perfect assembly, but there are still some genes such as the manY gene that should be present in my assembly but is not annotated through prokka. 

The synteny performed is not yielding a lot in terms of biological value. If I had managed to gather some fitness data, the vancomycin resistance genes could have been deduced further with the help of my comparison to _E. hirae_. The differential expression analysis above is not telling us a lot about the actual pathogenic genes involved in the survival for _E. faecium_, we did observe gene activation occurring in the Serum, which is indicating that the environment is activating the bacterium. However, the genes that are highly expressed and high in differential expression may just be coexpressed with the fitness gene. If I would have managed to study the Tn-seq data I would have been able to draw some further conclusions about the fitness. This would be because that a missing gene, in this case, would mean that the strains with the transposon inserted were negatively selected, thus leading to lower expression of the read count and thus showing the importance of the gene for _E. faecium_ survival in serum. 

#### Acknowledgments
I would really like to take the opportunity to thank the TA's for the course in Genome Analysis for helping us out with understanding the methodology and the thought process. I would also like to thank my classmates, for being helpful and delivering a lot of smart ideas.