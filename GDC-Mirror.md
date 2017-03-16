# `gdc_mirror`

The `gdc_mirror` tool provides a simple but flexible mechanism for downloading data from the GDC, supporting retrieval either in bulk or filtered to very specific criteria such as a single case or data category. The mirrored data is organized in a human-readable directory structure, with persistent metadata so that files which are already in the local mirror need not be downloaded again.  By default this tool will mirror harmonized data from the GDC, but [legacy data](https://gdc-portal.nci.nih.gov/legacy-archive) may also be mirrored as described below.  

## Usage
```
gdc_mirror [-c Config] [OPTIONS]

Options:
  -h, --help            show this help message and exit
  --verbose             Each time specified, increment verbosity level [None]
  --version             show program's version number and exit
  -c CONFIG [CONFIG ...], --config CONFIG [CONFIG ...]
                        One or more configuration files
  -l LOG_DIR, --log-dir LOG_DIR
                        Directory where logfiles will be written
  -g program [program ...], --programs program [program ...]
                        Process data ONLY from these GDC programs
  -p project [project ...], --projects project [project ...]
                        Process data ONLY from these GDC projects
  --cases case_id [case_id ...]
                        Process data ONLY from these GDC cases
  -m MIRROR_DIR, --mirror-dir MIRROR_DIR
                        Root of mirrored data folder tree
  -d category [category ...], --data-categories category [category ...]
                        Mirror only these data categories. Many data
                        categories have spaces, use quotes to delimit
  -L, --LEGACY          Retrieve legacy data (e.g. TCGA HG19), instead of data
                        harmonized at the GDC (the default)
  -w WORKFLOW_TYPE, --workflow-type WORKFLOW_TYPE
                        Mirror only data of thisworkflow type
  -f, --force-download  Download files even if already mirrored locally. (DO
                        NOT use during incremental mirroring)
```
Note that to facilitate automation these options can also be saved in a [configuration file, as described here](https://github.com/broadinstitute/gdctools/wiki/Configuration-by-example).

## Mirror Directory structure

Data is organized into a directory structure based on program, project, category, and type, following this basic structure:

```
mirror/
└── program
    ├── project
    │   ├── data_category
    │   │   ├── data_type
    │   │   │   ├── data.txt
    │   │   │   └── data2.txt
    │   │   └── data_type2
    │   └── metadata
    │       └── date
    │           └── metadata.json
    └── project2
        ├── data_category
        │   └── data_type
        │       ├── data.txt
        │       └── data2.txt
        ├── data_category2
        │   └── data_type
        └── metadata
```

In addition, note that file metadata is stored in a special folder and is stamped with the date that the mirror was run. This allows one mirror to track file provenance across time periods without duplicating the files themselves. Downstream, the dicer & reports can selectively include data from the mirror based on the cutoff date.

### Example: TCGA smoketest

Finally, here is an abbreviated version of the directory structure produced when the gdctools `make test` is run:

```
mirror
└── TCGA
    ├── TCGA-ACC
    │   ├── Biospecimen
    │   │   └── Biospecimen_Supplement
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-OR-A5K2.2fde5970-89ee-46d3-ad62-8172804ca952.xml
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-OR-A5K2.2fde5970-89ee-46d3-ad62-8172804ca952.xml.md5
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-OR-A5L1.2c6c5c9b-2ac1-46aa-83ef-401cb9e20bfc.xml
    │   │       └── nationwidechildrens.org_biospecimen.TCGA-OR-A5L1.2c6c5c9b-2ac1-46aa-83ef-401cb9e20bfc.xml.md5
    │   ├── Clinical
    │   │   └── Clinical_Supplement
    │   │       ├── nationwidechildrens.org_clinical.TCGA-OR-A5K2.e3e4a2d6-e5d6-46ec-8cef-d5b15ca4d9e4.xml
    │   │       ├── nationwidechildrens.org_clinical.TCGA-OR-A5K2.e3e4a2d6-e5d6-46ec-8cef-d5b15ca4d9e4.xml.md5
    │   │       ├── nationwidechildrens.org_clinical.TCGA-OR-A5L1.dba7fa86-f439-4d98-8bc0-b5879dac0acc.xml
    │   │       └── nationwidechildrens.org_clinical.TCGA-OR-A5L1.dba7fa86-f439-4d98-8bc0-b5879dac0acc.xml.md5
    │   ├── Copy_Number_Variation
    │   │   ├── Copy_Number_Segment
    │   │   │   ├── BLAIN_p_TCGA_282_304_b2_N_GenomeWideSNP_6_D05_1348482.grch38.seg.a774d500-8c68-4071-a3b1-328f346b417c.txt
...
    │   └── metadata
    │       ├── 2017_03_03
    │       │   └── metadata.TCGA-ACC.2017_03_03.json
    │       └── 2017_03_04
    │           └── metadata.TCGA-ACC.2017_03_04.json
    ├── TCGA-LAML
    │   ├── Biospecimen
    │   │   └── Biospecimen_Supplement
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2850.b4eb4ea4-73d4-4251-a2d8-8743de531dbf.xml
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2850.b4eb4ea4-73d4-4251-a2d8-8743de531dbf.xml.md5
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2959.2a69a436-a351-49c1-8c61-c70fa95f171b.xml
    │   │       └── genome.wustl.edu_biospecimen.TCGA-AB-2959.2a69a436-a351-49c1-8c61-c70fa95f171b.xml.md5
    │   ├── Clinical
    │   │   └── Clinical_Supplement
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2850.0583920c-278c-42db-a4cb-f75c0b2a6306.xml
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2850.0583920c-278c-42db-a4cb-f75c0b2a6306.xml.md5
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2959.db8d976c-6207-4f58-8656-4c00887d8800.xml
    │   │       └── genome.wustl.edu_clinical.TCGA-AB-2959.db8d976c-6207-4f58-8656-4c00887d8800.xml.md5
...
```
### Legacy Data
The GDC offers both [harmonized](https://gdc.cancer.gov/about-data/gdc-data-harmonization) and [legacy](https://gdc-portal.nci.nih.gov/legacy-archive) data, and by default the GDCtools suite will retrieve and process the (newer) harmonized data. As a convenience, however, the *gdc_mirror* tool offers a `-LEGACY`flag, which when specified has the following effects:
* Ensures that api requests are routed to the GDC legacy API
* Which ensures that legacy program data are returned (e.g. TCGA HG19)
* Turns OFF strict file processing: returned data files are thus mirrored "as is," i.e. verbatim, regardless of file type (or extension), with no UUID inserted into names of mirrored files
* Prohibits subsequent processing, e.g. dicing: the GDCtools suite ONLY supports MIRRORING of legacy data, nothing else
