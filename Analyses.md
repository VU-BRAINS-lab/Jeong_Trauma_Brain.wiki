## **Primary analyses with cortical thickness (CT) and cortical and subcortical gray matter volume (GMV) (Supplementary Tables 1, 2, 3)**

In Mplus, use the following scripts:

* Use [HJ_TraumaBrain_CorticalThickness_MainAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_CorticalThickness_MainAnalysis.inp) to run the ROI analyses for the 68 regional CT
* Use [HJ_TraumaBrain_GMV_MainAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_GMV_MainAnalysis.inp) to run ROI analyses for the 68 regional cortical GMV
* Use [HJ_TraumaBrain_SubcorticalGMV_MainAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_SubcorticalGMV_MainAnalysis.inp) to run ROI analyses for the 19 regional subcortical GMV

The scripts above analyzes associations between regional CT/GMV and a latent trauma variable derived from a unidimensional item-factor analysis controlling for the primary covariates (age, sex, race/ethnicity, MRI model). Details below.

* Load the subject data from the .dat file
* Specifies variable names in the .dat file in the correct order
* Specifies which variables will be used in the analyses
* Specifies which variables are categorical
* Specifies notation for missing variables
* Applies post-stratification weights to account for the stratification of the sample in data collection sites
* Specifies ID variable
* Accounts for clustering within families
* Standardizes the CT/GMV variables
* Specifies the analysis estimator, iterations, and type
* Runs a factor analysis with the KSADS items
* Runs SEM models for regional CT/GMV according to the following formula: regional CT/GMV = age + sex + race/ethnicity + MRI model + average CT/total GMV + trauma

## **Sensitivity regional CT and subcortical GMV analyses (Supplementary Tables 4, 5, 6)**

In Mplus, use the following scripts:
* Use [HJ_TraumaBrain_CorticalThickness_SES_SensitivityAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_CorticalThickness_SES_SensitivityAnalysis.inp) to run the income and parental education sensitivity analyses for the regional CT
* Use [HJ_TraumaBrain_SubcorticalGMV_SES_SensitivityAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_SubcorticalGMV_SES_SensitivityAnalysis.inp) to run the income and parental education sensitivity analyses for the regional subcortical GMV
* Use [HJ_TraumaBrain_SubcorticalGMV_ICV_SensitivityAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_SubcorticalGMV_ICV_SensitivityAnalysis.inp) to run the intracranial volume (ICV) sensitivity analyses for the regional subcortical GMV

All of the scripts above analyze associations between regional CT/subcortical GMV and the trauma variable controlling for the primary covariates (age, sex, race/ethnicity, MRI model), just as the primary scripts above. However, these scripts also control for the corresponding additional sensitivity covariates (income and parental education, ICV).

## **Sensitivity regional CT analyses with psychopathology factors (Supplementary Tables 7, 8)**

In Mplus, use the following scripts:

* Use [HJ_TraumaBrain_CorticalThickness_Bifactor_SensitivityAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_CorticalThickness_Bifactor_SensitivityAnalysis.inp) to run sensitivity analyses for regional CT with psychopathology factors
* Use [HJ_TraumaBrain_CorticalThickness_Bifactor_SensitivityAnalysis.inp](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_CorticalThickness_Bifactor_SensitivityAnalysis.inp) to run sensitivity analyses for regional CT with psychopathology factors controlling income and parent education

The scripts above analyze associations between regional CT and psychopathology factors from the bifactor model (general psychopathology, specific conduct problems, specific internalizing, and specific ADHD). The first script controls for the primary covariates (age, sex, race/ethnicity, MRI model) and the second script controls for the primary covariates and additional sensitivity covariates of income and parental education. The scripts have same commands with the primary analyses above except:

* Runs a confirmatory bifactor model with the CBCL items
* Runs SEM models for regional CT according to the following formula: regional CT = age + sex + race/ethnicity + MRI model + average CT + general psychopathology + internalizing + ADHD + conduct problems

## **Data extraction (Supplementary Tables 1-8)**

In R, use this script [HJ_ExtractingMplusResults_Trauma.R](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_ExtractingMplusResults_Trauma.R) (Supplementary Tables 1-6) and [LD_BifactorVol_ExtractingMplusResults.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_ExtractingMplusResults.R) (Supplementary Tables 7, 8) to extract data from the Mplus output files and perform FDR correction on the p-values. This script will create a .csv file with the factor name, standardized beta estimate, standard error of estimate, z-score, raw p-value, and FDR corrected p-value for each brain region that was included in the corresponding Mplus script and in the same order as analyzed in the script. 

* Read Mplus output file (specify file name)
* Read standardized results
* Read the index of regression results for each factor
* Read the p-value of regression results
* Perform FDR correction
* Covert corrected p-values to data frame and round to 3 decimal places
* Create data frames to store data for each factor
* Write data to .csv file (can specify file name accordingly)

## **Demographics (Table 1)**

In R, use [HJ_TraumaBrain_Demographics.R](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/blob/master/HJ_TraumaBrain_Demographics.R)
to obtain the demographics for the final sample included in the primary analyses (N = 9,270).
* Load data from the .dat file and append column names
* Find mean and SD of sample age
* Find number and percentage of each sex
* Find number and percentage of each race/ethnicity category
* Find number and percentage of each income category
* Find number and percentage of each parental education category

## **Brain Figures (Figures 3)**
* See Brain Figures [here](https://github.com/VU-BRAINS-lab/Jeong_Trauma_Brain/wiki/Brain-Figures)