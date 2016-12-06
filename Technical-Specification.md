## Introduction

This repository contains Python and UNIX CLI utilities to simplify interaction with the NIH/NCI Genomics Data Commons. 

# Command Line Tools

### Configuration file

Most command line tools accept a configuration file that lists common options, such as mirror and dice directories, and which projects to operate on. An example is shown here:

```
[DEFAULT]
ROOT_DIR: ./tests
LOG_DIR: %(ROOT_DIR)s/logs
REFERENCE_DIR: %(ROOT_DIR)s/reference
PROGRAMS: TCGA
DATESTAMPS: %(ROOT_DIR)s/datestamps.txt
PROJECTS: TCGA-UVM,TCGA-LAML,TCGA-SKCM,TCGA-CHOL,TCGA-THCA
CASES: TCGA-W6-AA0S, TCGA-4G-AAZR, TCGA-W5-AA30, TCGA-ZH-A8Y1, TCGA-W5-AA2G, TCGA-AB-2906, TCGA-AB-3006, TCGA-AB-2979, TCGA-AB-2963, TCGA-AB-2954, TCGA-D3-A3C6, TCGA-EB-A431, TCGA-D3-A3BZ, TCGA-EE-A2MM, TCGA-WE-A8K1, TCGA-DJ-A3UZ, TCGA-ET-A3BX, TCGA-EM-A2CP, TCGA-EM-A4FM, TCGA-FY-A40L, TCGA-WC-A883, TCGA-VD-AA8P, TCGA-YZ-A982, TCGA-V4-A9EU, TCGA-V4-A9EK

[mirror]
DIR: %(ROOT_DIR)s/mirror

[dice]
DIR: %(ROOT_DIR)s/dice

[loadfiles]
DIR: %(ROOT_DIR)s/loadfiles
FILTERED_SAMPLES: %(ROOT_DIR)s/loadfiles/filtered_samples.txt

[reports]
DIR: %(ROOT_DIR)s/sample_reports
HEATMAPS_DIR: %(ROOT_DIR)s/heatmaps
REDACTIONS_DIR: %(ROOT_DIR)s/redactions
BLACKLIST: %(ROOT_DIR)s/config/blacklist.tsv

[aggregates]
TCGA-UVMTHCA: TCGA-UVM,TCGA-THCA
```


## `gdc_mirror`

`gdc_mirror` retrieves files from the GDC, and can be configured to retrieve very specific sets of data, such as only CNV data for TCGA-ACC, or only a particular set of cases. The mirror queries the GDC api for a list of files and metadata, then downloads each file into an organized directory structure on disk.

### Mirror file structure

```
root
+--<program>
|  +--<project>
|  |  +--<data_category>
|  |  |  +--<data_type>
|  |  |  |  +--data.txt
|  |  |  |  +--data.txt
|  |  |  +--<data_type>
|  |  |  +--<data_type>
|  |  |  +--<metadata>
|  |  |     +--metadata.json
|  |  +--<data_category>
|  +--<project>
```

## `gdc_dice`

`gdc_dice` converts the raw data downloaded in a mirror into a common format recognized by GDAC algorithms, with one file per sample per data type. Raw files that span more than one sample are split up, in a process referred to as "dicing". A dicing can only be performed on a successful mirror, and will have the same datestamp. Where the datestamps are stored is a configuration option. Since the two have the same datestamp, we can easily compare metadata between the mirror and dicer.

### Dice file structure

```
root
+--<program>
|  +--<project>
|  |  +--<annotation>
|  |  +--<annotation>
|  |  +--<annotation>
|  |  |  +--data.txt
|  |  |  +--data.txt
|  |  +--<metadata>
|  |  |  +--<datestamp>
|  |  |     +--metadata.tsv
```

## `create_loadfile`
`create_loadfile` is used to create data freezes (loadfiles), which associate samples with each annotation in a matrix format suitable for analyses or for upload to an analysis engine such as Firehose or FireCloud.

## `sample_report`
`sample_report` creates GDAC-style Nozzle reports detailing the diced data.

## `gdc_ls`
`gdc_ls` queries the GDC api and lists available cases, files, and projects.