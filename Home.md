Welcome to the pncSingleFuncParcel wiki!

## Abstract:
The spatial distribution of large-scale functional networks on the anatomic cortex differs between individuals, and is particularly variable in association networks that are responsible for higher-order cognitive functions. However, it remains unknown how this functional topography evolves in development and supports cognition. Capitalizing upon advances in machine learning and a large sample of youth (n = 693, ages 8-23y) imaged with 27 minutes of high-quality fMRI data, we delineate how functional topography evolves during youth. We found that the functional topography of association networks is refined with age, allowing accurate prediction of an unseen individual’s brain maturity. Furthermore, the cortical representation of association networks predicts individual differences in executive function. Finally, variability of functional topography is  associated with fundamental properties of brain organization including evolutionary expansion, cortical myelination, and cerebral blood flow. Our results emphasize the importance of considering both the plasticity and diversity of functional neuroanatomy during development, and suggest advances in personalized therapeutics. 


## Run the codes according to the order:
### Step_1st_PrepareData:
<br>&emsp; Selecting our sample (i.e., 693 subjects).
<br>&emsp; ```We extracted the demographics, head motion during scanning and cognition performance (i.e., executive performance, memory and social cognition).```

### Step_2nd_SingleParcellation:
Here, step1 to step4 are codes for single brain functional parcellation ```(Li et al., 2017, NeuroImage)```. See ```https://github.com/hmlicas/Collaborative_Brain_Decomposition``` for the codes of single parcellation. To better compare with other methods ```(Yeo et al., 2011, J Neurophysiol; Kong et al., 2018, Cerebral Cortex)```, we parcellated the brain into 17 networks.

### Step_3rd_SingleParcellation_Kong:
Using MS-HBM single brain parcellation method ```(Kong et al., 2018, Cerebral Cortex; https://github.com/ThomasYeoLab/CBIG/tree/master/stable_projects/brain_parcellation/Kong2019_MSHBM)``` on our dataset. Then we will test the consistence between our results and MS-HBM method.

### Step_4th_Atlas_Homogeneity_Reliability:
We evaluated the network homogeneity and reliability of the acquired atlas. 

### Step_5th_ProportionSizeEffects:
1. Step_1st_NetworkProportionSize_AgeCognitionEffects.R
<br>&emsp; ```We examined whether the total cortical representation of each network was associated with age or executive performance. Specifically, for each network, we summed the loadings of all vertices to summarize the total cortical representation of each probabilistic network. Notably, as networks were derived in template space, this measure controls for individual differences in total surface area, which varies across development. As brain development is known to be a nonlinear process (Blakemore, 2012; Grayson and Fair, 2017; Tamnes et al., 2017), we used general additive models (GAMs; Wood (2004)) to capture both linear and nonlinear associations with age. Within each GAM, age was modeled using a penalized spline, while covarying for sex and in-scanner motion. When testing the associations with executive performance, we further controlled for a spline of age. Bonferroni correction (p < 0.05) was accounted.``` 

### Step_6th_LoadingEffects:
Mass-univariate associations between loading and age/executive performance of each vertex. FDR correction (Q < 0.05) was accounted.

### Step_7th_PredictionAnalysis:
Individualized prediction of brain maturity and executive function performance using brain functional topography (i.e., the pattern of whole-brain loadings or discrete labels).
1. Step_1st_AgeCognitionPsycho_SaveMat.R
<br>&emsp; ```Importing the demographics, motion and executive function, memory and social cognition performance into .mat file.```
#### AtlasLoading
##### 1st_Sorted_2FCV
Subjects were split into two folds according to the rank of outcomes (i.e., age or executive performance). 

##### 2nd_Random_2FCV
Using repeated (i.e., 100 times) random-split 2F-CV for evaluation of prediction performance.

##### 3rd_Sorted_2FCV_Validation & 4th_Random_2FCV_Validation
```We predicted brain maturity and executive performance using association networks and sensorimotor networks separately. Association networks included networks 1, 3, 5, 7, 8, 9, 12, 14, 15, 17. Sensorimotor networks included networks 2, 4, 6, 10, 11, 13, 16. We also used both sorted 2F-CV and repeated (i.e., 100 times) random 2F-CV to evaluate the model.```

#### AtlasLabel
We used discrete atlas from NMF method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading part.

#### AtlasLabel_Kong
We used discrete atlas from MS-HBM method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading part.

#### AtlasLoading_7Networks
We used the network loading of 7 networks parcellation from NMF method to predict brain maturity and executive function performance. Totally the same steps as AtlasLoading

### Step_8th_Corr_EvoMyelinCBF
We calculated the Pearson correlation between topographic variability and age/cognition prediction weights, evolutionary expansion ```(Hill et al., 2010, PNAS)```/myelin ```(Glasser and Van Essen, 2011, JN)```/cerebral blood flow. We also tested the correlation between age/cognition prediction weights and the three organization maps. Spin test ```(https://github.com/spin-test/spin-test; Alexander-Bloch et al., 2018, NeuroImage)``` was used to evaluate the significance of the correlation.

## Note:
1. g_ls.m is a funtion that will be used in the Maltab scripts here. PSOM (http://psom.simexp-lab.org/) is used for parallelization. Both g_ls.m and PSOM can also be found in our previous software PANDA (https://github.com/ZaixuCui/PANDA; https://www.nitrc.org/projects/panda).
2. The functions folder include the functions of homogeneity calculation, fMRI data projection to surface, modalities merge, and ridge regression for both continuous variables and categorical variables.
