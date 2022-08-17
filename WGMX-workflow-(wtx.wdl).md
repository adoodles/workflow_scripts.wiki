# Description

A mtx workflow based on the bioBakery ANADAMA2 wmgx workflows

# Stages

## General

Required inputs:
- Input extension (i.e. `fastq.gz`, `.fastq`)

Required for output file naming.

## QualityControl

Required inputs:
- Human database (HG37 Human Contamination Bowtie2 (?))
- RRNA database (SILVA 128 (?))
- Transcript database (HG38 Trasncriptome Bowtie2 (?))

QC stage uses [Kneaddata](https://huttenhower.sph.harvard.edu/kneaddata/) to perform quality checks on input reads.

## TaxonomicProfile

Required inputs:

none from user side

TaxonomicProfile uses [MetaPhlAn] (https://huttenhower.sph.harvard.edu/metaphlan/):

> MetaPhlAn (Metagenomic Phylogenetic Analysis) is a computational tool for profiling the composition of microbial communities from metagenomic shotgun sequencing data. MetaPhlAn relies on unique clade-specific marker genes identified from ~17,000 reference genomes (~13,500 bacterial and archaeal, ~3,500 viral, and ~110 eukaryotic)

_Taken from MetaPhlAn website_



