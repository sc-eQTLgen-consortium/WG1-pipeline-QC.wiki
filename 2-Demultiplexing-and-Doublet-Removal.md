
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
1. hg38 fasta reference
1. **Sample Table file that has Pools in the first column and the number of individuals per pool in the second column**
    - Tab separated
    - It is assumed that the pool names will be contained within  
    - *Note that the file must have a header*
 
    | Pool   | N Individuals |
    |--------|:-------------:|
    | Pool1  | 8             |
    | Pool2  | 5             |
    | ...    | ...           |
    | Pooln  | 16            |

1. **Reference genotypes vcf**
    - Imputed and prepared per consortium guidelines
    - Filtered for SNPs overlapping exons with MAF >= 0.05 
    - Some example code of how this can be done is shown below
        - A bed file containing exons can be obtained from UCSC or another resource. Instructions for getting the bed from UCSC are in the [Additional Resources](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#exon-locations-bed) tab

    ```bash
    ##### Filter the Imputed SNP Genotype by Minor Allele Frequency (MAF) #####
    bcftools filter \
        --include 'MAF>=0.05' \               ## Filter by SNPs that have MAF >= 0.05
        -O v \                                ## Output a vcf
        --output MAF0.05.vcf input.vcf.gz     ## Output a file named "MAF0.05.vcf" and use "input.vcf.gz" as the input file

    ##### Filter the vcf by SNPs overlapping Exons #####
    vcftools \
         --vcf MAF0.05.vcf \                  ## Use the vcf filtered in the last step as the input for exon 
         --max-alleles 2 \                    ## Use just locations that have 2 alleles
         --remove-indels \                    ## Keep just SNPs, no indels
         --bed exons_locations.bed \          ## bed file with exon locations 
         --recode \                           ## Write out a new file that has been filtered with the indicated parameters
         --recode-INFO-all \                  ## Keep all of the INFO fields from the original vcf
         --out MAF0.05.ExonFiltered.vcf       ## Output filename
    ```
1. **Bam of output aligned reads from cells**
1. **10x output directory or directory containing the following**
    - matrix.mtx (or matrix.mtx.gz)
    - genes.tsv (or features.tsv.gz)
    - barcodes.tsv (or barcodes.tsv.gz)
  
    This pipeline assumes the following structure for finding the bam and counts file directories:
 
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
     - The names of the pool directories are the same as those input into the Sample Table **or** the names of the pools in the Sample Table are contained somewhere within the name of the pool directories that contain the bam and matrix files
     - There is only one bam file within the Pool directory
     - The files to be used are in a directory that contains the word "filtered" in the name

1. **Directory containing files with individuals in each pool**
    - Directory should contain a file for each pool that has the ID of each individual that matches the ID used in the reference genotypes vcf
    - The individuals should be separated by a new line
    - No header
    - Assumed that the file name contains the pool name somewhere within it

1. You will also need the pipeline and additional files in this github repository. It can be cloned with 
    ```bash
    git clone https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC.git
    ```

1. Lastly you will need the singularity bucket (has all softwares needed for the pipeline installed for consistency across different systems). Unfortunately, singularity buckets are too large to keep on github so you will have to download it from ____________ with 
```
```

### Running the Pipeline
[Snakemake](https://snakemake.readthedocs.io/en/stable/) is a pipeline builder that has lots of functionality. All of the steps for running the softwares used for demultiplexing and doublet detection for this pipeline have been built into the snakemake infrastructure. Once all the softwares have run, the pipeline will also run steps to merge the results together, assign final droplet types and provide QC figures for selecting final thresholding. 

Ideally you would just run the pipeline and it would output all of those results. However, there are two softwares that require user input in order to ensure that the thresholds are adequate. If the thresholds are not well chosen by the software, you will have to rerun those steps before moving on. This has been built into the pipeline by ensuring that it will not move forward with merging results from multiple softwares until you have confirmed that the outputs look sufficient. We will provide examples of pools that are adequate to move forward as well as examples of pools that need further testing and thresholding before moving forward in the instructions below.

1. The first step is to copy the sceQTL-Gen-Demultiplex.yaml from the github directory to a working directory.
    - Snakemake uses the contents of this file for running all the steps of the pipeline
1. Then you will need to edit the contents of this file to reflect the file locations on your system
    - This file has all the possible parameters that you could change for the pipeline. However, most of the parameters shouldn't require editing so we have organized them into 4 main categories:
      - File locations on your system that require your input
      - Parameters that more often need to be edited but are not required to be changed
      - Parameters that will need to be changed if manual rerun of the two softwares that require user monitoring is needed
      - Parameters that usually do not need to be edited for each of the softwares
    - Within each of these categories, we also have separated the arguments for each software into separate sections for clarity

1. After you have provided the correct file locations


    - Note that some of the softwares use very large amounts of memory and can take a long time to run. By using `--restart-times`, you can decide how many times snakemake will automatically restart the same job and it will use more memory with each rerun. So if the original job uses 20Gb of memory and 1 thread, the first time, it will try to use 20Gb, if it fails, it will automatically rerun with 40Gb, then 60Gb and so on.

