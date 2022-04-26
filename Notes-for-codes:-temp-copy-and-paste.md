* saveMovieDataBOLD_movie123_subsessions.m
  * Modified from "saveMovieDataBOLD_indMov.m" 
  * Save new time series for movie 123 for Art and Ava, by excluding some later sessions that show some dropout due to MION accumulation
  * Previous file including all the sessions for all the movies are named now "Art_movieTS_fMRI_indMov_all.mat"
* saveMovieDataBOLD_indMov.m
* computeCorrMap_AllCells_FPAreaSummary.m
  * Load all the corr maps for 368 cells from cortical face patches and compute 1) maximum of absolute correlation across cells in each area and 2) average map across cells in each area
  * Save the results and merged maps in "/procdata/parksh/_macaque/CorrMap_SU_corticalFPMerged.mat"
* saveAreaSummaryCorrMaps_Surface.m


- genCritCorr1ValidVoxMap_pcaresAllCells.m
	• Make a map that shows the valid voxels that are used for clustering based on pca-red correlation maps with all cells ("doClusteringCorrMap_pcares_multipleSubjects_multiplePatches.m")
	• To check which voxels survived though the criterion of "any voxel that has greater than 0.3 correlation with at least 5% of the entire population (n=356)
	
- doClusteringSDF_allCells.m
	• Perform K-means clustering based on time courses in various temporal resolution. Use "matSDF_Movie123_allCells.mat" saved from "saveMovieDataSU_SDF_allCells.m"
- saveMovieDataSU_SDF_allCells.m 
	• Save all the cell's time courses into one file. All the populations that have been recorded. Every information including areas, cell index, monkey name, etc.
- doClusteringCorrMap_multipleSubjects_multiplePatches.m
	• Modified from doClusteringCorrMap_multipleSubjects.m
	• 2019/06/25: Assign "subject ID" to each neuron to indicate both area and subject identity
- doClusteringCorrMap_pcares_multipleSubj_multiPatches.m
	• Perform k-means clustering based on the correlation maps where the first principal component from fMRI data was regressed out
	• Modified from "doClusteringCorrMap_multipleSubjects_multiplePatches.m
- doClusteringCorrMap_pcares_multipleSubj_multiPatches_corrcrit.m
	• Perform k-means clustering based on the correlation maps where the first principal component from fMRI data was regressed out, using only a subset of voxels that beyond the correlation criterion
	 
	
- analClustering_multiplePatches.m: to check the results of clustering

- 
- 
- 
- ** 2019/05/06 IMPORTANT CHANGE : I re-organized /procdata/parksh directory. Now the macaque data is under /procdata/parksh/_macaque/, in each subject's directory. (e.g. Before it was /procdata/parksh/Tor. Now it's /procdata/parksh/_macaque/Tor)  
- 
- renameFiles_Matcha.m
	• Modified from earlier version of 'renameFiles_Spice.m'
- renameFiles_Spice.m
	• 2018/08/16: modified to name files using cell index in the excel file of the cell list (e.g. Spice_cell_list_180120_SHP.xls). This excel file contains the cell identity across days (by Kenji/Elena) and evaluation of cell quality (by me/ based on reliability of responses across days to finger printing stimuli and movies: 1 is good, 2 is so-so, 0 is bad).
- saveMovieDataSU_indMov.m
- computeCorrMap.m
- saveSUMaps_Surface.m
	• makeCellListTxtFile: list of cells / put this with the maps
	
- saveRasters.m: save raster plots
- saveSDF.m: save a plot of spike density functions from individual trails with a given sigma
- getSplitHalfCorr.m
	• Compute split-half (odd vs. even trials) correlations for 1) within cells across trials and 2) between cells across trials
	• Save the results in "Spi_splitHalfCorr_indMov_movie123456.mat" 
		○ the structure named "splitHalfCorr", for each movie, with fields as below:
			§ WithinCells(iCell): for each cell, save the Pearson correlation
			§ BetweenCells(iPair): for each pair, save the Pearson correlation
- genFigs_multiplePatchDataMining.m
	• Within neuron across trial variation change in time: using coefficient of variation
	• Across neuron correlation change in time
	• Subcortical maps
	• Clustering based on time series
	• Looked at Fingerprinting results
- saveSUMaps_D99atlasAligned.m
	• To quantify the subcortical areas
- computeFSI.m
	• Compute face-selective index using fingerprinting data. 


- genFig_SFN2018.m
	• Trying out various analyses (esp. PCA on fMRI signal, regress out 1st PC, etc.)
	• Making figures for SFN2018
- computePCA_moviefMRI.m
	• Perform PCA on fMRI voxel time series for each movie (for movie 1 2 3) 
	• Regress out the 1st PC 
- analPCA_moviefMRI_movieFeatures.m
	• Look into features that drive the shared activity (i.e. principal components) in fMRI responses to repeated movie watching
	• First, focus on 1st PC and scenes that drive 1st PC score high or low
	

	
- 2018/10/23: After modifying "saveMovieData_SU_SDF_multipleSubject.m", re-created the "/procdata/parksh/Dan/matSDF_DavSpiMatDanMovie123.mat", "/procdata/parksh/Dan/matSDF_AvaDavSpiMatDan_Movie456.mat" and "/procdata/parksh/Spi/2016Nov_movie/matSDF_TorRhoSigSpi_Movie123_new.mat"
	• The modification on the code includes 1) For matNeuralRGR: use same calculation for computing correlation maps 2) For matFR_SU_norm: do the normalization (zscore) for each movie first, then concatenate
- PCA and PCAres results of fMRI time series are saved as "Art_movieTS_fMRI_Movie123_PCA.mat"
- computeCorrMap_pcares.m

genFigs_Revision2_ReplyFig2_regressorMaps
savePrinCompMaps_surface





- Avalanche's cells were selected using


Table로 excel 파일 읽고
456, 123movie는 일단 같은 셀 인게 분명. Across set으로만 잘 합치면 됨.

	
- renameFiles_Mochi.m
	• New naming scheme: Session number is part of cell ID (1 for (181023) and 2 for (190313)session )
	• newFileName = strcat(lower(nameSubjNeural), 'mov', movID, 'sig', sprintf('%d%02d', iSession, indCell), nameArea, '.mat'); (e.g. "mocmov3sig252AM.mat" is cell index 52 from 190313 session (originally s3sig99_1-1.mat))
