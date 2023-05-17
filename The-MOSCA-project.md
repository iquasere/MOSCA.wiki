MOSCA was developed to perform metagenomics, metatranscriptomics and metaproteomics data analyses. It was built with Snakemake, and aims to perform all the major steps of meta-omics analyses, together with obtaining as much information as possible.

A typical MOSCA workflow includes the following steps:

## 🧹🗑️ Preprocessing removes undesired reads and regions

Preprocessing combines the power of quality reports by FastQC with low quality reads and regions removal with Trimmomatic and rRNA removal with SortMeRNA, which may be critical for metatrascriptomics analysis. Preprocessing includes:
* Initial quality check with FastQC;
* Illumina artificial sequences removal with Trimmomatic, if adapters were detected by FastQC;
* rRNA removal with SortMeRNA, if metatranscriptomics reads were inputted;
* Quality trimming with Trimmomatic, which includes the removal of reads' tails where quality drops below a critical threshold, and removal of sequences with size or average quality below values inputted by the user;
* Final quality check with FastQC.

The final outputs of preprocessing are the preprocessed reads and the initial and final quality reports.

## 🔗 Assembly

Assembly reconstructs the original genomes and transcriptomes from where inputted reads were produced. It includes:
* Assembly with either MetaSPAdes or Megahit - the choice is made by the user;
* Contig quality control with MetaQUAST - for classic metrics such as N50 - and Bowtie2 - for reporting on the percentage of reads used in the assembly

Tipically, a minimum of 50 % of reads should be included in the assembly. Results can vary wildly between MetaSPAdes and Megahit, and so both should potentially be experimented. 

The final outputs of assembly are the contigs and the corresponding quality reports.

## 🗃️ Binning

Binning groups contigs into distinct clusters based on their taxonomic origin. It includes:

* Binning with MaxBin2, based on tetranucleotide composition, relative abundance, and marker genes analysis;
* Bin quality control with CheckM.

The final outputs of binning are the bins and the corresponding quality reports.

## 🔍 Annotation

* Gene calling with FragGeneScan
* Annotation of identified ORFs with DIAMOND
* Retrieval of diverse biological information with UPIMAPI
* Functional annotation with reCOGnizer
* Multithread annotation with RPSBLAST
* Quantification of protein expression using Bowtie2 and HTSeq-count

## 🧬 Metatranscriptomics Analysis

* Alignment of MT reads to MG contigs with Bowtie2
* Quantification of gene expression using HTSeq-count
* Differential gene expression and multisample comparison using DESeq2
* Normalization of protein quantification using edgeR
* Pathway representation with KEGGCharter

## 📊 Metaproteomics Analysis

* Conversion of raw spectra to mzML
* Construction of a reference database
* Peptide-to-spectrum matching
* Normalization, imputation and differential protein expression analysis

## 🗺️ Metabolic Maps Representation

* Genomic potential
* Differential expression