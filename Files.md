* For multiple face patch data

`%% Voxel Selection`
`%% critCorr1: voxels that showed pca-res correlation higher than 0.3 with any 5% of the entire population`
`% critCorr = 0.3; `
`% critNumNeuron = ceil(size(matR_SU_all_moviemask, 2).*0.05); % 5% of the population %6; %13;`
`% matValidVox = abs(matR_SU_all_moviemask)>critCorr;`
`% locValidVox = sum(matValidVox, 2)>critNumNeuron;`
`% matR_SU_all_moviemask_valid  = matR_SU_all_moviemask(locValidVox, :);`
`% `
`% paramClustering_global.critCorr = critCorr;`
`% paramClustering_global.critNumNeuron = critNumNeuron;`
`% paramClustering_global.locValidVox = locValidVox;`

`%% critCorr2: voxels that showed original correlation (not pca-res correlation) higher than 0.3 with any 5% of the entire population`
`%% For critCorr2, we use the same set of voxels as in "Clustering_%%sMovie123_new_masked_critCorr1.mat"`
`% load the parameters that used previously`
`load(fullfile(dirDataBOLD, sprintf('Clustering_%s%sMovie123_new_masked_critCorr1.mat', cell2mat(setNameSubjNeural), nameSubjBOLD)),...`
    `'paramClustering_global') `
`locValidVox = paramClustering_global.locValidVox; `
`paramClustering_global.locValidVox_description = 'same set of voxels that are used in original (not pcares) correlation map critCorr1';`
`matR_SU_all_moviemask_valid  = matR_SU_all_moviemask(locValidVox, :);`
