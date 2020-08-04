# QC Figures

In the last step, you identified droplets that contained a single cell and assigned them to the correct individual. Next, we will use typical scRNA-seq QC metrics to assess the quality of those singlets and remove cells that don't pass those QC thresholds. The QC metrics that the pipeline provides figures for by default are:
   1. Mitochondrial percent
   1. Ribosomal percent
   1. Number UMIs
   1. Number features

You will see three violin plots for each of these QC metrics. These have the pools on the x-axis and the QC metric on the y-axis. One of the plots are just the violin plots:
    <p align="left">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89234171-85347700-d62a-11ea-9d56-f1335eb4d126.png">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89234276-cd539980-d62a-11ea-9a36-192b64131a7f.png">
    </p>
    <p align="left">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89235309-199fd900-d62d-11ea-9b45-bb43692d7227.png">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89235400-3dfbb580-d62d-11ea-9207-f283fa0415b3.png">
    </p>


One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for all the pools together:
    <p align="left">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89236470-ca0edc80-d62f-11ea-9e1a-684e14139783.png">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89236475-ce3afa00-d62f-11ea-8a9b-ff5ed7b327e3.png">
    </p>
    <p align="left">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89236397-9a5fd480-d62f-11ea-9a35-2a37c779dfaf.png">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89236362-81572380-d62f-11ea-82cc-a24959fddbf2.png">
    </p>


One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for each pool separately:
    <p align="left">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89235743-f32e6d80-d62d-11ea-9c27-b95a8667080f.png">
      <img width="600" height="400" src="https://user-images.githubusercontent.com/44268007/89235781-03464d00-d62e-11ea-806b-3fe43fa673ab.png">
    </p>    



Then there are a number of scatter plots that compare the QC metrics to one another:
  - The number of features per cell vs the percent of mitochondrial content per cell
    | Colored by Pool:    | With Median and MADs: |
    |:--------------------|:-------------|
    |![](https://user-images.githubusercontent.com/44268007/89236579-240fa200-d630-11ea-978b-9509915793d3.png)| ![](https://user-images.githubusercontent.com/44268007/89237825-5ec70980-d633-11ea-8691-5ba546c98ce4.png)|
      

  - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis)
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89241690-bd45b500-d63e-11ea-993e-0784922f2273.png) |![](https://user-images.githubusercontent.com/44268007/89241708-c8004a00-d63e-11ea-8de4-c3e1ef583a5e.png)


  - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis)
      | Colored by Pool:    | With Median and MADs: |
      |:--------------------|:-------------|
      |![](https://user-images.githubusercontent.com/44268007/89242204-1f52ea00-d640-11ea-88b6-41e2b50f1b8c.png) |![](https://user-images.githubusercontent.com/44268007/89242181-119d6480-d640-11ea-8d71-9585b25b0485.png)






These figures can be used for discussion with the other members of WG1 of the sceQTL-Gen Consortium and should help identify relevant QC thresholds for this dataset. If you require additional QC figures, you can generate them using the 

# Filtering Based on QC Metrics
The next step after QC will be to do cell type prediction. That step will use a seurat object as input for that step, so we will provide filtering examples with seurat objects to prepare for cell type prediction.

   