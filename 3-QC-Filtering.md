# QC Figures

In the last step, you identified droplets that contained a single cell and assigned them to the correct individual. Next, we will use typical scRNA-seq QC metrics to assess the quality of those singlets and remove cells that don't pass those QC thresholds. The QC metrics that the pipeline provides figures for by default are:
   1. Mitochondrial percent
   1. Ribosomal percent
   1. Number UMIs
   1. Number features

You will see three violin plots for each of these QC metrics. These have the pools on the x-axis and the QC metric on the y-axis. One of the plots are just the violin plots:






One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for all the pools together:





One of the plots will have the lines indicating the median and different median absolute deviations (MADs) from the median for each pool separately:




Then there are a number of scatter plots that compare the QC metrics to one another:
    - The number of features per cell vs the percent of mitochondrial content per cell
      - Colored by pool:
      

      - With lines indicating the median and MADs for all the pools together:




    - Two plots that compare the number of genes per cell (x-axis) vs the number of features per cell (y-axis)
      - Colored by pool:




      - With lines indicating the median and MADs for all the pools together:
    - Two plots that compare the UMIs per cell (x-axis) vs the number of features per cell (y-axis)
      - Colored by pool:




      - With lines indicating the median and MADs for all the pools together:




These figures can be used for discussion with the other members of WG1 of the sceQTL-Gen Consortium and should help identify relevant QC thresholds for this dataset. If you require additional QC figures, you can generate them using the 


   