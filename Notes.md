## TRIMMOMATIC (Linn) 
Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. There are two major modes of the program: Paired end mode and Single end mode. The paired end mode will maintain correspondence of read pairs and also use the additional
information contained in paired reads to better find adapter or PCR primer fragments introduced by the library preparation process.Trimmomatic works with FASTQ files (using phred + 33 or phred + 64 quality scores, depending on the Illumina pipeline used). Files compressed using either "gzip" or "bzip2" are
supported, and are identified by use of ".gz" or ".bz2" file extensions. 
### Code used:
`java -jar /sw/apps/bioinfo/trimmomatic/0.36/milou/trimmomatic-0.36.jar PE -threads 5 -phred33 $SEQDIR/SRR4342137.1.fastq.gz $SEQDIR/SRR4342137.2.fastq.gz $OUTDIR/RNA_trim_37.left_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.left_unpaired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_unpaired.trimmed.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/milou/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

-phred33: the base quality encoding.

-ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/milou/adapters/TruSeq3-PE.fa:2:30:10: Indicating Illumina adapters

-LEADING: Remove low quality from the beginning, specify minimum quality required to keep a base.

-TRAILING: Remove low quality from the end, specify minimum quality required to keep a base.

-SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required.

-MINLEN: Removes reads that falls below the specified minimum length.

To solve:
- How many reads have been discarded after trimming?

- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

## FastQC (Linn)
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.

To solve:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

## MEGAHIT (see Lina's)
MEGAHIT is an ultra-fast and memory-efficient NGS assembler. It is optimized for metagenomes, but also works well on generic single genome assembly (small or mammalian size) and single-cell assembly. Running the analysis is pretty straightforward.

To solve:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly. What is this step doing? we dont use this here
- How different do different assemblers perform for the same data?

## METAQUAST
- ###  What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)



## METABAT

To solve:
To think about:
- ### Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?
The main way that the tool works with is calculating the inter-species distance which can be performed in the following ways. Tetranucleotide frequency is used as sequence composition signatures as different microbial genomes have distinct TNF biases & it is an effective way to distinguish the organisms (calculated using likelihood of inter- and intra-species Euclidean distance). 
[Reference](https://peerj.com/articles/1165/#p-6)
![Metabat workflow](https://dfzljdn9uc3pi.cloudfront.net/2015/1165/1/fig-1-2x.jpg)
- ### Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up? Is this expected? What does it mean?
The number of contigs in the bins is lesser than that of the number of contigs in the assembly output. The number of contigs and bins are different because Short contigs will be ignored in bins &/ can’t fit the other contigs. (include the numbers)

## CheckM
- ### How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?
CheckM uses prodigal to identify the genes in the sequences. This creates a phylogenetic tree. Then the tool runs an hmmer to find out genes. The results from both of the above steps are compared to measure the completeness. The completeness is an estimate of the fraction of genes that are expected to be there which were actually found. The contamination is based on identifying the number of single copy genes, that should only be there once. Given the sample being  metagenomes, the chances of identifying “contaminations” is high because, the different organisms can be mistaken for contamination. The completeness can be wither overrepresented or underrepresented in case of metagenomes.
- ### What is the difference between the estimates of “contamination” and “heterogeneity”?
CheckM can distinguish between contamination resulting from the presence of genomic fragments from multiple strains and contamination resulting from the inclusion of genomic fragments from more divergent taxa hence detecting strain heterogeneity. The contamination estimate is the prime driving force for determining the heterogeneity & it can be defined as the number of erogenous/single copy genes. 
- ### How precise are the taxonomic ID’s you initially got?
The marker lineages show that the metagenome consists of bacteria, archaea & eukaryoarchaea with very limited specifications (for very few organisms (class)) & hence it is not very precise.
- ### Is it useful to have a rough ID of your assembled genome? Why?
It is useful to have a rough ID for the assembly in order to have an idea of what kind of organisms would be present & the data can be further processed with further attention to detail.  It also helps in curation of the dataset which can be further segregated/ processed for better quality of results.
![D1 Checkm Results](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images/D1_checkm.png)
![D3 Checkm](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images/D3_checkm.png)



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
- What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
- What do you interpret from your read coverage differences across the genome?
- Do you see big differences between replicates?

## SAMTOOLS
- What is the structure of a SAM file, and how does it relate to a BAM file?
- What is the structure of vcf and bcf files?
- How many SNPs and INDELs do you get?
- How is the quality of those variants?
- What is the difference between the variant quality, the mapping quality and the fastq quality?
- How are these variantes distributed along the genome?


## Add rest of the sections