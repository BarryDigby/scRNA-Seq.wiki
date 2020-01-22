```kallisto bus``` works with raw FASTQ files for single-cell RNA-Seq datasets. For each read the cell barcode and UMI information and the equivalence class resulting from pseudoalignment are stored in a BUS file ```output.bus``` stored in the output directory, along with ```matrix.ec``` and ```transcripts.txt``` which store information about the equivalence classes and transcript names for downstream processing.

For this script, I will show the input files and the indexing section, as they all flow into each other. 

``` nextflow 
#!/usr/bin/env nextflow

// V2 chemistry
// params.chemistry = '10xv2'
// params.barcode_whitelist = "/data/MA5112/Practicals/scRNA-Seq/Assets/10xv2_whitelist.txt"

// V3 chemistry
params.chemistry = '10xv3'
params.barcode_whitelist = "/data/MA5112/Practicals/scRNA-Seq/Assets/10xv3_whitelist.txt"

Channel
        .fromPath(params.barcode_whitelist)
        .set{barcode_whitelist_bustools }

params.trans = "/data/MA5112/Practicals/scRNA-Seq/Reference/Homo_sapiens.GRCh38.cdna.all.fa"
cDNA_fasta = files( params.trans )

params.read1 = "/data/MA5112/Practicals/scRNA-Seq/Data/5k_pbmc_protein_v3_fastqs/5k_pbmc_protein_v3_gex_fastqs/*_R1*"
Channel
	.fromPath( params.read1 )
	.set { read1_ch }
params.read2 = "/data/MA5112/Practicals/scRNA-Seq/Data/5k_pbmc_protein_v3_fastqs/5k_pbmc_protein_v3_gex_fastqs/*_R2*"
Channel
	.fromPath( params.read2 ) 
	.set { read2_ch }

params.tx2g = "/data/MA5112/Practicals/scRNA-Seq/Assets/transcripts_to_genes.txt"
Channel
	.fromPath( params.tx2g )
	.set { tx2gene }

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

combined = read1_ch.merge(read2_ch)
combined_flat = combined.flatten().collect()

process kallisto{
	publishDir "Analysis_output/raw", mode:'copy'

	input:
	file(index) from indexed_transcriptome.collect()
	file(reads) from combined_flat
	
	output:
	file "bus_output" into kallisto_bus_sort
	file "kallisto.log" into output
	script:
	"""
	kallisto bus \
	-i $index \
	-o bus_output/ \
	-x ${params.chemistry} \
	-t 4 \
	$reads | tee kallisto.log
	"""
}
```
#### Script notes: 
**Input Files:** 
* Chemistry: Depending on the chemistry used for the scRNA analysis, uncomment the appropriate lines. (simply add and remove the // comments as necessary). 
* FASTQ: For scRNA analysis, we will read in the R1 and R2 reads via separate channels. This is because for ```kallisto bus```, we need to provide all fastq files in the format:

 [ 5k_pbmc_protein_v3_gex_S1_L001_R1_001_fastqc.zip
, 5k_pbmc_protein_v3_gex_S1_L001_R2_001_fastqc.zip]

 [ 5k_pbmc_protein_v3_gex_S2_L001_R1_001_fastqc.zip
, 5k_pbmc_protein_v3_gex_S2_L001_R2_001_fastqc.zip]

* ... the only way to achieve this is to merge R1 and R2 to achieve a [ R1, R2 ] list structure. Then we will combine all of the reads (in the above structure) and flatten the channel. Instead of [R1, R2], [R1, R2], [R1, R2], which would run a ```kallisto bus``` analysis on each fastq pair, we make the input "long" so every fastq file is provided for 1 analysis. **(demonstrate on board if unclear)**. 

[R1, R2]

[R1, R2]

[R1, R2]

[R1, R2]
