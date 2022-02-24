# Please note that the documentation is being moved to [Read the Docs](https://wg1-pipeline-qc.readthedocs.io/en/latest/). The documentation there is currently the same as the documentation here on the wiki. The documention here will be removed upon the next release of the pipeline.


<img src="https://user-images.githubusercontent.com/44268007/89252548-35b96f80-d659-11ea-97e9-4b4176df5f08.png" width="300" height="140" />

The purpose of this repository is to provide references and instructions for preparation of data for the sceQTL-Gen Consortium. Please note that you can run this pipeline in parallel to the [Working Group 2 (Cell Classification)](https://github.com/sc-eQTLgen-consortium/WG2-pipeline-classification) pipeline both of which will be used for [Working Group 3 (eQTL Detection)](https://github.com/sc-eQTLgen-consortium/WG3-pipeline-QTL).

There are four major steps that this group is addressing with data preprocessing:
1. The first step is to [impute the SNP genotypes](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/1---SNP-Genotype-Imputation). This will be used for demultiplexing and for eQTL detection.
1. The second step is to [demultiplex and identify doublets](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal). This will allow droplets containing single cells to be assigned to an individual and droplets that contain two cells to be removed.
1. The third step is to [analyze the quality metrics](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering) of the data. These data and results should be fully discussed with members of WG1 too choose effective thresholds for each dataset
1. The last step is the [final data preparation](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/4-Data-Preparation-for-sceQTL-Gen-WG2) for WG2 to conduct cell classification

If you have any questions or issues, feel free to open an [issue](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/issues) or directly email Drew Neavin (d.neavin @ garvan.org.au)