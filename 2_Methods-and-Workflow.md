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

## Genome Assembly

### Flye
Genome assembly was done in two ways, the first using Flye software on the PacBio generated long reads. 

### Spades 
The second genome assembly was performed using Spades software with both short (Illumina) and long (Nanopore) reads in 

## Assembly improvement 

## Pilon

## Assembly Evaluation

### Quast
