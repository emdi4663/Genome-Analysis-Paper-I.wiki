## 3.1 Preprocessing

### FASTQC and Trimming 

## 3.2 Genome Assembly evaluation

### QUAST output

| **Quality metric** | **Flye genome** | **SPAdes genome** | 
|--------------------|-----------------|-------------------|
|N50                 |-----------------|-------------------|
|L50                 |-----------------|-------------------|

### Synteny comparison 


## Differential expression analysis
Differential gene expression analysis was performed in the DESeq2 R package using the RNA counts per gene. The conditions compared were the cells grown in control, BHI-rich medium, and blood 


| **Upregulated genes** | | |  **Downregulated genes** |  ||
|-------|---------|---------|---------|-------|---------|
| **.gff ID** | **Name** | **Function** | **.gff ID** | **Name** | **Function** |
| EPBGNNHA_01464 | _purS_  | Part of the phosphoribosylformylglycinamidine synthase complex involved in the purines biosynthetic pathway | EPBGNNHA_01077  | _lacC_1_| |
| EPBGNNHA_01463 |  _purQ_ | Part of the phosphoribosylformylglycinamidine synthase complex involved in the purines biosynthetic pathway| EPBGNNHA_01714 | _acpA_ |
| EPBGNNHA_01465 |  _purC_ | Phosphoribosylaminoimidazolesuccinocarboxamide synthase, purine metabolism |  EPBGNNHA_01713  | _fabD_ | |
| EPBGNNHA_01462 | _purL_ | 2 | EPBGNNHA_01078 | _fruA_5_ | |
| EPBGNNHA_01461 |  _purF_| 2 |EPBGNNHA_01712   | _fabG_2_  | |
| EPBGNNHA_01460 | _purM_  | 2 |EPBGNNHA_02700    | _lacS_| | 
| EPBGNNHA_01458 | _purH_ | 2 |   EPBGNNHA_01076 |  _glcR_  | | 
| EPBGNNHA_01457 | _purD_  | 2 |   EPBGNNHA_01709 | _fabZ_2_ | | 
| EPBGNNHA_01459|  _purN_ | func |   EPBGNNHA_01711 | _fabF_ | |
| EPBGNNHA_01404| hypothetical protein  | / | EPBGNNHA_01710  | _accB_ | |

![Top_20_differentially_expressed_genes](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/98140416-f4cf-48f6-936f-ea9769171a52)


