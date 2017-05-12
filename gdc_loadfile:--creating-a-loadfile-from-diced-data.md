# `create_loadfile`

Though `gdc_dice` significantly normalizes the GDC data, one still needs a mechanism for defining a snapshot of data (or freeze) and/or loading the data into downstream analysis systems. This is where a _loadfile_ comes in to play: a tab-delimited text file that describes the relationship between entities (samples), annotations (attributes), and data files.  Such loadfiles have been used in analysis systems for TCGA and GDAN data, e.g.
Firehose and FireCloud; and can be useful in other ways, too, such as denoting a set of data used by a particular working group, as _freeze lists_ did for TCGA analysis working groups (AWGs). `gdc_loadfile` performs this function, generating loadfiles from diced GDC data.

## Usage

```
gdc_loadfile [-c CONFIG [CONFIG ...]] [OPTIONS] [datestamp]

options:
  datestamp             Use GDC data for a specific date. If omitted, the
                        latest available data will be used.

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
  -f FILE_PREFIX, --file_prefix FILE_PREFIX
                        Path prefix of each file referenced in loadfile
                        [defaults to value of dice_dir]
  -d DICE_DIR, --dice-dir DICE_DIR
                        Dir from which diced data will be read
  -o LOAD_DIR, --load-dir LOAD_DIR
                        Where generated loadfiles will be placed
```

Again, configuration options are shared with the dicer. For more details on the config file format, see this [wiki page](https://github.com/broadinstitute/gdctools/wiki/Configuration-by-example).

## Loadfile format
`create_loadfile` can generate both Firehose & FireCloud style loadfiles, both slight variations on the following TSV format:


|sample_id|individual_id|sample_type|tcga_sample_id|CNV__snp6|CNV__unfiltered__snp6|
|---------|-------------|-----------|--------------|---------|---------------------|
|CHOL-W5-AA2G-NB|CHOL-W5-AA2G|NB|TCGA-W5-AA2G-10|/dice/TCGA/TCGA-CHOL/CNV__snp6/TCGA-W5-AA2G-10A-01D-A419-01.0679dcba-7ae6-4afe-8e1c-6162ee12ba49.txt|/dice/TCGA/TCGA-CHOL/CNV__unfiltered__snp6/TCGA-W5-AA2G-10A-01D-A419-01.edecdd0a-4994-4543-a49d-1e9fb1c021fa.txt|
|CHOL-W5-AA2G-TP|CHOL-W5-AA2G|TP|TCGA-W5-AA2G-01|/dice/TCGA/TCGA-CHOL/CNV__snp6/TCGA-W5-AA2G-01A-11D-A416-01.285e7ce9-8463-4923-869c-dc9cc0408bb6.txt|/dice/TCGA/TCGA-CHOL/CNV__unfiltered__snp6/TCGA-W5-AA2G-01A-11D-A416-01.6d183f76-b5cd-456c-8657-a1b55ee4bcb5.txt|

Documentation on the semantics of FireCloud loadfiles can be found [here](https://software.broadinstitute.org/firecloud/documentation/topic?name=firecloud-help-topics#data-model).
For TCGA cohorts, `create_loadfile` will also generate loadfiles describing sample set relations, such as CHOL-W5-AA2G-TP being part of the CHOL-TP sample set. The loadfile directory is also broken up by project, and by date, similar to the dicer and mirror.