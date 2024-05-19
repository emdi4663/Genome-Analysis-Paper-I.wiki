## 3.1 Preprocessing

### FastQC and Trimming
Considering that the reads had already been preprocessed, the FastQC results before and after the trimming were similar. The reads were of high quality over all the quality metrics, including the average phred quality score of ~38 out of 40. Scores as high as 40 indicate a very low probability of incorrect base calling, as low as 1 in 10000. The forward reads had slightly better quality than the reverse, with all the reads being within the green area in the Per base sequence quality graph (Figure 2) already before trimming. 

![image](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/659a7a72-86ad-44c6-951d-1a4286b91833) 
**Figure 2.** FastQC Per base sequence quality graph of the **forward** Illumina paired-end reads. 


![image](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/fa544e4c-3755-4357-beda-8608d93f844c)
**Figure 3.** FastQC Per base sequence quality graph of the **reverse** Illumina paired-end reads. 

The results post trimming are found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/tree/874c068d5a6559de173b4f94a935654141e704c9/results/01_preprocessing_results/fastqc_trimmed_data_results). 


## 3.2 Genome assembly evaluation

### QUAST output
Based on the quality metrics in Table 2, SPAdes genome was interpreted as the higher-quality genome and it was the one used in all further analyses. Specifically, the scaffolds.fasta output of SPAdes was chosen for the downstream analyses, instead of contigs.fasta. Despite them being very similar, scaffolds.fasta was chosen considering that the contigs are linked together with gaps and therefore represents a more complete genome. Further motivation of the choice is that scaffolds.fasta is generally being a more preferred output format. 

The choice of SPAdes over Flye is based on the higher N50 values compared to the Flye genome, especially in relation to the total genome length. SPAdes had higher N50 value, meaning that the length of the shortest contig when 50 % of the genome assembly is finished is longer than the shortest contig in the Flye genome. This in turn alludes to better contiguity of the SPAdes assembly. This is further supported by the L50 having a value of 1 in SPAdes, meaning that only 1 contig covers 50 % of the genome. In the Flye assembly, on the other hand, 2 contigs are needed to cover 50 % of the assembly. The total number of contigs is much higher in SPAdes which is usually undesirable. However, in this case, it is acceptable since the first few contigs have high contiguity and cover most of the genomic DNA (as seen in the continuation). The largest contig of SPAdes constituted approximately 65% of the total assembly length, a percentage that would have increased had the plasmid DNA been excluded. The GC content was similar in both genomes and is within an optimal range. Overall, these results are similar to the findings in the article where one contig covered the whole 2.77 Mbp genome assembly.  

**Table 2.** QUAST output summary for Flye and SPAdes genome assemblies
| **Quality metric** | **Flye genome** | **SPAdes genome** | 
|--------------------|-----------------|-------------------|
|**Number of  contigs**  |12|34|
|**Total length**        |3192025|3143672|
|**Length largest contig**  |1414516|2057303|
|**N50**                 |1362697|2057303|
|**L50**                 |2|1|
|**GC %**               |37.71|37.69|

### Synteny comparison 

The SPAdes-assembled genome aligned to the reference using BLASTN tool is shown below, featuring only the first 3 contigs of the assembly that seem to cover the whole genome. Overall the genomes align well. One large inversion in the de novo assembly can be observed in the middle (blue). It is probably a result of a random inversion event in the bacterial culture used in this project. This can occur naturally due to recombination errors or random genomic rearrangements. 

The diagonal red matching sequence part is actually located in the same place, however, due to the circularity of the bacterial chromosome the matching regions wrongfully seem to be in different places in the genomes when flattened out.   

![ACT_contig1-2](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/20f5f5f0-a182-4447-891b-b6d3895f9a42)

**Figure 4.** Illustration of the synteny comparison of the SPAdes de novo genome assembly with the _E.faecium_ reference genome, visualised in ACT. Filtered by bitscore. 

### BUSCO
The completeness of the genome assembly was further assessed with BUSCO analysis which searches for the universal orthologue gene copies in the assembly which should be present in the lineage. When comparing to the Lactobacillus orthologues set, my de novo assembly had 99.5% identity, while the 98.4% identity was found with more general bacteria-wise orthologues. The high percentages allude to high genome assembly quality and completeness. 


## 3.3 Genome annotation 
The genomic features of the SPAdes-generated assembly revealed by Prokka genome annotation are presented in Table 3. 

**Table 3.** Genomic features annotated by Prokka. 
| **Feature name** | **Feature number** |
|--------------------|-----------------|
| **CDS**| 3068 | 
| **rRNA**| 15 | 
|**tRNA** | 59 |
|**tmRNA** | 1 | 

Of the 3068 coding sequences, **1328 were hypothetical proteins**, meaning that the annotation information was missing in the databases. The article found 3095 coding sequences in total. 


## 3.4 RNA read mapping and read count
RNA reads were mapped to the assembled genome using HTSeq-count software, prior to counting and differential expression analysis. The RNA reads were sequenced by Illumina paired-end sequencing and preprocessed before the project start. The mapping was successful, with **over 99 %** of the reads mapping back to the genome across all replicates of both samples. Such a high percentage of mapped reads is possibly a result of the good quality RNA-sequencing reads, well-prepared library specifically targeting the coding regions, but also the nature of bacterial genome which mostly consists only of coding regions without introns and splice sites. 


## 3.5 Differential expression analysis
Differential gene expression analysis was performed in the DESeq2 R package using the RNA counts per gene. The conditions compared were the cells grown in control, BHI-rich medium, and blood. Following the convention in the article, the parameter for discovering the significant genes were set to p-adjusted value of 0.001, and the log2fold change of larger than absolute 1. This revealed 1080 significant genes, while there were 860 reported by the article. Out of those, I chose to filter the top 10 most up-an downregulated genes, compared to the control sample. Those genes and their function are summarized in Table 4 and visualized in Figure 5. 

**Table 4.** Differentially expressed genes and their functions in _E. faecium_, divided into down- and upregulated categories. 
| **Upregulated genes** | | |  **Downregulated genes** |  ||
|-------|---------|---------|---------|-------|---------|
| **.gff ID** | **Name** | **Function** | **.gff ID** | **Name** | **Function** |
| EPBGNNHA_01464 | **_purS_** | Catalyzes the ATP-dependent conversion of formylglycinamide ribonucleotide (FGAR) and glutamine to yield formylglycinamidine ribonucleotide (FGAM) and glutamate | EPBGNNHA_01077  | **_lacC_1_**| Tagatose-6-phosphate kinase, carbohydrate metabolism |
| EPBGNNHA_01463 |  **_purQ_**| Catalyzes the ATP-dependent conversion of formylglycinamide ribonucleotide (FGAR) and glutamine to yield formylglycinamidine ribonucleotide (FGAM) and glutamate.| EPBGNNHA_01714 | **_acpA_**| Carrier of the growing fatty acid chain in fatty acid biosynthesis| 
| EPBGNNHA_01465 |  **_purC_** | Involved in the purines metabolic pathway|  EPBGNNHA_01713  | **_fabD_** |Malonyl CoA-acyl carrier protein transacylase, lipid metabolism |
| EPBGNNHA_01462 | **_purL_** | Catalyzes the ATP-dependent conversion of formylglycinamide ribonucleotide (FGAR) and glutamine to yield formylglycinamidine ribonucleotide (FGAM) and glutamate | EPBGNNHA_01078 | **_fruA_5_** | Catalyzes the phosphorylation of incoming sugar substrates, fructose transport |
| EPBGNNHA_01461 |  **_purF_**| Catalyzes the formation of phosphoribosylamine from phosphoribosylpyrophosphate (PRPP) and glutamine |EPBGNNHA_01712   | **_fabG_2_**  | Catalyses the first reductive step in the elongation cycle of fatty acid biosynthesis|
| EPBGNNHA_01460 | **_purM_**  | Catalyzes the ATP-dependent conversion of formylglycinamide ribonucleotide (FGAR) and glutamine to yield formylglycinamidine ribonucleotide (FGAM) and glutamate.  |EPBGNNHA_02700    | **_lacS_**| Responsible for transport of lactase into the cell | 
| EPBGNNHA_01458 | **_purH_** | Bifunctional purine biosynthesis protein |   EPBGNNHA_01076 |  **_glcR_**  | Transcriptional repressor of levanase operon | 
| EPBGNNHA_01457 | **_purD_**| phosphoribosylamine-glycine ligase activity |   EPBGNNHA_01709 | **_fabZ_2_** | Involved in unsaturated fatty acids biosynthesis| 
| EPBGNNHA_01459|  **_purN_** | Catalyzes the transfer of a formyl group from 10-formyltetrahydrofolate to 5-phospho-ribosyl-glycinamide (GAR), (FGAR) and tetrahydrofolate |   EPBGNNHA_01711 | **_fabF_** | Involved in the type II fatty acid elongation cycle|
| EPBGNNHA_01404| **hypothetical protein**  | / | EPBGNNHA_01710  | **_accB_**| Biotin carboxyl carrier protein of acetyl-CoA carboxylase, fatty acid biosynthesis |

![Top_20_differentially_expressed_genes](https://github.com/emdi4663/Genome-Analysis-Paper-I/assets/164479386/98140416-f4cf-48f6-936f-ea9769171a52)
**Figure 5.** The 10 top most down- and upregulated genes in _E.facieum_ found through DESeq2 analysis of differentially expressed genes. The conditions were the human blood serum and BHI, nutrient-rich medium (control) 

The majority of the upregulated genes belong to the Pur-gene family, with the main role in purine biosynthesis pathway. This could indicate that the serum condition promotes the expression of genes important for cell survival and proliferation, considering the role of purines as DNA-building blocks. In turn, such genetic composition could be a predisposition for increased bacterial cell survival which indeed was observed in the blood samples. These findings agree with the article where a gene cluster involved in purine biosynthesis was also characterized as the most upregulated in _E.faecium_ upon growth in the blood serum. Due to the time restrictions, I did however not proceed to identify the genes specifically required for bacterial growth in the serum condition (Tn-seq profiling). 

## Extra analyses
Besides the already additional assembly approach (SPAdes) and assembly evaluation step (BUSCO), I also identified the plasmids present in the bacterial genome, as well as the resistance genes carried by the plasmids.  

### 3.6 Plasmid identification
The plasmids identified in all the contigs that did not map to the reference genome are shown in Table 5. 

**Table 5.** The plasmids identified in the part of the genome that did not map to the reference genome. 
| **Plasmid name** | **Accession number** |
|--------------------|-----------------|
|**pMG1** | [AB206333](https://www.ncbi.nlm.nih.gov/nuccore/AB206333)
|**pRE25**  |[X92945](https://www.ncbi.nlm.nih.gov/nuccore/X92945)|
|**pAMbeta**        |[AF007787.1](https://www.ncbi.nlm.nih.gov/nuccore/AF007787)|
|**Aus0085p4**  |[CP006624.1](https://www.ncbi.nlm.nih.gov/nuccore/CP006624.1)|
|**pRUM**                 |[AF507977.1](https://www.ncbi.nlm.nih.gov/nuccore/AF507977)|
|**pNB2354p1**                 |[CP004064.1](https://www.ncbi.nlm.nih.gov/nuccore/CP004064)|

The first three plasmids, pMG1, pRE25 and pAMbeta, belong to the lnc18 plasmid family which are commonly found in the enterococci and streptococci gram positive bacteria. They carry various antibiotic resistance genes, including the vancomycin antibiotic. [Source].(https://www.sciencedirect.com/science/article/pii/S0147619X1830026X). pMG1 plasmid was even identified in the article. 

For a more in-depth analysis of the plasmids, I would consider aligning the plasmid sequences from the article to mine to look for similarities and differences in, for example, gene composition. 

### 3.7 Antibiotic resistance genes identification 
As expected, since the strain was vancomycin-resistant, the _E.faecium_ carried the vancomycin resistance gene. However, resistance to Teicoplanin was not addressed by the researchers. 
 
**Table 6.** The antibiotic resistance genes identified in the plasmid DNA of _E.faecium_
| **Antibiotic resistance** | **Resistance gene** |
|--------------------|-----------------|
|Vancomycin | _VanHAX_ |
|Teicoplanin | _VanHAX_ |