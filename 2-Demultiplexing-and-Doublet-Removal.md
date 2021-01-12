# Background and Introduction
In order to enable consistency for QC of the datasets used for the sceQTL-Gen Consortium, demultiplexing and doublet detection has been built into a snakemake pipeline leveraging [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) environments to maintain consistency across different compute structures. We identified five softwares to use for the sceQTL-Gen Consortium by testing the combination of 10 demultiplexing and doublet detection softwares with multiple intersectional methods (manuscript in process). The five softwares that will be used for demultiplexing and doublet detection in this consortium include two SNP-based demultiplexing and doublet detection softwares:

- [popscle-demuxlet](https://github.com/statgen/popscle/wiki)
- [souporcell](https://github.com/wheaton5/souporcell)

and three transcriptome-based doublet detection softwares:
- [DoubletDetection](https://github.com/JonathanShor/DoubletDetection)
- [scds](https://github.com/kostkalab/scds)
- [scrublet](https://github.com/AllonKleinLab/scrublet)

The complete pipeline was built in Snakemake in order to provide reproducibility across labs and users with a [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image to enable consistency in softwares across systems. Most of the softwares (popscle-demuxlet, souporcell and scds) run without need for any user interaction besides providing input files. However, both DoubletDetection and scrublet require users to check that the thresholding used is effective for the data. Therefore, the pipeline has been built to stop and only run certain jobs after users have provided input regarding each pool they are demultiplexing. Below are the instructions for running the demultiplexing and doublet detection software.

If you run into any errors, please first check the [Common Errors and How to Fix Them](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#common-errors-and-how-to-fix-them) section.


# Required Input
_Please note that all data must be aligned to hg38_

Here is a table of the input you will need:

| Input   | Example Included with Test Data? |
|:--------|:-------------:|
| hg38 fasta reference  | No    |
| Sample Table tsv | Yes |
|Cellranger output directory | Yes |
| Reference genotypes vcf| Yes |
| Per pool files that contain individual IDs | Yes |

For more detailed instructions for each required input, please see below

### hg38 fasta reference

- An hg38 fasta reference can be obtained from ENSEMBL. Instructions on how to download a fasta reference from ENSEMBL are available on the [Additional References](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#fasta-reference) tab.

### Data

_We have provided a test dataset that contains one pool of a 10x run. This dataset will be used for all example steps below. The gzipped directory that contains all the required files can be downloaded from https://www.dropbox.com/s/f631raoi9zwztvs/TestData4PipelineFull.tar.gz. This gzipped directory is ~40Gb. If you don't want to download such a large amount of data, we have included a significantly down-sized and sub-sampled version of this dataset provided in the Singularity image (in the [Required Software](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation#required-software) section below). Here is the structure of the unzipped TestData4PipelineFull directory:_

```bash
TestData4PipelineFull
├── donor_list.txt
├── individuals_list_dir
│   └── test_dataset.txt
├── samplesheet.txt
├── test_dataset
│   ├── outs
│   │   └── filtered_gene_bc_matrices
│   │       └── Homo_sapiens_GRCh38p10
│   │           ├── barcodes.tsv
│   │           ├── genes.tsv
│   │           └── matrix.mtx
│   ├── possorted_genome_bam.bam
│   └── possorted_genome_bam.bam.bai
└── test_dataset.vcf
```


### *Here is a detailed list of the required pieces of data:*

1. **Sample Table tsv that has Pools in the first column and the number of individuals per pool in the second column**
    - Tab separated
    - It is assumed that the pool names used here will be somewhere in the directory names for each pool
    - This file must have a header
    - The Sample Table provided in the test dataset is the `TestData4PipelineFull/samplesheet.txt` file:

      | Pool   | N Individuals |
      |--------|:-------------:|
      | test_dataset  | 14     |

1. **Reference genotypes vcf**
    - The vcf should be imputed, filtered for minor allele frequency >= 0.05 and filtered for SNPs that overlap exons. Instructions on preparation of this file are on the [SNP Genotype Imputation](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation#filtering-for-demultiplexing-and-doublet-removal) tab.
    - The vcf provided in the test dataset is the `TestData4PipelineFull/test_dataset.vcf` file
    
1. **Cellranger output directory**
    - The pipeline assumes a cellranger output or a similar directory structure to below that contains these files:
      - Bam of aligned reads from single cells
      - matrix.mtx (or matrix.mtx.gz)
      - genes.tsv (or features.tsv.gz)
      - barcodes.tsv (or barcodes.tsv.gz)
  
    - Assumed structure for finding the bam and counts file directories:
 
     ```bash
     parent_data_directory
     ├──Pool1
     │  ├──bam_file.bam
     │  ├──filtered_counts_matrix_dir
     │      ├──barcodes.tsv                     # or barcodes.tsv.gz
     │      ├──genes.tsv                        # or features.tsv.gz
     │      └──matrix.mtx                       # or matrix.mtx.gz
     │  └──...
     ├──Pool2
     │  ├──bam_file.bam
     │  ├──filtered_counts_matrix_dir
     │      ├──barcodes.tsv                     # or barcodes.tsv.gz
     │      ├──genes.tsv                        # or features.tsv.gz
     │      └──matrix.mtx                       # or matrix.mtx.gz
     │  └──...
     └──...
     ```
     - We make the following assumptions when finding files:
       - The names of the pool directories are the same as those input into the Sample Table **or** the names of the pools in the Sample Table are contained somewhere within the name of the pool directories that contain the bam and matrix files
       - There is only one bam file within the Pool directory
       - The matrix, barcode and feature files to be used are downstream of a directory that contains the string "filtered" in the name
    - The test dataset cellranger output directory is `TestData4PipelineFull/test_dataset`

1. **Directory containing files that contain individual IDs for each pool**
    - Directory should contain a file for each pool that has the ID of each individual that matches the ID used in the reference genotypes vcf
    - Each individual ID should be separated by a new line
    - No header
    - Assumed that the file name contains the pool name somewhere within it
    - In the test dataset, this file is `TestData4PipelineFull/individuals_list_dir/donor_list.txt`:
    ```bash
    113_113
    349_350
    352_353
    39_39
    40_40
    41_41
    42_42
    43_43
    465_466
    596_597
    597_598
    632_633
    633_634
    660_661
    ```


# Required Software

Here is a table listing all the required software to run this pipeline:

| Software   | Requires Additional Set up Steps? |
|:--------|:-------------:|
| Singularity Image  | Yes    |
| Snakemake | No |
| scipy | No |

Please see below for additional details on acquiring these software pieces:

1. **Singularity Image**
    - You will also need the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image (has all softwares needed for the pipeline installed for consistency across different systems). Most HPCs have [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) installed so you should be able to run [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) images without any issue. If you are unsure, try running `singularity --help`. If [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) is not installed on your HPC, reach out to your system administrators and see if they can install it. Otherwise, feel free to open an issue and we can find another solution. To install the singularity bucket with the pipeline:
      1. Make a directory where you want to house the pipeline 
      1. Move to the directory that you just make to house the pipeline
      1. Download the singularity bucket from singularity hub with the following
          ```bash
          singularity pull --name WG1-pipeline-QC_wgpipeline.sif shub://sc-eQTLgen-consortium/WG1-pipeline-QC:wgpipeline
          ```
      1. Set up the pipeline with the following command; you will need to provide an absolute directory path to allow singularity to find the correct directories - this must be a directory somewhere above where you current working directory or the current working directory itself:
          ```bash
          singularity run --bind <absolute_directory_path> --app snakefile WG1-pipeline-QC_wgpipeline.sif .
          singularity run --bind <absolute_directory_path> --app mods WG1-pipeline-QC_wgpipeline.sif .
          singularity run --bind <absolute_directory_path> --app yaml WG1-pipeline-QC_wgpipeline.sif .
          ```
          - If you want to use the smaller test dataset to test the pipeline and installation, please also run:
            ```bash
            singularity run --bind <absolute_directory_path> --app test_dataset WG1-pipeline-QC_wgpipeline.sif .
            tar xzvf TestData4PipelineSmall.tar.gz
            ```
            - The directory structure is exactly the same as the full test dataset but the parent directory is called `TestData4PipelineSmall`
          - This should copy all the files from the singularity bucket that are needed to run the pipeline to the current directory
          - ***Note:*** the pipeline assumes that the files are in the same directory as the singularity image so it is important that you do not copy them to a different location - follow the instructions above and you shouldn't have any issues

1. **Install Snakemake**
    - You will also need to install [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). This pipeline was built with v5.14.0 but should be compatible with most [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) versions.
    - Instructions for installing [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) can be found on their [website](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)

1. **Install scipy**
    - The pipeline depends on scipy and will need it to be installed. Once snakemake is installed, you can install scipy with `pip install scipy`




# Running the Pipeline
Phew, ok, now that you have prepared all of the inputs, downloaded all the materials and installed the software, you are ready to run the pipeline. All of the steps for running the softwares used for demultiplexing and doublet detection for this pipeline have been built into a [snakemake](https://snakemake.readthedocs.io/en/stable/) infrastructure using softwares installed in a [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image. Once all the softwares have run, the pipeline will also run steps to merge the results together, assign final droplet types and provide QC figures for selecting final filtering thresholds. 

Ideally you would just run the pipeline and it would output all of those results. However, there are two softwares that require user input in order to ensure that the thresholds are adequate. If the thresholds are not well chosen by the software, you will have to rerun those steps before moving on. This has been built into the pipeline by ensuring that it will not move forward with merging results from multiple softwares until you have confirmed that the outputs look sufficient. We will provide examples of pools that are adequate to move forward as well as examples of pools that need further testing and thresholding before moving forward with the pipelein in the instructions below.

## Preparing to Run the Pipeline
1. The first step is to copy the sceQTL-Gen-Demultiplex.yaml from the pipeline directory to a working directory and edit it based on your system, directories and setup
    - [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) uses the contents of this file for running all the steps of the pipeline
1. Then you will need to edit the contents of this file to reflect the file locations on your system
    - This file has all the parameters that you can change for the pipeline. However, most of the parameters shouldn't require editing so we have organized them into 4 main categories:
      - File locations on your system that require your input (Requires user input)

      ![image](https://user-images.githubusercontent.com/44268007/95427510-67b9bb80-0993-11eb-9924-495d8a91d787.png)

      - Parameters that more often need to be edited but are not required to be changed (Mostly includes the number of threads and amount of memory to use)

      ![image](https://user-images.githubusercontent.com/44268007/95428152-591fd400-0994-11eb-924b-d293e0c96af5.png)

      - Parameters that will need to be changed if manual rerun of the two softwares that require user monitoring is needed (This will be addressed below after identifying what results would require manual reruns of specific pools)

      ![image](https://user-images.githubusercontent.com/44268007/95428153-59b86a80-0994-11eb-9721-ba8ba8383316.png)

      - Parameters that usually do not need to be edited for each of the softwares (default parameters of each of the softwares - these will only need to be changed if the defaults are returning unanticipated results)

      ![image](https://user-images.githubusercontent.com/44268007/95428142-558c4d00-0994-11eb-8dd5-288ece9acdb3.png)

    - Within each of these categories, we also have separated the arguments for each software into separate sections for clarity

1. After you have provided the correct file locations, you are ready to run the pipeline

1. Before running [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), let's define some variables that will make it easier to run and cleaner.
    - Let's define a variable, `$SCEQTL_PIPELINE_SNAKEFILE` which is the location of the snakefile which is in the cloned github repository:
    ```bash
    SCEQTL_PIPELINE_SNAKEFILE=/path/to/WG1-pipeline-QC/Snakefile
    ```
    - Let's also define a variable for the location of the edited configuration yaml:
    ```bash
    SCEQTL_PIPELINE_CONFIG=/path/to/edited/sceQTL-Gen_Demultiplex.yaml
    ```
    - Finally, let's define a location that we would like to keep the cluster log outputs and make the directory
    ```bash
    LOG=/path/to/cluster/log/outputs
    mkdir -p $LOG
    ```


## Phase 1

Finally, we can run [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). We will use the full test dataset described at the beginning. If you decide to also use this dataset, your results should be similar to what is presented here.

1. First let's do a "dry run".  This will allow [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) to check all our files and tell us which jobs it will run:
    ```bash
    snakemake \                                                       ## Run snakemake
      --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $SCEQTL_PIPELINE_CONFIG \                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is an example dryrun output for one pool:
    <img src="https://user-images.githubusercontent.com/44268007/88874676-c7426f00-d25e-11ea-95d0-fde7bc26f866.png" width="750">

      - Note that the jobs: "all", "make_DoubletDetection_selection_df" and "make_scrublet_selection_df" will only run one count regardless of the number of Pools that you have but all other jobs will run the count number of pools that are being demultiplexed (ie if 4 pools are being demultiplexed, then the count should be 4)
      - For this example, we are using the example Sample Table (#2 of [Required Input](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#required-input)) in this github repository: `samplesheet.txt`, which only contains one pool of 12 individuals

1. We can also create a directed acyclic graph (dag) showing each of the jobs that will be run and their dependency on one another:
    ```bash
    snakemake \                                                       ## Run snakemake
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## Tell snakemake which snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```
    - Here's an example of a dag for the above dry run
    ![image](https://user-images.githubusercontent.com/44268007/88876302-2190ff00-d262-11ea-9a79-61448064b101.png)
    - The name of the pool we are using in this example is "OneK1K_scRNA_Sample1"
    - As you can see, the jobs for each of the softwares are independent of one another

1. Next we can actually submit the pipeline so that each of the jobs are run. I don't recommend running this pipeline locally because because it will require many parallel jobs, some of which could use upwards of 250GB of memory. Therefore, you can ask [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) to run each independent job as a separate cluster submission with the following code (or some variation of it depending on your system):  
    ```bash
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## tell snakemake what snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 20 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity image
        --restart-times 2 \                                           ## If the job fails, it will try to rerun this many additional times
        --keep-going \                                                ## If one job fails, keep running independent jobs
        --cluster \                                                   ## Tell snakemake to run these on the cluster
            "qsub -S /bin/bash \                                      ## The cluster command will depend on your system. Our HPC is sge
            -q short.q \                                              ## The name of the queue you want to use. Some of the jobs can take quite some time so you may have to use a longer queue accordingly
            -r yes \                                                  ## Indicates that the job can be rerun
            -pe smp {threads} \                                       ## The number of threads the job will use. This is pulled directly from the snakemake file for each independent job but is defined by the user in the configuration yaml file for each job
            -l tmp_requested={resources.disk_per_thread_gb}G \        ## The amount of disk space that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -l mem_requested={resources.mem_per_thread_gb}G \         ## The amount of memory that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -e $LOG \                                                 ## The log directory that the cluster errors should be written to
            -o $LOG \                                                 ## The log directory that the cluster output should be written to
            -j y \                                                    ## I like to have the error and output files combined into a single file so I don't have extra
            -V" \                                                     ## Pass everything defined in the current environment to the job
    > $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &                      ## Since I don't want to watch all the output from snakemake appear on my screen for ages, have it write out to a file and tell it to run in the background
    ```
    - A couple of additional notes about the above command:
      - The pipeline has been setup to use more memory with each rerun, which is increased linearly. This has been done so that the user does not have to manually increase and manually rerun when a job fails. Therefore, if the user has indicated that 20GB should be used with 1 thread, that amount will be used for the first run and if it fails, 40GB with 1 thread would be used, then 60GB and so on. Of course this will only happen if `--restart-times` is used in the snakemake command 
      - You can also use `--resources` as another parameter to constrain the maximum amount of resources that will be used so it won't try to use more than a total amount of memory across all the jobs. The addition of this parameter would look something like this:
      ```bash
      --resources mem_mb=500000                                       ## If you have 10 jobs that are trying to use 100GB each, only 5 of them will be run at a time
      ```
      - There are many additional parameters that can be used by [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) which can be found on their [website](https://snakemake.readthedocs.io/en/stable/executing/cli.html)
      - Souporcell and popscle can take up to a day or so to run. Popscle-pileup (the step before using demuxlet) also uses a huge amount of resources and will fail if it doesn't have enough memory. However, remember that if you use the `--restart-times` option, this will enable it to restart automatically with more memory. However, we have noticed that on our cluster, popscle will core dump or stop without returning a failed signal to snakemake. In these instances, snakemake does not know that it failed and thus does not know that it has to be rerun. Therefore, the user may have to manually rerun popscle-pileup after increasing the amount of memory

1. Once those jobs have finished running you should have a data structure similar to this:
    - There should be one manual_selections folder and one folder for each of the pools with subdirectories for each of the softwares.

    ![image](https://user-images.githubusercontent.com/44268007/88882473-33c66980-d271-11ea-9e92-c7bf07df9638.png)

## Phase 2
1. Now we can run the next steps of the pipeline: DoubletDetection and Scrublet. These two softwares require that the user look at the output and decide if the thresholding is reasonable. Scrublet is sensitive to which percentile of variable genes are used for simulating and identifying doublets so, by default, we run scrublet for each pool with 4 different percentile variable genes: 80, 85, 90 and 95. Let's take a look at the jobs that will be run with a "dry run" using the same code as before:
    ```bash
    snakemake \                                                       ## Run snakemake
      --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $SCEQTL_PIPELINE_CONFIG \                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is the output for the dry run with one pool:
    ![image](https://user-images.githubusercontent.com/44268007/88883136-b6035d80-d272-11ea-8dcb-c16303b7595c.png)
    - As you can see, there is 1 job that will be run for DoubletDetection and 4 that will be run for scrublet for our one pool (OneK1K_scRNA_Sample1)

1. Let's take a look at the dag using the same code as before:
    ```bash
    snakemake \                                                       ## Run snakemake
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## Tell snakemake which snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```
    - Here is the dag for the one pool that we already ran the first set of jobs for (OneK1K_scRNA_Sample1):
    ![image](https://user-images.githubusercontent.com/44268007/88884838-8e15f900-d276-11ea-9c1a-4ca89fbc6e83.png)
    - As you can see, snakemake uses dashed lines for the jobs that are completed and solid lines for the jobs that still have to be run 

1. Now let's run those jobs: the 1 DoubletDetection job and the 4 scrublet jobs using the same code as before:
    ```bash
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## tell snakemake what snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 200 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity image
        --restart-times 2 \                                           ## If the job fails, it will try to rerun this many additional times
        --keep-going \                                                ## If one job fails, keep running independent jobs
        --cluster \                                                   ## Tell snakemake to run these on the cluster
            "qsub -S /bin/bash \                                      ## The cluster command will depend on your system. Our HPC is sge
            -q short.q \                                              ## The name of the queue you want to use. Some of the jobs can take quite some time so you may have to use a longer queue accordingly
            -r yes \                                                  ## Indicates that the job can be rerun
            -pe smp {threads} \                                       ## The number of threads the job will use. This is pulled directly from the snakemake file for each independent job but is defined by the user in the configuration yaml file for each job
            -l tmp_requested={resources.disk_per_thread_gb}G \        ## The amount of disk space that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -l mem_requested={resources.mem_per_thread_gb}G \         ## The amount of memory that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -e $LOG \                                                 ## The log directory that the cluster errors should be written to
            -o $LOG \                                                 ## The log directory that the cluster output should be written to
            -j y \                                                    ## I like to have the error and output files combined into a single file so I don't have extra
            -V" \                                                     ## Pass everything defined in the current environment to the job
    > $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &                      ## Since I don't want to watch all the output from snakemake appear on my screen for ages, have it write out to a file and tell it to run in the background
    ```

1. These jobs should not take as many resources or as long as the previous jobs so they should be done in a matter of hours. When they have completed, the data structure in your output directory should be similar to the following example with just one pool (OneK1K_scRNA_Sample1). The new directories and files are highlighted in red:
    ![image](https://user-images.githubusercontent.com/44268007/88886063-de8e5600-d278-11ea-853b-a41a2579630d.png)

## Manual Inspection of DoubletDetection and Scrublet Results
1. Now comes the manual part of the pipeline. Let's start with the DoubletDetection output. Take a look at the "convergence_test.pdf" in the DoubletDetection folder in each Pool directory. Ideally, the doublet number predicted should converge toward a common number with each iteration similar to the figure below:

    ![image](https://user-images.githubusercontent.com/44268007/88886500-c539d980-d279-11ea-82e9-d6bb63ad856f.png)
    
    - In order to indicate whether the pool passed or failed your manual inspection, go to the "DoubletDetection_manual_selection.tsv" located in `outdir/manual_selections/DoubletDetection`. This is a tab separated file that has the pools in the first column and a second column header to indicate whether or not the sample passed or failed the manual inspection. For this example, this is what our tsv looks like:
      |Pool  |  DoubletDetection_PASS_FAIL |
      |:-----|:----------------------------|
      |OneK1K_scRNA_Sample1| |

    - Type "PASS" next to the pools that passed and "FAIL" next to the pools that failed the manual inspection. The pipeline will not proceed until all samples are indicated as "PASS". Since DoubletDetection reached convergence above, we will type "PASS" into the second column of the table:
      |Pool  |  DoubletDetection_PASS_FAIL |
      |:-----|:----------------------------|
      |OneK1K_scRNA_Sample1| PASS |

    - Sometimes DoulbetDetection does not reach convergence after 50 iterations such as below:
    <img src="https://user-images.githubusercontent.com/44268007/95423527-f545dd00-098c-11eb-8a48-1ca6bb507151.png" width="550">
    
    - In this situation,  you will have to manually rerun DoulbetDetection by changing "run_DoubletDetection_manual" to `True` in the "DoubletDetection_manual" section of the configuration file and altering the other parameters in this section. 

    - Most often, DoubletDetection will reach convergence with more iterations. In this case, when we set `n_iterations` in the configuration yaml file to 150, we see that we do indeed reach convergence

    <img src="https://user-images.githubusercontent.com/44268007/95423536-f7a83700-098c-11eb-8e95-3f24b89dc0b6.png" width="550">

    - I have not yet encountered a pool where DoulbetDetection did not reach convergence after 150 iterations. However, if increasing the number of iterations does not enable DoubletDetection to reach convergence, try changing the `phenograph` parameter to `True`, the `standard_scaling` to `False`, `p_thresh` to `1e-7` and `voter_thresh` to `0.8` in the configuration yaml file
          - Note that this will cause DoubletDetection to run for much more time and use much more memory so you may have to change the memory and thread options accordingly
      - Please note that you have to indicate the pools that need to be rerun in this section as well - a list of pools that need to be rerun should be designated in the `DoubletDetection_manual_pools` parameter of the configuration yaml file. 
      - After you have changed the parameters for a manual rerun, you can run the job with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) commands as before. Be aware that the files in the DoubletDetection directory will be overwritten by running this manual step so move them to another directory if you want to keep them for your reference.

1. Next let's check the scrublet results to see if the thresholding was automatically well chosen. Remember that we ran scrublet for each pool with 4 different percentile variable genes: 80, 85, 90 and 95. Take a look at the "doublet_score_histogram.png" in each of the scrublet directories in each of the pool directories. You want to see that the threshold that was automatically selected nicely separates a bimodal distribution of simulated doublets like below:

    ![image](https://user-images.githubusercontent.com/44268007/88887847-5f028600-d27c-11ea-8552-723bdf7ae187.png)

    - In order to identify which scrublet results should be used for downstream analyses, you need to decide which percentile variable gene threshold resulted in the  best simulated doublet bimodal distribution with an effectively set threshold and provide that information in the `outdir/manual_selections/scrublet/scrublet_percentile_manual_selection.tsv` file. For this example, the contents of our `scrublet_percentile_manual_selection.tsv` look like this:
      |Pool  |  scrublet_Percentile |
      |:-----|:----------------------------|
      |OneK1K_scRNA_Sample1| |


    - Enter the percentile variable gene threshold number that resulted in the best bimodal distribution and effectively selected a threshold for the doublet score into the second column of `scrublet_percentile_manual_selection.tsv`. In our case, the best distribution and threshold selection was for 95th percentile variable genes so we enter the number 95 next to our pool:

      |Pool  |  scrublet_Percentile |
      |:-----|:----------------------------|
      |OneK1K_scRNA_Sample1| 95 |

    - If you are not happy with any of the scrublet results, leave the second column of that row empty and use the manual rerun function. The pipeline will not proceed until all pools have a value in the second column.
    - Occasionally, scrublet does not choose an appropriate threshold so it will have to be set manually. Here is an example figure from that situation for "Pool7":
      ![image](https://user-images.githubusercontent.com/44268007/88889203-ed780700-d27e-11ea-9104-60d7015f2510.png)
    - In this situation, you would want to find the percentile level that results in the best bimodal distribution of the simulated doublets and then rerun with different parameters by setting "run_scrublet_manual" to `True` in the configuration yaml file and putting changing the other parameters in the `scrublet_manual` section of the configuration yaml. For this example, the best bimodal distribution of simulated doublets was for the 95th percentile of variable genes:
      ![image](https://user-images.githubusercontent.com/44268007/89266083-9f934280-d674-11ea-9180-21a7020e2b77.png)
    - As you can see, the distribution is still very similar to the previous figure, but the separation between the two distributions is a bit clearer. However, the threshold selected by scrublet still doesn't seem quite right and should probably be closer to ~0.21
    - Therefore, to set a better threshold to select doublets for this pool, you would change the following parameters in the `scrublet_manual` section of the configuration yaml file:
      ```bash
      run_scrublet_manual: True
      scrublet_manual_threshold_pools: [Pool7]
      scrublet_manual_threshold_percentiles: [95]
      scrublet_manual_threshold_thresholds: [0.21]
      ```
    - If you had two pools that you wanted to rerun, say Pool7 and Pool13 but you wanted to use 95 percent variable genes and 0.21 doublet score for Pool7 but 85 percent variable genes and 0.25 doublet score for Pool13, your parameters would look like this:
      ```bash
      run_scrublet_manual: True
      scrublet_manual_threshold_pools: [Pool7,Pool13]
      scrublet_manual_threshold_percentiles: [95,85]
      scrublet_manual_threshold_thresholds: [0.21,0.25]
      ```
      - Then you would run the job with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) commands as before. Be aware that if you use one of the variable gene percentiles originally used (80, 85, 90 or 95), the contents of that directory will be overwritten by this manual step. If you want to keep those files for your records, move them to a new directory.

## Last run
1. Ok, done with the hard part. Now that you have decided that DoubletDetection and scrublet effectively identified doublets for each of your pools, make sure that you have all the rows of the second column in the manual_selections files filled in with appropriate values. Now the pipeline will proceed with the final steps of merging the results, identifying final cell types and producing QC figures. Let's make sure that is what will be run by doing a dry run:
    ```bash
    snakemake \                                                       ## Run snakemake
      --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $SCEQTL_PIPELINE_CONFIG \                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is the output for the dry run with one pool:
    ![image](https://user-images.githubusercontent.com/44268007/88890725-303ade80-d281-11ea-981e-52d6494e44ab.png)

1. Let's take a look at the dag for this last [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) run using the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) command:
    ```bash
    snakemake \                                                       ## Run snakemake
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## Tell snakemake which snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```

    ![image](https://user-images.githubusercontent.com/44268007/88891047-a2abbe80-d281-11ea-8b42-532aab6c3827.png)

    - As you can see, the first jobs that will be run are jobs to check whether the your input is complete, then the results from each of the softwares will be combined into a single tab separated file, the individual IDs will be added for the souporcell results (which just identifies clusters by default but doesn't assign individual IDs to them). Then a few final checks will be done before producing the final QC figures.

1. Let's run the final steps of the pipeline with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) command as before:
    ```bash
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SCEQTL_PIPELINE_SNAKEFILE \                      ## tell snakemake what snakefile to use
        --configfile $SCEQTL_PIPELINE_CONFIG \                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 200 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity image
        --restart-times 2 \                                           ## If the job fails, it will try to rerun this many additional times
        --keep-going \                                                ## If one job fails, keep running independent jobs
        --cluster \                                                   ## Tell snakemake to run these on the cluster
            "qsub -S /bin/bash \                                      ## The cluster command will depend on your system. Our HPC is sge
            -q short.q \                                              ## The name of the queue you want to use. Some of the jobs can take quite some time so you may have to use a longer queue accordingly
            -r yes \                                                  ## Indicates that the job can be rerun
            -pe smp {threads} \                                       ## The number of threads the job will use. This is pulled directly from the snakemake file for each independent job but is defined by the user in the configuration yaml file for each job
            -l tmp_requested={resources.disk_per_thread_gb}G \        ## The amount of disk space that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -l mem_requested={resources.mem_per_thread_gb}G \         ## The amount of memory that will be requested for the job per thread. Again, snakemake pulls the number from the Snakefile but it is defined in the configuration yaml file 
            -e $LOG \                                                 ## The log directory that the cluster errors should be written to
            -o $LOG \                                                 ## The log directory that the cluster output should be written to
            -j y \                                                    ## I like to have the error and output files combined into a single file so I don't have extra
            -V" \                                                     ## Pass everything defined in the current environment to the job
    > $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &                      ## Since I don't want to watch all the output from snakemake appear on my screen for ages, have it write out to a file and tell it to run in the background
    ```

    - The QC figures use [Seurat](https://satijalab.org/seurat/) to merge and process the data from each pool so the amount of memory that will be needed for this step will be dependent on the number of pools in your dataset. Like all other steps, depending on the number indicated for `--restart-times`, this step will rerun with more memory if it fails.

1. Following completion of these last steps, your final directory structure should be similar to the following with the new directories and files highlighted in red:
    <p align="left">
      <img width="460" height="700" src="https://user-images.githubusercontent.com/44268007/88893958-4c8d4a00-d286-11ea-86fa-f8cc246b9d84.png">
    </p>
    <p align="left">
      <img width="460" height="700" src="https://user-images.githubusercontent.com/44268007/88893998-5c0c9300-d286-11ea-98a3-d29e255e13db.png">
    </p>

## Checking the Output
1. Now you should check the assignments of individuals to the clusters identified by souporcell. Those results are located in each pool directory in the `souporcell/genotype_correlations/` directory. Take a look at the `pearson_correlation.png` which should have the pearson correlation between each genotypes from each cluster identified by souporcell and the genotypes of the individuals that were in that pool. Your figure should look similar to:

    ![image](https://user-images.githubusercontent.com/44268007/88897912-32a23600-d28b-11ea-8e2b-9d377d726909.png)
    - As you can see, each individual (x-axis) is highly correlated with one souporcell cluster (y-axis). Double check that this is true for all of your pools as well.
    - The final key used for assigning individuals to clusters is also in this directory: `Genotype_ID_key.txt`. Here are the contents of this file for this pool:

      | Genotype_ID |	Cluster_ID	| Correlation |
      |-------------|:---------------:|:-----------:|
      | 682_683	| 7	| 0.9163030121224692 |
      | 683_684	| 4	| 0.9265455147316569 |
      | 684_685 |	9	| 0.9107843275967489 |
      | 685_686	| 11	| 0.9284317392716154 |
      | 686_687	| 1	| 0.9219102164266239 |
      | 687_688	| 2	| 0.9246182763295034 |
      | 688_689	| 10	| 0.9348958226290542 |
      | 689_690	| 5	| 0.939624737838483 |
      | 690_691	| 0	| 0.9340365996245479 |
      | 691_692	| 8	| 0.9330716692194011 |
      | 692_693	| 3	| 0.9293909880756412 |
      | 693_694	| 6	| 0.9145568800079141 |

    - This file will be used to substitute the souporcell cluster IDs with the individual IDs


1. Next, let's see how many cells were classified as "singlet" and assigned to each individual and how many were classified as "doublets" or "unassigned". You will find a barplot of this data in the `CombinedResults` folder in each Pool directory labeled `DropletType_Assignment_BarPlot.png`. These are the final assignments for each droplet after intersecting the results from all of the softwares.

    <p align="left">
      <img width="700" height="700" src="https://user-images.githubusercontent.com/44268007/89270364-652ca400-d67a-11ea-91e0-ef8bfff7b8a6.png">
    </p>

    - As you can see, for this intersectional method, we identified ~4,000 doublets and ~1,000 singlets per individual. The doublet rate is a bit higher than anticipated (20% instead of 16%) but we wanted to be more conservative with singlet selection for this consortium to remove noise for cell classification (working group 2) and eQTL detection (working group 3). 
    - Please be aware that if you have individuals in a pool that were not genotyped, they will be called doublets. So in pools where not all individuals were genotyped you will see far more doublets than anticipated for the number of droplets that were captured. Here is an example where 15 individuals were pooled together but, due to various reasons, the genotype data was only available for 11 of those individuals, resulting in almost half the droplets being called "doublets":
      <p align="left">
        <img width="700" height="700" src="https://user-images.githubusercontent.com/44268007/89273623-f3a32480-d67e-11ea-902b-678c62086ac6.png">
      </p>
    - Once you calculate that you expect ~3,200 doublets for this capture and ~1,000 cells per individual with 4 individuals who were not genotyped, we expect ~7,200 droplets to be classified as doublets.

    - If you find that the results in this figure are unanticipated (ie you have far more or far fewer singlets or doublets than expected), that would be a really good indication that either there is something strange about this pool (ie most droplets didn't contain cells) or that one or more of the softwares need to be rerun with different parameters. You can reach out to us by opening an issue if you find that this is the case and we can troubleshoot with you.

1. Now let's check the contents of the `QC_figures` directory. As you can see, there are a number of files and figures have been generated. The single cell counts have been stored in a Seurat object and saved at various stages of processing:
    - `seurat_object_all_pools_all_barcodes_all_metadata.rds` has all the droplets from all pools and also has each of the software assignments in the `meta.data` slot. The `meta.data` slot of the seurat object has all the droplets as rows and the following columns:
      - orig.ident: Name for the project. This will be "SeuratProject" by default
      - nCount_RNA: nUMIs per cell
      - nFeature_RNA: Number of genes per cell
      - Barcode: Original barcode ID; Note that this will be different from the rownames as seurat automatically changes the barcode names when multiple pools are merged together so that there are no issues with replicate barcode names across pools
      - demuxlet_nSNP: The number of SNPs used for each droplet to determine the cell assignment for demuxlet
      - demuxlet_DropletType: The droplet type assignment from demuxlet (singlet, doublet, unassigned)
      - demuxlet_Assignment: The droplet individual assignment (individual ID, doublet or unassigned)
      - demuxlet_SingletLLK: The log likelihood for the best singlet assignment from demuxlet
      - demuxlet_DoulbetLLK: The log likelihood for the best doublet assignment from demuxlet
      - demuxlet_DiffLLK: The difference of the singlet and doublet log likelihoods demuxlet (this ratio is used to call whether a droplet is a singlet or a doublet)           
      - souporcell_DropletType: The droplet type assignment from souporcell (singlet, doublet, unassigned)
      - souporcell_Assignment: The droplet individual assignment from souporcell (individual ID, doublet or unassigned)
      - souporcell_LogProbSinglet: The log probability of the best singlet assignment from souporcell
      - souporcell_LogProbDoublet: The log probability that the droplet is a doublet from souporcell
      - scrublet_DropletType: The droplet type assignment from scrublet (singlet, doublet, unassigned)
      - scrublet_Scores: The scrublet doublet scores
      - scds_score: The doublet score assigned by scds
      - scds_DropletType: The droplet type assignment from scds  (singlet, doublet, unassigned)
      - DoubletDetection_DropletType: The droplet type assignment from DoubletDetection (singlet, doublet, unassigned)
      - Pool: Pool name that droplet was collected in

    - `seurat_object_all_pools_all_barcodes_final_assignments.rds` has all the droplets from all pools and includes some metadata including the final droplet types and cell assignments from the intersectional method
      - orig.ident: Name for the project. This will be "SeuratProject" by default
      - nCount_RNA: nUMIs per cell
      - nFeature_RNA: Number of genes per cell
      - Barcode: Original barcode ID; Note that this will be different from the rownames as seurat automatically changes the barcode names when multiple pools are merged together so that there are no issues with replicate barcode names across pools
      - Assignment: The droplet individual assignment from the intersectional method (individual ID, doublet or unassigned)
      - DropletType: The droplet type assignment from the intersectional method (singlet, doublet or unassigned)
      - Pool: Pool name that droplet was collected in

    -  `seurat_object_all_pools_singlet_barcodes_final_assignments.rds` only contains singlets as identified with the intersectional method file and has the same metadata as the last object as well as mitochondrial and ribosomal percent
       - orig.ident: Name for the project. This will be "SeuratProject" by default
       - nCount_RNA: nUMIs per cell
       - nFeature_RNA: Number of genes per cell
       - Barcode: Original barcode ID; Note that this will be different from the rownames as seurat automatically changes the barcode names when multiple pools are merged together so that there are no issues with replicate barcode names across pools
       - Assignment: The droplet individual assignment from the intersectional method (individual ID, doublet or unassigned)
       - DropletType: The droplet type assignment from the intersectional method (singlet, doublet or unassigned)
       - Pool: Pool name that droplet was collected in
       - percent.mt: Percent of genes that are mitochondrial per droplet
       - percent.rb: Percent of genes that are ribosomal per droplet
A number of QC figures of the singlet droplets have also been produced. These can be used to discuss possible QC thresholds with the WG1 and before final QC filtering. Let's move to the [QC Filtering Page](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering) to discuss the figures produced and next next steps for additional QC filtering.

# Common Errors and How to Fix Them
1. **I am getting an error that says that the file doesn't exist but when I type `ll /path/to/file`, it is there.**

    This error will occur if the directory or parent directory to the file has not been exported to the $SINGULARITY_BINDPATH. Please check that you have indeed exported a parent directory to the file to the $SINGULARITY_BINDPATH

1. **Snakemake is telling me that my directory cannot be locked:**

    ```bash
    Building DAG of jobs...
    Error: Directory cannot be locked. Please make sure that no other Snakemake process is trying to create the same files in the following directory:
    /path/to/directory
    If you are sure that no other instances of snakemake are running on this directory, the remaining lock was likely caused by a kill signal or a power loss. It can be removed with the --unlock argument.
    ```

    This error will occur for one of two reasons:
    - If you still have jobs running. Snakemake won't allow you to start more than one instance at a time. This is to ensure that it doesn't start the same job more than once since it depends on the file outputs to identify what has been run. 
    - One of the jobs failed without providing an exit code for snakemake. If you check your jobs that are running on the cluster and see that there are no snakemake jobs, you can unlock the directory by running the same command with `--unlock`. This will unlock the directory and then you can run the snakemake command.
      - On our HPC, this happens often for popscle-pileup and results in a core dump file. If you find the same on your system, you may need to increase the memory allotment in the configuration yaml


1. **I am getting an error from the popscle_pileup step telling me that my chromosome ordering is different in my vcf and my bam:**
    ```
    FATAL ERROR - 
    [E:int32_t cmdCramDscPileup(int32_t, char**)] Your VCF/BCF files and SAM/BAM/CRAM files have different ordering of chromosomes. 
    SAM/BAM/CRAM file has 19 before 2, but VCF/BCF file has 19 after 2
    ```

1. **Some of my rules are running fine but DoubletDetection and scrublet are returning core dumps and segmentation faults, I don't know what to do?**
    - We have found that there are some environment variables that need to be set for OpenBLAS when running from snakemake built in conda. You can set these variables by running the following code in your terminal before executing your snakemake command:
      ```bash
      export OMP_NUM_THREADS=1
      export USE_SIMPLE_THREADED_LEVEL3= 1
      ```

1. **I am receiving an error from snakemake about `PuLP` and `coincbc`:**
    ```bash
    WorkflowError:
    You need to install at least one LP solver compatible with PuLP (e.g. coincbc). See https://coin-or.github.io/pulp for details. Alternatively, run Snakemake with --scheduler greedy.
    ```
    but I have both PuLP and coincbc installed and when I run with `--scheduler greedy`, it doesn't work.
    - We have noticed this issue with snakmake version 5.25.0. PuLP was introduced in snakemake version 5.23.0 so you can try to install an earlier version of snakemake in order to omit this error. 
    - You can also try using `drmaa` by installing it and using `--drmaa` in place of your `--cluster` option and remove the "qsub" or equivalent portion of the command




