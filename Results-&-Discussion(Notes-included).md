## TRIMMOMATIC 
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

## FastQC 
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.

To solve:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

## MEGAHIT
MEGAHIT is an ultra-fast and memory-efficient NGS assembler. It is optimized for metagenomes, but also works well on generic single genome assembly (small or mammalian size) and single-cell assembly. Running the analysis is pretty straightforward.