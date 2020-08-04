- Instructions for SNP genotype imputation here
- Include information on pre-filtering and QC
- Include information on filtering post-filtering

# SNP Genotype Preprocessing


# Imputing on Michigan Imputation Server


# Quality Control Post Imputation


# Filtering for Demultiplexing and Doublet Removal
The [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#required-input) step requires a SNP genotype vcf that has been filtered for SNPs with minor allele frequency (MAF) >= 0.05 and SNPs that overlap known exon locations
* A bed file containing exons can be obtained from UCSC or another resource. Instructions for getting the bed from UCSC are in the [Additional Resources](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#exon-locations-bed) tab
1. Let's first filter for SNPs that are common (MAF >= 0.05) using bcftools:

    ```bash
    ##### Filter the Imputed SNP Genotype by Minor Allele Frequency (MAF) #####
    bcftools filter \
        --include 'MAF>=0.05' \               ## Filter by SNPs that have MAF >= 0.05
        -O v \                                ## Output a vcf
        --output MAF0.05.vcf input.vcf.gz     ## Output a file named "MAF0.05.vcf" and use "input.vcf.gz" as the input file
    ```
1. Next we can filter for SNPs that overlap known exons and remove indels using vcftools:
    ```
    vcftools \
         --vcf MAF0.05.vcf \                  ## Use the vcf filtered in the last step as the input for exon 
         --max-alleles 2 \                    ## Use just locations that have 2 alleles
         --remove-indels \                    ## Keep just SNPs, no indels
         --bed exons_locations.bed \          ## bed file with exon locations 
         --recode \                           ## Write out a new file that has been filtered with the indicated parameters
         --recode-INFO-all \                  ## Keep all of the INFO fields from the original vcf
         --out MAF0.05.ExonFiltered.vcf       ## Output filename
    ```