# Clinical Data Loading Instructions

## Clinical Data Layout ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/tree/master/fixtures/Test%20Studies/Test%20Study_GSE0/ClinicalDataToUpload))

To load Clinical Data you should have following files in your study directory:
```
<STUDY_NAME>_<STUDY_ID>
...
\-ClinicalData
  \-<STUDY_NAME>_<STUDY_ID>_Mapping_File.txt
  \-<CLINICAL_DATA_FILE1>.txt
  ...
  \-<CLINICAL_DATA_FILEN>.txt
...
```

## Mapping file ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/blob/master/fixtures/Test%20Studies/Test%20Study_GSE0/ClinicalDataToUpload/Test%20Study_GSE0_Mapping_File.txt))

The mapping file should contain 5 required columns (filename, category_cd, col_nbr, data_label, data_label_source) and may contain two optional columns for data validation purposes (variable_type and validation_rules).

### Columns
* filename - references to data file
* category_cd - multi-level variable category, separated by '+' symbol
* col_nbr - number of column from data file to obtain variable value
* data_label - name of variable
* data_label_source - in conjunction with special value (`\`) in data_label may be used to form dynamic variable name
* variable_type - type of variable (Numerical, Text, Date, Categorical)
* validation_rules - list of variable specifications separated by `;` (see bellow)

### `category_cd` loading

`Category_cd` contains path to variable separated by `+`. Target variable path will be combined from the study path, `category_cd`, `data_label`, `data_value` (for non-numeric variables) and visit_name. Empty values will be omitted from path.  

Effectively result path is concatenation of the followings: `STUDY_PATH+CATEGORY_CD+DATALABEL+DATAVALUE+VISITNAME`.  
I.e., if study loaded to `/Test Studies/Test Study_GSE0/,` `data_label` = 'Sex', `data_value` = 'Female', `visit_name` = 'v1', `category_cd` = 'Clinical Data+Demographics', then result path will be `'/Test Studies/Test Study_GSE0/Sex/Female/v1/'`.

You can change rules for `category_cd` building. 

If you enable `visitNameFirst` option either in config or with `--visit-name-first` command line switcher, then `VISITNAME` and `DATAVALUE` will be reordered: `STUDY_PATH+CATEGORY_CD+VISITNAME+DATALABEL+DATAVALUE`. For the sample above you will get `'/Test Studies/Test Study_GSE0/Sex/v1/Female/'`.

If you specify VISITNAME, DATALABEL or DATAVALUE in category_cd, then they will not be added to the end of path. For example, it may be useful if you want to place `VISITNAME` before `DATALABEL`, then you can just use the following value for category_cd: `'Clinical Data+Demographics+VISITNAME+DATALABEL+DATAVALUE'` or just: `'Clinical Data+Demographics+VISITNAME'`.  
Both variants will produce the same variable path: `'/Test Studies/Test Study_GSE0/v1/Sex/Female/'`.  

If you want to use `+` in your category_cd, then read '`+` special handling' section.  

For advanced path building using multiple variables read 'Using tags' section.

### `+` special handling

