### For the sake of convenience, I use "BOLD" to refer fMRI data in my codes, instead of MION, which is actually measured


***

### saveMovieDataBOLD_indMov.m
* Save fMRI data for individual movies for a particular subject under the individual data folder
* Modified from "genMovieDataBOLD_indMov.m" and "savemovietseries.m" on 3/20/15
 * Generates "SUBJ_movieTS_fMRI_indMov.mat", where SUBJ is subject's name
 * voltcIndMov: cell array of mean responses across trials, each cell for individual movie


### saveMovieDataSU_indMov.m
* 	Save single unit data for individual movies for a particular subject under the individual folder
* 	- Use "createCellRegressor_indMov_discreteTime(dirDataNeural, setCellIDs, setMovIDs, sizeTimeBin_sec)"
* 	- Generates "SUBJ_movieTS_SU_indMov.mat", where SUBJ is subject's name
* 	

### createCellRegressor_BLP_indMov_discreteTime.m
* 	- Input: dirDataNeural, sizeTimeBin_sec, flagSave
* 	- Saves SUBJ_movieTS_BLPLFP_indMov.mat

### computeCorrMap.m
* 	- For a given pair of subjects, compute Spearman's rank correlation between each neuron and each voxel for movie [1 2 3]
* 	- Load the neural and fMRI data from each subject, Convert fMRI tc to percent signal, 
* 	- For each single unit, coonvolve the MION kernel (simple gamma PDF function) and then compute
* 	Spearman's rank correlation using MATLAB's corr function
* 	- Resulting matrix is in "voxel x neuron" format and is saved as "CorrMap_SU_TorArtMovie123.mat"
* 	In neural subject's directory in /procdata
* 	- ** 2016/04/05: Corr maps were re-calculated after modiying the order of the preprocessing steps for neural regressor (now HRF convolution is done for each movie and then concatenated across movies) and saved as "CorrMap_SU_TorArtMovie123_new.mat"
* 	- 2016/04/27: Replace the first 7 data points of neural regressor to NaNs as well (before NaNs were only in fMRI responses)

### computeCorrMap_LFP.m
* 	- For a given pair of subjects, compute Spearman's rank correlation between each frequency of BLP and each voxel, for movie [1 2 3]
* 	- matR_LFP, matP_LFP, paramCorr are saved as "CorrMap_LFP_TorArtMovie123_new.mat"

### computeCorrMap_seedVox.m
* 	- Compute seed-voxel-based map in two different fashions, 1) mean ROI based and 2) one seed voxel based. 
* 	- Save maps onto the surface

### saveAvgMap_Surface.m
* 	- Compute averaged SDF based correlation map and then save it
* 	- Then Convert those onto the surface
 	
### ComputeFaceROICorr.m
* 	- For each cluster, compute averaged correlation in face ROIs
* 	- ClusterCorrMap_FaceROI.mat
* 	- genFig_clusterCorrFaceROI.m

### saveMovieData_SU_SDF_multipleSubject.m
* 	- Save single unit data from all 4 monkeys in various temporal resolution
* 	- a struct called "matSDF"
* 	- Saved in /procdata/parksh/Spi/matSDF_TorRhoSigSpiMovie123.mat
* 	- 2018/10/23 Modified to 
* 		○ For matNeuralRGR: use same calculation for computing correlation maps 
* 		○ For matFR_SU_norm: do the normalization (zscore) for each movie first, then concatenate
