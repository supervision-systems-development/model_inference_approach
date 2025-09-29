**Replicating the results presented in the paper**
In order to replicate the results presented in the paper using pre-computed results, as used in the paper, all cells in the file "select_optimal_LPM.ipynb" have to be executed. For a correct execution, the following files are required in the same folder with the file:
```
idx_results_negative_validation_10_20_v6.json
idx_results_test_patterns_10_20_v6.json
idx_results_validation_0_321_v6.json
idx_sequences_all_positive_grades_2.csv
idx_sequences_negative_grades_v2.csv
```
The `.csv` files contain grade information and are included in this repository.
The `.json` files contain precalculated supervision results. These files are too large to be included in the repository and therefore can be found in the following OneDrive:
```
https://upvedues-my.sharepoint.com/:u:/g/personal/insanamr_upv_edu_es/ESt-7dMX6BVHmaYye_gdnsQB_sjXlia1Wk0vY2kRnlrMtg?e=C7jeim
https://upvedues-my.sharepoint.com/:u:/g/personal/insanamr_upv_edu_es/ETTXF0azYetOnEml4yyiFnwBw7oz5XZgSneWz8SPdMC-ZA?e=N1vEht
https://upvedues-my.sharepoint.com/:u:/g/personal/insanamr_upv_edu_es/EYdmDBAH729AqLvM91IwgGIBZBVn6-3Da2PPleq6L7ITvw?e=GFH2AL
```


**Calculating the results locally from logs using the supervision system and logs**

Initially, the logs need to be preprocessed using the `preprocessing_with_grades.ipynb` file. The original files containing logs and student final exam results can not be included in this repository, however, external logs and exam results can be imported. However, these external logs will need to be adjusted to fit the correct format. 

After the logs have been preprocessed, the results need to be calculated using the `calculate_results_using_supervision_system.ipynb`. In order to execute the file, the supervision system is required to be in the same folder. The supervision system can be found in this repository: `github.com/supervision-systems-development/graph-models`
Task models are also required to be present in the same folder, in a subfolder with models. A folder with models is included in the folder that has been used for calculating the results presented in the paper. 

The resulting `.json` files will include the precalculated results that will be usable by the `select_optimal_LPM.ipynb` file to select an optimal model based on results. 



The `.ipynb` files are adjusted for the purposes of this particular dataset and any other dataset will require adjustment according to the results. 

The source dataset cannot be published because of privacy concerns, however, the `.json` files linked in this repository contain the calculated results using the source dataset, but don't contain any information that cannot be published for privacy reasons, as the results contain solely the calculated percentages and grades. 

The calculation results depend on the exact distribution of the samples into training, validation and testing datasets and since this distribution is performed using a random shuffle in the preprocessing stage, the results with a different distribution might be slightly different. 

