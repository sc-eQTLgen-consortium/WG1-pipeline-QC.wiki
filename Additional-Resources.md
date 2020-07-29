# References 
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