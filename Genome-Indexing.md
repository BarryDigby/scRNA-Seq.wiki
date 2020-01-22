We must create an index of the reference transcriptome to align our cDNA reads to:

``` nextflow
process index{
	publishDir "Reference/", mode:'copy'

	input:
	file cDNA_fasta

	output:
	file "Homo_sapiens.cDNA.idx" into indexed_transcriptome

	script:
	"""
	kallisto index -i Homo_sapiens.cDNA.idx ${cDNA_fasta}
	"""
}

This script is the same as the RNA-Seq pipeline using kallisto. 