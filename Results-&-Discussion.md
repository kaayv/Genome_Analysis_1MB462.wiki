The aim of the project was to first follow a pipeline of tools to assemble, classify & annotate the metagenomic data. All of the basic steps were completed with one extra analysis. We were given with DNA trimmed & RNA untrimmed data of samples from D1(DNA - SRR4342129, RNA - SRR4342137) & D3(DNA - SRR4342133, RNA - SRR4342139) to start with.

The first step performed was the trimming of RNA reads. 
## Trimming reads using TRIMMOMATIC 
Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. There are two major modes of the program: Paired end mode and Single end mode. The paired end mode will maintain correspondence of read pairs and also use the additional information contained in paired reads to better find adapter or PCR primer fragments introduced by the library preparation process.Trimmomatic works with FASTQ files (using phred + 33 or phred + 64 quality scores, depending on the Illumina pipeline used). Files compressed using either "gzip" or "bzip2" are supported, and are identified by use of ".gz" or ".bz2" file extensions. 
The parameters are:
- threads: Number of threads.
- phred33: Base quality encoding.
- LEADING: Remove low quality from the beginning of the sequence by specifying the minimum quality required to keep a base. If the quality is below the base will be skipped.
- TRAILING: Remove low quality from the end of the sequence by specifying the minimum quality required to keep a base.
- SLIDINGWINDOW: Sliding window trimming approach, based on window size and average quality required.
- MINLEN: Removes reads that falls below the specified minimum length.

The DNA data provided was already trimmed. The task in hand is to trim the RNA sequence data. The quality of the reads before trimming would not be preferable for analysis, so [trimming ](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/1_trimRNA)was performed. 


## Quality Analysis with FASTQC & MultiQC
FastQC aims to provide a simple way to check the quality of short reads coming from high throughput sequencing pipelines. It performs a modular set of analyses to generate a report that you can use to have a quick impression of whether your data have any problems of which you should be aware before doing any further analysis.

The qualities of the trimmed and untrimmed sequences were analysed using this [FASTQC script](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/2_quality_check_DNA_RNA)

For cumulative visualization & easy interpretation, [MultiQC](https://github.com/ewels/MultiQC) was performed on the reads.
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



## Metagenome Assembly with MEGAHIT

After assessing the quality of the reads, it is then proceeded to the assembly part! [MEGAHIT](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/3_megahit) is an ultra-fast and memory-efficient NGS assembler. It is optimized for metagenomes, but also works well on generic single genome assembly (small or mammalian size) and single-cell assembly. [source](https://github.com/voutcn/megahit)
The k mer settings are followed according to the recommendations of the paper. The assembly is also run without references(relying on the reference set that the tool has). 
The kmers were set to these values
- --k-min 65
- --k-max 105
- --k-step 10
 

## Metagenome Assembly evaluation with METAQUAST

[MetaQUAST](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/4_metaquast4megahit) evaluates and compares metagenome assemblies based on alignments to close references. It is based on [QUAST](http://quast.sourceforge.net/quast.html) genome quality assessment tool, but addresses features specific for metagenome datasets:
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

I was trying to do depth normalization of the assembly by aligning the assembly with the given DNA sequences. I was not successful in that stream of analysis so I stuck on to the basic analysis. I believed that the addition of that step would have given me better results in regards to bins & further processes. 

## Binning of the assembled reads with METABAT
MetaBAT is an automated metagenome binning software which integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency. MetaBAT, An Efficient Tool for Accurately Reconstructing Single Genomes from Complex Microbial Communities. Grouping large genomic fragments assembled from shotgun metagenomic sequences to deconvolute complex microbial communities, or metagenome binning, enables the study of individual organisms and their interactions. [source](https://bitbucket.org/berkeleylab/metabat/src)
The script used to run the tool is [here](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/Codes/5_metabat)

The parameters used in the analysis are as follows -- this does not have any specific parameter constraints during the process.
- -i: input
- -o: output
- -t: number of threads
- -v: verbose

Just like assembly, the evaluation & visualization of the binning process is done with another tool!

## Binning evaluation with CheckM!
[CheckM](https://kbase.us/applist/apps/kb_Msuite/run_checkM_lineage_wf/release#:~:text=CheckM%20provides%20a%20set%20of,copy%20within%20a%20phylogenetic%20lineage.) provides a set of tools for assessing the quality of genomes recovered from isolates, single cells, or metagenomes. It provides robust estimates of genome completeness and contamination by using collocated sets of genes that are ubiquitous and single-copy within a phylogenetic lineage. This tools also has options to produce a lot of plots & summaries(which I tried but couldn't get it done in time). Here are the results obtained! It is a table that says what kind of organism be potentially present(from metabat) and how reliable is the prediction(with scores of completeness, contamination & heterogeneity)

[Here](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/qa_D1.out) is the table for D1(oxic sample)!

![d1](https://user-images.githubusercontent.com/98012800/169379587-5ffba3f7-ab66-45eb-8963-6a26489f0785.jpg)

[Here](https://github.com/kaayv/Genome_Analysis_1MB462/blob/main/images%26files/qa_D3.out) is the table for D3(anoxic sample)! 

![2022-05-19 20_54_31-qa_D3 - Notepad](https://user-images.githubusercontent.com/98012800/169379619-bc626bc7-6f24-4aae-a5a6-89cfe58ef149.jpg)

The important factors to consider while choosing the bins are completeness, contamination & heterogeneity. The completeness has to be at least above 50%, contamination less than 10.
Strain heterogeneity is an important factor to consider here. It indicates how many unique organisms(contigs) are present in a bin. Hence, the bins with more than 0 heterogeneity can be preferably used for the downstream analysis(but I chose to keep all of them to see what happens :))


## BWA - Mapping reads

BWA is a software package for mapping low-divergent sequences against a large reference genome, such as the human genome. It consists of three algorithms: BWA-backtrack, BWA-SW and BWA-MEM. 
BWA & sam tools were used to map the transcripts against the bins for differential expression analysis. I tried to replicate the method that the authors used by combining all the bins into one but it did not quite work out for me so I proceeded with running BWA mapping for each of the bins.  
After mapping and sorting, the percent of mapped genes was elucidated.
Here are the mapped % of genes

![bwa](https://user-images.githubusercontent.com/98012800/169384273-5c10af14-cf50-4cce-ad3d-6a633124fd2a.jpg)

The number of mapped genes against the transcriptome is very less, which can be due to RNA contamination(?)

## Expression studies with HTSEQ
HTseq is a powerful tool to process High Throughput sequencing data. Here it was used to find out the counts of genes expressed by using the bwa alignment & the gff annotation file from Eggnog mapper.

![Picture1](https://user-images.githubusercontent.com/98012800/169798227-d4e3de72-26f4-4924-ac0c-5a610bff6ea7.png)
![Picture2](https://user-images.githubusercontent.com/98012800/169798877-aa53584b-33b6-4f0e-b9ce-1e1f5c392217.png)





From the image above, we can see that the genes expressed & the counts are very low, for the most part.

#Phylogenetic placement with PHYLOPHLAN
PhyloPhlAn is an integrated pipeline for large-scale phylogenetic profiling of genomes and metagenomes. PhyloPhlAn is an accurate, rapid, and easy-to-use method for large-scale microbial genome characterization and phylogenetic analysis at multiple levels of resolution. PhyloPhlAn can assign both genomes and metagenome-assembled genomes (MAGs) to species-level genome bins (SGBs). PhyloPhlAn can reconstruct strain-level phylogenies using clade-specific maximally informative phylogenetic markers.[source](https://github.com/biobakery/phylophlan)
In addition to phylogenetic identification by CheckM, this helps in refining the taxonomy of the organisms present.

The tree for D1

![D1 tree int nwk](https://user-images.githubusercontent.com/98012800/169387530-309e0ade-d75a-47bf-8f80-fe2a00aa7c1a.jpeg)

The refined classification for D1 is as follows. 

![phyloD1](https://user-images.githubusercontent.com/98012800/169387377-d5c5017e-af04-4814-bc7f-7243ce36c086.jpg)

The tree for D3

![D3 tree int nwk](https://user-images.githubusercontent.com/98012800/169388079-e9214ea1-55b3-416d-96f3-78e0926f4eaa.jpeg)

The refined classification for D3

![d3333333](https://user-images.githubusercontent.com/98012800/169388573-3501d70b-64f2-458b-ac92-5605ed6d3530.jpg)

It can be observed that the classification goes no further than family. This shows weak taxonomic assignment for the bins. This can be due to the absence of normalization of the contigs since it gives more clarity to the population. 


## Structural & Functional Annotation using PROKKA & EGGNOG MAPPER
 
The structural and functional annotation is important for prokaryotic metagenome to identify the differentially expressed genes especially in this study while comparing organisms from regions of low oxygen levels & the mechanisms they follow to thrive in the environment. The structural annotation tells us what are the coding regions, miscellaneous RNA coding regions in the genome. The functional annotation is essential to indicate what the genes are doing - hence predicting their characteristics!

Here is the structural annotation of the bins separately

![prokkafull](https://user-images.githubusercontent.com/98012800/169395626-982a5009-d490-41e6-808b-60a041c4932d.jpg)

The weird thing I observed is that the tool either did not predict the hypothetical proteins or there was a problem with the file(anywhere along the pipeline - which I desperately hope isn't the case) when theoretically there should be a lot of hypothetical proteins that were predicted. 
The functional annotations file was pretty tough to visualize so I will try & find a way to do it.

## Extra Analysis - Profiling using MetaPhlAn!
MetaPhlAn (Metagenomic Phylogenetic Analysis) is a computational tool for profiling the composition of microbial communities from metagenomic shotgun sequencing data.source)[https://huttenhower.sph.harvard.edu/metaphlan/] The tool was run for the shotgun DNA reads directly. The reference genomes were set to default for the analysis(however I wanted to try and have a choice of reference genomes)
The results are as follows!

![meta](https://user-images.githubusercontent.com/98012800/169397484-44f7fcc7-08e0-4223-9528-93caa05201f0.jpg)

It can be observed that the classification is tuned only to the clade & phylum levels with the proportion of the D1 & D3 metagenomes entails

