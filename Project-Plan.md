# Genome Analysis

## Aim of project
The aim of this project is to reproduce some of the results from ["The draft genome of tropical fruit durian (Durio zibethinus)" by Bin Tean Teh et al](https://www.nature.com/articles/ng.3972/). Scaffold 10 will be analysed instead of the entire genome.

## Methods
To assemble the provided PacBio reads Canu will be used. For quality control of provided Illumina reads FastQC will be used, after which Trimmomatic will be used to trim the reads if necessary. The Illumina reads will then be aligned with the PacBio assembly using BWA and can then be used to improve the assembly using Pilon.

The RNA reads will be trimmed with Trimmomatic and then quality controlled with FastQC. They will then be mapped to the assembly using STAR.

To find where in the assembly potential genes are BRAKER will be used to perform a structural annotation and to find potential functions of the genes eggNOGmapper will be used to perform a functional annotation.

Then Htseq and Deseq2 will be used to determine up- and down regulation of the genes.

## Timeline
In order to be on track the genome assembly should be done on April 18th, the annotation on May 2nd and the RNA mapping on May 9th. The timeline from the student manual have been moved up slightly here so that each deadline is on a Sunday, which allows for work on the weekends, should it be needed.

## Data organisation
It's unclear how much space will be needed so the goal will be to keep files compressed where possible and to use soft links for raw data to conserve space. All files used in the project will be stored in my UPPMAX directory. This git repository will contain all files except for those that contain data. These files will be many different formats, such as .fasta, .fastq or .bam.

If I run out of storage there is a shared folder available, however hopefully I won't have to use that.