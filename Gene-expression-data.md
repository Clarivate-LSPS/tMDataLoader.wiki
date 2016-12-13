# Gene Expression Data Loading Instructions

## Gene Expression Data Layout ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/tree/master/fixtures/Test%20Studies/Test%20Study_GSE0/ExpressionDataToUpload))

To load Expression Data you should have following files in your study directory:
```
<STUDY_NAME>_<STUDY_ID>
...
\-ExpressionData
  \-<STUDY_NAME>_<STUDY_ID>_Subject_Sample_Mapping_File.txt
  \-<STUDY_NAME>_<STUDY_ID>_Gene_Expression_Data_<DATA_TYPE>.txt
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
* platform - gene platform ID. It should be UPPERCASE, it can't start with "GSE".
* tissuetype - tissue type (i.e. Blood)
* attr1 - custom attribute 1. Optional
* attr2 - custom attribute 2. Optional
* category_cd - multi-level category, separated by '+' symbol, used to build path in tree

### `category_cd` placeholders

Usually category_cd converts to path as is. So, if you have `category_cd`=Expression Data+GPL100+Blood you should expect following path in tree under study root: /<Study Path>/Expression Data/GPL100/Blood/. But you can use special keywords as tokens which will be automatically replaced with corresponding values.

* PLATFORM - this token is replaced with `Platform Title` from the Platform File for the Platform ID indicated in the `Platform` column
* TISSUETYPE - value from `tissuetype` column
* ATTR1 - value from `attr1` column
* ATTR2 - value from `attr2` column

## Data file ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/blob/master/fixtures/Test%20Studies/Test%20Study_GSE0/ExpressionDataToUpload/Test%20Study_GSE0_Gene_Expression_Data_R.txt))

The file contains gene expression data. Values meaning defined by last letter in data file name.

### Columns

The first column contains Probes. All other columns contains values for corresponding samples (defined in header).

### Data Types

The last symbol in data file name (before extension) is one of following letters: 
`R` - raw data. Values is a raw data, which should be transformed to calculate log2 value and z-score.
`L` - log2 data. Values is a log2 data, raw values can be restored and z-score calculated.
`T` and `Z` - z-score data. Has same meaning, value will be written to z-score without modifications if it in range of (-2.5; 2.5). It will be truncated to this range otherwise.

### Platform File
GEO platform files for gene array data can be downloaded and used directly in the format provided. A custom platform file can also be created. The platform file should start with three metadata strings containing platform ID, name and species. The metadata lines should be at the beginning of the file and before the table header and start with ‘#’ symbol. Example


\#PLATFORM_ID: GEX_TST  

\#PLATFORM_TITLE: Test GEX Platform  

\#SPECIES: Homo Sapiens  


| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

| Tables        | Are           | Cool  |Cool  |
| ------------- |:-------------:| -----:|-----:|
| col 3 is      | right-aligned | $1600 | $1600 |
| col 2 is      | centered      |   $12 |   $12 |
| zebra stripes | are neat      |    $1 |    $1 |


    |ID|GENE_SYMBOL|ENTREZ_GENE_I|GENE TITLE                                    
    |:---:|:---:|:----------:|:---------------:
    |1007_s_at	        |DDR1	|780	        |discoidin domain receptor tyrosine kinase 1  
    |1053_at	        |RFC2	|5982	        |replication factor C (activator 1) 2, 40kDa  
    |117_at	        |HSPA6	|3310	        |heat shock 70kDa protein 6 (HSP70B')         
    |121_at	        |PAX8	|7849	        |paired box 8                                
    |1255_g_at	        |GUCA1A	|2978	        |guanylate cyclase activator 1A (retina)       

