# References 

## Fasta Reference
### hg19
A genome fasta can be obtained from [ENSEMBL](http://asia.ensembl.org/info/data/ftp/index.html). You may have to check for the most current version of the reference.

```
rsync -av rsync://ftp.ensembl.org/ensembl/pub/grch37/current/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.dna.chromosome.* .

zcat Homo_sapiens.GRCh37.dna.chromosome.* >> genome.fa
```

### hg38
A genome fasta can be obtained from [ENSEMBL](http://asia.ensembl.org/info/data/ftp/index.html).  Following is an example for the most recent release - release 100 - as of 30 July, 2020. You will have to substitute the release number with the most updated release for the most current genome version.

```
rsync -av rsync://ftp.ensembl.org/ensembl/pub/release-100/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.* .

zcat Homo_sapiens.GRCh38.dna.chromosome.* >> genome.fa
```


## Exon Locations bed 
A bed of exon locations can be obtained from UCSC genome browser with the following steps:
* Go the the [UCSC Table Browser](https://genome.ucsc.edu/cgi-bin/hgTables?hgsid=865858089_Lmu1LHqwcjfSIKykY7g0YNZ7HIgq&clade=mammal&org=Human&db=hg38&hgta_group=genes&hgta_track=knownGene&hgta_table=0&hgta_regionType=genome&position=chrX%3A15%2C560%2C138-15%2C602%2C945&hgta_outputType=primaryTable&hgta_outFileName=)
* Make sure that the following are correctly filled in:
  * clade: Mammal
  * genome: Human
  * assembly: hg38
  * group: Genes and Gene Predictions
  * track: GENCODE v32
  * table: knownGene
  * output format: BED - browser extensible data
  * output file: fill in with name you want the file to have
* Press "get output"
* On the next page make sure you click "Exons plus"
  * Make sure that the box is filled in with **0 bases at each end**
* Click "get BED"
* You now have a bed of all exon locations on hg38 according to the GENVODE v32


# Submission Examples
The submission command for snakemake is dependent on the cluster infrastructure so here are a few examples submission commands to help get you started. If you find a different submission works on your cluster and you think it could help others, feel free to send it to us so that we can add it here (either open an [issue]() or email d.neavin @ garvan.org.au directly)

## SGE Example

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

## SLURM Examples

  ```bash
    nohup \
      snakemake \
       --snakefile $IMPUTATION_SNAKEFILE \
       --configfile $IMPUTATION_CONFIG \
       --rerun-incomplete \
       --jobs 48 \
       --use-singularity \
       --restart-times 2 \
       --keep-going \
       --cluster \
         "sbatch \
         --qos debug \
         -N 1 \
         --ntasks 1 \
         --cpus-per-task 48 \
         -o $LOG/%{rule}.out \
         --export ALL" \
       > $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &
    ```
  Another SLURM example where file latency causes issues with snakemakes ability to detect if a job is completed (note the `--latency-wait` parameter):

    ```bash
      nohup 
        snakemake \
        --snakefile $IMPUTATION_SNAKEFILE \
        --configfile $IMPUTATION_CONFIG \
        --rerun-incomplete \
        --jobs 1 \
        --use-singularity \
        --restart-times 2 \
        --keep-going \
	--latency-wait 30 \
        --cluster \
	  "sbatch \
	  --qos regular \
	  -N {threads} \
	  --mem={resources.mem_per_thread_gb}G \
	  --tmp={resources.disk_per_thread_gb}G \
	  -o $LOG/{rule}.out \
	  --export ALL \
	  --time=05:59:59" \
	> $LOG/nohup_`date +%Y-%m-%d.%H:%M:%S`.log &


