## 1.1 Introduction

### 1.1.1 The aim
The overall aim of the project is to reproduce parts of the bioinformatics analysis from the research paper _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_, with the end goal of discovering the genes responsible for successful bacterial growth in blood. _E.faecium_ is usually a commensal bacterium of the gastrointestinal tract that can enter the bloodstream of immunocompromised patients, causing severe infections, hence the interest in the research question. 

The bioinformatics analysis in this project starts with the genome assembly using DNA sequencing reads generated with Illumina and PacBio sequencing techniques. Firstly, the quality control of the reads is performed (FASTQ software), followed by preprocessing (only short, and using Trimmomatic software) and finally the assembly. Two types of assembly approaches will be performed, one using the Flye assembler for only long reads (PacBio) and one using the SPAdes assembler of short reads (Illumina) combined with scaffolding with the long reads. 
The genome assembly is followed by synteny comparison to the consensus _E. faecium_ genome and the evaluation of the assembly (software). Finally, genome functional and structural annotation will be performed using Prokka. 

Parallely, RNA seq data is to be quality checked (FASTQ) and following the annotation of the previously assembled genome, mapped to the genome. To investigate differential expression between BHI (rich medium) and the heat-inactivated human serum (blood), RNA seq data sets of both conditions are to be compared to the reference genome.   

The overview of the workflow is found under 1.2 Software and workflow.  

### 1.1.2 Samples and Data
(Any advice on how to structure this part and what do include?)
|Data type | Data location | Data name
|:---:|:---:| :---: |
DNA seq |xxxx |
RNA seq |xxxx |
DNA Tn-seq |xxx |
###Data type


## 1.2 Softwares and workflow 
![Schematic_workflow](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/main/GenAnalysis_project_'smaller.png)

## 1.3 Timeline


| Week | Start date | Analysis                          |Data type                | Software | Estimated time | Status | Software manual |
|----: |:----------:| :----------------------------------------------:| :----------------------:|:--------:| :------------------: |:------:|:--------------:|
| 13   | **28/3**   | **Project Plan**                                |                /        | **GitHub**    | 4h                 | In progress | / |
| 15   | **28/3**   | **Reads Quality Control**                       | short DNA seq (Ilummina)| **FastQC**    | 1h (one sample)  |  Not started | / |
| 15   | **8/4**    | **Short Reads Preprocessing**                   | DNA seq (short?)        |  **Trimmomatic** | 1h |  DONE | / |
| 15   | **9/4**    | **Genome Assembly**                             |PacBio DNA seq           | **Flye**      |  4h | DONE | / |
| 15   | **9/4**    | **Genome Assembly**                             | Illumina + PacBio     | **Spades**    | 3h | DONE | / |
| 15   | **9/4**    | **Polishing the assembly**            | Flye assembled genome        |**BWA + SAMtools + Pilon**| 2h | N  | / |
| 15   | **11/4**   | **Evaluation of polished assembly**               | Flye Assembled genome        | **Quast**| 2h | DONE |/ |
|15    | **11/4**   | **Synteny**                                       |                 |           |  **BLAST+Artemis**|2h | In progress | / |           
| 15   | **11/4**   | **Evaluation of Spades**             | Spades Assembled genome        | **Quast** | 2h | DONE  | / |
| 15   | **11/4**   | **Comparing the two assemblies**                | Spades vs Flye        | **Quast stats** | 2h | DONE | / |
|16    | **19/4**   | **Additional evaluation software**              |Spades                 | **Busco**      | xxx | Not started | xx|
| 16   | **12-15/4**| **Annotation**                                  | The best genome       |  **Prokka**    | 2h | DONE but not evaluated | / |
| 16   | **17-18/4**| **Mapping RNA seq data to the reference genome** | RNA seq (paired), assembled genome    | **BWA + SAMtools**  (BAM file product)      | 4 | Started | / |
| 17   | **25/4**   | **Differential expression analysis**            |                         | **Htseq** (feed BAM file) | 1-10h does this depend on which genome assembly is used or RNA seq data? | /                    |Not started |
| 19   |**8/5** | **Identifying the conditionally essential genes**    |  | **R** | ? | Not started | / |

