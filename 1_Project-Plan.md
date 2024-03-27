## 1.1 Introduction

### 1.1.1 The aim
The overall aim of the project is to reproduce parts of the bioinformatics analysis from the research paper _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_, with the end goal of discovering the genes responsible for successful bacterial growth in blood. _E.faecium_ is usually a commensal bacterium of the gastrointestinal tract that is able to enter the bloodstream of immunocompromised patients causing severe infections, hence the interest in the research question. 

The bioinformatics analysis in this project starts with the genome assembly using DNA seq reads generated through Illumina, Nanopore and PacBio sequencing techniques. Firstly, the quality control of the reads is performed (FASTQ software), followed by preprocessing (only short, and using Trimmomatic software) and finally the assembly. Two types of assembly approaches will be performed, one using Flye for only long reads (PacBio) and one using short reads in combination with scaffolding using long reads (Spades). 
The genome assembly is followed by synteny comparison to the consensus _E. faecium_ genome and the evaluation of the assembly (software). Finally, genome functional and structural annotation will be performed using Prokka. 

Parallely, RNA seq data is to be quality checked (FASTQ) and following the annotation of the previously assembled genome, mapped to the genome. To investigate differential expression between BHI (rich medium) and the heat-inactivated human serum (blood), RNA seq data sets of both conditions are to be compared to the reference genome.   

The overview of the workflow is found under 1.2 Software and workflow.  

### 1.1.2 Samples and Data

|Data type | Data location | Data name
|:---:|:---:| :---: |
DNA seq |xxxx |
RNA seq |xxxx |
DNA Tn-seq |xxx |

## 1.2 Softwares and workflow 
Add the figure from Canva

## 1.3 Timeline



| Week | Start date | Analysis     |Data type| Software | Estimated time (h) | Status |
| ------- |:---------:| :-----:|      :-----:|     :-----:| :-----: | :-----: |
| 13   | **28/3** | Project Plan|      /   | GitHub   | 4                  | In progress |
| 15   | **8/4**| **Reads Quality Control**  | short DNA seq (Ilumina)| **FastQC** | XXXX    |  Not started | 
| 15   | **8/4** | **Short Reads Preprocessing** | DNA seq (short?)|  **Trimmomatic** | XXX |  15 |
| 15 | **9/4** | **Genome Assembly** |Flye | PacBio DNA seq |
| 15 | **9/4** | **Genome Assembly** |Spades| Illumina + Nanopore |
| 15 | **9/4** | **Fixing the assembly** |RepeatMasker + Synetni comparison| Assembled genome |
| 15 | **11/4** | **Assembly Evaluation**    |   Quast, MUMmerplot or BCFtools |
| 16 | **12/4** | **Annotation**    |   **Prokka** |


There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3