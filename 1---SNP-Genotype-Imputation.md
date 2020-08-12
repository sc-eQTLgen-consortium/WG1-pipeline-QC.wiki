- Instructions for SNP genotype imputation here
- Include information on pre-filtering and QC
- Include information on filtering post-filtering

# Background and Introduction
In preparation for sceQTL detection as part of the sceQTL-Gen consortium, we want to ensure that all the genotypes have been imputed using the same reference, imputation method and processing steps. The imputed SNP genotypes will also be needed for demultiplexing and doublet removal. To that end, we have put together instructions for processing and imputing SNP genotype data using the [Michigan Imputation Server](https://imputationserver.sph.umich.edu/index.html#!) using the HRC (Version r1.1 2016) reference panel.


# Required Input
- SNP genotype vcf (on hg38 or hg19)
- fam file
  - Important for comparing reported sexes with SNP-genotype predicted sexes
  - Within-family ID must be the same IDs that are used in the vcf file
  - Contains following columns white-spaced separated without column names in [plink](https://www.cog-genomics.org/plink2/formats#fam) format
    - Family ID ('FID')
    - Within-family ID ('IID'; cannot be '0')
    - Within-family ID of father ('0' if father isn't in dataset)
    - Within-family ID of mother ('0' if mother isn't in dataset)
    - Sex code ('1' = male, '2' = female, '0' = unknown)
    - Phenotype value ('1' = control, '2' = case, '-9'/'0'/non-numeric = missing data if case/control)

# Required Software


# SNP Genotype Preprocessing


# Imputing on Michigan Imputation Server
 - If Array build on hg38, use hg38 if arrary build on hg19, indicate hg19
   - If array is on hg38, MIS will liftover to hg19 to match the reference panel
   - The final output will be on hg19 and will need to liftover to hg38 post imputation

# Quality Control Post Imputation


# Filtering for Demultiplexing and Doublet Removal
The [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#required-input) step requires a SNP genotype vcf that has been filtered for SNPs with minor allele frequency (MAF) >= 0.05 and SNPs that overlap known exon locations.
* A bed file containing exons can be obtained from UCSC or another resource. Instructions for getting the bed from UCSC are in the [Additional Resources](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/Additional-Resources#exon-locations-bed) tab
* bcftools can be used to filter based on the above criteria:

    ```bash
    bcftools filter \
        --include 'MAF>=0.05' \               ## Filter by SNPs that have MAF >= 0.05
        --regions-file exons_locations.bed \  ## bed file with exon locations
        --skip-indels \                       ## Remove indels
        --max-alleles 2 \                     ## Limit the SNPs to be biallelic
        --min-alleles 2 \                     ## Limit the SNPs to be biallelic
        -O v \                                ## Output a vcf
        --output MAF0.05_exons.vcf \          ## Output a file
        input.vcf.gz                          ## Input file
    ```
