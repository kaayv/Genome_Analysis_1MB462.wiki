The aim of the project was to first follow a pipeline of tools to assemble, classify & annotate the metagenomic data. All of the basic steps were completed with one extra analysis. We were given with DNA trimmed & RNA untrimmed data of samples from D1(DNA - SRR4342129, RNA - SRR4342137) & D3(DNA - SRR4342133, RNA - SRR4342139) to start with.

The first step performed was the trimming of RNA reads. 
## TRIMMOMATIC 
Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. There are two major modes of the program: Paired end mode and Single end mode. The paired end mode will maintain correspondence of read pairs and also use the additional information contained in paired reads to better find adapter or PCR primer fragments introduced by the library preparation process.Trimmomatic works with FASTQ files (using phred + 33 or phred + 64 quality scores, depending on the Illumina pipeline used). Files compressed using either "gzip" or "bzip2" are supported, and are identified by use of ".gz" or ".bz2" file extensions. 
Code used:
`java -jar /sw/apps/bioinfo/trimmomatic/0.36/milou/trimmomatic-0.36.jar PE -threads 5 -phred33 $SEQDIR/SRR4342137.1.fastq.gz $SEQDIR/SRR4342137.2.fastq.gz $OUTDIR/RNA_trim_37.left_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.left_unpaired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_paired.trimmed.fastq.gz $OUTDIR/RNA_trim_37.right_unpaired.trimmed.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/milou/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36`


## FASTQC
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.
Code template used:

`for file in $RNA/*
do
fastqc $file -o $OUT/RNA_untrimmed/
done`

## MEGAHIT


## METAQUAST

MetaQUAST evaluates and compares metagenome assemblies based on alignments to close references. It is based on [QUAST](http://quast.sourceforge.net/quast.html) genome quality assessment tool, but addresses features specific for metagenome datasets:
Huge species diversity – the tool accepts multiple references and makes multi-genome tables and plots, including Krona charts.
Commonly unknown species content – the tool automatically detects and downloads reference sequences from NCBI.
Presence of highly relative genomes – the tool detects chimeric contigs and reports "interspecies misassemblies" in addition to the regular assembly errors types. [source](http://quast.sourceforge.net/metaquast)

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


