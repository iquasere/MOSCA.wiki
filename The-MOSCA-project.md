## 🧹🗑️ Preprocessing

* Initial quality check with FastQC
* Illumina artificial sequences removal with Trimmomatic
* rRNA removal with SortMeRNA
* Quality trimming with Trimmomatic
* Final quality check with FastQC

## 🔗 Assembly

* Assembly with MetaSPAdes and Megahit
* Contig quality control with MetaQUAST

## 🔍 Annotation

* Gene calling with FragGeneScan
* Annotation of identified ORFs with DIAMOND
* Retrieval of diverse biological information with UPIMAPI
* Functional annotation with reCOGnizer
* Multithread annotation with RPSBLAST
* Quantification of protein expression using Bowtie2 and HTSeq-count

## 🗃️ Binning

* MaxBin2 bins the contigs based on tetranucleotide composition, relative abundance, and marker genes analysis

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