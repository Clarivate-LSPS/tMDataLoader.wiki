# Meta Expression Data Loading Instructions

## Meta Data Layout ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/tree/master/fixtures/Test%20Studies/Test%20Study_GSE0/MetaDataToUpload))

To load Meta Data you should have following files in your study directory:
```
<STUDY_NAME>_<STUDY_ID>
...
\-MetaData
  \-<STUDY_NAME>_<STUDY_ID>_MetaData.txt
...
```

or for loading multiple studies metadata at once:

```
Studies_MetaData
\-MetaData.txt
```

## Meta Data file ([sample](https://github.com/ThomsonReuters-LSPS/tMDataLoader/blob/master/fixtures/Test%20Studies/Test%20Study_GSE0/MetaDataToUpload/TestStudy_GSE0_MetaData.txt)

The file contains study metadata fields.

### Columns

The mapping file may contains following columns (all except "Accession (Internal study_id)" are optional):

* Accession (Internal study_id) - study identifier (should be same for all samples)
* Title
* Description - study description
* Study design
* Completion date
* PI
* Study Owner
* Study Phase
* Blinding Procedure
* Study Type
* Duration of Study
* Number of Patients
* Number of Sites
* Route of Administration
* Dosing Regimen
* Group Assignment
* Type of Control
* Primary Endpoints
* Secondary Endpoints
* Inclusion Criteria
* Exclusion Criteria
* Subjects
* Gender Restriction
* Min Age
* Max Age
* Secondary IDs
* Development Partner
* GEO Platform
* Main Findings
* Area
* Drug name
* Condition
* Species (or Organism)

These fields may be used for study search (using "Filter" functionality in Transmart).

## NOTES

* This functionality also mostly covered by Faceted Search in Transmart GUI (Program Explorer)
* Search may not work for some study attributes (because this part of Transmart functionality currently in unstable state)
