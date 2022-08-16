# Description
> ShortBRED is a system for profiling protein families of interest at very high specificity in shotgun meta’omic sequencing data. ShortBRED-Identify collapses proteins of interest into families, and then screens these families (as represented by consensus sequences) against 1) each other and 2) a comprehensive protein reference. ShortBRED-Identify then identifies short, distinguishing peptide sequences (“markers”) for each protein family. This process is performed once for a given set of proteins of interest to produce a reusable marker set. ShortBRED-Quantify then screens a metagenome or metatranscriptome against a given marker set to profile the presence/absence and relative abundance of the associated proteins.

_Taken from [ShortBRED website](https://huttenhower.sph.harvard.edu/shortbred/)_
---
## Stages

### Identify

~~skipped ~~

### Quantify

Required Files
- Marker file (generated from Identify stage)
- Genome sample


<img width="920" alt="Shortbred sample results" src="https://user-images.githubusercontent.com/85982111/184792163-148699f0-0fc8-4168-b27f-f85c85444a9a.png">




