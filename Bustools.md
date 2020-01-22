#### Correct
BUS files can be barcode error corrected with regards to a technology specific whitelist of barcodes. The ```correct``` command will correct all barcodes that are at Hamming distance 1 (i.e. one substitution) away from a single barcode in the whitelist.

* ```-o``` ```--output```          File for corrected bus output
* ```-w``` ```--whitelist```       File of whitelisted barcodes to correct to

#### Sorting 
Raw BUS output from ```kallisto bus```pseudoalignment may be unsorted. To accelerate downstream processing BUS files can be sorted using ```bustools sort```.

This will create a new BUS file where the BUS records are sorted by barcode first, UMI second, and equivalence class third.

* ```-t``` ```--threads```         Number of threads to use
* ```-m``` ```--memory```          Maximum memory used
* ```-T``` ```--temp```            Location and prefix for temporary files 
* ```-o``` ```--output```          File for sorted output

#### Count 
BUS files can be converted into a barcode-feature matrix, where the feature can be TCCs (Transcript Compatibility Counts) or genes. The output is in a standard [Matrix Market Exchange format](https://math.nist.gov/MatrixMarket/formats.html#MMformat).

* ```-o``` ```--output```          File for corrected bus output
* ```-g``` ```--genemap```         File for mapping transcripts to genes
* ```-t``` ```--txnames```         File with names of transcripts
* ```--genecounts```          Aggregate counts to genes only

This section of code is an excerpt of ```kallisto_scRNA.nf``` available in the **<> code** section of the repository.

``` nextflow
process bustools_correct_sort{
	publishDir "Analysis_output/sorted", mode:'copy'

	input:
	file bus from kallisto_bus_sort
	file whitelist from barcode_whitelist_bustools

	output:
	file bus into (kallisto_corrected, kallisto_metrics)

	script:
	correct = "bustools correct -w $whitelist -o ${bus}/output.corrected.bus ${bus}/output.bus" 
	sort_file = "${bus}/output.corrected.bus"
	"""
	$correct
	mkdir -p tmp
	bustools sort \
	-T tmp/ \
	-t ${task.cpus} \
	-o ${bus}/output.corrected.sort.bus \
	$sort_file
	"""
} 

process bustools_count{
	publishDir "Analysis_output/counts", mode:'copy'

	input:
	file bus from kallisto_corrected
	file t2g from tx2gene.collect()

	output:
	file "${bus}_genecount"

	script:
	"""
	mkdir -p ${bus}_genecount
	bustools count \
	-o ${bus}_genecount/gene \
	-g $t2g \
	-e ${bus}/matrix.ec \
	-t ${bus}/transcripts.txt \
	--genecounts \
	${bus}/output.corrected.sort.bus
	"""
}
```
#### Output:
Under ```Analysis_output/counts/bus_output_genecount/```, Bustools will output the matrices in ```.mtx``` format, and gene names in a file ending as ```.genes.txt``` and barcodes in a file ending with ```.barcodes.txt.``` These can then be loaded into python or R for further analysis.