The aim of the project was to first follow a pipeline of tools to assemble, classify & annotate the metagenomic data. All of the basic steps were completed with one extra analysis. We were given with DNA trimmed & RNA untrimmed data of samples from D1(DNA - SRR4342129, RNA - SRR4342137) & D3(DNA - SRR4342133, RNA - SRR4342139) to start with.

The first step performed was the trimming of RNA reads. 
## TRIMMOMATIC 
Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. There are two major modes of the program: Paired end mode and Single end mode. The paired end mode will maintain correspondence of read pairs and also use the additional information contained in paired reads to better find adapter or PCR primer fragments introduced by the library preparation process.Trimmomatic works with FASTQ files (using phred + 33 or phred + 64 quality scores, depending on the Illumina pipeline used). Files compressed using either "gzip" or "bzip2" are supported, and are identified by use of ".gz" or ".bz2" file extensions. 
Code used:
`java -jar /sw/apps/bioinfo/trimmomatic/0.36/milou/trimmomatic-0.36.jar PE -threads 5 -phred33 $SEQDIR/SRR4342137.1.fastq.gz $SEQDIR/SRR4342137.2.fastq.gz $OUTDIR/RNA_trim_37.left_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.left_unpaired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_unpaired.trimmed.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/milou/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`

- threads: Number of threads.
- phred33: Base quality encoding.
- LEADING: Remove low quality from the beginning of the sequence by specifying the minimum quality required to keep a base. If the quality is below the base will be skipped.
- TRAILING: Remove low quality from the end of the sequence by specifying the minimum quality required to keep a base.
- SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required.
- MINLEN: Removes reads that falls below the specified minimum length.

The DNA data provided was already trimmed. The task in hand is to trim the RNA sequence data. The quality of the reads before trimming would not be preferable for analysis, so [trimming ](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/1_trimRNA)was performed. 


## FASTQC
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.

The qualities of the trimmed and untrimmed sequences were analysed using this [FASTQC script](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/2_quality_check_DNA_RNA)

For cumulative visualization & easy interpretation, MultiQC was performed on the reads.
This tool gives a one stop, view all for read quality analyses.
There are few major parameters that has to be considered in assessing the quality of the reads.

Listed below are the base statistics for the analysis. The notable parameters of duplications, GC content are included
![image](https://user-images.githubusercontent.com/98012800/169370065-d2f29d0d-d335-4231-878a-066107176632.png)

The first parameter is the mean quality score, which is a function of phred scoring.
![fastqc_per_base_sequence_quality_plot](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/fastqc_per_base_sequence_quality_plot.png)

This image shows that the trimmed files in green has quality scores in the allowed(green) regions in the graph. The difference in the mean quality scores between the trimmed(green) and the untrimmed(red) reads can be clearly seen! (the per sequence quality scores also tell the same!)

![fastqc_per_sequence_quality_scores_plot](https://user-images.githubusercontent.com/98012800/169371710-fe9bf9e0-920c-47e9-8e5f-4edf28e06863.png)


Per sequence GC content is crucial for the assessment of the quality of the reads in usual cases. But for metagenomic dataset, there happens to be a noise because of heterogeneity.

![fastqc_per_sequence_gc_content_plot](https://user-images.githubusercontent.com/98012800/169371639-10d0cdf8-0515-43a6-9755-2e6df6b3c407.png)

The sequence duplication levels are also important because we are in need of one unique copy of every read so as to represent the organisms in the metagenome. the graph also shows that there are unique copies for most of the reads.

![fastqc_sequence_duplication_levels_plot](https://user-images.githubusercontent.com/98012800/169372043-29263b75-bb67-456c-88d1-b7675124f74e.png)



## MEGAHIT

After assessing the quality of the reads, it is then proceeded to the assembly part! MEGAHIT is an ultra-fast and memory-efficient NGS assembler. It is optimized for metagenomes, but also works well on generic single genome assembly (small or mammalian size) and single-cell assembly. [source](https://github.com/voutcn/megahit)
The k mer settings are followed according to the recommendations of the paper. The assembly is also run without references(relying on the reference set that the tool has). 
The kmers were set to these values
- --k-min 65
- --k-max 105
- --k-step 10

## METAQUAST

MetaQUAST evaluates and compares metagenome assemblies based on alignments to close references. It is based on [QUAST](http://quast.sourceforge.net/quast.html) genome quality assessment tool, but addresses features specific for metagenome datasets:
Huge species diversity – the tool accepts multiple references and makes multi-genome tables and plots, including Krona charts.
Commonly unknown species content – the tool automatically detects and downloads reference sequences from NCBI.
Presence of highly relative genomes – the tool detects chimeric contigs and reports "interspecies misassemblies" in addition to the regular assembly errors types. [source](http://quast.sourceforge.net/metaquast)

The results are as follows:
The base statistics for D1(oxic samples)
![image](https://user-images.githubusercontent.com/98012800/169373231-d693b30b-95c0-4b1f-b91e-e7d6b3510e7d.png)

The analysis shows that the final contigs make up to 55% of the genome fraction with 89 614 contigs when compared to 1 reference(I understand that it was the only reference that was aligning well.)

The contig plot for D1(oxic)
![image](https://user-images.githubusercontent.com/98012800/169373327-05a3899f-797b-4c30-859b-0fdf692ff4e6.png)
![image](https://user-images.githubusercontent.com/98012800/169373362-18af313a-fd29-4237-8fad-5e6dc5857118.png)

Here we follow with the results for D3 samples
The base statistics:

![image](https://user-images.githubusercontent.com/98012800/169373949-7d005f8d-0977-4e71-b985-eb4248da54db.png)

The analysis shows that the final contigs make up to 1%, which is very low, of the genome fraction with 88 130 contigs when compared to 41 references(the difference in genome fraction & having several references ae correlated I guess?)

![image](https://user-images.githubusercontent.com/98012800/169374299-9ac9ffb5-5cf2-44cf-8300-48bdee61abc3.png)

![image](https://user-images.githubusercontent.com/98012800/169374326-8a2e9833-9705-4115-88da-679a8b6bb32a.png)

The listed species are the references that are mapped against the contigs in the assembly!












## BWA - Mapping reads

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


