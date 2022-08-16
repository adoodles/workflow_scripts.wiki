# Description
> ShortBRED is a system for profiling protein families of interest at very high specificity in shotgun meta’omic sequencing data. ShortBRED-Identify collapses proteins of interest into families, and then screens these families (as represented by consensus sequences) against 1) each other and 2) a comprehensive protein reference. ShortBRED-Identify then identifies short, distinguishing peptide sequences (“markers”) for each protein family. This process is performed once for a given set of proteins of interest to produce a reusable marker set. ShortBRED-Quantify then screens a metagenome or metatranscriptome against a given marker set to profile the presence/absence and relative abundance of the associated proteins.

_Taken from [ShortBRED website](https://huttenhower.sph.harvard.edu/shortbred/)_

---
## Stages

### Identify

~~skipped ~~

### Quantify

Required Inputs
- Marker file (generated from Identify stage or precompiled)
- FASTQ/FASTA sequence file
- Quantify input method (`wgs` or `genome`)
- Sequence file compression extension (`.gz` or `.tar.gz` or `none`)
- Sequence input extension (e.g. `.fasta.gz`)

Quantify stage is the main stage of this workflow. As of time of writing, we have only used the precompiled markers from the ShortBRED website instead of running the Identify stage. The command that this stage uses is:

<pre><code>shortbred_quantify.py --markers ~{<br>markerFile</br>} --~{<br>quantifyInputMethod</br>} ${<br>EXTRACTEDFILE</br>} --results quantify/~{<br>resultName</br>}`</code></pre>

We break down each argument provided as follows:

**markerFile**

This is the marker file that is required to run the Quantify command. 

**quantifyInputMethod**

Only 2 possible values for this input: `wgs` or `genome`. `wgs` looks to be more commonly used, and it seems like `genome` is only used with amino acid readings. A detailed explanation is written [here](https://github.com/biobakery/shortbred#method-2-profile-a-set-of-orfs-from-isolate-genome-an-annotated-genome-using-shortbred-quantify-and-a-set-of-markers)

**EXTRACTEDFILE**

`shortbred_quantify.py` only works with FASTA/FASTQ files. Meaning that any compression will cause the command to fail. `.gz`, `.tar.gz` are common compression extensions that are used with these files. This file is obtained using the *file compression extension* user input. If input sequence files are not compressed, then the user input should be `none`.

**resultName**

This argument tells the command what the result file should be named as. This is usually the file name of the input samples so the results are easier to analyze. It is obtained by removing the *input file extension* that the user provides from the actual file name.

### Collect

<img width="920" alt="Shortbred sample results" src="https://user-images.githubusercontent.com/85982111/184792163-148699f0-0fc8-4168-b27f-f85c85444a9a.png">




