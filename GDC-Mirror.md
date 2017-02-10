# `gdc_mirror`

`gdc_mirror` provides a flexible mechanism for downloading data from the GDC. The mirror can download the data whole-sale, or filter to very specific criteria such as one particular case or data category. The resulting data is organized in a human-readable directory structure.

## Usage
```
gdc_mirror [-c Config] [OPTIONS]

Options:
  -h, --help            show this help message and exit
  --verbose             set verbosity level [None]
  --version             show program's version number and exit
  -l LOG_DIR, --log-dir LOG_DIR
                        Folder to store logfiles
  -c CONFIG [CONFIG ...], --config CONFIG [CONFIG ...]
                        One or more configuration files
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
  -w WORKFLOW_TYPE, --workflow-type WORKFLOW_TYPE
                        Mirror only data of thisworkflow type
  -f, --force-download  Download files even if already mirrored locally. (DO
                        NOT use during incremental mirroring)

```
Note that there are numerous options for filtering, including project, program, case id, & workflow type. These options can also be written in a config file, to facilitate automation. 

For more details on the config file format, see this [wiki page](https://github.com/broadinstitute/gdctools/wiki/Configuration-by-example).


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

Finally, here is an abbreviated version of the directory structure produced when the gdctools smoketests are run:

```
mirror/
└── TCGA
    ├── TCGA-CHOL
    │   ├── Biospecimen
    │   │   └── Biospecimen_Supplement
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-4G-AAZR.71c929b8-af88-4fc7-bc35-a18c54c1b9c5.xml
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-4G-AAZR.71c929b8-af88-4fc7-bc35-a18c54c1b9c5.xml.md5
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W5-AA2G.19a04cf2-3610-486d-ba37-55a0b0f45e9d.xml
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W5-AA2G.19a04cf2-3610-486d-ba37-55a0b0f45e9d.xml.md5
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W5-AA30.48a7951c-58c2-4bb4-9c8e-bf25a7bbc378.xml
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W5-AA30.48a7951c-58c2-4bb4-9c8e-bf25a7bbc378.xml.md5
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W6-AA0S.11221f71-7acb-4dc7-948d-212ef109978a.xml
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-W6-AA0S.11221f71-7acb-4dc7-948d-212ef109978a.xml.md5
    │   │       ├── nationwidechildrens.org_biospecimen.TCGA-ZH-A8Y1.a3153085-83c3-46ae-bd99-924c6a40caeb.xml
    │   │       └── nationwidechildrens.org_biospecimen.TCGA-ZH-A8Y1.a3153085-83c3-46ae-bd99-924c6a40caeb.xml.md5
    │   ├── Clinical
    │   │   └── Clinical_Supplement
    │   │       ├── nationwidechildrens.org_clinical.TCGA-4G-AAZR.b2216109-fde8-4ea8-8aaf-9aee5893ead9.xml
    │   │       ├── nationwidechildrens.org_clinical.TCGA-4G-AAZR.b2216109-fde8-4ea8-8aaf-9aee5893ead9.xml.md5
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W5-AA2G.167ccfb5-1229-4870-bda6-6b90363fb4aa.xml
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W5-AA2G.167ccfb5-1229-4870-bda6-6b90363fb4aa.xml.md5
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W5-AA30.fe90b8c3-3100-41ba-a39e-40d3144c9d96.xml
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W5-AA30.fe90b8c3-3100-41ba-a39e-40d3144c9d96.xml.md5
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W6-AA0S.02608799-2075-4089-aef4-143647a12265.xml
    │   │       ├── nationwidechildrens.org_clinical.TCGA-W6-AA0S.02608799-2075-4089-aef4-143647a12265.xml.md5
    │   │       ├── nationwidechildrens.org_clinical.TCGA-ZH-A8Y1.a0bc5b52-c32b-47cd-9962-e52eb60707bd.xml
    │   │       └── nationwidechildrens.org_clinical.TCGA-ZH-A8Y1.a0bc5b52-c32b-47cd-9962-e52eb60707bd.xml.md5
...
    │   └── metadata
    │       ├── 2016_12_13
    │       │   └── metadata.TCGA-CHOL.2016_12_13.json
    │       └── 2017_02_08
    │           └── metadata.TCGA-CHOL.2017_02_08.json
    ├── TCGA-LAML
    │   ├── Biospecimen
    │   │   └── Biospecimen_Supplement
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2906.92bc9f18-1fc7-4651-a6d4-9fa2adf84a24.xml
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2906.92bc9f18-1fc7-4651-a6d4-9fa2adf84a24.xml.md5
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2954.c8fefb15-7ae2-475b-985c-3c645d3d3375.xml
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2954.c8fefb15-7ae2-475b-985c-3c645d3d3375.xml.md5
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2963.0baaa689-2ccb-4138-8bc9-98bab391f655.xml
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2963.0baaa689-2ccb-4138-8bc9-98bab391f655.xml.md5
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2979.4d46cdb4-10d2-432d-bede-f3d3dc6ec713.xml
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-2979.4d46cdb4-10d2-432d-bede-f3d3dc6ec713.xml.md5
    │   │       ├── genome.wustl.edu_biospecimen.TCGA-AB-3006.71299d55-edac-46f0-8a1a-51faaa28b447.xml
    │   │       └── genome.wustl.edu_biospecimen.TCGA-AB-3006.71299d55-edac-46f0-8a1a-51faaa28b447.xml.md5
    │   ├── Clinical
    │   │   └── Clinical_Supplement
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2906.e0b515aa-ce92-4433-9041-1077dabc2942.xml
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2906.e0b515aa-ce92-4433-9041-1077dabc2942.xml.md5
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2954.45c83293-669b-4660-865e-ae9eb14881d7.xml
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2954.45c83293-669b-4660-865e-ae9eb14881d7.xml.md5
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2963.bc41601c-0dec-4201-a973-66c12637b2d4.xml
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2963.bc41601c-0dec-4201-a973-66c12637b2d4.xml.md5
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2979.3d2fdc32-13fb-43e4-b4f8-8a21718c906b.xml
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-2979.3d2fdc32-13fb-43e4-b4f8-8a21718c906b.xml.md5
    │   │       ├── genome.wustl.edu_clinical.TCGA-AB-3006.19503c8d-539b-48d5-aa41-627ae3317238.xml
    │   │       └── genome.wustl.edu_clinical.TCGA-AB-3006.19503c8d-539b-48d5-aa41-627ae3317238.xml.md5
...
    │   └── metadata
    │       └── 2017_02_08
    │           └── metadata.TCGA-LAML.2017_02_08.json
...
```