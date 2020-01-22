### scRNA files:
For a scRNA-seq analysis, you will need to know which chemistry was used for the experiment. It is usually explicitly stated on the files themselves as either ```v2``` or ```v3```. This will require a different ```whitelist``` file depending on the analysis (```10xv2_whitelist.txt``` & ```10xv2_whitelist.txt``` respectively). A ```barcode whitelist``` is the list of all known barcode sequences that have been included in the assay kit and are available during library preparation.

You will also need a ```tx2gene``` file to map transcripts to genes during the bustools analysis. This can be downloaded from [kallisto resources](https://github.com/pachterlab/kallisto-transcriptome-indices/releases) however I have already downloaded the files for you and they are available under 

```
/data/MA5112/Practicals/scRNA-Seq/Assets
```

### Kallisto files:
As with the RNA-Seq tutorial using ```kallisto```, we will be mapping our cDNA reads to the ENSEMBL transcriptome file ```Homo_sapiens.GRCh38.cdna.all.fa```. This is provided for you in the directory
```
/data/MA5112/Practicals/scRNA-Seq/Assets
```
