# Pre-Processing Quality Check 
	
1. Group sizes (don’t want too small): For instance, if a particular race (e.g., Asian) is too small, you should refined small perhaps by combining Asian with other races to ensure that there is no group size that is too small.
- [ ] Be sure to check combo variables and document what is being combined and what is baseline

2. Outliers

3. Missing data: Check column and row-wise for missingness 

4. Correlation: Check for correlation 
 
5. Timing (baseline or within certain window of visit): 

6. Normalization or scaling when appropriate 

7. Look at distributions of time and group (e.g. sta3n) when possible to be sure you are not missing anything. 
- [ ] Sometimes a variable (name of drugs) can change over time. To detect this, plot that variable over the time period of your dataset. My data is from 2009 to 2020, why does drug A only shows up from 2009 to 2018. Oh, the name of drug A was changed to drug B.

**Do the above quality check in the training data and then apply to test**

# Quality Check before running a model

1. No NAs in Train and Test CUI dataset. If NAs exists, carefully look at how it is handled by the algorithm

2. Keep train and test separate!!!

3. Set seed to ensure reproducibility of results

4. Decide whether to use Cross validation or a validation set to choose hyperparameters 

5. When using predict function, ensure that the correct function is called

**For CUI Data**

1. Ensure that the addition of CUI above 4 and CUI below 4 equals the dimension of the original CUI dataset

2. Both train and test CUI dataset have the same dimension 

3. Each CUI is at the same index in both train and test dataset (Check columns to ensure CUI in column 1 in training data is also the same CUI in column 1 in test data. Check to ensure this is true in all columns).

4. Mapping between the encounter_id and outcome variables (0/1) in the structured data aligned with the CUI dataset. 
- Structured dataset: Same encounter_id corresponding to same outcome variables (0/1) 
- CUI dataset: Same encounter_id corresponding to same outcome variables (0/1) as in structured dataset. 

# Quality Check after running a model

1. Look at top 20 important features from the model. **Note** If this is a cui model, checking the overlap between the top 20 important features and the cui vocabulary. This means you would check the overlap between the top 20 and the train cui dataset vocabulary. The overlap between the top 20 and the test cui dataset vocabulary size. 
- [ ]  Low overlap: Take those that did not overlap and see if they exist in the entire cui cohort. 
- [ ] High overlap: Check the sum of each cui in the train and test dataset. It is mostly likely that those CUI that are selected have low counts in the test data. 

2. Look at the results of the hyperparameter tuning: Sometimes the number of iterations (nrounds as in tree-based models) are not enough to find the optimal parameters that results in high out-of-sample AUC during cross validation (CV). As a result, the model would choose the edge of the search grid. In this case, you need to increase the number of iterations. The takeway here is to make sure that the selected parameters are not at the edge of the search space. Exception is the max_depth. Our GPU can only hold up to 15, so max_depth shouldn't exceed that number. 

3. Look at the results of the training auc. If the training AUC is very low, it means that there is a problem with your dataset. You would need do or redo the quality check listed in the first section of this page.

4. Check how many encounter_ids in the training data have a "1" for the top 20 important features of the model. Do same for the test dataset. 

5. Think about discrimination vs calibration 

# General Quality Check 

- [ ] Date formats
- [ ] Use R default functions when possible. When using a new function, first understand the function before use. Do not just copy and past, but make sure you understand the different arguments that can be passed to the function.
- [ ] Always use complete.obs for correlation and don't use pairwise unless there is a lot of missingness 
- [ ] Merge correctly. If possible always use rbind. Why bind_rows is faster, it does introduce NA and and sometimes does not catch errors when binding. 
- [ ] Factors for indexing columns names should be changed to characters 
- [ ] Table function does not show na's unless you indicate to do so. Use (useNa="always") if you want NA in your table
- [ ] Remember to ungroup if necessary when using dplyr
- [ ] Set seed
- [ ] Make sure correct number of observations and variables are what goes into the models (don't include ids and ensure **outcome variable** is not included in the X variables)
- [ ] Save outputs
- [ ] Save version of Code runs
- [ ] Comments to ensure your code is readable and understandable 
- [ ] **Understand R function before usage**
- [ ] **Hand checks outputs:** Manually check few of the outputs to ensure everything is as it supposed to be
