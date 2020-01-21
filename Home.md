This analysis will use the ```kallisto | bustools``` workflow to generate single cell RNA count tables for analysis in R using ```Seurat```. The ```kallisto | bustools``` part of the analysis will take place on the cluster before moving the outputs to your local machine for analysis in R. 

### Dataset:
The dataset used for the tutorial consists of a 1:1 mixture of fresh frozen human (HEK293T) and mouse (NIH3T3) cells. The dataset along with many others, can be retrieved at the [10X genomics website](https://support.10xgenomics.com/single-cell-gene-expression/datasets). 

You can obtain a copy of the fastq files at the following li