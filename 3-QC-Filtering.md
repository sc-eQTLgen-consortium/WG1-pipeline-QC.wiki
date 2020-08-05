# QC Figures

In the last step ([Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal)), you identified droplets that contained a single cell and assigned them to the correct individual. Next, we will use typical scRNA-seq QC metrics to assess the quality of those singlets and remove cells that don't pass those QC thresholds. For clarity, in the ([Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal) example we used just one pool. To look at the QC metrics figures, we will be using the results from two pools so we can easily see a comparison between the two pools. The QC metrics that the pipeline provides figures for by default are:
   1. Mitochondrial percent
   1. Ribosomal percent
   1. Number UMIs
   1. Number features

You will see three violin plots for each of these QC metrics. These have the pools on the x-axis and the QC metric on the y-axis. 
- One of the plots are just the violin plots:

  | ![](https://user-images.githubusercontent.com/44268007/89234171-85347700-d62a-11ea-9d56-f1335eb4d126.png)| ![](https://user-images.githubusercontent.com/44268007/89234276-cd539980-d62a-11ea-9a36-192b64131a7f.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89235309-199fd900-d62d-11ea-9b45-bb43692d7227.png) | ![](https://user-images.githubusercontent.com/44268007/89235400-3dfbb580-d62d-11ea-9207-f283fa0415b3.png)


- One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for **all the pools together**. This will be useful to discuss the possibility of using a single filtering threshold across all pools:
  | ![](https://user-images.githubusercontent.com/44268007/89236470-ca0edc80-d62f-11ea-9e1a-684e14139783.png)| ![](https://user-images.githubusercontent.com/44268007/89236475-ce3afa00-d62f-11ea-8a9b-ff5ed7b327e3.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89236397-9a5fd480-d62f-11ea-9a35-2a37c779dfaf.png) | ![](https://user-images.githubusercontent.com/44268007/89236362-81572380-d62f-11ea-82cc-a24959fddbf2.png)


- One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for **each pool separately**. This will be helpful to demonstrate possible pool-specific QC metrics and will be helpful in trying to decide if the pools shoudld each be filtered with a different threshold or if a common filtering threshold can be used for all the pools:
  | ![](https://user-images.githubusercontent.com/44268007/89235743-f32e6d80-d62d-11ea-9c27-b95a8667080f.png)| ![](https://user-images.githubusercontent.com/44268007/89235781-03464d00-d62e-11ea-806b-3fe43fa673ab.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89243036-182cdb80-d642-11ea-9099-59c514085b8b.png) | ![](https://user-images.githubusercontent.com/44268007/89243057-25e26100-d642-11ea-9f7e-9b27020ea184.png)




Then there are a number of scatter plots that compare the QC metrics to one another:
  - The number of features per cell vs the percent of mitochondrial content per cell
    | Colored by Pool:    | With Median and MADs: |
    |:--------------------|:-------------|
    |![](https://user-images.githubusercontent.com/44268007/89249983-c80a4500-d652-11ea-85ce-d66df6e1cb94.png)| ![](https://user-images.githubusercontent.com/44268007/89237825-5ec70980-d633-11ea-8691-5ba546c98ce4.png)|
      

  - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis)
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89241690-bd45b500-d63e-11ea-993e-0784922f2273.png) |![](https://user-images.githubusercontent.com/44268007/89241708-c8004a00-d63e-11ea-8de4-c3e1ef583a5e.png)


  - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis)
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89242204-1f52ea00-d640-11ea-88b6-41e2b50f1b8c.png) |![](https://user-images.githubusercontent.com/44268007/89242181-119d6480-d640-11ea-8d71-9585b25b0485.png)






These figures can be used for discussion with the other members of WG1 of the sceQTL-Gen Consortium and should help identify relevant QC thresholds for this dataset. If you require additional QC figures, you can generate them using one of the seurat objects in the output directory:
  - `seurat_object_all_pools_all_barcodes_all_metadata.rds` to look at all the droplets from all pools and the assignments from each software
  - `seurat_object_all_pools_all_barcodes_final_assignments.rds` to look at the droplets from all pools and the final assignment using the intersectional method
  - `seurat_object_all_pools_singlet_barcodes_final_assignments.rds` to look at the singlets as defined by the intersectional method

# Filtering Based on QC Metrics
Once appropriate QC thresholds have been identified after discussions with WG1 of the consortium, the cells that fall outside of those thresholds need to be removed. We will use seurat functions for this step since the final object that WG2 will use for cell prediction is a seurat object.

Since there are a few possible possibilities for setting thresholds that will depend on each dataset, we will provide pseudo-code for multiple possibilities. Please choose the scenario that best fits your data:
## Filter All Pools Together
If the characteristics of all the pools are pretty similar, it may be deemed appropriate through discussions with WG1 to filter all pools on a common threshold. If this is the case, either an absolute threshold may be chosen or a certain MAD from the median may be chosen. We will provide some pseudo-code below for each case. If your pools are significantly different on these QC metrics, it may be desirable to filter each pool with a different threshold and you can move to the [Filter Each Pool Separately](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#filter-each-pool-separately) section.
### Absolute Threshold
If you would like to filter your all your pools with absolute thresholds (ie a specific numbers) for each of the QC metrics

```R
### Load in required packages
.libPaths("/usr/local/lib/R/site-library")  ## The location of R packages in the Singularity image - so R doesn't try to lead packages from outside the image
library(Seurat)

### Read in the seurat object
seurat <- readRDS("seurat_object_all_pools_singlet_barcodes_final_assignments.rds")

### Check the size of the seurat object
print(seurat)

### Filter based on your absolute thresholds
## Substitute the values for nFeature_RNA (number of genes), nCount_RNA (number of UMI) and percent.mt as you need
seurat_final <- subset(seurat, subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 12 & nCount_RNA > 250)

### Check the size of the seurat object after filtering to ensure that cells have been removed
print(seurat_final)

### Save the Seurat Object
saveRDS(seurat_final, "/path/to/out/dir/seurat_singlets_QCfiltered.rds")
```


### MAD Threshold
```R
### Load in required packages
.libPaths("/usr/local/lib/R/site-library")  ## The location of R packages in the Singularity image - so R doesn't try to lead packages from outside the image
library(Seurat)

### Define a function to identify cells that are outliers based on certain MAD from the median
mad_function <- function(seurat, column, number_mad){
    mad <- mad(seurat@meta.data[,column])
    low <- median(seurat@meta.data[,column]) - number_mad*mad
    high <- median(seurat@meta.data[,column]) + number_mad*mad
    print("The lower bound is:")
    print(low)
    print("The upper bound is:")
    print(high)
    seurat@meta.data[,paste0(column,"_mad")] <- ifelse((seurat@meta.data[,column] > low & seurat@meta.data[,column] < high),"NotOutlier", "Outlier")
    return(seurat)
}

### Read in the seurat object
seurat <- readRDS("seurat_object_all_pools_singlet_barcodes_final_assignments.rds")

### Identify the cells that are outliers using MAD function
seurat <- mad_function(seurat = seurat, column = "percent.mt", number_mad = 3)
seurat <- mad_function(seurat = seurat, column = "nCount_RNA", number_mad = 3)
seurat <- mad_function(seurat = seurat, column = "nFeature_RNA", number_mad = 3)

##### Remove the outliers #####
seurat_final <- subset(seurat, subset = percent.mt_mad == "NotOutlier" & nCount_RNA_mad == "NotOutlier" & nFeature_RNA_mad == "NotOutlier") 

### Check the size of the seurat object after filtering to ensure that cells have been removed
print(seurat_final)

### Save the Seurat Object
saveRDS(seurat_final, "/path/to/out/dir/seurat_singlets_QCfiltered.rds")
```


## Filter Each Pool Separately
### Absolute Threshold
```R
.libPaths("/usr/local/lib/R/site-library")  ## The location of R packages in the Singularity image - so R doesn't try to lead packages from outside the image
### Load in required packages
library(Seurat)

### Read in the seurat object
seurat <- readRDS("seurat_object_all_pools_singlet_barcodes_final_assignments.rds")

### Switch the identity of the seurat object to the pools
Idents(seurat) <- "Pool"

### Create a list to store seurat objects of each individual pool
seurat_list <- list()

### Separate the one Seurat object into separate objects for each pool that are stored in a list
for (pool in unique(seurat@meta.data$Pool)){
    seurat_list[[pool]] <- subset(seurat, idents = pool)
}

### Then you can filter each pool based on the filtering thresholds selected
seurat_list[["Pool1"]] <- subset(seurat_list[["Pool1"]], subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 12 & nCount_RNA > 250)
seurat_list[["Pool2"]] <- subset(seurat_list[["Pool2"]], subset = nFeature_RNA > 500 & nFeature_RNA < 2500 & percent.mt < 15 & nCount_RNA > 300)
## ... continue this until all pools have been filtered. You can also put all the thresholding values into a dataframe, lists, or vectors and write a for loop to do this for all the pools

### Merge each of the seurat objects together again
seurat_final <- merge(seurat_list[[1]], y = seurat_list[2:length(seurat_list)])

### Check the size of the seurat object after filtering to ensure that cells have been removed
print(seurat_final)

### Save the Seurat Object
saveRDS(seurat_final, "/path/to/out/dir/seurat_singlets_QCfiltered.rds")
```


### MAD Threshold
```R
### Load in required packages
.libPaths("/usr/local/lib/R/site-library")  ## The location of R packages in the Singularity image - so R doesn't try to lead packages from outside the image
library(Seurat)

### Define a function to identify cells that are outliers based on certain MAD from the median
## This will return a seurat object that contains new columns that indicate whether each cell is an outlier for that QC metric
mad_function <- function(seurat, column, number_mad){
    mad <- mad(seurat@meta.data[,column])
    low <- median(seurat@meta.data[,column]) - number_mad*mad
    high <- median(seurat@meta.data[,column]) + number_mad*mad
    print("The lower bound is:")
    print(low)
    print("The upper bound is:")
    print(high)
    seurat@meta.data[,paste0(column,"_mad")] <- ifelse((seurat@meta.data[,column] > low & seurat@meta.data[,column] < high),"NotOutlier", "Outlier")
    return(seurat)
}

### Read in the seurat object
seurat <- readRDS("seurat_object_all_pools_singlet_barcodes_final_assignments.rds")


### Switch the identity of the seurat object to the pools
Idents(seurat) <- "Pool"

### Create a list to store seurat objects of each individual pool
seurat_list <- list()

### Separate the one Seurat object into separate objects for each pool that are stored in a list
for (pool in unique(seurat@meta.data$Pool)){
    seurat_list[[pool]] <- subset(seurat, idents = pool)
}

### Calculate the MAD and cells to filter for each of the QC metrics of interest
seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "percent.mt", number_mad = 3)
seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "nCount_RNA", number_mad = 3)
seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "nFeature_RNA", number_mad = 3)

seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "percent.mt", number_mad = 2)
seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "nCount_RNA", number_mad = 2)
seurat_list[["Pool1"]] <- mad_function(seurat = seurat_list[["Pool1"]], column = "nFeature_RNA", number_mad = 2)
## ... continue this until all pools have calculated all the MAD outliers for each QC metric . You can also put all the MAD thresholds into a dataframe, lists, or vectors and write a for loop to do this for all the pools

### Then you can filter each pool based on the filtering thresholds selected
seurat_list[["Pool1"]] <- subset(seurat_list[["Pool1"]], subset = seurat_final <- subset(seurat, subset = percent.mt_mad == "NotOutlier" & nCount_RNA_mad == "NotOutlier" & nFeature_RNA_mad == "NotOutlier")
seurat_list[["Pool2"]] <- subset(seurat_list[["Pool2"]], subset = seurat_final <- subset(seurat, subset = percent.mt_mad == "NotOutlier" & nCount_RNA_mad == "NotOutlier" & nFeature_RNA_mad == "NotOutlier") 
## ... continue this until all pools have been filtered. You can also put all the thresholding values into a dataframe, lists, or vectors and write a for loop to do this for all the pools

### Check the size of the seurat object after filtering to ensure that cells have been removed
print(seurat_final)

### Save the Seurat Object
saveRDS(seurat_final, "/path/to/out/dir/seurat_singlets_QCfiltered.rds")
```


# Final Seurat Object for WG2 Cell Prediction
The object that you saved from the [Filtering Based on QC Metrics](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#filtering-based-on-qc-metrics) section is the final seurat object that can be passed to working group 2 for cell type prediction. This object now has just singlets as defined by our intersectional method and meta.data that can be used by working group 2 and working group 3. The cell metadata is stored in the seurat meta.data slot (`seurat@meta.data`) and the gene-level metadata (ENSG IDs and Gene IDs) is available from the features metadata slot in the "RNA" assay (`seurat[["RNA"]][[]]`).