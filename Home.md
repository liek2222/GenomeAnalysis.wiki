# Project plan
The paper in focus for this project is: The draft genome of the tropical fruit durian (Durio zibethinus), Tean Teh et al. 2017

## Basic analyses:
* Reads preprocessing: trimming + quality check (before and after)
* Genome assembly of PacBio reads
* Correct the assembly with Illumina reads.
* Assembly quality assessment.
* Structural and functional annotation.
* Differential expression analyses.

## What is the aim of your project? What question(s) do you want to answer with your research?

Before this article was published, no complete genome of the durian fruit or any other member of the subfamily Helicteroidae was publicly available. Only the genomes of relatively distantly related plant species were available, for instance cacao, Theobroma cacao and different cotton species, such as Gossypium raimondii and Gossypium arboreum. The aim of the study is to perform a draft genome assembly of Durio zibethinus using PacBio as well as investigate the differences in gene expression (transcriptomics) between tissues isolated from two different cultivars of the durian species. 

## What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

### Reads preprocessing: trimming + quality check
These analyses are performed within the software CANU before assembly. The input PacBio reads are in FASTAq format. CANU reports an output contig file containing quality scores for each contig. The higher the scores, the better quality. It will also output an assembly statistics file containing quality metrics such as N50, accuracy, completeness and redundancy. 

###  Genome assembly of PacBio reads
* Genome assembly on full PacBio long reads. This is done using the software CANU, a whole genome shotgun assembler. CANU is an overlap graph assembler specialized for PacBio-reads. This is a time-consuming step, it is assumed it will take about 17 hours, so it is important to be careful with the input settings of this analyze to avoid errors and a need to redo the analysis. 

* The output of CANU is summarized in a report and contains histogram of read lengths, k-mers histogram for both raw and corrected reads, summary of corrected data as well as summary of contigs length and overlaps. 
* The analysis will be performed in uppmax and submitted as batch job, number of cores = 4. Input data: raw sequences in FASTAq format. Output: assembled genome, fasta format.

### Assembly correction using Illumina reads
* The software used for assembly correction is Pilon. After long read assembly using CANU, the Illumina short reads will be used to polish the assembly. Pilon is the software that will be used to correct the assembly produced by CANU. The aim is that the assembly after Pilon correction will be more continuous, contain fewer gaps and errors and more bases than before the correction. The improvements Pilon can do includes single base differences, small indels, larger indel block substitution events, gap filling and identification of local misassemblies, including optional opening of new gaps.

* Input data: draft assembly of the genome of Durio zibethinus constructed using CANU, fasta format. Output data: improved assembly of the Durio zibethinus genome, fasta format.

### Repeat masking 
* The software RepeatMasker mask repeats, which is needed for accurate gene predictions. Many genomes contain regions of repetitive segments that doesn´t code for any functional protein and will make gene identification and gene annotation hard. To get more accurate gene predictions, such regions should be identified and masked before genome annotation. This is done using the software RepeatMaker after the assembly by CANU and correction using Pilon, but before annotation.
* Input data, the assembled and corrected genome in fasta format. Output: masked genome assembly, fasta format.
* Masking is required for BRAKER to be able to run, the software that will be used for the annotation. BRAKER should only be applied to sequences that have been softmasked for repeats.

### Assembly quality assessment
* The software that will be used for quality evaluation is Quast. Quast is a tool for quality evaluation of genome assemblies that works both with and without a reference genome, which is needed because there is no reference genome present for any Durian species.
* Basic statistics that can be used to evaluate the quality of the assembly without a reference genome include number of contigs, size of the largest contig, N50 and L50 values and GC-content. These results will be compared to the results presented in the article. 


### Structural and functional annotation:
* This step aims at associate information with the genetic elements identified, i.e., the biological function of the elements.
* The software that will be used here is BRAKER, a pipeline that combines GeneMark and AUGUSTUS to produce complete annotation of novel eukaryotic genomes. BRAKER provides both structural and functional annotation of the provided material. First, GeneMark-ETis used to predict locations splice sites based on homology models and statistical models. Then, AUGUSTUS is used to predict intron- and exon structures based on ab- initio prediction and the information provided by RNA-sequences. After the prediction, BRAKER searches for homologous sequences in protein databases and provides functional annotation.
* BRAKER needs several modules to be loaded and flags of the paths to the software used in the pipeline to be able to run. 
* BRAKER should be run on 8 cores.
* Input data for BRAKER is the genome file (fasta) and RNA-sequences in bam format or FASTQ format. Output data of BRAKER is several different files containing information about the predicted genes. Detailed information about each file can be found under the header Output of BRAKER, in the link provided at the annotation page.

