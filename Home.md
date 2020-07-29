- link to imputation and genotype preparation steps (perhaps also on this github repo)

## Demultiplexing and Doublet Detection
### Background and Introduction
In order to enable consistency for QC of the datasets used for the sceQTL-Gen Consortium, demultiplexing and doublet detection has been built into a snakemake pipeline leveraging Singularity environments to maintain consistency across different compute structures. We identified five softwares to use for the sceQTL-Gen Consortium by testing the combination of 10 demultiplexing and doublet detection softwares with multiple intersectional methods (manuscript in process). The five softwares include two SNP-based demultiplexing and doublet detection softwares:

- [popscle-demuxlet](https://github.com/statgen/popscle/wiki)
- [souporcell](https://github.com/wheaton5/souporcell)

and three transcriptome-based doublet detection softwares:
- [DoubletDetection](https://github.com/JonathanShor/DoubletDetection)
- [scds](https://github.com/kostkalab/scds)
- [scrublet](https://github.com/AllonKleinLab/scrublet)

The complete pipeline was built in Snakemake in order to provide reproducibility across labs and users with Singularity buckets to enable consistency in softwares across systems. Most of the softwares (popscle-demuxlet, souporcell and scds) run without need for any user interaction besides providing input files. However, both DoubletDetection and scrublet require users to check that the thresholding used is effective for the data. Therefore, the pipeline has been built to stop and only run certain jobs after users have provided input in the provided text files for each pool they are demultiplexing. Below are the intructions for running the demultiplexing and doublet detection software.

### Required Input
_Please note that all data must be aligned to hg38 per sceQTL-Gen Consortium Guidelines_
1. **Reference genotypes vcf**
    - Imputed and prepared per consortium guidelines
    - Filtered for SNPs overlapping exons with MAF >= 0.05 
    - Some example code of how this can be done is shown below
        - A bed file containing exons can be obatined from UCSC or another resource

    ```bash
    bcftools filter \
        --include 'MAF>=0.05' \
        -O v \
        --output MAF0.05.vcf input.vcf.gz
    
    vcftools \
         --vcf MAF0.05.vcf \
         --max-alleles 2 \
         --remove-indels \
         --bed exons_locations.bed \
         --recode \
         --recode-INFO-all \
         --out MAF0.05.ExonFiltered.vcf
    ```
1. **Bam of output aligned reads from cells**
1. **10x output directory or directory containing the following**
    - matrix.mtx (or matrix.mtx.gz)
    - genes.tsv (or features.tsv.gz)
    - barcodes.tsv (or barcodes.tsv.gz)
  
    This pipeline assumes the follwing structure for finding the bam and counts file directories:
 
     ```bash
     parent_data_directory
     ├──Pool1
     │  ├──bam_file.bam
     │  ├──counts_matrix_dir
     │      ├──barcodes.tsv                     # or barcodes.tsv.gz
     │      ├──genes.tsv                        # or features.tsv.gz
     │      └──matrix.mtx                       # or matrix.mtx.gz
     │  └──...
     ├──Pool2
     │  ├──bam_file.bam
     │  ├──counts_matrix_dir
     │      ├──barcodes.tsv                     # or barcodes.tsv.gz
     │      ├──genes.tsv                        # or features.tsv.gz
     │      └──matrix.mtx                       # or matrix.mtx.gz
     │  └──...
     └──...
     ```
     We make the following assumptions when finding files:
     - assumes that there is only one bam file within the Pool directory
     - assumes that the files to be used are in a directory that contains the word "filtered" in the name

1. **Sample table that has Pools in the first column and the number of individuals per pool in the second column**
    - *Note that the file must have a header*
 
## QC Filtering


## Preparation for Working Group 2 - Cell Classification
- instructions for creating QC plots using Seurat or Scanpy for example
- instructions for running/installing pipeline
- instructions for preparing data for next WG pipelines?