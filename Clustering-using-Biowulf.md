# Swarm at Biowulf

2021/06/16: decided to separate the biowulf enviorment files from main github repository

## Directories in Biowulf
* /data/parks20/analysis/Biowulf : home dir for swarm-related scripts
  * ./_compiled : compiled matlab script & other outcomes from compilation. Different functions are stored in separate sub-directories.
  * ./logSwarm : swarm log files (.e and .o for each subjob)
* /data/parks20/analysis/SUfMRIMapping : git dir for all the codes used in SUfMRIMapping project. The *.m files described below are usually stored here.

## How to submit a job
NOTE: This style of swarm job applies only when you want to run the same analysis/function to multiple incidents (e.g. for-loop in matlab)
* e.g. K-means clustering for different cases of Ks: you can run a for-loop for this, but also can run a swarm job for each of the case so that it can run all at the same time in parallel, multiple swarm jobs on each cpu
* Make a function : e.g. doClusteringCorrMap_multipleSubjects_multiplePatches_parallel.m 
  * Self-contained
  * Full directory and filename for any file required to be read within the function
* Compile the function using mcc2 function in Matlab 
  * You should be on interactive node to open Matlab, not on the Biowulf logon node
    * Type "sinteractive" in the logon node
    * Once on the new node, "module load matlab" to open Matlab. This way a GUI will come up. 
  * You need to know which version of Matlab you're using to compile the code
    * You will need a corresponding MCR (matlab component runtime) version to use later for swarm
    * Unless you predefine a version (e.g. "module load matlab/2018a"), a default one will be open.
  * Two ways to compile a code:
    * Use the command line command:
      * mcc2 -m -R singleCompThread YOURFILETHATNEEDTOBECOMPILED.m
    * Use a pre-written Matlab script/function, containing same line as above
      * e.g. first half of "genSwarm_clusteringMultiplePatches.m"
      ```
      flagRecompile = 1;
      if flagRecompile
       if ~isdir(script_path)
       mkdir(script_path)
      end
      %     delete(fullfile(script_path, '*'))
      mcc2('-m', '-R', '-nodisplay', '-R', '-singleCompThread', '-d', script_path, 'doClusteringCorrMap_multipleSubjects_multiplePatches_parallel.m')
      end
      ```
  * Exit the interactive node
* Generate swarm file
  * See example code: later part of genSwarm_clusteringMultiplePatches.m, or any other genSwarm*.m
* Execute swarm at the biowulf terminal
  * swarm -g 4 -f SWARMFILE.swarm --logdir /data/parks20/analysis/Biowulf/logSwarm --time 1-00:00:00 --gres=lscratch:50 --sbatch "--mail-type=ALL"
  * Adding "--devel --verbose 4" can give you an idea of how the job will run. Note that the --devel flag doesn't execute the job.
* Monitor your job
  * squeue -u parks20
  * sjobs -u parks20


## After clustering is done
* Copy files from biowulf to nifstorage
* Run "getClusteringResultsBiowulf.m" : this script loads and merges the clustering results across different "K"s
* Run "analClustering_SU_probability.m": this script loads and computes the probability of cells being clustered together
