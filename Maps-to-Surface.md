### saveSUMaps_Surface.m 

### saveClusterMaps_Surface.m 
	** the Numbering of cluster maps on surface are in original K-means order 
	(not the # used in figures)
	- ** naming scheme: 'new_': brain-masked maps (comparing to previous non-masked maps, this is 'new'), 'new_masked': movie-driven masked maps
	- 2017/01/21 Add subject name to the file names of the output maps: now the file name contains neural data monkey too (e.g. new_Spi_Cluster1
	- 2016/06/06 add another way of computing each cluster map, which is 1) first to average the time series across all the neurons in one cluster and 2) then to compute the map based on that averaged time series 
	(=> 'new_Cluster1AvgTS_7Means_Art_CorrMapMovie123_noFiltering.BRIK' or
	'new_masked_Cluster1AvgTS_7Means_Art_CorrMapMovie123_noFiltering.BRIK)
	
### saveClusterMaps_Surface_multipleSubjects.m
	- Clustering of cells of Toroid and Spice together

### saveClusterMaps_Surface_multipleSubjects_validVoxProb.m
	- Clustering of cells from all 4 monkeys, only using valid voxels by applying correlation criterion (Clustering results from "doClusteringCorrMap_multipleSubj_prob_corrcrit.m")

### saveClusterMaps_Surface_multipleSubjects_validVoxProb_pcares.m
	- During the second revision, we tried to regress out the first PC and then average neurons in each cell group, while still using the same group assignment from the clustering based on the original correlation matrix. This is to save those cluster maps to flat surface
	
### saveClusterMaps_Surface_voxel.m
	- Clustering of voxels based on correlation
	
### saveClusterMaps_Surface_voxel_VoxTS.m
	- Clustering of voxels
	
### saveLFPMaps_Surface.m
### makeSurfMapROI.m / makeSurfMapROI_faceROI.m

