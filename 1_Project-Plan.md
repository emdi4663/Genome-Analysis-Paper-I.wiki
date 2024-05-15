## 1.1 Introduction

### The aim
The overall aim of the project was to reproduce parts of the bioinformatics analyses from the research paper _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_, with the end goal of discovering differentially expressed genes between bacteria grown in human blood serum and BHI, nutrient-rich medium (control). _E.faecium_ is usually a commensal bacterium of the gastrointestinal tract that can enter the bloodstream of immunocompromised patients, causing severe infections, hence the interest in the research question. 

The bioinformatics analyses in this project start with the genome assembly using DNA sequencing reads generated with Illumina and PacBio sequencing techniques. Firstly, the quality control of the reads was performed, before and after the read-preprocessing (trimming), and finally the assembly. Two assembly approaches were taken, one using the Flye assembler for only long reads (PacBio) and another using the SPAdes hybrid assembler of the short reads (Illumina) combined with scaffolding with the long reads. 
The genome assembly was followed by synteny comparison to the consensus _E. faecium_ genome and the evaluation of the assembly using quality assessment tools QUAST and BUSCO. This was followed by functional and structural genome annotation in Prokka. Subsequently, RNA sequencing data was mapped to the assembled genome to generate the read count of each gene in the different samples using Htseq. Differential expression analysis between BHI (rich medium) and the heat-inactivated human serum (blood) was done using the DESeq2 package in R.  

The overview of the workflow is found under 1.2 Software and workflow.  

## 1.2 Softwares and workflow 

![Untitled (3)](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/dcffc48e-66f7-4ac9-bc54-dcfb206bbd43)
**Figure 1.** The project workflow with the process names in bold and the software names in plain text. 

## 1.3 Timeline
**Table 1.** The timeline of the project. 
 Start date | Analysis                                      |Data type                | Software | Estimated time | Status |
:----------:| :--------------------------------------------------:| :----------------------:|:--------:| :------------------: |:------:|
| **28/3**   | **Project Plan**                                   |                /        | **GitHub**    | 4h                 | DONE | 
 | **28/3**   | **Reads Quality Control**                         | Iklumina short DNA reads    | **FastQC**    | 1h   |  DONE | 
  | **8/4**    | **Short Reads Preprocessing**                    | Illumina short DNA reads    |  **Trimmomatic** | 1h |  DONE | 
  | **9/4**    | **Genome Assembly**                              |PacBio long DNA reads        | **Flye**      |  4h | DONE | 
 | **9/4**    | **Genome Assembly**                               | Illumina + PacBio DNA reads | **SPAdes**    | 3h | DONE | 
 | **9/4**    | **Polishing the assembly**                        | Flye-assembled genome       |**BWA, SAMtools, Pilon**| 2h | DONE  | 
  | **11/4**   | **Evaluation of Flye-polished assembly**         | Flye-assembled genome       | **Quast**| 2h | DONE |          
 | **11/4**   | **Evaluation of SPAdes assembly**                 | SPAdes-assembled genome     | **Quast** | 2h | DONE  | 
| **11/4**   | **Synteny**                                        | SPAdes-assembled genome     |    **BLAST+Artemis visualisation tool**  | 2h | DONE |
 | **19/4**   | **Additional evaluation software**                |SPAdes-assembled genome                       | **Busco**      | 30min | DONE | 
 | **12-15/4**| **Annotation**                                    | SPAdes-assembled genome     |  **Prokka**      | 2h | DONE  | 
  | **17-18/4**| **Mapping RNA seq data to the reference genome** | RNA seq paired-end + reference| **BWA + SAMtools** |5h | DONE|
  | **17-18/4**| **RNA seq count**                                | Mapped RNA-seq reads          | **Htseq** |5h | DONE|
  | **25/4**   | **Differential expression analysis**             | RNA read counts per gene      | **DESeq package in R**  | 2 days | DONE|
 |**8/5** | **Plasmid identification and antimicrobial resistance gene search**    | The contings not mapping to the reference genome | **[PlasmidFinder](https://bio.tools/PlasmidFinder)** **[ResFinder](http://genepi.food.dtu.dk/resfinder)** | 30min | DONE |

