The aim of the project was to first follow a pipeline of tools to assemble, classify & annotate the metagenomic data. All of the basic steps were completed with one extra analysis. We were given with DNA trimmed & RNA untrimmed data of samples from D1(DNA - SRR4342129, RNA - SRR4342137) & D3(DNA - SRR4342133, RNA - SRR4342139) to start with. The Methods, Results & Discussion part will entail the steps executed, the outputs, discussion of the outputs & answering questions from the student manual.

The first step performed was the trimming of RNA reads. 
## TRIMMOMATIC 
Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. There are two major modes of the program: Paired end mode and Single end mode. The paired end mode will maintain correspondence of read pairs and also use the additional information contained in paired reads to better find adapter or PCR primer fragments introduced by the library preparation process.Trimmomatic works with FASTQ files (using phred + 33 or phred + 64 quality scores, depending on the Illumina pipeline used). Files compressed using either "gzip" or "bzip2" are supported, and are identified by use of ".gz" or ".bz2" file extensions. 
Code used:
`java -jar /sw/apps/bioinfo/trimmomatic/0.36/milou/trimmomatic-0.36.jar PE -threads 5 -phred33 $SEQDIR/SRR4342137.1.fastq.gz $SEQDIR/SRR4342137.2.fastq.gz $OUTDIR/RNA_trim_37.left_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.left_unpaired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_unpaired.trimmed.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/milou/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`


To solve:
- How many reads have been discarded after trimming?
From MultiQC output, the number of reads of the samples before & after trimming were recorded. For D1, the average number of untrimmed reads for right & left pair is (638804+735623)/2=687213.5 and for D3, the average = (481113+731927)/2=606520.0.
Consecutively after trimming, D1 had (490454+546467)/2=518460.5 and for D3, it was (352238+410939)/2=381588.5. This shows that there were 24.2% reads trimmed out from sample D1 & 37% from the sample D3.
- How can this affect your future analyses and results?
The process of trimming removes sequences with low quality bases, based on the quality score in the fastq files. It also removes adapters from the sequences. From a metagenomic analysis point of view, this step is not very critical but for better clarity of sequences in downstream analysis, it is however essential. Overtrimming of sequences can lead to incomplete transcriptomes. 
- How is the quality of your data after trimming?
The phred score per base has gone from 1-40(untrimmed) to 28-40(trimmed). The higher the phred score, better the quality.
This is represented by the images below. To the left is D1 left paired Untrimmed sequence & the one to the right is D1 left paired trimmed.
![Untrimmed D1 left paired ](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/d1_untrimmed.png)
![Trimmed D1 left paired ](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/d1_trimmed.png)
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
1. > The Leading option removes low quality bases from the beginning of the sequence by specifying the minimum quality required to keep a base. 
1. > Trailing option removes the bases in the end of the sequence based on the minimum quality score required.
1. > The sliding window trimming is done by using the sliding window approach to examine the quality of the bases based on the average quality of the window and window size.

## FastQC 
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.
Code template used:

`for file in $RNA/*
do
fastqc $file -o $OUT/RNA_untrimmed/
done`

To solve:
- What is the structure of a FASTQ file?

The first line of the FASTQ is its sequence header which starts with an ‘@’. Everything from the leading ‘@’ to the first whitespace character is the sequence identifier & everything after is the sequence description. The second line is the sequence.
The third line starts with ‘+’ and can have the same sequence identifier appended. The fourth line are the quality scores. [source](https://learn.gencore.bio.nyu.edu/ngs-file-formats/fastq-format/)

- How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The quality of data stored in the fastq files are on line 4. They are represented in ASCII characters. Paired reads are identified as R1 & R2.

- How is the quality of your data?

Based on the mean quality score from MultiQC output, the quality of the reads after trimming seems to be better & acceptable. The green lines indicate the trimmed files, the red lines are for untrimmed files.

![base quality](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/fastqc_per_base_sequence_quality_plot.png) 

The other important quality of the data is the sequence duplication levels. Given this is a metagenome sequence, we appreciate the presence of one unique read per organism is appreciated,=. The reads also tend to prove that the dataset has a one read per sequence and the duplication levels are indeed low.

![dul levels](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/fastqc_sequence_duplication_levels_plot.png)

- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

The major issues would be adapter sequences since we are handling Illumina reads and maybe a bit of PCR primer sequences. They might form false overlaps and might result in false positives.
  
## MEGAHIT 

MEGAHIT is an ultra-fast and memory-efficient NGS assembler. It is optimized for metagenomes, but also works well on generic single genome assembly (small or mammalian size) and single-cell assembly. Running the analysis is pretty straightforward.
Code used:

`megahit --k-min 65 --k-max 105 --k-step 10 --kmin-1pass -1 $DNA/SRR4342129_1.paired.trimmed.fastq.gz -2 $DNA/SRR4342129_2.paired.trimmed.fastq.gz -o $OUTDIR/D1_megahit_output 2>$OUTDIR/D1_assembly_output`

k-min, k-max, k-step - the different kmer values to be considered. k-min for the lowest, k-max for the highest & k-step for the size of step. The tool also considers the forward and reverse reads for assembly.

To solve:
- What information can you get from the plots and reports given by the assembler (if you get any)?

The assembler we used did not result in a plot/reports. The results that we obtained were the final contigs.

- What intermediate steps generate informative output about the assembly?

The intermediate steps are producing contigs with different k-mer limits.

- How many contigs do you expect? How many do you obtain?

Since we are handling metagenome of not characterized ecosystem, we cannot expect the number of contigs that the assembler would result in. Also given we are handling several bacterial genomes, we cannot really predict the number of contigs unlike eukaryotes.

- What is the difference between a ‘contig’ and a ‘unitig’?

A contig is an assembled genome fragment, as a result of overlapping reads, provides a contiguous representation of the genomic region. A unitig is a special type of contig that is in other terms, high confidence contig. It is the perfect representation of a contig which has full consistency with reads, overlaps & mate constraints.

- What is the difference between a ‘contig’ and a ‘scaffold’?

As stated above, A contig is an assembled genome fragment, as a result of overlapping reads, provides a contiguous representation of the genomic region. A scaffold is formed by aligning contigs together.

- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

K mers are short segments of the sequence of length k. The kmer usage is purely based on the type of data that's being handled, the purpose of analysis. The kmers used here were chosen as suggested by the paper. The advantages od using lower limit is that they are less likely to overlap & can thus be used for De Bruijn graphs. The higher kmer results in overlaps that has more information, relatively. A disadvantage would be that the large kmers will take up more time and computation space.

- Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 

The read correction is applicable for de Bruijn based assemblers since it is more prone to corrections. But megahit is a Next generation assembler hence it doesn't use the correction.

- How different do different assemblers perform for the same data?

We used only one assembler and hence cannot answer the question. However, the results can differ based on the algorithms used.

- Can you see any other letter apart from AGTC in your assembly? If so, what are those?

I dont see any more characters but there are possibilities of presence of N in some other assemblers I've seen before.

## METAQUAST
MetaQUAST evaluates and compares metagenome assemblies based on alignments to close references. It is based on [QUAST](http://quast.sourceforge.net/quast.html) genome quality assessment tool, but addresses features specific for metagenome datasets:
Huge species diversity – the tool accepts multiple references and makes multi-genome tables and plots, including Krona charts.
Commonly unknown species content – the tool automatically detects and downloads reference sequences from NCBI.
Presence of highly relative genomes – the tool detects chimeric contigs and reports "interspecies misassemblies" in addition to the regular assembly errors types. [source](http://quast.sourceforge.net/metaquast)

-  What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

N50 is the statistical measure that defines the assembly for contiguity. The sequence length of the shortest contig that covers 50% of the whole genome. Same concept goes for N90 measure. These measures assesses how fragmented the assembly is. For metagenomic assembly however the measure of completeness could be considered important over N50.

- How does your assembly compare with the reference assembly? What can have caused the differences?

We don't use a reference to assemble the genomes.

-  Why do you think your assembly is better/worse than the public one?

There is no such public assembly to refer to.

- When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?

Metaquast's assessment of the genomes is by comparing the assembly with its own reference list, which primarily contains bacteria & archaea. This excludes eukaryoarchaea & phytoplanktons which can potentially be a part of the assembly. Hence the difference in the number of contigs present to the number that maps back to the reference. There can also be novel organisms that were not reported before. The quality of the assembly is based on the research question and which organisms are being targeted.  

## METABAT

- Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?

The main way that the tool works with is calculating the inter-species distance which can be performed in the following ways. Tetranucleotide frequency is used as sequence composition signatures as different microbial genomes have distinct TNF biases & it is an effective way to distinguish the organisms (calculated using likelihood of inter- and intra-species Euclidean distance). 
[Reference](https://peerj.com/articles/1165/#p-6)

![metabat](https://user-images.githubusercontent.com/98012800/169284387-3b965c0f-c77a-4a12-a44f-704f381a55fb.jpg)


- Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up? Is this expected? 
What does it mean?

The number of contigs in the bins(D1=3963 & D3=7214) is way lesser than that of the number of contigs(D1=89614&D3=88130) in the assembly output. The number of contigs and bins are different because Short contigs will be ignored in bins &/ can’t fit the other contigs. 

## CheckM
- How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

CheckM uses prodigal to identify the genes in the sequences. This creates a phylogenetic tree. Then the tool runs an hmmer to find out genes. The results from both of the above steps are compared to measure the completeness. The completeness is an estimate of the fraction of genes that are expected to be there which were actually found. The contamination is based on identifying the number of single copy genes, that should only be there once. Given the sample being  metagenomes, the chances of identifying “contaminations” is high because, the different organisms can be mistaken for contamination. The completeness can be wither overrepresented or underrepresented in case of metagenomes.

- What is the difference between the estimates of “contamination” and “heterogeneity”?

CheckM can distinguish between contamination resulting from the presence of genomic fragments from multiple strains and contamination resulting from the inclusion of genomic fragments from more divergent taxa hence detecting strain heterogeneity. The contamination estimate is the prime driving force for determining the heterogeneity & it can be defined as the number of erogenous/single copy genes. 

- How precise are the taxonomic ID’s you initially got?

The marker lineages show that the metagenome consists of bacteria, archaea & eukaryoarchaea with very limited specifications (for very few organisms (class)) & hence it is not very precise.

- Is it useful to have a rough ID of your assembled genome? Why?

It is useful to have a rough ID for the assembly in order to have an idea of what kind of organisms would be present & the data can be further processed with further attention to detail.  It also helps in curation of the dataset which can be further segregated/ processed for better quality of results.


## bwa - Burrows-Wheeler Alignment Tool
BWA is a software package for mapping low-divergent sequences against a large reference genome, such as the human genome. It consists of three algorithms: BWA-backtrack, BWA-SW and BWA-MEM. The first algorithm is designed for Illumina sequence reads up to 100bp, while the rest two for longer sequences ranged from 70bp to 1Mbp.
index	bwa index [-p prefix] [-a algoType] <in.db.fasta>
Index database sequences in the FASTA format.

* -p STR - Prefix of the output database [same as db filename]
* -a STR - Algorithm for constructing BWT index. Available options are:
* is - IS linear-time algorithm for constructing suffix array. It requires 5.37N memory where N is the size of the database. IS is moderately fast, but does not work with database larger than 2GB. IS is the default algorithm due to its simplicity. 


bwtsw	Algorithm implemented in BWT-SW. This method works with the whole human genome.

mem	bwa mem [-aCHMpP] [-t nThreads] [-k minSeedLen] [-w bandWidth] [-d zDropoff] [-r seedSplitRatio] [-c maxOcc] [-A matchScore] [-B mmPenalty] [-O 
gapOpenPen] [-E gapExtPen] [-L clipPen] [-U unpairPen] [-R RGline] [-v verboseLevel] db.prefix reads.fq [mates.fq]
In the paired-end mode, the mem command will infer the read orientation and the insert size distribution from a batch of reads.

-t INT	Number of threads

To Solve:
- What percentage of your reads map back to your contigs? Why do you think that is?

(Insert table) Because it is a metagenomic assembly, it is expected that the reads mapped back is low.

- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

In case of eukaryotes, the expression system is more complicated with several components such as introns, non coding regions & especially dealing with transcriptomes requires additional parameters or filters for splice variants and so on. But in prokaryotes, it is rather simple since they dont entail these above elements apart from coding region. 

- What percentage of reads map to genes?

(insert table) Refer to the table

- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
The reads that does not map back can be due to the type of data in hand. For this instance, the metagenomic data could contain either different organisms that haven't been reported yet or they might be incomplete.

- What do you interpret from your read coverage differences across the genome?

The read coverage differences observed can be a result of difference in transcription patterns in the organisms or the abundance of organisms
  
- Do you see big differences between replicates?

We are not handling many replicates in this study.

## SAMTOOLS
- What is the structure of a SAM file, and how does it relate to a BAM file?

The SAM format consists of one header section and one alignment section. The lines in the header section start with character ‘@’, and lines in the alignment section do not. All lines are TAB delimited. Each alignment line has 11 mandatory fields and a variable number of optional fields. BAM files are compressed binary  versions of SAM files.[source](https://academic.oup.com/bioinformatics/article/25/16/2078/204688)

- What is the structure of vcf and bcf files?

VCF is a text file format (most likely stored in a compressed manner). It contains meta-information lines, a header line, and then data lines each containing information about a position in the genome. The format also has the ability to contain genotype information on samples for each position. A bcf is a binary vcf file.

- How many SNPs and INDELs do you get?

It is not relevant to metagenomics.

- How is the quality of those variants?

It is not relevant to metagenomics.

- What is the difference between the variant quality, the mapping quality and the fastq quality?

It is not relevant to metagenomics.

- How are these variantes distributed along the genome?

It is not relevant to metagenomics.

## HTSEQ
-  What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

On an attempt to compare the counts of genes expressed, we can observe that not many genes are reported as being expressed and the genes expressed are low in copy number as well. The expression levels of genes also indicate that they might be either housekeeping genes or differentially expressed genes.

-  In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?

The lack of statistical power is due to the lack of sample types(here we have only 2) where it works better for a large set of samples. The levels of gene expression is also a driving factor of the quality of the differential expression analysis.

## PHYLOPHLAN
- How precise are the taxonomic ID’s you got? How could you improve them? What are the implications of erroneous IDs to the analyses?

The best resolution that the tool could go to was Family. This is not as accurate as expected but probably with depth normalization before binning would have resulted in more accurate predictions. Better set of references could also result in better prediction. It is quite a sensitive step if elucidating the varieties of organisms and their relationships is of main focus. Erroneous predictions will result in incorrect downstream analysis. 

## PROKKA & EGGNOG
- What types of features are detected by the software? Which ones are more reliable a priori?

The features predicted by the software are the number of contigs, CDs, rRNA, tRNA, mRNA & hypothetical proteins. The most reliable results are of RNA since the expression can be conserved among organisms.

- How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?

(insert table)

- Why is it more difficult to do the functional annotation in eukaryotic genomes?

It is difficult to predict eukaryotic genomes than prokaryotic genomes because of features such as presence of repeats, several splice variants, different start codons & regions before start codons. Whereas prokaryotes have high gene density and no such structural complications as eukaryotes.

- How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

Refer to the table. The prediction of hypothetical proteins is based on the type of algorithm and database used to predict features. The reasons might be that they're not produced in vivo or have been identified but not entirely characterized. For instance the prokka software predicts so many hypothetical proteins whereas eggnog porduces fewer. A change in algorithm & database that they're annotated based on would help refine annotation.

- How can you evaluate the quality of the obtained functional annotation?

Comparing different annotation methods might help in this case. Additional annotation with the transcriptome is also a good way to validate the annotation.

- How comparable are the results obtained from two different structural annotation softwares?

Only one structural annotation software was used.
