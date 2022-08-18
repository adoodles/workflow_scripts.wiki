# Description

A mtx workflow based on the bioBakery ANADAMA2 wmgx workflows

# Stages

## General

Required inputs:
- Input extension (i.e. `fastq.gz`, `.fastq`)

User needs to provide input extension for workflow to correctly name the output files of each stage.

## QualityControl

Required inputs:
- Human database (HG37 Human Contamination Bowtie2 (?))
- RRNA database (SILVA 128 (?))
- Transcript database (HG38 Trasncriptome Bowtie2 (?))

QC stage uses [Kneaddata](https://huttenhower.sph.harvard.edu/kneaddata/) to perform quality checks on input reads. Files required for Kneaddata to run can be mostly found [here](http://huttenhower.sph.harvard.edu/kneadData_databases/).

## TaxonomicProfile

Required inputs:

  none from user side

TaxonomicProfile uses [MetaPhlAn](https://huttenhower.sph.harvard.edu/metaphlan/):

> MetaPhlAn (Metagenomic Phylogenetic Analysis) is a computational tool for profiling the composition of microbial communities from metagenomic shotgun sequencing data. MetaPhlAn relies on unique clade-specific marker genes identified from ~17,000 reference genomes (~13,500 bacterial and archaeal, ~3,500 viral, and ~110 eukaryotic)

_Taken from MetaPhlAn website_

## Strain marker stages

Affected stages:
- StrainMarkers
- StrainList
- PickStrains
- PickReferences
- StrainProfile

These stages are skipped for now.

## FunctionalProfile

Required Inputs:
- Chocophlan database
- UniRef90 database 

This stage uses the [HUMAnN 3.0](https://huttenhower.sph.harvard.edu/humann/) software:
> HUMAnN is a method for efficiently and accurately profiling the abundance of microbial metabolic pathways and other molecular functions from metagenomic or metatranscriptomic sequencing data. 

_Taken from HUMAnN website_

## Regroup stages

Included stages:
- RegroupECs
- RegroupKOs
- RegroupRXNs

Required inputs:
- utility mapping file (unique to each stage)

These stages call the `human_regroup_table` command, the README file from the author explains:
> This script takes as arguments a gene family abundance table and a mapping (groups) file that indicates which gene families belong to which groups.

_More information can be seen [here](https://github.com/biobakery/humann#humann_regroup_table)_

Essentially, each stage will be given its own mapping file (e.g. RegroupECs stage will have a `map_level4ec_uniref90.txt` file) that allows the script to properly produce a mapped table.

## JoinTable stages

Included stages:
- JoinECs
- JoinKOs
- JoinRXNs
- JoinPathways
- JoinGeneFamilies

The mentioned JoinTable stages will run the `human_join_table` command, which merges multiple output files of given samples into a single table. 

## Collect

Collect stage gathers all required outputs and writes them to the data table in Terra.