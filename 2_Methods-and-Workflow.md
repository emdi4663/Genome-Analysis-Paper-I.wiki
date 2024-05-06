## Reads Preprocessing

### FASTQC
The first step before starting any downstream analysis is data preprocessing which includes the quality control and trimming of the reads. In this case the reads had already been preprocessed by the teaching assistants, so all the preprocessing steps are performed for demonstrative purpose. 

Read quality control was performed before and after the trimming, using the **[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)** software.  
An example of FastQC command is the following:

```
module load bioinfo-tools FastQC/0.11.9

fastqc Illumina_read_1.fq.gz Illumina_read_2.fq.gz \
-o output_directory
```
The parameters were:
* forward and reverse read
* -o output path

### Trimmomatic
Trimming, the removal of adapters and bad-quality Illumina reads, was performed with the **[Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)** command line tool (paired end mode).  

As the last part of demonstrative preprocessing, the trimmed reads were again assessed using FastQC. The FastQC results prior and post trimming can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/tree/f0a7d1f198a1a0d670f8415fb98344baf94360c7/results/01_preprocessing_results). 

## Genome Assembly

### Flye
Two approaches were explored to generate de novo genome assemblies, Flye and SPAdes assembler. Firstly, long PacBio-generated reads were assembled using [Flye](https://github.com/fenderglass/Flye/blob/flye/docs/USAGE.md).  
The parameters set when executing the flye command were:
* --pacbio-raw: path_to_the_long_reads
* --out-dir: path_to_output_directory
* --threads 2: number of threads to run the assembly on

An example of the command is found below. 
```
module load bioinfo-tools Flye/2.9.1

flye --pacbio-raw ~/Genome-Analysis-Paper-I/data/raw_data/PacBio_raw/* \
--out-dir ~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/flye \
--threads 2
``` 

The full script of the genome assembly using Flye can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/f0a7d1f198a1a0d670f8415fb98344baf94360c7/code/02_genome_assembly_flye_PacBio_script.sh). 

### Spades 
The second approach was the SPAdes software which forms hybrid assemblies from both short and long reads. The assembly starts with the short reads (Illumina paired-end), and finishes with long-read scaffolding (PacBio). 

The parameters used were:
* -1 and -2: forward and reverse reads, respectively  
* --pacbio: path_to_the_pacbio_reads (previously concatenated and compressed)
* -o: path_to_the_ouput_directory

An example of the command is found below. 
```
module load bioinfo-tools spades/3.15.5

spades.py \
-1 ~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz \
-2 ~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz \
--pacbio ~/Genome-Analysis-Paper-I/data/raw_data/PacBio_total.fastq.gz \
-o ~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/spades
```

The full script of the genome assembly using SPAdes can be found here. 

## Assembly improvement 
## Pilon
The Flye de novo assembly created from the long PacBio reads was improved using Pilon. By mapping the short Illumina paired-end reads to the assembled Flye genome, and comparing the input genome to the mapped reads, Pilon performs the polishing. The alignment was performed using the `BWA` software, while the indexing and sorting the .bam files was done using `samtools`. 

The Pilon parameters used were:
* --genome: indexed Flye genome assembly 
* --frags: short reads aligned to the assembly
* --output: path_to_the_ouput_directory

An example of the command executed follows below:
```
module load bioinfo-tools
module load Pilon/1.24
module load bwa/0.7.17
module load samtools/1.19

flye_assembly=~/Genome-Analysis-Paper-I/analyses/02_genome_assembly/flye/assembly.fasta
illumina_reads=~/Genome-Analysis-Paper-I/data/raw_data/Illumina_raw/

#Indexing the assembled genome that the reads are to be aligned to
bwa index $flye_assembly

#Performing the alignment between the assembled genome and PacBio reads, and saving as .sam file 
bwa mem $flye_assembly -$illumina_reads/* > aligned_pacbio.sam

#Converting .sam to .bam files 
samtools view aligned_pacbio.sam -b -o aligned_pacbio.bam
samtools sort aligned_pacbio.bam -o aligned_pacbio_sorted.bam

#Indexing the .bam file (needed for Pilon)
samtools index aligned_pacbio_sorted.bam

#Creating Pilon working directory if it already doesn't exist
[ ! -d $work_dir/pilon ] && mkdir $work_dir/pilon

#Running Pilon with the assembled genome as the first argument, followed by the aligned reads to that genome. 
java -Xmx16G -jar /sw/bioinfo/Pilon/1.24/snowy/pilon.jar \
--genome $flye_assembly \
--frags aligned_pacbio_sorted.bam \
--output $work_dir/pilon
```

The complete script can be found here. 

## Assembly Evaluation

### Quast

Quast (Quality Assessment Tool for Genome Assemblies) was used to assess the quality of both genome assemblies, Flye and Spades. The output of QUAST is a summary report with different metrics indicating the quality of the newly assembled genome. Examples of the metrics are total number and length of contigs, CG content of the genome, N50 and L50 metrics and number of missassemblied. The software was run according to the [official manual](https://quast.sourceforge.net/docs/manual.html#sec3) with the following parameters used for both assemblies:  
* assembled_genome 
* -r reference_genome \
* -o output_path

An excerpt of the code is found below, while the full script can be accessed here. 
```
python /sw/bioinfo/quast/5.0.2/snowy/bin/quast.py \
$flye_assembly \
-r $genome_ref \
-o $output_path
```

The whole evaluation reports for the genome assemblies performed by Flye can be found [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/47410c2379cda08f9fd9dfc1f4e9e232dd522800/results/02_genome_assembly_results/flye_evaluation_results/report.pdf), and that of Spades [here](https://github.com/emdi4663/Genome-Analysis-Paper-I/blob/47410c2379cda08f9fd9dfc1f4e9e232dd522800/results/02_genome_assembly_results/spades_evaluation_results/report.pdf).

### Syntheny comparison
After assembly assessment, Spades assembly was chosen to proceed with. To better understand the genome structure and completeness of the assembly, synteny comparison to a closely related genome was performed. The reference genome can be assessed here. The comparison was performed using BLASTN, followed by visualisation in ACT (Artemis Comparison tool).  



## Annotation
The Spades generated de novo assembly was annotated using Prokka.   

## Gene expression analysis

Analysis of differentially expressed genes between the two conditions followed after successfully assembling and annotating the _E. faecium_ genome. The conditions were bacteria grown in control media and in the human (heat inactivated) serum. 

### RNA mapping - BWA 
The first step of the differential expression analysis was to map the RNA sequencing reads to the assembled genome. 
(think about strandedness, and why NO was used as a parameter! [this video](https://www.youtube.com/watch?v=lG11JjovJHE) has info on that, in the description. 

### Read count - HTseq
