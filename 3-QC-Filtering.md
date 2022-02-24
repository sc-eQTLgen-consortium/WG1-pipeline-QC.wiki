# Please note that the documentation is being moved to [Read the Docs](https://wg1-pipeline-qc.readthedocs.io/en/latest/). The documentation there is currently the same as the documentation here on the wiki. The documention here will be removed upon the next release of the pipeline.


If you have any questions or issues while running the pipeline, feel free to open an [issue](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/issues) or directly email Drew Neavin (d.neavin @ garvan.org.au).

# QC Figures

In the last step ([Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal)), you identified droplets that contained a single cell and assigned them to the correct individual. Next, we will use typical scRNA-seq QC metrics to assess the quality of those singlets and remove cells that don't pass those QC thresholds. For clarity, in the [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal) example we used just one pool. To look at the QC metrics figures, we will be using the results from two pools so we can easily see a comparison between the two pools. The QC metrics that the pipeline provides figures for by default are:
   1. Mitochondrial percent
   1. Ribosomal percent
   1. Number UMIs
   1. Number features

You will see three violin plots for each of these QC metrics. These have the pools on the x-axis and the QC metric on the y-axis. 
- One of the plots are the violin plots without any additional information:

  | ![](https://user-images.githubusercontent.com/44268007/89234171-85347700-d62a-11ea-9d56-f1335eb4d126.png)| ![](https://user-images.githubusercontent.com/44268007/89234276-cd539980-d62a-11ea-9a36-192b64131a7f.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89235309-199fd900-d62d-11ea-9b45-bb43692d7227.png) | ![](https://user-images.githubusercontent.com/44268007/89235400-3dfbb580-d62d-11ea-9207-f283fa0415b3.png)


- One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for **all the pools together**. This will be useful to discuss the possibility of using a single filtering threshold across all pools. The median is in grey, 1 MAD is in blue, 2 MADs is in purple, 3 MADs is in red, 4 MADs is in orange and 5 MADs is in yellow:
  | ![](https://user-images.githubusercontent.com/44268007/89236470-ca0edc80-d62f-11ea-9e1a-684e14139783.png)| ![](https://user-images.githubusercontent.com/44268007/89236475-ce3afa00-d62f-11ea-8a9b-ff5ed7b327e3.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89236397-9a5fd480-d62f-11ea-9a35-2a37c779dfaf.png) | ![](https://user-images.githubusercontent.com/44268007/89236362-81572380-d62f-11ea-82cc-a24959fddbf2.png)


- One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for **each pool separately**. This will be helpful to demonstrate possible pool-specific QC metrics and will be helpful in trying to decide if the pools shoudld each be filtered with a different threshold or if a common filtering threshold can be used for all the pools. The median is in grey, 1 MAD is in blue, 2 MADs is in purple, 3 MADs is in red, 4 MADs is in orange and 5 MADs is in yellow:
  | ![](https://user-images.githubusercontent.com/44268007/89235743-f32e6d80-d62d-11ea-9c27-b95a8667080f.png)| ![](https://user-images.githubusercontent.com/44268007/89235781-03464d00-d62e-11ea-806b-3fe43fa673ab.png) |
  |:--------------------|:-------------|
  | ![](https://user-images.githubusercontent.com/44268007/89243036-182cdb80-d642-11ea-9099-59c514085b8b.png) | ![](https://user-images.githubusercontent.com/44268007/89243057-25e26100-d642-11ea-9f7e-9b27020ea184.png)




Then there are a number of scatter plots that compare the QC metrics to one another:
  - There will be two plots that compare number of features per cell vs the percent of mitochondrial content per cell where the cell is colored by pool (left) or includes lines that indicate the median and MADs from the median across all the cells for both the number of features per cell (x-axis) vs the percent of mitochondrial (y-axis). The median is in grey, 1 MAD is in blue, 2 MADs is in purple, 3 MADs is in red, 4 MADs is in orange and 5 MADs is in yellow.
    | Colored by Pool:    | With Median and MADs: |
    |:--------------------|:-------------|
    |![](https://user-images.githubusercontent.com/44268007/89249983-c80a4500-d652-11ea-85ce-d66df6e1cb94.png)| ![](https://user-images.githubusercontent.com/44268007/89237825-5ec70980-d633-11ea-8691-5ba546c98ce4.png)|
      

  - Two plots that compare the UMIs per cell (x-axis) vs the percent of mitochondrial genes per cell (y-axis) where the cell is colored by pool (left) or includes lines that indicate the median and MADs from the median across all the cells for both the UMIs per cell (x-axis) vs the percent of mitochondrial genes per cell (y-axis) (right). The median is in grey, 1 MAD is in blue, 2 MADs is in purple, 3 MADs is in red, 4 MADs is in orange and 5 MADs is in yellow.
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89241690-bd45b500-d63e-11ea-993e-0784922f2273.png) |![](https://user-images.githubusercontent.com/44268007/89241708-c8004a00-d63e-11ea-8de4-c3e1ef583a5e.png)


  - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis) where the cell is colored by pool (left) or includes lines that indicate the median and MADs from the median across all the cells for both the UMIs per cell (x-axis) vs the percent of mitochondrial genes per cell (y-axis) (right). The median is in grey, 1 MAD is in blue, 2 MADs is in purple, 3 MADs is in red, 4 MADs is in orange and 5 MADs is in yellow.
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89242204-1f52ea00-d640-11ea-88b6-41e2b50f1b8c.png) |![](https://user-images.githubusercontent.com/44268007/89242181-119d6480-d640-11ea-8d71-9585b25b0485.png)






These figures can be used for discussion with the other members of WG1 of the sceQTL-Gen Consortium and should help identify relevant QC thresholds for this dataset. If you require additional QC figures, you can generate them using one of the seurat objects in the output directory. All the meta.data provided in each of these objects are provided toward the end of the [Demultiplexing and Doublet Removal](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/2-Demultiplexing-and-Doublet-Removal#checking-the-output) section:
  - `seurat_object_all_pools_all_barcodes_all_metadata.rds` to look at all the droplets from all pools and the assignments from each software
  - `seurat_object_all_pools_all_barcodes_final_assignments.rds` to look at the droplets from all pools and the final assignment using the intersectional method
  - `seurat_object_all_pools_singlet_barcodes_final_assignments.rds` to look at the singlets as defined by the intersectional method

# Filtering Based on QC Metrics
Once appropriate QC thresholds for your data have been identified after discussions with other members from WG1, the cells that fall outside of those thresholds need to be removed. We will use the [Seurat](https://satijalab.org/seurat/) package functions to perform QC filtering and and produce a final seurat object that can be directly used by WG2 for cell type prediction.

Since there are a few possible methods that thresholds could be selected depending on your dataset, we will provide pseudo-code for multiple possibilities. Please choose the scenario that best fits your data:
## Filter All Pools Together
If the characteristics of all the pools in your dataset are pretty similar, it may be deemed appropriate (through discussions with WG1) to filter all pools on a common threshold. If this is the case, either an absolute threshold may be chosen or a certain MAD from the median may be chosen for each QC metric. We will provide some pseudo-code below for each case. If your pools are significantly different on these QC metrics, it may be desirable to filter each pool with a different threshold and you can jump to the [Filter Each Pool Separately](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#filter-each-pool-separately) section.


### Absolute Threshold
Here is some example code that you can use if you would like to filter all your pools with absolute thresholds (ie a specific numbers instead of MADs from the median) for each of the QC metrics. You will have to change the thresholding values so that they are appropriate for your data. If you would like to instead filter by MADs from the median for each QC metric across all pools, you can jump to the [MAD Threshold](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#mad-threshold) section below.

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
Here is some example code in order to filter by the same MAD from the median across all the pools in your dataset - you can choose a different MAD number for each QC metric. If you instead want to filter by different MAD thresholds in each pool, you can jump down to the [Filter Each Pool Separately: MAD Threshold](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#mad-threshold-1) section.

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
If the QC figures reveal that some of your pools have quite different QC metric characteristics, it may be better to filter each of the pools with different thresholds - this can be decided through discussion with WG1. If this is the case for your dataset, you can follow the sample code below. As mentioned in the code below, a for loop would be beneficial for each of the QC metrics in order to reduce the risk of potential errors. 

### Absolute Threshold
If you need to filter each of your pools on different QC metric thresholds and would like to use absolute thresholds (ie exact numbers as opposed to MAD from the median), you can use some of the example code below. If you have decided to use MAD from the median per pool instead, you can jump down to the [next section](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#mad-threshold-1)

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
Here is some example code to filter by different MAD from the median per pool. Of course, you will have the change the number of MADs depending on each of the pools in your dataset. 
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
Congrats! The object you saved after [QC metric filtering](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/wiki/3-QC-Filtering#filtering-based-on-qc-metrics) is ready to be used by working group two for cell classification. This final object is a seurat object that has all the genes (none of the genes have been filtered out yet) and the cells that were identified as singlets and passed QC metric filtering. There is also gene-level metadata and cell-level metadata saved in this object:
- Gene-level metadata is saved in the "RNA" assay of the seurat object and can be accessed with `seurat[["RNA"]][[]]`. It contains the following columns:
  - Gene_ID: The HGNC symbol for this gene (Note that these were used for row names as well but since the Gene_IDs are not unique, they would have been made unique for the rownames)
  - ENSG_ID: The ENSG symbol for this gene
- Cell-level metadata can be accessed with `seurat@meta.data`. It contains the following columns:
  - orig.ident: Name for the project. This will be "SeuratProject" by default
  - nCount_RNA: nUMIs per cell
  - nFeature_RNA: Number of genes per cell
  - Barcode: Original barcode ID; Note that this will be different from the rownames as seurat automatically changes the barcode names when multiple pools are merged together so that there are no issues with replicate barcode names across pools
  - Assignment: The droplet individual assignment from the intersectional method (individual ID, doublet or unassigned)
  - DropletType: The droplet type assignment from the intersectional method (singlet, doublet or unassigned)
  - Pool: Pool name that droplet was collected in   - percent.mt: Percent of genes that are mitochondrial per droplet
  - percent.rb: Percent of genes that are ribosomal per droplet
  - If you calculated MADs for filtering, columns indicating whether they are an outlier ("Outlier") or not ("NotOutlier") will also be present in the meta.data. Note that all "Outliers" should have been removed so only cells labled as "NotOutlier" should be present. 

These final QC-filterd seurat objects can now be integrated with the cell type classifications from [Working Group 2](https://github.com/sc-eQTLgen-consortium/WG2-pipeline-classification).

If you have any questions or issues while running the pipeline, feel free to open an [issue](https://github.com/sc-eQTLgen-consortium/WG1-pipeline-QC/issues) or directly email Drew Neavin (d.neavin @ garvan.org.au).