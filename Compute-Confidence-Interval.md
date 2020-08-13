### computeCorrcoeffCI.m
	- For one single unit & a set of voxels, compute confidence interval of correlation values (for each voxel) using bootstrap
		○ Generate bootstrap sample (neural & MION time series) using stationary bootstrap
		○ Compute  Spearman's r for each bootstrap sample
		○ Get the confidence interval for each correlation coefficient 
		○ Save results in "sprintf('corrcoeffCI_cell%d_vox%d.mat', iChannel, idStartVoxel)"
			§ This should be changed to also contain the information of subject name (neural & BOLD), i.e. something like: corrcoeffCI_TorArt_cell1_vox1.mat
			§ -> changed all the previous files for channel 1 to 12 using bash script "tempRename20160307corrCoeff.sh" which runs after the first swarm job

### prepData4ComputeCorrcoeffCI.m
	- Prepare (save) data to run "computeCorrcoeffCI.m" on Biowulf
	- Creates:
		○ fmritc4computeCorrcoeffCI_SUBJBOLD.mat: "fmritc" array (time x movie x voxel)
		○ neuraltc4computeCorrcoeffCI_SUBJNEURAL.mat: "neuraltc" array (time x movie x cell) 

### reconVoxCI.m
	- Reconstruct the struct VoxCI computed from the swarm version of "computeCorrcoeffCI" for each cell

### genSwarm_computeCorrcoeffCI.m
	- Make a text file of swarm commands

### runParallel_computeCorrcoeffCI.m
	- For 12 cells
		○ genSwarm_ computeCorrcoeffCI (with 82 commands)
		○ Jobid_compute = evalC('!swarm -f computeCorrcoeffCI_TorArt_cell1.swarm -p 2 …)
		○ Depend_string = sprintf('-W depend=afterany:%s', Jobid_compute)
		○ genCommand_reconstructCorrcoeffCI
		○ Jobid_recon = evalC
	- It's not reliable somehow.


### computeCorrMap_sigCI.m
	- Compute  correlation map with only voxels above the 95% (or 99%) confidence interval
	
### getSigVoxIndex.m
	- 2017/01/23
	- Get the index of significant voxels based on the confidence intervals computed from separate bootstrap procedure 
	- getSigVoxIndex(nameSubjNeural, nameSubjBOLD, indUnit)

	
### SWARM FUNCTION AT TERMINAL
	> swarm -f computeCorrcoeffCI_TorArt_cell37_48.swarm --dependency afterany:15663841 -p 2 --time 1-00:00:00 --partition nimh --logdir ./testSwarm --gres=lscratch:50 --sbatch --mail-type=ALL
> 	
> 	swarm -f reconVoxCI_TorArt_cell37_48.swarm --dependency afterany:15664520  -p 2 --partition nimh --logdir ./testSwarm --gres=lscratch:50 --sbatch —mail-type=ALL 
