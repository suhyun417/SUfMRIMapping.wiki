* New results after re-calculation of the correlation maps (after 2016/04/27) are "_new.mat"
* Final cluster order for 2017 Neuron paper: 4 2 3 6 7 5 1 (see keynote files for figures to get a sense)


***
### doClusteringCorrMap.m
: Run k-means clustering based on correlation map between single unit activity and whole-brain fMRI responses Make a struct "Clustering" and save it in "sprintf('Clustering_%s%sMovie123.mat', subjNameNeural, subjNameBOLD)"  (Clustering_TorArtMovie123.mat, Clustering _TorAvaMovie123.mat, Clustering_TorArtAvaMovie123.mat (put both sets of maps in the algorithm)) : 2016/06/19: Add clustering based on movie-driven masked maps : 2017/01/19: Allow possible exclusion of some units when do the clustering, as new dataset from Spice has not gone through the process before this stage Under "Clustering" or "paramClustering" struct, look for "validChanIndex" and "validChanID" field for which channels were used for clustering : 2017/01/19: Save command window output from each replicate of k-means algorithm to a text file in neural data directory (using diary function)

### doClusteringCorrMap_GM.m
: Gaussian Mixture model fit

### doClusteringCorrMap_probability.m
: 2017/01/21 Repeat kmeans clustering for 100 times (with smaller number of "Replicates" for each kmeans algorithm), save clustering result for 100 repetitions for further computation of the probability that each cell is clustered together with other cells

### doClusteringCorrMap_multipleSubj_prob_corrcrit.m
: Apply correlation criterion (0.3 corr with any one of the neurons) then run it repeatedly to get likelihood For both single unit clustering and voxel clustering  

### doClusteringCorrMap_voxel_probability.m

### doClusteringCorrMap_voxel.m

### doClusteringCorrMap_voxel_multipleSubj_prob_corrcrit.m
: apply correlation criterion (0.3 corr with any one of the neurons)  then run it repeatedly to get likelihood  

### doClusteringCorrMap_multipleSubjects.m
: Clustering cells from multiple subjects

### doClusteringCorrMap_voxel_multipleSubjects_probability
 
### doClusteringCorrMap_auxTests.m : Do additional auxiliary tests; (un)explained variance, reliability test, etc.
   
### doClusteringSDF.m
: Run k-means clustering based on single-unit time series Make multiple structs  name of which start with "ClusteringSDF", mainly in different time scales ClusteringSDF: fine temporal resolution (10Hz) ClusteringSDFnorm: z-scored time series in 10Hz resolution 

### ClusteringSDF_MION: MION convolved time series in TR resolution. Same time series that used to compute  the correlation maps in "doClusteringCorrMap" ClusteringSDF_TR: time series in TR resolution. Not MION convolved. They are saved in "ClusteringSDF_TorMovie123.mat" (we don't need to consider fMRI animal here)

### doClusteringVoxTS.m
: Cluster voxels based on voxel time series  

### analClustering_checkandmovies.m
: Fun stuff. Compare clustering results (basically cell categories from different clustering basis) and look into the relationship of clusters with movies (using movie regressors that Brian made) Mostly draw figures and save them into graphic files in /projects/parksh/NeuralBOLD/_labNote/_figs

### analClustering_checkandmovies_allCells.m
: 135 cells from 4 monkeys. Comparison between different clustering basis  
analClustering_movieFeatures.m
: Another fun stuff. To compare functions of different clutsers, analyze the scenes drive the average activity of each clusters (using some kind of reverse-correlation method) Tried to quantify those selected scenes First tried to use the existing regressors in 4fps (high-level) and 10fps (low-level), but I wasn't quite sure about how the time points are matched with the up-sampling  

### analClustering_voxel_probability.m
### analCorrMap_voxClusterCorrMatrix.m
