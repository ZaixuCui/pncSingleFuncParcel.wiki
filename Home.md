Welcome to the pncSingleFuncParcel wiki!

## Abstract:
The spatial distribution of large-scale functional networks on the anatomic cortex differs between individuals, and is particularly variable in association networks that are responsible for higher-order cognitive functions. However, it remains unknown how this functional topography evolves in development and supports cognition. Capitalizing upon advances in machine learning and a large sample of youth (n = 693, ages 8-23y) imaged with 27 minutes of high-quality fMRI data, we delineate how functional topography evolves during youth. We found that the functional topography of association networks is refined with age, allowing accurate prediction of an unseen individual’s brain maturity. Furthermore, the cortical representation of association networks predicts individual differences in executive function. Finally, variability of functional topography is  associated with fundamental properties of brain organization including evolutionary expansion, cortical myelination, and cerebral blood flow. Our results emphasize the importance of considering both the plasticity and diversity of functional neuroanatomy during development, and suggest advances in personalized therapeutics. 


## Run the codes according to the order:
### Step_1st_PrepareData:
1. Step_1st_SubjectFilter.R
<br>&emsp; Selecting our sample (i.e., 693 subjects).
<br>&emsp; ```Inclusion criteria: ltnExcludev2 = 0; fsFinalExclude = 0; restExclude = 0; restExcludeVoxelwise = 0; nbackFcExclude = 0; nbackFcExcludeVoxelwise = 0; idemoFcExclude = 0; idemoFcExcludeVoxelwise = 0. Finally, a sample of 693 subjects was created.```
2. Step_2nd_ExtractBehavior.R
<br>&emsp; ```We extracted the demographics, head motion during scanning and cognition performance (i.e., executive performance, memory and social cognition).```
3. Step_3rd_CopyStructFSFiles.R
<br>&emsp; ```Copying FreeSurfer processing results of structural MRI data, will be used for projecting functional data to surface space.```
4. Step_4th_DataFSProcessing.m
<br>&emsp; ```Projecting functional time series to surface space, and smoothing with 6mm kernel size in the fsaverage5 surface space. ```
5. Step_5th_MergeModalities.m
<br>&emsp; ```Merging the three functional MRI runs across time points.```
6. Step_6th_tSNRMask_1_ExtractSignal.m; Step_6th_tSNRMask_2_ProjectSurface.m; Step_6th_tSNRMask_3_ModeNorm_Thresh.m
<br>&emsp; ```According to previous literatures (Ojemann et al., NeuroImage, 1997; Wig et al., NeuroImage, 2014), we used the procedures below.```
<br>&emsp; ```1. Extracting the first frame of acquisition (post-steady state magnetization) of the three runs of all subjects.```
<br>&emsp; ```2. Projecting the acquired data to the surface.```
<br>&emsp; ```3. Normalizing the acquired average BOLD data to a mode of 1000 and create a mask removing the regions with low SNR (signal < 800).```


### Step_2nd_SingleParcellation:
Here, step1 to step4 are codes for single brain functional parcellation ```(Li et al., 2017, NeuroImage)```. See ```https://github.com/hmlicas/Collaborative_Brain_Decomposition``` for the codes of single parcellation. To better compare with other methods ```(Yeo et al., 2011, J Neurophysiol; Kong et al., 2018, Cerebral Cortex)```, we parcellated the brain into 17 networks.
1. Step_1st_CreatePrepData.m
<br>&emsp; ```Creating the spatial neighborhood for fsaverage5 surface space. After removing medial wall, we have 18715 vertices.```
2. Step_2nd_ParcellationInitialize.m
<br>&emsp; ```Calculating the group parcellation, which will be the initialization of single subject parcellation. We randomly chose 100 subjects and combined these subjects' data along time points and run non-negative matrix factorization (NMF) to decompose the whole brain into 17 networks. We repeated this procedure 50 times, finally 50 group atlas was acquired.```
3. Step_3rd_SelRobustInit.m
<br>&emsp; ```Using normalized cuts based spectrum clustering method to cluster the acquired 50 group atlases. Finally, one group atlas with 17 networks was acquired.```
4. Step_4th_IndividualParcel.m
<br>&emsp; ```Based on the acquired group atlas and the subject's specific fMRI data, we calculated the atlas for this specific subject. Finally, each subject had a loading matrix (size: 18715*17), in which the loading value quantifies the probability each vertex belonging to each network.```
5. Step_5th_AtlasInformation_Extract.m
<br>&emsp; ```Extract all subjects' loading matrix information into the same folder.```
<br>&emsp; ```Also, extracting the discrete atlas for each subject by categorizing each vertex to the network with the highest loading, and put them into the same folder.```
6. Step_6th_GroupAtlas_Extract.m
<br>&emsp; ```Extracting loading matrix group atlas (the output of the script 'Step_3rd_SelRobustInit.m') and create the group discrete atlas by categorizing each vertex to the network with the highest loading.```
7. Step_7th_NetworkNaming_Yeo.m
<br>&emsp; ```Calculating the overlap between our networks with Yeo atlas.```
8. Step_8th_Visualize_Workbench_Atlas.m
<br>&emsp; ```Creating files for workbench visualization, including group loading map of 17 network, group hard label atlas and two specific subjects' hard label atlases.```
8. Step_9th_1_Visualize_Workbench_AtlasVariability.m
<br>&emsp; ```Calculating inter-subjects variability of loadings according to the formula: MADM=median(|x(i) - median(x)|).```
<br>&emsp; ```Calculating the average of 17 variability brain map.```
<br>&emsp; ```Calculating inter-subjects variability of all subjects hard label atlases according to the formula: H(x)=-sum(p(label(i))*log2(p(label(i))), i is from 1 to 17, p(label(i)) is the probability label(i) appears.```
9. Step_9th_2_Visualize_Workbench_AtlasVariability.m
<br>&emsp; ```Calculating network variability map of the three age groups, including youngest (231 subjects), middle (231 subjects) and oldest (231 subjects).```
10. Step_10th_ViolinPlot_AtlasVariability_Loading.R
<br>&emsp; ```Visualizing the variability of each network using violin plot.```
11. Step_11th_SingleParcellation_7Networks
<br>&emsp; ```Single parcellation into 7 networks for validation analysis.```

### Step_3rd_SingleParcellation_Kong:
Using MS-HBM single brain parcellation method ```(Kong et al., 2018, Cerebral Cortex; https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Kong2019_MSHBM)``` on our dataset. Then we will test the consistence between our results and MS-HBM method.
1. Step_1st_MaskTimeSeries.m
<br>&emsp; ```Masking the time series data using the SNR mask.```
2. Step_2nd_ConvertFileFormat.m
<br>&emsp; ```Converting .mgh file into .nii.gz file. MS-HBM method need this kind input.```
3. Step_3rd_PrepareInput_ForGenerateProfile.m & Step_4th_1_GenerateProfile.m & Step_4th_2_AverageProfile_IniParams.m
<br>&emsp; ```As we have three fMRI runs and MS-HBM method needs multiple sessions data, so we used each run as a separate session.```
```Generating the functional connectivity profiles and estimate initialization parameters (i.e., group atlas, inter-/intra- subjects variability).```
4. Step_5th_PrepareInput_ForParcellation.m and Step_6th_IndividualizedParcellation.m
<br>&emsp; ```Single parcellation for each subject. We used parameters c=30 and alpha=200, which was the optimal parameters for GSP dataset reported in Kong et al., 2018 Cerebral Cortex. GSP dataset had the same scanning parameters with PNC dataset we used. ```
5. Step_7th_NetworkNaming_Yeo.m
<br>&emsp; ```Calculating the overlap between MS-HBM networks atlas with Yeo atlas.```
6. Step_8th_Visualize_Workbench.m
<br>&emsp; ```Creating the atlas files for visualization in workbench.```
7. Step_9th_LabelVariability_Map.m
<br>&emsp; ```Calculating the across-subjects variability and creating files for visualization in workbench.```

### Step_4th_Atlas_Homogeneity_Reliability:
We evaluated the network homogeneity and reliability of the acquired atlas. 
1. Step_1st_Homogeneity_Hongming.m
<br>&emsp; ```Calculating the homogeneity of NMF loading atlas of each single subject. ```
2. Step_2nd_Homogeneity_HongmingGroupAtlas.m
<br>&emsp; ```Calculating the homogeneity of NMF group loading atlas. ```
3. Step_3rd_Homogeneity_Yeo17Atlas.m
<br>&emsp; ```Calculating the homogeneity of each subject using Yeo 17 atlas (Yeo et al., 2011, J Neurophysiol). ```
4. Step_4th_Homogeneity_Kong.m
<br>&emsp; ```Calculating the homogeneity of the single atlas created by MS-HBM method (Kong et al., 2018, Cerebral Cortex) for each single subject. ```
5. Step_5th_Homogeneity_BarPlot.m
<br>&emsp; ```Plotting the homogeneity. ```
6. Step_6th_PrepareData_ForSpinTest.R
<br>&emsp; ```Creating input files for spin test of each single subject's atlas and group atlas. ```
7. Step_7th_SpinTest_PermutationCreate.m
<br>&emsp; ```Creating the permutated atlas data by spin test. ```
8. Step_8th_ARI_HongmingGroup_Yeo17.m
<br>&emsp; ```Calculating the adjust rand index (ARI) between NMF discrete group atlas and Yeo 17 atlas, and testing the significance of the ARI. ```
9. Step_9th_ARI_Hongming_Kong.m
<br>&emsp; ```Calculating the ARI between single atlas of created by NMF method and that created by MS-HBM method, and testing the significance of the ARI. ```
10. Step_10th_ARIMatrix_HistogramPlot.R & Step_10th_ARIMatrix_Plot.py
<br>&emsp; ```Plotting the within-subject similarity and between-subject similarity of the parcellations from the two methods.```

### Step_5th_ProportionSizeEffects:
1. Step_1st_NetworkProportionSize_AgeCognitionEffects.R
<br>&emsp; ```We examined whether the total cortical representation of each network was associated with age or executive performance. Specifically, for each network, we summed the loadings of all vertices to summarize the total cortical representation of each probabilistic network. Notably, as networks were derived in template space, this measure controls for individual differences in total surface area, which varies across development. As brain development is known to be a nonlinear process (Blakemore, 2012; Grayson and Fair, 2017; Tamnes et al., 2017), we used general additive models (GAMs; Wood (2004)) to capture both linear and nonlinear associations with age. Within each GAM, age was modeled using a penalized spline, while covarying for sex and in-scanner motion. When testing the associations with executive performance, we further controlled for a spline of age. Bonferroni correction (Q < 0.05) was accounted.``` 

### Step_6th_LoadingEffects:
Mass-univariate associations between loading and age/executive performance of each vertex. FDR correction (Q < 0.05) was accounted.
1. Step_1st_AgeCognitionEffects_AtlasLoading.R
<br>&emsp; ```For each network, applying GAM model to each vertex to test the age and cognition effect of network loadings.```
2. Step_2nd_WriteEffectMap_Workbench_Age.m & Step_2nd_WriteEffectMap_Workbench_EF.m
<br>&emsp; ```Creating the workbench file to visualizing both age and EF effects.```
3. Step_3rd_NetworkLoading_Youngest_Oldest.m
<br>&emsp; ```Comparing the average atlas between young group (100 youngest subjects) and old group (100 oldest subjects) and extracting the difference between them.```
4. Step_4th_Corr_NetworkVariability_EffectSize.R
<br>&emsp; ```Calculating the correlation between the median across-subject network variability and number of significant vertices (FDR q < 0.05) across the 17 networks.```
5. Step_5th_Loading_AgeZ_Corr_EachNetwork_PositiveZ_FDR.R
<br>&emsp; ```For each network, calculating the correlation between the network loading and positive association strength (Z statistical value) across the significant vertices (FDR q < 0.05).```

### Step_7th_PredictionAnalysis:
Individualized prediction of brain maturity and executive function performance using brain functional topography (i.e., the pattern of whole-brain loadings or discrete labels).
1. Step_1st_AgeCognitionPsycho_SaveMat.R
<br>&emsp; ```Importing the demographics, motion and executive function, memory and social cognition performance into .mat file.```
#### AtlasLoading
##### 1st_Sorted_2FCV
Subjects were split into two folds according to the rank of outcomes (i.e., age or executive performance). 
1. Step_1st_AtlasFeature_SaveMat.m
<br>&emsp; ```For each subject, reshaping the loading matrix (17734*17) to a vector (1*301478), then combine all subjects' vectors. So, we have a big matrix 713*301478. However, most columns are all 0, we remove these columns. Finally, we have a matrix 713*78068, with 713 subjects and 78068 features.```
<br>&emsp; ```Removing these 0 columns or not has no impact on the final prediction accuracy, as these features are 0 for all subjects and have no contribution to the prediction. But removing them could reduce the matrix size and accelerate the computation.```
2. Step_2nd_Prediction_2Fold_Age.py and Step_2nd_Prediction_2Fold_EFAccuracy.py
<br>&emsp; ```Predict brain maturity and executive function (EF) performance using networks loading features acquired in the first step. Two-fold cross validation was used here. We first sorted all subjects according to the rank of the outcome (i.e., age or EF) and split the subjects into two halves, the first subset was (1st, 3rd, 5th, ...) and the second subset was (2nd, 4th, 6th, ...). Ridge regression was used to predict the behavior.```
<br>&emsp; ```We applied permutation testing (i.e., 1,000 times) to evaluate the significance of the prediction accuracy.```
3. Step_3rd_Prediction_Specificity_Sig_Age.m and Step_3rd_Prediction_Specificity_Sig_EFAccuracy.m
<br>&emsp; ```Calculating the significance of the prediction accuracy based on the results of permutation testing. We controlled the covariates while calculating the correlation between actual and predicted scores.```
4. Step_4th_Prediction_ScatterPlot_2Fold_Age.R and Step_4th_Prediction_ScatterPlot_2Fold_EFAccuracy.R
<br>&emsp; ```Visualizing the scatter plot of the correlation between actual and predicted scores, controlling for covariates.```
5. Step_5th_PermutationHistogram.R
<br>&emsp; ```Displaying the histogram of the permutation testing.```

##### 2nd_Random_2FCV
Using repeated (i.e., 100 times) random-split 2F-CV for evaluation of prediction performance.
1. Step_1st_Prediction_2Fold_Age_RandomCV.py & Step_1st_Prediction_2Fold_EFAccuracy_RandomCV.py
<br>&emsp; ```Predict brain maturity and executive function (EF) performance. Repeated (i.e., 100 times) random-split 2F-CV was used here. Average prediction accuracy (i.e., correlation r and MAE) across the 100 repeataions was reported.```
2. Step_2nd_Prediction_Specificity_Age_RandomCV.m & Step_2nd_Prediction_Specificity_EFAccuracy_RandomCV.m
<br>&emsp; ```Calculating the significance of the prediction accuracy using permutation testing. We controlled the covariates while calculating the correlation between actual and predicted scores.```
3. Step_3rd_Histogram_Age.R & Step_3rd_Histogram_EFAccuracy.R
<br>&emsp; ```Displaying the histogram of the permutation testing.```
4. Step_4th_Weight_Visualize_Workbench_Age_RandomCV.m & Step_4th_Weight_Visualize_Workbench_EFAccuracy_RandomCV.m
<br>&emsp; ```As random 2F-CV was repeated 100 times, 200 weight maps were created for both age and EF prediction. We averaged these 200 weight maps and created files to visualize in workbench.```
5. Step_5th_SumWeights_Age.R & Step_5th_SumWeights_EF.R
<br>&emsp; ```For each network, we summed the positive weights and negative weights separately for both age prediction weight map and EF prediction weight map.```
6. Step_6th_Loading_AgePredictionWeights_Corr_First25_EachNetwork_PositiveWeight.R
<br>&emsp; ```By visualizing the first 25% features with the highest absolute contribution weight, we observed that the vertices with positive weight and contributed the most to the age prediction tended to be located at the border of the network. Here, we tested this observation by correlating the network loadings and positive contribution weight across the vertices for each network.```
7. Step_7th_Prediction_2Fold_Memory_RandomCV.py & Step_7th_Prediction_2Fold_SocialCog_RandomCV.py & Step_7th_Prediction_2Fold_Motion_RandomCV.py 
<br>&emsp; ```Testing if functional network topography can predict the memory, social cognition accuracy and motion parameter.```
8. Step_8th_Prediction_Specificity_Sig_Memory_RandomCV.m & Step_8th_Prediction_Specificity_Sig_SocialCog_RandomCV & Step_8th_Prediction_Specificity_Motion_RandomCV.m
<br>&emsp; ```Calculating the significance of the prediction accuracy using permutation testing for memory, social cognition and motion.```
9. Step_9th_1_Prediction_2Fold_500LeastMotion.py & Step_9th_2_Prediction_2Fold_Age_RegressMotion.py & Step_9th_3_Prediction_2Fold_Motion_RegressMotion.py
<br>&emsp; ```1) Selecting the 500 subjects with the least head motion. With these subjects, we used functional network topography to predict motion parameter and brain maturity. 2) The features that regress out the motion cannot prediction motion, but can still predict brain maturity with almost the same prediction accuracy with our main results.```
10. Step_10th_1_Prediction_Specificity_Sig_500LeastMotion.m & Step_10th_2_Prediction_Specificity_Sig_Age_RegressMotion.m & Step_10th_3_Prediction_Specificity_Sig_Motion_RegressMotion.m
<br>&emsp; ```Calculating the significance of the prediction accuracy using permutation testing.```
11. Step_11th_1_Histogram_Motion.R & Step_11th_2_Histogram_500LeastMotion.R & Step_11th_3_Histogram_RegressMotion.R
<br>&emsp; ```Displaying the histogram of the permutation testing.```

##### 3rd_Sorted_2FCV_Validation & 4th_Random_2FCV_Validation
<br>&emsp; ```We predicted brain maturity and executive performance using association networks and sensorimotor networks separately. Association networks included networks 1, 3, 5, 7, 8, 9, 12, 14, 15, 17. Sensorimotor networks included networks 2, 4, 6, 10, 11, 13, 16. We also used both sorted 2F-CV and repeated (i.e., 100 times) random 2F-CV to evaluate the model.```

#### AtlasLabel
We used discrete atlas from NMF method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading part.

#### AtlasLabel_Kong
We used discrete atlas from MS-HBM method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading part.

#### AtlasLoading_7Networks
We used the network loading of 7 networks parcellation from NMF method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading

### Step_8th_Corr_EvoMyelinCBF
We calculated the Pearson correlation between topographic variability and age/cognition prediction weights, evolutionary expansion ```(Hill et al., 2010, PNAS)```/myelin ```(Glasser and Van Essen, 2011, JN)```/cerebral blood flow. We also tested the correlation between age/cognition prediction weights and the three organization maps. Spin test ```(https://github.com/spin-test/spin-test; Alexander-Bloch et al., 2018, NeuroImage)``` was used to evaluate the significance of the correlation.
1. Step_1st_PrepareData_ForSpinTest.R
<br>&emsp; ```Importing variability into .csv file, which will be the input file for the spin test function.```
2. Step_2nd_SpinTest_PermutationCreate.m
<br>&emsp; ```Creating 1,000 permutation data of network variability, age prediction weights and cognition prediction weights using spin test function.```
3. Step_3rd_Data_Extract.m
<br>&emsp; ```Extracting all data into a .mat file, including actual data and 1,000 permutation data of variability, age prediction weights and EF prediction weights, also including the values of evolutionary expansion, myelin, and mean CBF data.```
4. Step_4th_MeanVariability_AgeCognitionEffects_Corr.R
<br>&emsp; ```Calculating the Pearson correlation between variability and age or cognition prediction weights. Also calculating the correlation between variability and the 1,000 permuted age or cognition prediction weights. The P value was calculated by dividing the number of permutations that showed a higher value than the actual value for the real sample by the total number of permutations (i.e., 1,000).```
5. Step_5th_1_Corr_Variability_EvoMyelinCBF.R
<br>&emsp; ```Calculating the correlation between network variability and evolutionary expansion / myelin / cerebral blood flow, and also calculating the significance of the correlation by spin test.```
6. Step_5th_2_Corr_AgePredictionWeights_EvoMyelinCBF.R & Step_5th_3_Corr_EFPredictionWeights_EvoMyelinCBF.R
<br>&emsp; ```Calculating the correlation between age/cognition prediction weights and evolutionary expansion / myelin / cerebral blood flow, and also calculating the significance of the correlation by spin test.```
7. Step_6th_Corr_MyelinCBF
<br>&emsp; ```Calculating the correlation among the three organization maps, including evolutionary expansion, myelin and cerebral blood flow.

## Note:
1. g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization. Both g_ls.m and PSOM can also be found in our previous software PANDA (https://github.com/ZaixuCui/PANDA; https://www.nitrc.org/projects/panda).
2. The functions folder include the functions of homogeneity calculation, fMRI data projection to surface, modalities merge, and ridge regression for both continuous variables and categorical variables.
