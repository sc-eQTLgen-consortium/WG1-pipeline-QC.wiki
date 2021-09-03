If you have any questions or issues while running the pipeline, feel free to open an [issue](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/issues) or directly email Drew Neavin (d.neavin @ garvan.org.au).

# Background and Introduction
Im

In preparation for sceQTL detection as part of the sceQTL-Gen consortium, we want to ensure that all the genotypes have been imputed using the same reference, imputation method and processing steps. The imputed SNP genotypes will also be needed for demultiplexing and doublet removal. To that end, we have put together instructions for processing and imputing SNP genotype data using [eagle](https://alkesgroup.broadinstitute.org/Eagle/#x1-320005.3.2) for phasing and [minimac4](https://genome.sph.umich.edu/wiki/Minimac4) for imputation with the [1000G hg38 reference](https://www.internationalgenome.org/data-portal/data-collection/30x-grch38).


# Required Input
This table illustrates the input that the pipeline requires to run and whether it is provided or needs to be prepared and provided by the user. 

| Input                                      | Category    | User-provided       | Developer-provided |
|:-------------------------------------------|:-----------:|:-------------------:|:------------------:|
| Reference genotype plink2 pfiles (on hg19) | Study Data  | :heavy_check_mark:  | ✖️<br />(Example dataset provided) |
| 1000G hg38 imputation reference            | Reference   | ✖️                   | :heavy_check_mark: |
| Singularity image                          | Software    | ✖️                   | :heavy_check_mark: |
| Snakemake                                  | Software    | ✖️                   | :heavy_check_mark: |
| scipy                                      | Software    | ✖️                   | :heavy_check_mark: |

## Reference
We will be using the [1000G hg38 reference](https://www.internationalgenome.org/data-portal/data-collection/30x-grch38) to impute the data and have prepared the reference. You can access it by running 

```bash
wget https://www.dropbox.com/s/l60a2r3e4vo78mn/eQTLGenImpRef.tar.gz
wget https://www.dropbox.com/s/l60a2r3e4vo78mn/eQTLGenImpRef.tar.gz.md5
```

After downloading the reference, it is best to make sure the md5sum of the `eQTLGenImpRef.tar.gz` file matches the md5sum in the `eQTLGenImpRef.tar.gz.md5`. Then, unpack the contents of the file:

```bash
tar xvzf eQTLGenImpRef.tar.gz
```

Now you should have the references that are needed to impute the SNP genotype data. You will have the following directory structure:

![imp_ref_tree](https://user-images.githubusercontent.com/44268007/131945418-bdbdd722-974a-44a5-ab08-58f1c0428cc5.png)



## Data
_We have provided a test dataset that can be used to test the pipeline and we have built it in to the singularity image (below). It will be used for the example below and can be used to test the pipeline._

For your own dataset, you will need to make sure you have all the following files in the correct formats. You can check the test dataset for an example._

### SNP genotype vcf on hg19
   - The vcf individual IDs must be familyID_IndividualID (to match the psam file below)
   - The imputation reference is on hg19 so we need to impute with that reference and the data will be lifted over post-imputation to hg38

### Plink2 pfiles
  - This file will be important for: 
    - Comparing reported sexes with SNP-genotype predicted sexes
    - Comparing reported ancestries with 1000 Genomes-projected ancestry predictions
    - Creating a per-individual meta-data file for use in WG3 (eQTL detection)

  - Contains following columns white-spaced separated with column names in [plink](https://www.cog-genomics.org/plink/2.0/formats#psam) format

  - Here is an example psam file:

    |#FID  |  IID   |  PAT   |  MAT  |   SEX   |  Provided_Ancestry| Genotype_Platform |	Array_Available |	WGS_Available |	WES_Available |	Age |	Age_Range |	Study |
    |------|--------|--------|-------|---------|-------------------|---------|------|---------|--------|-------|--------|--------|
    | 113  |   113  |   0  |     0  |     1    |   EUR| IlluminaInfiniumGlobalScreeningArray	| Y |	N |	N |	78 |	70 |	OneK1K|
    |349   |  350  |   0   |    0  |     1   |    EUR| IlluminaInfiniumGlobalScreeningArray |	Y	| N |	N |	81	| 80 |	OneK1K |
    |352  |   353  |   0   |    0   |    2   |    EUR| IlluminaInfiniumGlobalScreeningArray	| Y |	N |	N |	89 |	80 |	OneK1K |
    |39   |   39  |    0  |     0   |    2   |    EUR| IlluminaInfiniumGlobalScreeningArray	| Y |	N |	N |	56 |	50 |	OneK1K |
    |40  |    40  |    0   |    0   |    2   |    EUR| IlluminaInfiniumGlobalScreeningArray	| Y	| N |	N |	53	| 50 |	OneK1K |
    |41  |    41  |    0   |    0   |    1  |     EUR| IlluminaInfiniumGlobalScreeningArray |	Y |	N |	N |	63 |	60 |	OneK1K |
    |42   |   42   |   0   |    0    |   2  |     EUR| IlluminaInfiniumGlobalScreeningArray	| Y |	N |	N |	76 |	70 |	OneK1K |
    |...   | ...    | ...    | ...   | ...     | ...   | ... | ... | ... | ... | ... | ... | ... |

    - **#FID**: Family ID
    - **IID**: Within-family ID
    - **PAT**: Within-family ID of father ('0' if father isn't in dataset)
    - **MAT**: Within-family ID of mother ('0' if mother isn't in dataset)
    - **SEX**: Sex code ('1' = male, '2' = female, '0' = unknown)
    - **Provided_Ancestry**: reported ancestry. If you don't know, you can fill this with any character string. ('AFR' = African, 'AMR' = Ad Mixed American, 'EAS' = East Asian, 'EUR' = European, 'SAS' = South Asian)
    - **Genotype_Platform**: array genotyping was done on
    - **Array_Available** ('Y' or 'N'; whether gsa array data is available)
    - WGS_Available ('Y' or 'N'; whether whole genome sequencing is available)
    - WES_Available ('Y' or 'N'; whether whole exome sequencing is available)
    - Age (age in years of integer)
    - Age_Range (age in decades - lower bound)
    - Study (name of the study this donor was included in)
  - *Any additional metadata can be added as additional columns*

# Required Software

Here is a table listing all the required software to run this pipeline:

| Software   |
|:--------|
| Singularity Image  |
| Snakemake |
| scipy | 



Please see below for additional details on acquiring these software pieces:

### Singularity Image

- You will also need the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image (has all softwares needed for the pipeline installed for consistency across different systems). Most HPCs have [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) installed so you should be able to run [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) images without any issue. If you are unsure, try running `singularity --help`. If [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) is not installed on your HPC, reach out to your system administrators and see if they can install it. Otherwise, feel free to open an issue and we can find another solution. To install the singularity bucket with the pipeline:
    1. Make a directory where you want to house the pipeline 
    1. Move to the directory that you just make to house the pipeline
    1. Download the singularity bucket from singularity hub. You will need to provide an absolute directory path to allow singularity to find the correct directories - this must be a directory somewhere above where you current working directory or the current working directory itself:
          ```bash
          wget https://www.dropbox.com/s/xlcj5f1ujnzibw0/WG1-pipeline-QC_imputation.sif
          ```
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
You will also need [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and scipy to run the pipeline. You can either use a conda environment that we have prepared with all the requirements (recommended) or install these yourself. The conda environment yaml (`snakemake.yaml`) should have been copied into your local directory when you set up the singularity image above.

To make a conda environment from this yaml, you can run:

```bash
conda env create -f snakemake.yaml -n wg1_snakemake
```

Then, to activate this environment, run:

```bash
conda activate wg1_snakemake
```


If you would prefer to install snakemake and scipy yourself, you can follow the instructions for installing [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) and then install scipy with `pip install scipy`



# SNP Genotype Preprocessing
Here's an outline of the general steps that will be taken by this pipeline:

<img width="400" alt="dag3_minimized_readable_pipeline" src="https://user-images.githubusercontent.com/44268007/108648145-69cb8380-750a-11eb-9e1f-62736c76f2d1.png">




## Preparing to Run the Pipeline
1. The first step is to copy the PreImputation.yaml from the pipeline directory to a working directory and edit it based on your system, directories and setup
    - [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) uses the contents of this file for running all the steps of the pipeline
1. Then you will need to edit the contents of this file to reflect the file locations on your system
    - This file has all the parameters that you can change for the pipeline. However, most of the parameters shouldn't require editing so we have organized them into 2 main categories:
      - File locations on your system that require your input (Requires user input)

      <img width="1255" alt="Screen Shot 2021-01-15 at 7 52 10 am" src="https://user-images.githubusercontent.com/44268007/111925330-8a343100-8afc-11eb-9b36-0ba57a46bf71.png">


      - Parameters that may be changed if memory errors arise or based on user prefereces

    - Within each of these categories, we also have separated the arguments for each software into separate sections for clarity

1. After you have provided the correct file locations, you are ready to run the pipeline

1. Before running [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), let's define some variables that will make it easier to run and cleaner.
    - Let's define a variable, `$IMPUTATION_SNAKEFILE` which is the location of the snakefile which is in the cloned github repository. hange the path based on where the file is on your system:
    ```bash
    IMPUTATION_SNAKEFILE=/path/to/WG1-pipeline-QC/Snakefile
    ```
    - Let's also define a variable for the location of the edited configuration yaml. Change the path based on where the file is on your system:
    ```bash
    IMPUTATION_CONFIG=/path/to/edited/PreImputation.yaml
    ```
    - Finally, let's define a location that we would like to keep the cluster log outputs and make the directory. Change the path based on where you want log files to be written.
    ```bash
    LOG=/path/to/cluster/log_dir
    mkdir -p $LOG
    ```

*** ___Please Note:___ If you log out of the cluster and log back in to run more jobs, you will have to redefine each of those variables. We recommend keeping the commands in a file that can easily be used to define each variable ***

## Running the Pipeline - Phase 1
Now we have all the pieces that we need to run the pipeline. This [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) pipeline is built to run all the SNP genotype imputation pre-processing steps that are necessary to prepare for imputing the SNP genotypes on the [Sanger Imputation Server](https://imputation.sanger.ac.uk/). However, there is one step that needs user input on potential discrepancies between recorded sexes and ancestries compared to the SNP-predicted sexes and ancestries. Therefore, we will have to submit the pipeline twice after obtaining individual input. So let's start get started.

This example will use the test dataset that was provided with the Singularity image so your results should be the same if you are using the same dataset.

1. First, let's do a "dry run" to identify what jobs will be run (remember to activate you snakemake environment before running: `conda activate wg1_snakemake`):
      ```bash
      snakemake \
          --snakefile $IMPUTATION_SNAKEFILE \
          --configfile $IMPUTATION_CONFIG \
          --dryrun \
          --cores 1 \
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
    - *** Keep in mind that you may need to change the cluster command dependent on your job submission platform. This example is the job submission command for an SGE cluster. ***
      - Some other submission examples for SLURM clusters are available [here](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#submission-examples)
    - *** One of the rules (`final_pruning`) requires OpenBLAS variables to be set when running from a conda environment. you may want to set these before running or if you receive segmentation faults for that rule. Instructions to do so can be found in the [Common Errors and How to Fix Them Section](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation#common-errors-and-how-to-fix-them). ***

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

## Running the Pipeline - Manual Selections
1. So far we ran a few QC steps and checked to see if the user reported information matches the SNP-based predictions for sex and ancestry.
Let's take a look at the files that would report if there were any discrepancies. These will be located in the `pca_sex_checks` directory:
    - The `ancestry_update_remove.tsv` file will contain any potential discrepancies between the reported and SNP-predicted ancestry
    - The `check_sex_update_remove.tsv` file will contain any potential discrepancies between the reported and the SNP-predicted sex
    - If there are any individuals in either of these files, you will have to decide whether to `UPDATE`,`REMOVE`, or `KEEP`, the individual and the predicted assignment.
        - `UPDATE` will update the assignment to the SNP-predicted assignment
        - `REMOVE` will remove the individual from downstream analysis
        - `KEEP` will keep the original manual reported assignment
    - Our `check_sex_update_remove.tsv` file has one individual with non-matching information - we provided that the individuals sex was male (1) but the SNP-based prediction was female (2):
        |#FID  |  IID   |  PEDSEX | SNPSEX | STATUS | F   |    UPDATE/REMOVE/KEEP|
        |---|----------|------|----------|--------|----------------------|-------------------|
        |113  |   113   |  2   |    1    |   PROBLEM |0.9736| |
    - Our `ancestry_update_remove.tsv` file has one individual with non-matching information - we provided that the individuals ancestry was South Asian (SAS) and the SNP-predicted ancestry was European (EUR). There is also an empty field for our decision to be entered:

        |#FID  |  IID   |  PAT |    MAT   |  SEX   |  Provided_Ancestry   |    PCA_Assignment | UPDATE/REMOVE/KEEP|
        |---|----------|------|----------|--------|----------------------|-------------------|-------------------|
        | 349  |   350  |   0  |     0    |   1    |   SAS   |  EUR|

    - There is also be a figure that demonstrates where each of the individuals from the vcf file sits within the 1000G reference PCA space. The left panel has all the individuals from the 1000G reference colored by ancestry, the middle panel has the individuals from our dataset colored by the predicted ancestry and the right panel has the individuals from our dataset colored by whether the provided and predicted ancestries match:
        ![Ancestry_PCAs](https://user-images.githubusercontent.com/44268007/105093939-6734d300-5af3-11eb-8a9f-d51d6a8f5f10.png)
        - We can see the one individual who was recorded as SAS but was predicted to be from EUR ancestry colored in maroon on the right panel. This figure should help when making decisions about the individuals where the provided and SNP-based ancestries do not match
    - Upon double checking our records and based on the PCA, we can see that both of our manual inputs were incorrectly entered so we will decide to `UPDATE` both records:
        - Our `check_sex_update_remove.tsv` file:

            |#FID  |  IID   |  PEDSEX | SNPSEX | STATUS | F   |    UPDATE/REMOVE/KEEP|
            |---|----------|------|----------|--------|----------------------|-------------------|
            |113  |   113   |  2   |    1    |   PROBLEM |0.9736| UPDATE|

        - Our `ancestry_update_remove.tsv` file:

             |#FID  |  IID   |  PAT |    MAT   |  SEX   |  Provided_Ancestry   |    PCA_Assignment | UPDATE/REMOVE/KEEP|
             |---|----------|------|----------|--------|----------------------|-------------------|-------------------|
             | 349  |   350  |   0  |     0    |   1    |   SAS   |  EUR| UPDATE |


## Running the Pipeline - Updating sex and ancestry
1. Now that we have provided the manual information that is required, we can run the steps to update our sex and ancestries based on our decisions. Let's first take a look at the additional steps that will be run:
      ```bash
      snakemake \
          --snakefile $IMPUTATION_SNAKEFILE \
          --configfile $IMPUTATION_CONFIG \
          --dryrun \
          --cores 1 \
          --reason
      ```
    - The result should show you all the jobs that snakemake will run:

        <img width="350" alt="Screen Shot 2021-01-20 at 8 06 46 am" src="https://user-images.githubusercontent.com/44268007/105096071-7c5f3100-5af6-11eb-972a-02541d2280ed.png">

1. Let's also take a look at how those new jobs fit in with the steps that we already ran:
    ```bash
    snakemake \
        --snakefile $IMPUTATION_SNAKEFILE \
        --configfile $IMPUTATION_CONFIG \
        --dag | \
        dot -Tsvg \
            > dag2.svg
    ```

    - The resulting image will show jobs that are completed in dashed lines and those that still need to be run in solid lines. This will be saved to your current directory:

    <img width="350"  src="https://user-images.githubusercontent.com/44268007/105097520-a31e6700-5af8-11eb-8c81-ae5c0b73c8be.png">


1. Next, let's run those two new jobs:
    - *** Remember that you may need to change the cluster command dependent on your job submission platform. This example is the job submission command for an SGE cluster. ***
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

    - This step should be quite quick - should only take 2 minutes for the test dataset and not much longer for larger datasets


## Running the Pipeline - Manual Minor Allele Frequency Selections
So now the pipeline has updated, removed or kept the original coding for the sex and ancestry of the individuals based on your selections. The pipeline has also pulled out each of the broad ancestry groups that you have in your dataset. Now, we have to choose the minor allele frequency that we would like to filter out before running the next steps. The minor allele frequency will depend the number individuals are in your dataset in each ancestry supergroup. For example, if you have one or small number of individuals in an ancestry supergroup but still want to include them for downstream processing, it doesn't make much sense to filter based on a minor allele frequency because all the homozygous SNPs will be filtered out. 

We recommend a minor allele frequency of 1% (0.01) for most large datasets where there are a large number of individuals in each ancestry supergroup. This will help to maintain consistency across the sceQTLGen Consortium Groups. However this will be dataset specific so feel free to reach out if you have any questions about the best threshold to set.

to set the minor allele frequency for each ancestry supergroup:
1. You will need to edit the `update_sex_ancestry/uniq_acestries.tsv` file by putting your minor allele frequency selections in the second column labeled `maf_threshold` which looks like:
    |unique_ancestry  |  maf_threshold   |
    |---|----------|
    |EUR  |     |


    - The field can be a number between 0 and 1 (0 means that no filtering will be done). A minor allele frequency of 1% would be coded as 0.01, 3% as 0.03 etc. For example, your finalized file may look like this:
              |unique_ancestry  |  maf_threshold   |
        |---|----------|
        |EUR  |    0.03 |




Once you have set this parameter, you will be ready to run the final steps of the imputation pre-processing.


## Running the Pipeline - Final QC and vcf production
1. Alright, now it is time to run the remaining jobs which will do all the remaining QC steps and also produce a vcf that is ready to submit to the [Sanger Imputation Server](https://imputation.sanger.ac.uk/). Let's take a look at the remaining jobs to be run:
      ```bash
      snakemake \
          --snakefile $IMPUTATION_SNAKEFILE \
          --configfile $IMPUTATION_CONFIG \
          --dryrun \
          --cores 1 \
          --reason
      ```
    ![Screen Shot 2021-01-20 at 10 46 56 am](https://user-images.githubusercontent.com/44268007/105109632-d965e180-5b0c-11eb-9068-a2dd9acf3135.png)
    - The number of jobs listed here will be dependent on the number of unique super population ancestry groups you have. This is the number required for one supergroup but you will have over 200 for 2 and so on.

1. Let's take a look at how all of those jobs relate to one another:
    ```bash
    snakemake \
        --snakefile $IMPUTATION_SNAKEFILE \
        --configfile $IMPUTATION_CONFIG \
        --dag | \
        dot -Tsvg \
            > dag3.svg
    ```
    - The result from this is quite complicated because it includes each job for each chromosome so we won't show it here but you can take a look at it if you're interested: https://user-images.githubusercontent.com/44268007/105111393-b806f480-5b10-11eb-8c53-6a548f41cc44.png

1. Ok, now we can run the remaining jobs. If you are using a conda environment to run snakemake, you may need to set some OpenBLAS variables for these steps to run effectively - otherwise, you may get segmentation faults of these jobs. See the [Common Errors and How to Fix Them section](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation#common-errors-and-how-to-fix-them) about how to set those variables.
    - *** Remember that you may need to change the cluster command dependent on your job submission platform. This example is the job submission command for an SGE cluster. ***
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
    - At the end of running these jobs, you should have a number of new directories with each of the QC steps. The final vcf for the [Sanger Imputation Server](https://imputation.sanger.ac.uk/) will be in `results_dir/vcf/files4submission/`. You should have three files in this directory:
        - `individual_sexes.tsv`: file containing the sexes of each individual which are necessary for X chromosome imputation
        - `QC_filtered_sorted_chr_updated.vcf.gz`: vcf containing QC filtered genotypes for all individuals
        - `QC_filtered_sorted_chr_updated.vcf.gz.csi`: index for the vcf


# Imputing on [Sanger Imputation Server](https://imputation.sanger.ac.uk/)
The instructions for preparing to run on the [Sanger Imputation Server](https://imputation.sanger.ac.uk/) are available [here](https://imputation.sanger.ac.uk/?instructions=1) but we have step-by-step instructions here as well:
1. First, you will have to make an account on [globus](https://www.globus.org/) if you don't already have one.
1. Next, navigate to the Sanger Imputation Server [homepage](https://imputation.sanger.ac.uk/) and fill out the form under the **Ready to start?** header to request a private end point 
    - For the reference panel, select "Haplotype Reference Consortium (r1.1)"
    - For the pipeline, select "pre-phase with EAGLE2 and impute"
1. Once you receive the email from globus with details about the point sharing, click on the "Use this URL to access the share:" link
1. Click on the Transfer or Sync to... option on the right panel
    - In the upper right hand "Endpoint", search for your institution. If your institution does not have a globus account, you can make a personal account and download the software [here](https://www.globus.org/globus-connect-personal)
    - If you are using a personal account, click on the "Your Collections" tab and select the collection that you created
    - Navigate to your `results_dir/vcf/files4submission` directory that was produced by the snakemake pipeline and select the files and click start to start the transfer
    - If the upload is successful, you will receive an email that tells you it was successfully uploaded
1. You will receive two emails. One will be from Globus, confirming the upload has been successful. The other will be from the Sanger Imputation Service. Be sure that you have checked that you have a successful data upload from the Globus email. Once you confirmed the successful upload of your data, click on the link in the Sanger Imputation Service email and click on the "Confirm" button to confirm the successful upload of your data.
    - You can follow on the status of your imputation job in the link provided after confirming the data upload
1. Your data imputation should be complete in about 24 hours.
1. Lastly, download the results from the server when you receive an email that it has completed



# Filtering for Demultiplexing and Doublet Removal
The [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#required-input) step requires a SNP genotype vcf that has been filtered for SNPs with minor allele frequency (MAF) >= 0.05, INFO >= 0.4 and that overlap known exon locations.
- A bed file containing exons can be obtained from UCSC or another resource. Instructions for getting the bed from UCSC are in the [Additional Resources](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#exon-locations-bed) tab
- bcftools and vcftools can be used to combine and filter the results

1. First, we need to combine all the vcf.gz files into a single file. We can do this with `bcftools concat`. We have built both bcftools and vcftools into the singularity image used for the pipeline so you can either use bcftools from the image or use a local version of the software. Assuming you want to use it from the singularity image, your code to combine all the files into one would be:
    ```bash
    DIR=/path/to/imputation/results/directory
    SIF=/path/to/WG1-pipeline-QC_imputation.sif
    BIND_PATH=/path/to/parent/directory/of/all/files
    
    files=`ls $DIR/*.vcf.gz`

    singularity exec --bind $BIND_PATH $SIF bcftools concat -Oz $files > $DIR/Merged_Imputed.vcf.gz
    ```

1. Great, now all our imputed data is in a single file so we can next filter for MAF and INFO scores from IMPUTE2 with bcftools as well:
    ```bash
    ##### Filter the Imputed SNP Genotype by Minor Allele Frequency (MAF) and INFO scores #####
    singularity exec --bind $BIND_PATH $SIF bcftools filter \
        --include 'MAF>=0.05 & INFO>=0.4' \
        -O v \
        --output $DIR/Merged_Imputed_INFO_0.4_MAF0.05.vcf $DIR/Merged_Imputed.vcf.gz
    ```

1. Finally, we can  filter by locations that overlap exons and remove indels and then sort the vcf
    ```bash
    BED=/path/to/exon_locations.bed

    singularity exec --bind $BIND_PATH $SIF vcftools \
         --vcf $DIR/Merged_Imputed_INFO_0.4_MAF0.05.vcf \
         --max-alleles 2 \
         --remove-indels \
         --bed $BED \
         --recode \
         --recode-INFO-all \
         --out $DIR/Merged_Imputed_INFO_0.4_MAF0.05ExonFiltered.vcf

    singularity exec --bind $BIND_PATH $SIF java -jar /opt/picard/build/libs/picard.jar SortVcf \
        I=$DIR/Merged_Imputed_INFO_0.4_MAF0.05ExonFiltered.recode.vcf \
        O=$DIR/Merged_Imputed_INFO_0.4_MAF0.05ExonFiltered_Reordered.vcf
    ```

# Common Errors and How to Fix Them
1. My `final_pruning` or my `sex4imputation` and `subset_ancestry` rules have returned core dumps and segmentation faults. How do I fix this?
    These rules depend on OpenBLAS and need some variables to be set when running from a conda environment. Try running these options before resubmitting the command:
    ```bash
    export OMP_NUM_THREADS=1
    export USE_SIMPLE_THREADED_LEVEL3=1
    ```

If you have any questions or issues while running the pipeline, feel free to open an [issue](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/issues) or directly email Drew Neavin (d.neavin @ garvan.org.au).
