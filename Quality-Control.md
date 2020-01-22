#### FastQC 
_**Same script, different analysis**_. 

You should **always** run FastQC on your fastq files. Always keep a copy of the fastQC nextflow script, you willbe using it for every analysis. (N.B: alter the BBDUK script adapters as you see fit) The files deposited at 10X genomics have already been preprocessed, so there is no need to trim and adapters or filter by quality. 