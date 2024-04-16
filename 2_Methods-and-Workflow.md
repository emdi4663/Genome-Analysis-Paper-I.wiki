## Reads Preprocessing

### FASTQC
The first step of preprocessing the data is FASTQC analysis. 
An example of Fastqc command is the following:

```
module load bioinfo-tools FastQC/0.11.9

fastqc Illumina_read_1.fq.gz Illumina_read_2.fq.gz \
-o output_directory
```

### Trimmomatic

As the last part of demonstrative preprocessing, the trimmed reads were again assessed using FastQC. The result can be found here. 
## Genome Assembly

### Flye
Genome assembly was done in two ways, the first using Flye software on the PacBio generated long reads. 

### Spades 
The second genome assembly was performed using Spades software with both short (Illumina) and long (Nanopore) reads in 

The full script of the genome assembly using Spades can be found here. 

## Assembly improvement 

## Pilon

## Assembly Evaluation

The whole evaluation reports for the genome assemblies performed by Flye can be found here, and that of Spades [here](results/02_genome_assembly_results/spades_evaluation_results/report.pdf). 

### Quast
