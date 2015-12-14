# Gene Expression Data Loading Instructions

## Gene Expression Data Layout ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/tree/master/fixtures/Test%20Studies/Test%20Study_GSE0/ExpressionDataToUpload))

To load Expression Data you should have following files in your study directory:
```
<STUDY_NAME>_<STUDY_ID>
...
\-ExpressionData
  \-<STUDY_NAME>_<STUDY_ID>_Subject_Sample_Mapping_File.txt
  \-<STUDY_NAME>_<STUDY_ID>_Gene_Expression_Data_<R|L|T|Z>.txt
  \-<GENE_PLATFORM_NAME>.txt
...
```

## Mapping file ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/blob/master/fixtures/Test%20Studies/Test%20Study_GSE0/ExpressionDataToUpload/Test%20Study_GSE0_Subject_Sample_Mapping_File.txt))

The file contains mapping between samples and corresponding subjects. It also contains additional information about samples - such as tissue type and optional attributes (attr1, attr2). Finally, it has category_cd which used to determine path to sample related expression data.

### Columns

The mapping file should contain 9 columns (study_id, site_id, subject_id, sample_cd, platform, tissuetype, attr1, attr2, category_cd).

* study_id - study identifier (should be same for all samples)
* site_id - samples's site. Optional
* subject_id - subject identifier
* sample_cd - sample code, should match record from data file
* platform - gene platform name
* tissuetype - tissue type (i.e. Blood)
* attr1 - custom attribute 1. Optional
* attr2 - custom attribute 2. Optional
* category_cd - multi-level category, separated by '+' symbol, used to build path in tree

### `category_cd` placeholders

Usually category_cd converts to path as is. So, if you have `category_cd`=Expression Data+GPL100+Blood you should expect following path in tree under study root: /<Study Path>/Expression Data/GPL100/Blood/. But you can use special keywords as tokens which will be automatically replaced with corresponding values.

* PLATFORM - value from `platform` column
* TISSUETYPE - value from `tissuetype` column
* ATTR1 - value from `attr1` column
* ATTR2 - value from `attr2` column

## Data file ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/blob/master/fixtures/Test%20Studies/Test%20Study_GSE0/ExpressionDataToUpload/Test%20Study_GSE0_Gene_Expression_Data_R.txt))

