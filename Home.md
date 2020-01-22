### Briefing:

This analysis will use the ```kallisto | bustools``` workflow to generate single cell RNA count tables for analysis using ```scanpy```. 

Further information and tutorials for ```bustools``` can be found here:
* https://bustools.github.io/

The ```scanpy``` docs can be found at this link:
* https://icb-scanpy.readthedocs-hosted.com/en/stable/index.html

### Dataset:
The dataset consists of 5k Peripheral blood mononuclear cells (PBMCs) from a healthy donor with cell surface proteins (v3 chemistry). The dataset along with many others gene expression datasets, can be retrieved at the [10X genomics repository for gene expression data.](https://support.10xgenomics.com/single-cell-gene-expression/datasets). 

The downloaded FASTQ files will be under two directories: ```5k_pbmc_protein_v3_antibody_fastqs/``` and ```5k_pbmc_protein_v3_gex_fastqs/```. We are interested in the **gex** directory, as this contains gene expression data. The **antibody fastqs** are files for a different type of analysis, Single Cell Immune Profiling. Different types of scRNA analyses and their datasets can be retrieved from the [support page of the 10X Genomics Website](https://support.10xgenomics.com/).

The Datasets are deposited under the following directory and follow a different file structure than we are used to:
```
/data/MA5112/Practicals/scRNA-Seq/Data/5k_pbmc_protein_v3_fastqs/5k_pbmc_protein_v3_gex_fastqs

|---5k_pbmc_protein_v3_gex_fastqs/
|             |
|             |--- 5k_pbmc_protein_v3_gex_S1_L001_I1_001.fastq.gz
|             |--- 5k_pbmc_protein_v3_gex_S1_L001_R1_001.fastq.gz
|             |--- 5k_pbmc_protein_v3_gex_S1_L001_R2_001.fastq.gz

``` 

Each lane has three reads of R1 (barcodes), R2 (cDNA sequences), I1 (illumina lane info). The pipeline we are using today will not require the I1 files for each sample. 