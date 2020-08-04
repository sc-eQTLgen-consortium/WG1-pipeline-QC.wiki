# Background and Introduction
In order to enable consistency for QC of the datasets used for the sceQTL-Gen Consortium, demultiplexing and doublet detection has been built into a snakemake pipeline leveraging [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) environments to maintain consistency across different compute structures. We identified five softwares to use for the sceQTL-Gen Consortium by testing the combination of 10 demultiplexing and doublet detection softwares with multiple intersectional methods (manuscript in process). The five softwares include two SNP-based demultiplexing and doublet detection softwares:

- [popscle-demuxlet](https://github.com/statgen/popscle/wiki)
- [souporcell](https://github.com/wheaton5/souporcell)

and three transcriptome-based doublet detection softwares:
- [DoubletDetection](https://github.com/JonathanShor/DoubletDetection)
- [scds](https://github.com/kostkalab/scds)
- [scrublet](https://github.com/AllonKleinLab/scrublet)

The complete pipeline was built in Snakemake in order to provide reproducibility across labs and users with [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) buckets to enable consistency in softwares across systems. Most of the softwares (popscle-demuxlet, souporcell and scds) run without need for any user interaction besides providing input files. However, both DoubletDetection and scrublet require users to check that the thresholding used is effective for the data. Therefore, the pipeline has been built to stop and only run certain jobs after users have provided input in the provided text files for each pool they are demultiplexing. Below are the instructions for running the demultiplexing and doublet detection software.

# Required Input
_Please note that all data must be aligned to hg38 per sceQTL-Gen Consortium Guidelines_
1. **hg38 fasta reference**
    - An hg38 fasta reference can be obtained from ENSEMBL. Instructions on how to download a fasta reference from ENSEMBL are available on the [Additional References](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#fasta-reference) tab.
1. **Sample Table file that has Pools in the first column and the number of individuals per pool in the second column**
    - An example is provided in this github repository labled `SampleSheet_example.txt`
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
    - Imputed and prepared per consortium guidelines on the last tab: [SNP Genotype Imputation](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation)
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
     We make the following assumptions when finding files:
     - The names of the pool directories are the same as those input into the Sample Table **or** the names of the pools in the Sample Table are contained somewhere within the name of the pool directories that contain the bam and matrix files
     - There is only one bam file within the Pool directory
     - The files to be used are in a directory that contains the word "filtered" in the name

1. **Directory containing files with individuals in each pool**
    - Directory should contain a file for each pool that has the ID of each individual that matches the ID used in the reference genotypes vcf
    - The individuals should be separated by a new line
    - No header
    - Assumed that the file name contains the pool name somewhere within it

1. **Github Repository**
    - You will also need the pipeline and additional files in this github repository. It can be cloned with:
    ```bash
    git clone https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC.git
    ```

1. **Singularity Bucket**
    - You will also need the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image (has all softwares needed for the pipeline installed for consistency across different systems). Unfortunately, [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) images are too large to keep on github so you will have to download it from Singularity Hub with 
    ```
    singularity pull shub://sc-eQTLgen-consortium/WG1-pipeline-QC:wgpipeline
    ```

    - Most HPCs have [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) installed so you should be able to run [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) buckets without any issue. If you are unsure, try running `singularity --help`. If [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) is not installed on your HPC, reach out to your system administrators and see if they can install it. Otherwise, feel free to open an issue and we can find another solution.

1. **Install Snakemake**
    - Lastly, you will need to install [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). This pipeline was built with v5.14.0 but should be compatible with most [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) versions.
    - Instructions for installing [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) can be found on their [website](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)




# Running the Pipeline
Phew, ok, now that you have prepared all of the inputs, downloaded all the materials and installed the software, you are ready to run the pipeline. All of the steps for running the softwares used for demultiplexing and doublet detection for this pipeline have been built into a [snakemake](https://snakemake.readthedocs.io/en/stable/) infrastructure using softwares installed in a [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) bucket. Once all the softwares have run, the pipeline will also run steps to merge the results together, assign final droplet types and provide QC figures for selecting final thresholding. 

Ideally you would just run the pipeline and it would output all of those results. However, there are two softwares that require user input in order to ensure that the thresholds are adequate. If the thresholds are not well chosen by the software, you will have to rerun those steps before moving on. This has been built into the pipeline by ensuring that it will not move forward with merging results from multiple softwares until you have confirmed that the outputs look sufficient. We will provide examples of pools that are adequate to move forward as well as examples of pools that need further testing and thresholding before moving forward in the instructions below.

1. The first step is to copy the sceQTL-Gen-Demultiplex.yaml from the github directory to a working directory.
    - [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) uses the contents of this file for running all the steps of the pipeline
1. Then you will need to edit the contents of this file to reflect the file locations on your system
    - This file has all the possible parameters that you could change for the pipeline. However, most of the parameters shouldn't require editing so we have organized them into 4 main categories:
      - File locations on your system that require your input
      - Parameters that more often need to be edited but are not required to be changed
      - Parameters that will need to be changed if manual rerun of the two softwares that require user monitoring is needed
      - Parameters that usually do not need to be edited for each of the softwares
    - Within each of these categories, we also have separated the arguments for each software into separate sections for clarity

1. After you have provided the correct file locations, you are ready to run the pipeline
1. Since all of the steps are being run in the [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) image, we need to make sure that it can find all the files that it needs to run each command. By default, [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) will mount the current working directory and all downstream directories. Therefore, if there are any files (ie bam files or pipeline files) that are not below your current directory, you have to give [Singularity](https://singularity.lbl.gov/archive/docs/v2-2/index.html) a parent directory to look in. By default, I always mount my parent directory so I won't have any issues. This can be done with the following command:
    ```
    export SINGULARITY_BINDPATH="/path/to/directory,/another/path/to/directory:/mnt"
    ```

1. Before running [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html), let's define some variables that will make it easier to run and cleaner.
    - Let's define a variable, `$SNAKEFILE` which is the location of the snakefile which is in the cloned github repository:
    ```
    SNAKEFILE=/path/to/WG1-pipeline-QC/Snakefile
    ```
    - Let's also define a variable for the location of the edited configuration yaml:
    ```
    CONFIG=/path/to/edited/sceQTL-Gen_Demultiplex.yaml
    ```
    - Finally, let's define a location that we would like to keep the cluster log outputs and make the directory
    ```
    LOG=/path/to/cluster/log/outputs
    mkdir -p $LOG
    ```

1. Finally, we can run [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html). First let's do a "dry run".  This will allow [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) to check all our files and tell us which jobs it will run:
    ```
    snakemake \                                                       ## Run snakemake
      --snakefile $SNAKEFILE \                                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $CONFIG \                                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is an example dryrun output for one pool:
    ![image](https://user-images.githubusercontent.com/44268007/88874676-c7426f00-d25e-11ea-95d0-fde7bc26f866.png)
      - Note that the jobs: "all", "make_DoubletDetection_selection_df" and "make_scrublet_selection_df" will only run one count regardless of the number of Pools that you have but all other jobs will run the count number of pools that are being demultiplexed (ie if 4 pools are being demultiplexed, then the count should be 4)

1. We can also create a directed acyclic graph (dag) showing each of the jobs that will be run and their dependency on one another:
    ```
    snakemake \                                                       ## Run snakemake
        --snakefile $SNAKEFILE \                                      ## Tell snakemake which snakefile to use
        --configfile $CONFIG \                                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```
    - Here's an example of a dag for the above dry run
    ![image](https://user-images.githubusercontent.com/44268007/88876302-2190ff00-d262-11ea-9a79-61448064b101.png)
    - The name of the pool we are using in this example is "OneK1K_scRNA_Sample1"
    - As you can see, the jobs for each of the softwares are independent of one another but dependent on jobs

1. Next we can actually submit the pipeline so that each of the jobs are run. I don't recommend running this pipeline locally because because it will require many parallel jobs, some of which could use upwards of 250GB of memory. Therefore, you can ask [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) to run each independent job as a separate cluster submission with the following code (or some variation of it depending on your system):  
    ```
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SNAKEFILE \                                      ## tell snakemake what snakefile to use
        --configfile $CONFIG \                                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 200 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity bucket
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
      - The pipeline has been setup to use more memory which is increased linearly with each rerun. This has been done so that the user does not have to manually increase and manually rerun when a job fails. Therefore, if the user has indicated that 20GB should be used with 1 thread, that amount will be used for the first run and if it fails, 40GB with 1 thread would be used, then 60GB.
      - You can also use `--resources` as another parameter to constrain the maximum amount of resources that will be used so it won't try to use more than a total amount of memory across all the jobs. The addition of this parameter would look something like this:
      ```
      --resources mem_mb=500000                                       ## If you have 10 jobs that are trying to use 100GB each, only 5 of them will be run at a time
      ```
      - There are many additional parameters that can be used by [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) which can be found on their [website](https://snakemake.readthedocs.io/en/stable/executing/cli.html)
      - Souporcell and popscle can take up to a day or so to run. Popscle-pileup (the step before using demuxlet) also uses a huge amount of resources and will fail if it doesn't have enough memory. However remember that if you use the `--restart-times` option, this will enable it to restart automatically with more memory.

1. Once those jobs have finished running you should have a data structure similar to this:
    - There should be one manual_selections folder and one folder for each of the pools with subdirectories for each of the softwares.

    ![image](https://user-images.githubusercontent.com/44268007/88882473-33c66980-d271-11ea-9e92-c7bf07df9638.png)

1. Now we can run the next steps of the pipeline: DoubletDetection and Scrublet. These two softwares requires that the user look at the output and decide if the thresholding is reasonable. Scrublet is sensitive to which percentile of variable genes are used for simulating and identifying doublets so, by default, we run scrublet for each pool with 4 different percentile variable genes: 80, 85, 90 and 95. Let's take a look at the jobs that will be run with a "dry run" using the same code as before:
    ```
    snakemake \                                                       ## Run snakemake
      --snakefile $SNAKEFILE \                                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $CONFIG \                                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is the output for the dry run with one pool:
    ![image](https://user-images.githubusercontent.com/44268007/88883136-b6035d80-d272-11ea-8dcb-c16303b7595c.png)
    - As you can see, there is 1 job that will be run for DoubletDetection and 4 that will be run for scrublet

1. Let's take a look at the dag using the same code as before:
    ```
    snakemake \                                                       ## Run snakemake
        --snakefile $SNAKEFILE \                                      ## Tell snakemake which snakefile to use
        --configfile $CONFIG \                                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```
    - Here is the dag for the one pool that we already ran the first set of jobs for:
    ![image](https://user-images.githubusercontent.com/44268007/88884838-8e15f900-d276-11ea-9c1a-4ca89fbc6e83.png)
    - As you can see, snakemake uses dashed lines for the jobs that are completed and solid lines for the jobs that still have to be run 

1. Now let's run those jobs: the 1 DoubletDetection job and the 4 scrublet jobs using the same code as before:
    ```
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SNAKEFILE \                                      ## tell snakemake what snakefile to use
        --configfile $CONFIG \                                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 200 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity bucket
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

1. These jobs should not take as many resources or as long as the previous jobs so they should be done in a matter of hours. When they have completed, the data structure in your output directory should be similar to the following example with just one pool. The new directories and files are highlighted in red:
    ![image](https://user-images.githubusercontent.com/44268007/88886063-de8e5600-d278-11ea-853b-a41a2579630d.png)

1. Now comes the manual part of the pipeline. Let's start with the doublet detection output. Take a look at the "convergence_test.pdf" in the DoubletDetection folder in each Pool directory. Ideally, the doublet number predicted should converge toward a common number similar to the figure below:

    ![image](https://user-images.githubusercontent.com/44268007/88886500-c539d980-d279-11ea-82e9-d6bb63ad856f.png)
    
    - In order to indicate whether the pool passed or failed your manual inspection, go to the "DoubletDetection_manual_selection.tsv" located in `outdir/manual_selections/DoubletDetection`. This is a tab separated file that has the pools in the first column and a second column header to indicate whether or not the sample passed or failed the manual inspection. Type "PASS" next to the pools that passed and "FAIL" next to the pools that failed the manual inspection. The pipeline will not proceed until all samples are indicated as "PASS"
    - In the event that this figure does not appear to reach convergence, you will have to manually rerun DoubletDetection by changing "run_DoubletDetection_manual" to True in the "DoubletDetection_manual" section of the configuration and altering the other parameters in this section. Please note that you have to indicate the pools that need to be rerun in this section as well. Then you would run the job with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) commands as before. Be aware that the files in the DoubletDetection directly will be overwritten by running this manual step.

1. Next let's check the scrublet results to see if the thresholding was well chosen. Take a look at the "doublet_score_histogram.png" in each of the scrublet directories in each of the pool directories. You want to see that the threshold that was automatically selected nicely separates a bimodal distribution like below:

    ![image](https://user-images.githubusercontent.com/44268007/88887847-5f028600-d27c-11ea-8552-723bdf7ae187.png)
    - In order to identify which scrublet results should be used for downstream analyses, you need to decide which percentile variable gene threshold resulted in the  best simulated doublet bimodal distribution with an effectively set threshold. Enter that number (ie 90) into the second column of the tab separated file in `outdir/manual_selections/scrublet/scrublet_percentile_manual_selection.tsv` next to that pool. If you are not happy with any of the scrublet results, leave the second column of that row empty and use the manual rerun function. The pipeline will not proceed until all pools have a value in the second column.
    - Occasionally, scrublet does not choose an appropriate threshold so it will have to be set manually. Here is an example figure from that situation:
      ![image](https://user-images.githubusercontent.com/44268007/88889203-ed780700-d27e-11ea-9104-60d7015f2510.png)
    - In this situation, you would want to find the percentile level that results in the best bimodal distribution of the simulated doublets and then rerun with different parameters by setting "run_scrublet_manual" to True in the "scrublet_manual" section and putting that pool name in the list of pools to rerun in the "scrublet_manual_threshold_pools" parameter and directly selecting the threshold location in the "scrublet_manual_threshold_thresholds". Then you would run the job with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) commands as before. Be aware that if you use one of the variable gene percentiles originally used, the contents of that directory will be overwritten by this manual step.

1. Ok, done with the hard part. Now that you have decided whether DoubletDetection and scrublet effectively identified doublets for each of your pools, make sure that you have all the rows of the second column in the manual_selections files filled in with appropriate values. Now the pipeline will proceed with the final steps of merging the results, identifying final cell types and producing QC figures. Let's make sure that is what will be run by doing a dry run:
    ```
    snakemake \                                                       ## Run snakemake
      --snakefile $SNAKEFILE \                                        ## Tell snakemake which snakefile to use (defined above)
      --configfile $CONFIG \                                          ## Tell snakemake which configuration yaml file to use (defined above)
      --dryrun                                                        ## Do a "dryrun" so don't submit any jobs but tell me what you would run 
      --reason                                                        ## Tell me why you want to run the each job
    ```
    - Here is the output for the dry run with one pool:
    ![image](https://user-images.githubusercontent.com/44268007/88890725-303ade80-d281-11ea-981e-52d6494e44ab.png)

1. Let's take a look at the dag for this last [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) run using the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) command:
    ```
    snakemake \                                                       ## Run snakemake
        --snakefile $SNAKEFILE \                                      ## Tell snakemake which snakefile to use
        --configfile $CONFIG \                                        ## use the configuration yaml file that you edited
        --dag | \                                                     ## Make a directed acyclic graph
        dot -Tsvg \                                                   ## Dot from Graphviz provides visualization
            > dag.svg                                                 ## Write out to a file name dag.svg
    ```

    ![image](https://user-images.githubusercontent.com/44268007/88891047-a2abbe80-d281-11ea-8b42-532aab6c3827.png)

    - As you can see, the first jobs that will be run are jobs to check whether the your input is complete, then the results from each of the softwares will be combined into a single tab separated file, the individual IDs will be added for the souporcell results (which just identifies clusters by default but doesn't assign individual IDs to them). Then a few final checks will be done before producing the final QC figures.

1. Let's run the final steps of the pipeline with the same [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html) command as before:
    ```
    nohup \                                                           ## this will allow snakmake to run in the background, monitoring the jobs that are submitted to the cluster even after you are no longer monitoring the job
      snakemake \                                                     ## the snakemake command
        --snakefile $SNAKEFILE \                                      ## tell snakemake what snakefile to use
        --configfile $CONFIG \                                        ## tell snakemake where the configuration yaml is (defined above)
        --rerun-incomplete \                                          ## If a job didn't fully complete running from a previous run, it will rerun it
        --jobs 200 \                                                  ## The maximum number of jobs to run in parallel
        --use-singularity \                                           ## Tell snakemake that you will be using a singularity bucket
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

    - The QC figures use [Seurat](https://satijalab.org/seurat/) to merge and process the data so the amount of memory that will be needed for this step will be dependent on the number of pools you use but like all other steps, this will rerun if it fails with more memory, linear to the number of rerun attempts. The f

1. Following completion of these last steps, your final directory structure should be similar to the following with the new directories and file highlighted in red:
    <p align="left">
      <img width="460" height="700" src="https://user-images.githubusercontent.com/44268007/88893958-4c8d4a00-d286-11ea-86fa-f8cc246b9d84.png">
    </p>
    <p align="left">
      <img width="460" height="700" src="https://user-images.githubusercontent.com/44268007/88893998-5c0c9300-d286-11ea-98a3-d29e255e13db.png">
    </p>

1. Now you should check the assignments of individuals to the clusters identified by souporcell. Those results are located in each pool directory in the `souporcell/genotype_correlations/` directory. Take a look at the `pearson_correlation.png` which should have the pearson correlation between each cluster identified by souporcell and the individuals individuals that were in that pool. Your figure should look similar to:

    ![image](https://user-images.githubusercontent.com/44268007/88897912-32a23600-d28b-11ea-8e2b-9d377d726909.png)
    - As you can see, each individual (x-axis) is highly correlated with one souporcell cluster (y-axis). Double check that this is true for all of your pools as well.
    - The final key used for assigning individuals to clusters is also in this directory: `Genotype_ID_key.txt`



    - As you can see, in the `QC_figures` directory, a number of files and figures have been generated. The single cell counts have been stored in a seurat object and saved at various stages of processing:
       - `seurat_object_all_pools_all_barcodes_all_metadata.rds` has all the droplets from all pools and includes all the metadata including all the results from `CombinedDropletAssignments_w_genotypeIDs.tsv` from the `CombinedResults` directory in each pool
      - `seurat_object_all_pools_all_barcodes_final_assignments.rds` has all the droplets from all pools and includes just the final droplet types and cell assignments as they are in the `Final_Assignments_demultiplexing_doublets.txt` from the `CombinedResults` directory in each pool
      -  `seurat_object_all_pools_singlet_barcodes_final_assignments.rds` only contains singlets as identified in the `Final_Assignments_demultiplexing_doublets.txt` has that information in the metadata slot of the seurat object.

    - A number of QC figures of the singlet droplets have also been produced. These can be used to discuss possible QC thresholds with the WG1 and before final QC filtering. Let's move to the [QC Filtering Page](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering) to discuss the figures produced and next next steps for additional QC filtering.
