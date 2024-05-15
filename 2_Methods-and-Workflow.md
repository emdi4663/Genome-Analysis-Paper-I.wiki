## 2.1 Reads Preprocessing

### FastQC
The first step before starting any downstream analyses is the data preprocessing which entails the quality control and trimming of the reads. In this case, the reads had already been preprocessed by the teaching assistants, meaning that all the preprocessing steps are performed for demonstrative purposes. 

Read quality control was performed before and after the trimming, using the **[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)** software.  
It was done directly on the command line for each set of Illumina reads (forward and reverse), following the example of FastQC command bellow. The Illumina reads were generated using paired-end sequencing mode. 

```
module load bioinfo-tools FastQC/0.11.9

fastqc Illumina_read_1.fq.gz Illumina_read_2.fq.gz \
-o output_directory
```
With the parameters:
* forward and reverse read
* -o output path

### Trimmomatic
Trimming, the removal of the adapters and bad-quality Illumina reads, was performed with the **[Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)** command line tool (paired-end mode). The full script can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/01_trimmomatic_script.sh). 

As the last part of demonstrative preprocessing, the trimmed reads were again assessed using FastQC. The FastQC results before and post-trimming can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/tree/f0a7d1f198a1a0d670f8415fb98344baf94360c7/results/01_preprocessing_results). 

## 2.2 Genome Assembly

### Flye
Two approaches were explored to generate the de novo _E. faecium_ genome assemblies from the preprocessed reads, Flye and SPAdes assemblers. Firstly, the long PacBio-generated reads were assembled using **[Flye](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md)**.  

An example of the command is found below. 
```
module load bioinfo-tools Flye/2.9.1

flye --pacbio-raw ~/Genome-Analysis-Paper-I/data/raw_data/PacBio_raw/* \
--out-dir ~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/flye \
--threads 2
``` 
With the parameters:
* --pacbio-raw: path_to_the_long_reads
* --out-dir: path_to_output_directory
* --threads 2: number of threads to run the assembly on

The full script of the genome assembly using Flye can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/02_genome_assembly_flye_PacBio_script.sh). 

###  SPAdes 
The second approach was the **[SPAdes](https://github.com/ablab/spades)** software which forms hybrid assemblies from both the short and long reads. The assembly starts with the short reads (Illumina paired-end), and finishes with long-read scaffolding (PacBio). 

An example of the command is found below. 
```
module load bioinfo-tools spades/3.15.5

spades.py \
-1 ~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz \
-2 ~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
--pacbio ~/Genome-Analysis-Paper-I/data/raw_data/PacBio_total.fastq.gz \
-o ~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/spades
```
With the parameters:
* -1 and -2: forward and reverse reads, respectively  
* --pacbio: path_to_the_pacbio_reads (previously concatenated and compressed)
* -o: path_to_the_ouput_directory

The full script of the genome assembly using SPAdes can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/02_genome_assembly_spades_script.sh). 

###  Assembly improvement 
####  Pilon
The Flye de novo assembly created from the long PacBio reads was improved/polished using **[Pilon](https://github.com/broadinstitute/pilon/wiki/Requirements-&-Usage)**. Pilon performs the polishing by mapping the short Illumina paired-end reads to the genome assembled from long reads, and comparing the two. The alignment was performed using the `BWA` software, while the indexing and sorting of the .bam files was done using `SAMtools` package. 

The Pilon parameters used were:
* --genome: indexed Flye genome assembly 
* --frags: short reads aligned to the assembly
* --output: path_to_the_ouput_directory

An excerpt from the executed script: 
```
module load bioinfo-tools
module load Pilon/1.24
module load bwa/0.7.17
module load samtools/1.19

flye_assembly=~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/flye/assembly.fasta
illumina_reads=~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/

#Running Pilon with the assembled genome as the first argument, followed by the aligned reads to that genome. 
java -Xmx16G -jar /sw/bioinfo/Pilon/1.24/snowy/pilon.jar \
--genome $flye_assembly \
--frags aligned_pacbio_sorted.bam \
--output $work_dir/pilon
```
The complete script including the steps leading to the Pilon command can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/02_genome_polishing_pilon_fly_script.sh). 

## 2.3 Assembly Evaluation

### QUAST

**[QUAST](https://quast.sourceforge.net/docs/manual.html) (Quality Assessment Tool for Genome Assemblies)** was used to assess the quality of both genome assemblies, Flye and SPAdes. The output of QUAST is a summary report with different quality metrics indicating the quality of the newly assembled genome. Examples of the quality metrics are the total number and length of contigs, CG content of the genome, N50 and L50 metrics and the number of missassemblies. The software was run according to the [official manual](https://quast.sourceforge.net/docs/manual.html#sec3) with the following parameters used for both assemblies:  
* assembled_genome 
* -r reference_genome 
* -o output_path

An excerpt of the code is found below, while the full scripts can be accessed through the following links: [Flye](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/main/code/02_genome_flye_evaluation_quast.sh) and [SPAdes](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/main/code/02_genome_spades_evaluation_quast.sh). 
```
python /sw/bioinfo/quast/5.0.2/snowy/bin/quast.py \
$flye_assembly \
-r $genome_ref \
-o $output_path
```

The whole evaluation reports for the genome assemblies performed by Flye can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/47410c2379cda08f9fd9dfc1f4e9e232dd522800/results/02_genome_assembly_results/flye_evaluation_results/report.pdf), and that of SPAdes [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/47410c2379cda08f9fd9dfc1f4e9e232dd522800/results/02_genome_assembly_results/spades_evaluation_results/report.pdf).

### Syntheny comparison 
After the assembly assessment, SPAdes assembly was chosen for downstream analyses. To better understand the genome structure and completeness of the assembly, a synteny comparison to a closely related genome was performed. The reference genome can be accessed [here](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_009734005.1/). The comparison was performed using **[BLASTN ](https://www.ncbi.nlm.nih.gov/books/NBK279690/)**, followed by visualisation in **ACT** (Artemis Comparison tool) locally. 
Bellow follows a code excerpt of the BLASTN alignment.
```
spades_query=~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/spades/scaffolds.fasta
genome_ref=~/Genome-Analysis-Paper-I/data/genome_reference/*.fna.gz

output_path=~/Genome-Analysis-Paper-I/code

#The alignment command
blastn -query $spades_query -subject  <(gunzip -c $genome_ref) -outfmt 6 -out $output_path/spades_blast.out
```
With the parameters:
* -query: assembled genome sequence
* -subject: reference genome sequence
* -outfmt 6: format output (6 suitable for visualisation in ACT)
* -out: output file

The full script for running BLASTN can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f465e838ac3210b90cbf448220bfe1fb8c9c67a1/code/02_genome_spades_syntheny.sh). 

To be mentioned is that after aligning the whole genome assembly to the reference and visualizing in ACT, it was noticeable that only the first 3 contigs covered most of the genome. Therefore I removed the rest from the assembly file, concatenated the first three and aligned only those to the reference, for clearer and tidier visualisation. The command with the edited assembly is included at the end of the script (the only difference is the input assembly file). The visualisation was filtered by bitscore to remove the low-quality alignments. 

### BUSCO 
The completeness of the genome assembly was further assessed with **[BUSCO](https://busco.ezlab.org/busco_userguide.html#running-busco)** software package, which searches for the universal orthologue gene copies that should be present in the assembly. The idea is to, by looking at the presence of the pre-defined set of orthologues, determine the genome completeness, with a high percentage of the present genes being desirable. The search was done against the more general bacteria-wise sets of orthologues, and the more specific to the enterococcus, the lactobacillales lineage orthologue set.  

BUSCO analysis was run directly on the command line. Code examples:

```
busco -i scaffolds.fasta -l $BUSCO_LINEAGE_SETS/bacteria_odb10 -m geno -o busco_evaluation
```
and 

```
busco -i scaffolds.fasta -l $BUSCO_LINEAGE_SETS/lactobacillales_odb10 -m geno -o busco_evaluation_specific
```
With the parameters:
* -i input_genome_assembly
* -l lineage_datased_to_be_used, in this case bacteria (general) and lactobacillales (specific)
* -m analysis_mode, in this case genome 
* -o -output_directory

## 2.4 Genome annotation
The SPAdes-generated de novo assembly was annotated using **[Prokka](https://github.com/tseemann/prokka#invoking-prokka)** which performs the annotation in two parts, the Prodigal prediction of protein-coding regions and the functional annotation through an extensive protein database search. The input of Prokka was simply the SPAdes-assembled genome. The full script can be accessed [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/03_genome_annotation_prokka.sh).

# Gene expression analysis

After successfully assembling and annotating the _E. faecium_ genome, the analysis of differentially expressed genes between the two conditions was performed. The bacterial growth conditions were the control medium (BHI) and the human (heat-inactivated) serum. 

## 2.5 RNA mapping - BWA 
The first step of the differential expression analysis was to map the RNA-sequencing reads to the assembled genome. The mapping was performed using the `BWA` software tool. 

The full script of RNA mapping can be accessed [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/34c95bfcd965e237434220d67ef3472033593fbc/code/04_RNA_mapping_LocDir.sh). Another, more clear, script of RNA mapping is also uploaded and can be accessed [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/04_RNA_mapping.sh). However, it was not efficient enough due to the memory overload as a result of SAM files created. 

## 2.6 Read count - HTSeq
The reads mapped to the genome were then counted using the **[HTSeq](https://htseq.readthedocs.io/en/release_0.9.1/count.html#count)** software (-count command) to obtain the count per gene per sample data. This created 6 separate .txt files with the counts per gene, one for each sample and repeat.

The complete HTSeq analysis script can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/main/code/04_RNA_Htseq). 
An excerpt of the code is shown below.
```
for i in $bh_1 $bh_2 $bh_3 $serum_1 $serum_2 $serum_3; do
    htseq-count -f bam -t CDS -i ID -r pos -s no ${i} $annotated_genome > $(basename -s ".bam" ${i})_count.txt
done
```
With the parameters:
* -f bam: indicates that the input files are of bam format 
* -i ID: indicates the attribute in the GFF (general feature format) file to be used to identify features/genes
* -t CDS: indicates the type of feature of interest (protein-coding regions in this case)
* -r pos: indicates that the mapped reads are sorted by position 
* -s no: indicates that the strand to which the read maps compared to feature location does not matter 
* $annotated_genome: the GFF file obtained from Prokka 
* "<$(basename -s ".bam" ${i})_count.txt" saving the output as .txt file 

## 2.7 DESeq2
The raw counts were then analyzed in R, using the **[DESeq2](https://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html#htseq-count-input)** package to find the differentially expressed genes between the two conditions, human blood serum and BHI medium (control). DESeq2 takes into account sequencing depth and library size, estimates variance for each gene per sample using the negative binomial distribution, and with that data fits a generalized linear model for each gene. Based on the output metrics in the form of **log2fold change** and **p-adjusted values**, significantly differentially expressed genes between samples can be identified. As in the article, the results were filtered based on the absolute value of log2fold change larger than 1, and the p-adjusted value of 0.001. 

The full R script of DESeq2 analysis can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/main/code/06_DESeq2_analysis_R). The script was written following the "_htseq-count input_" section of the manual page linked above. 

## 2.8 Extra analyses

### Plasmid and resistance gene identification
Besides the already mentioned additional assembly approach (SPAdes) and assembly evaluation step (BUSCO), I also identified the plasmids present in the non-genomic DNA, as well as the resistance genes carried by the plasmids. The contigs that did not map to the reference genome in the synteny comparison were extracted from the FASTA file and concatenated into a new one. That file was used as a query in the plasmid search using the [PlasmidFinder](https://bio.tools/PlasmidFinder) online search tool. Likewise, the antimicrobial resistance potential was analysed by the online resistance search tool, [ResFinder](http://genepi.food.dtu.dk/resfinder). 