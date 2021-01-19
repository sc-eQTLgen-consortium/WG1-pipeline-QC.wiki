- Instructions for SNP genotype imputation here
- Include information on pre-filtering and QC
- Include information on filtering post-filtering

# Background and Introduction
In preparation for sceQTL detection as part of the sceQTL-Gen consortium, we want to ensure that all the genotypes have been imputed using the same reference, imputation method and processing steps. The imputed SNP genotypes will also be needed for demultiplexing and doublet removal. To that end, we have put together instructions for processing and imputing SNP genotype data using the [Sanger Imputation Server](https://imputation.sanger.ac.uk/) using the HRC (Version r1.1 2016) reference panel.


# Required Input
| Input   | Example Included with Test Data? |
|:--------|:-------------:|
| hg19 fasta reference  | No    |
| Reference genotypes vcf| Yes |
| Individual fam file | Yes |

## References

### hg19 fasta reference

- An hg19 fasta reference can be obtained from ENSEMBL. Instructions on how to download a fasta reference from ENSEMBL are available on the [Additional References](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#fasta-reference) tab.

## Data
_We have provided a test dataset that can be used to test the pipeline and we have built it in to the singularity image (below). If you are planning to use that dataset, you can skip below. Or, if you would like to see examples of these files, you can see them from the test dataset._
### SNP genotype vcf (on hg38 or hg19)
   - The vcf individual IDs must be familyID_IndividualID (to match the fam file below)

### psam file
  - This file will be important for: 
    - Comparing reported sexes with SNP-genotype predicted sexes
    - Comparing reported ancestries with 1000 Genomes-projected ancestry predictions
  - Within-family ID must be the same IDs that are used in the vcf file and **in the same order in both files**
  - Contains following columns white-spaced separated with column names in [plink](https://www.cog-genomics.org/plink2/formats#fam) format
    - Family ID ('FID')
    - Within-family ID ('IID'; cannot be '0')
    - Within-family ID of father ('0' if father isn't in dataset)
    - Within-family ID of mother ('0' if mother isn't in dataset)
    - Sex code ('1' = male, '2' = female, '0' = unknown)
    - Provided_Ancestry ('AFR' = African, 'AMR' = Ad Mixed American, 'EAS' = East Asian, 'EUR' = European, 'SAS' = South Asian)

  - Here is an example psam file:
    |#FID  |  IID   |  PAT   |  MAT  |   SEX   |  Provided_Ancestry|
    |------|--------|--------|-------|---------|-------------------|
    | 113  |   113  |   0  |     0  |     1    |   EUR|
    |349   |  350  |   0   |    0  |     1   |    EUR|
    |352  |   353  |   0   |    0   |    2   |    EUR|
    |39   |   39  |    0  |     0   |    2   |    EUR|
    |40  |    40  |    0   |    0   |    2   |    EUR|
    |41  |    41  |    0   |    0   |    1  |     EUR|
    |42   |   42   |   0   |    0    |   2  |     EUR|
    |...   | ...    | ...    | ...   | ...     | ...   |



# Required Software

Here is a table listing all the required software to run this pipeline:

| Software   | Requires Additional Set up Steps? |
|:--------|:-------------:|
| Singularity Image  | Yes    |
| Snakemake | No |
| scipy | No |



Please see below for additional details on acquiring these software pieces:

### Singularity Image

- You will also need the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image (has all softwares needed for the pipeline installed for consistency across different systems). Most HPCs have [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) installed so you should be able to run [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) images without any issue. If you are unsure, try running `singularity --help`. If [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) is not installed on your HPC, reach out to your system administrators and see if they can install it. Otherwise, feel free to open an issue and we can find another solution. To install the singularity bucket with the pipeline:
    1. Make a directory where you want to house the pipeline 
    1. Move to the directory that you just make to house the pipeline
    1. Download the singularity bucket from singularity hub. You will need to provide an absolute directory path to allow singularity to find the correct directories - this must be a directory somewhere above where you current working directory or the current working directory itself:
          ```bash
          singularity pull --name WG1-pipeline-QC_imputation.sif shub://sc-eQTLgen-consortium/WG1-pipeline-QC:imputation
          ```
        - _**Note:** Two additional flags may also be required on some HPCs to correctly download the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image: `--no-home --bind <absolute_directory_path>`_
    1. Set up the pipeline with the following command; you will need to provide an absolute directory path to allow singularity to find the correct directories - this must be a directory somewhere above where you current working directory or the current working directory itself:
          ```bash
          singularity run --bind <absolute_directory_path> --app setup WG1-pipeline-QC_imputation.sif .
          ```
        - If you want to follow along with our test dataset, also run the following to get the test dataset from the image to your local directory:

          ```
          singularity run --bind <absolute_directory_path> --app test_dataset WG1-pipeline-QC_imputation.sif .
          tar -xzf ImputationTestDataset.tar.gz
          ```
        - ***Note:*** the pipeline assumes that the files are in the same directory as the singularity image so it is important that you do not copy them to a different location - follow the instructions above and you shouldn't have any issues


### Install Snakemake
  - You will also need to install [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). This pipeline was built with v5.14.0 but should be compatible with most [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) versions.
  - Instructions for installing [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) can be found on their [website](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)


### Install scipy
  - The pipeline depends on scipy and will need it to be installed. Once snakemake is installed, you can install scipy with `pip install scipy`



# SNP Genotype Preprocessing

## Preparing to Run the Pipeline
1. The first step is to copy the PreImputation.yaml from the pipeline directory to a working directory and edit it based on your system, directories and setup
    - [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) uses the contents of this file for running all the steps of the pipeline
1. Then you will need to edit the contents of this file to reflect the file locations on your system
    - This file has all the parameters that you can change for the pipeline. However, most of the parameters shouldn't require editing so we have organized them into 2 main categories:
      - File locations on your system that require your input (Requires user input)

      <img width="1255" alt="Screen Shot 2021-01-15 at 7 52 10 am" src="https://user-images.githubusercontent.com/44268007/104650842-bdc29b80-5706-11eb-8d36-727f55c7381b.png">


      - Parameters that may be changed if memory errors arise or based on user prefereces

    - Within each of these categories, we also have separated the arguments for each software into separate sections for clarity

1. After you have provided the correct file locations, you are ready to run the pipeline

1. Before running [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), let's define some variables that will make it easier to run and cleaner.
    - Let's define a variable, `$IMPUTATION_SNAKEFILE` which is the location of the snakefile which is in the cloned github repository:
    ```bash
    IMPUTATION_SNAKEFILE=/path/to/WG1-pipeline-QC/Snakefile
    ```
    - Let's also define a variable for the location of the edited configuration yaml:
    ```bash
    IMPUTATION_CONFIG=/path/to/edited/PreImputation.yaml
    ```
    - Finally, let's define a location that we would like to keep the cluster log outputs and make the directory
    ```bash
    LOG=/path/to/cluster/log_dir
    mkdir -p $LOG
    ```

## Running the Pipeline - Phase 1
Now we have all the pieces that we need to run the pipeline. This [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) pipeline is built to run all the SNP genotype imputation pre-processing steps that are necessary to prepare for imputing the SNP genotypes on the [Sanger Imputation Server](https://imputation.sanger.ac.uk/). However, there is one step that needs user input on potential discrepancies between recorded sexes and ancestries compared to the SNP-predicted sexes and ancestries. Therefore, we will have to submit the pipeline twice after obtaining individual input. So let's start get started.

This example will use the test dataset that was provided with the Singularity image so your results should be the same if you are using the same dataset.

1. First, let's do a "dry run" to identify what jobs will be run:
      ```bash
      snakemake \
          --snakefile $IMPUTATION_SNAKEFILE \
          --configfile $IMPUTATION_CONFIG \
          --dryrun \
          --reason
      ```
    - The result should show you all the jobs that snakemake will run:

        <img width="350" alt="Screen Shot 2021-01-19 at 10 24 18 pm" src="https://user-images.githubusercontent.com/44268007/105031581-6d03c780-5aa5-11eb-8f22-a83e186066aa.png">

1. Next we can check how each of these jobs relates to one another:
    ```bash
    snakemake \                                                       
        --snakefile $IMPUTATION_SNAKEFILE \                      
        --configfile $IMPUTATION_CONFIG \                        
        --dag | \                                                     
        dot -Tsvg \                                                   
            > dag1.svg 
    ```

    - The resulting image will be saved to your current directory:

        <img width="300" src="https://user-images.githubusercontent.com/44268007/105032653-f798f680-5aa6-11eb-90fc-c6ee43b6848c.png">

1. Next, let's run those jobs:
    ```bash
    nohup \
      snakemake \
        --snakefile $IMPUTATION_SNAKEFILE \
        --configfile $IMPUTATION_CONFIG \
        --rerun-incomplete \
        --jobs 20 \
        --use-singularity \
        --restart-times 2 \
        --keep-going \
        --cluster \
            "qsub -S /bin/bash \
            -q short.q \
            -r yes \
            -pe smp {threads} \
            -l tmp_requested={resources.disk_per_thread_gb}G \
            -l mem_requested={resources.mem_per_thread_gb}G \
            -e $LOG \
            -o $LOG \
            -j y \
            -V" \
      > $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &
    ```

    - These first 10 steps shouldn't take too long to run. For our example dataset with 15 individuals, it should take about 8 minutes.

1. So far we ran a few QC steps and checked to see if the user reported information matches the SNP-based predictions for sex and ancestry.
Let's take a look at the files that would report if there were any discrepancies. These will be located in the `pca_sex_checks` directory:
    - The `ancestry_update_remove.tsv` file will contain any potential discrepancies between the reported and SNP-predicted ancestry
    - The `check_sex_update_remove.tsv` file will contain any potential discrepancies between the reported and the SNP-predicted sex
    - If there are any individuals in either of these files, you will have to decide whether to `UPDATE`,`REMOVE`, or `KEEP`, the individual and the predicted assignment.
        - `UPDATE` will update the assignment to the SNP-predicted assignment
        - `REMOVE` will remove the individual from downstream analysis
        - `KEEP` will keep the original manual reported assignment
    - There will also be a figure demonstrating where each of the individuals from your vcf file sits within the 1000G reference PCA space
    - Our `ancestry_update_remove.tsv` file has one individual with non-matching information with an empty field for our decision to be entered:

        |#FID  |  IID   |  PAT |    MAT   |  SEX   |  Provided_Ancestry   |    PCA_Assignment | UPDATE/REMOVE/KEEP|
        |---|----------|------|----------|--------|----------------------|-------------------|-------------------|
        | 349  |   350  |   0  |     0    |   1    |   SAS   |  EUR|


# Imputing on Sanger Imputation Server
 - If Array build on hg38, use hg38 if arrary build on hg19, indicate hg19
   - If array is on hg38, MIS will liftover to hg19 to match the reference panel
   - The final output will be on hg19 and will need to liftover to hg38 post imputation

# Quality Control Post Imputation


# Filtering for Demultiplexing and Doublet Removal
The [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#required-input) step requires a SNP genotype vcf that has been filtered for SNPs with minor allele frequency (MAF) >= 0.05 and SNPs that overlap known exon locations.
* A bed file containing exons can be obtained from UCSC or another resource. Instructions for getting the bed from UCSC are in the [Additional Resources](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#exon-locations-bed) tab
* bcftools can be used to filter based on the above criteria:


    ```bash
    ##### Filter the Imputed SNP Genotype by Minor Allele Frequency (MAF) #####
    bcftools filter \
        --include 'MAF>=0.05' \               ## Filter by SNPs that have MAF >= 0.05
        -O v \                                ## Output a vcf
        --output MAF0.05.vcf input.vcf.gz     ## Output a file named "MAF0.05.vcf" and use "input.vcf.gz" as the input file

    vcftools \
         --vcf MAF0.05.vcf \                  ## Use the vcf filtered in the last step as the input for exon 
         --max-alleles 2 \                    ## Use just locations that have 2 alleles
         --remove-indels \                    ## Keep just SNPs, no indels
         --bed exons_locations.bed \          ## bed file with exon locations 
         --recode \                           ## Write out a new file that has been filtered with the indicated parameters
         --recode-INFO-all \                  ## Keep all of the INFO fields from the original vcf
         --out MAF0.05.ExonFiltered.vcf       ## Output filename

    java -jar picard.jar SortVcf \
      I=$DIR/MergedAutosomesFilteredGenes.recode.MAF0.05_4reorder.vcf \
      O=$DIR/MergedAutosomesFilteredGenes.recode.MAF0.05_Reordered.vcf
    ```
