Many of the tools in this repository support a large number of options, and specifying each at the command line can get tedious and error prone. To ameliorate the issue, each tool accepts a configuration file with a common syntax & options. This page guides you through the accepted options and provides an example that can be run with `make test`.

## Example Configuration File 
```
[DEFAULT]
ROOT_DIR: ./sandbox
LOG_DIR: %(ROOT_DIR)s/logs
REFERENCE_DIR: %(ROOT_DIR)s/reference
PROGRAMS: TCGA
DATESTAMPS: %(ROOT_DIR)s/datestamps.txt
PROJECTS: TCGA-ACC,TCGA-LAML,TCGA-OV,TCGA-SKCM
CASES: TCGA-OR-A5L1,TCGA-OR-A5K2,TCGA-AB-2959,TCGA-AB-2850,TCGA-72-4233,TCGA-24-2295,TCGA-D3-A3C7,TCGA-EE-A3J8

[mirror]
DIR: %(ROOT_DIR)s/mirror
LOG_DIR: %(ROOT_DIR)s/logs/mirror

[dice]
DIR: %(ROOT_DIR)s/dice
LOG_DIR: %(ROOT_DIR)s/logs/dice

[loadfiles]
DIR: %(ROOT_DIR)s/loadfiles
FILTERED_SAMPLES: %(ROOT_DIR)s/loadfiles/filtered_samples.txt

[reports]
DIR: %(ROOT_DIR)s/sample_reports
REDACTIONS_DIR: %(ROOT_DIR)s/redactions
BLACKLIST: %(ROOT_DIR)s/config/blacklist.tsv

[aggregates]
TCGA-ACCOV: TCGA-ACC,TCGA-OV
```

Note that there are some common options, as well as options specific to a particular gdctool, as well as a way to specify aggregate cohorts (projects). Let's examine each section individually:

### `[DEFAULT]`
This section lists options common to all gdctools. `ROOT_DIR` is the enclosing folder where data will be stored (though this can be overridden by each tool). Note that `%(ROOT_DIR)` evaluates to the root directory, allowing other config options to make relative paths, such as `%(ROOT_DIR)/mirror`. `LOG_DIR` & `REFERENCE_DIR` specify where tool execution logs & reference data will be stored, respectively. `PROJECTS`, `PROGRAMS`, & `CASES` allow you to filter which data is retrieved from the GDC. In this example, we simplify and shorten the runtime of `make test` by choosing only 2 patients from each of 4 cohorts (ACC, LAML, OV, and SKCM): 1 blood tumor (TB), 1 MET (TM) and 2 primaries (TP). The `DATESTAMPS` provides a quick way to check what dates are present for a given set of gdctool data (i.e when a mirror, dicer, etc. was run with this config).

### `[mirror]`
You can change where the mirror root directory is with `DIR`, and the logs with `LOG_DIR`.

### `[dice]`
You can change where the mirror root directory is with `DIR`, and the logs with `LOG_DIR`.

### `[loadfiles]`
In addition to the root dir, you can add a txt file that lists samples to ignore when generating loadfiles.

### `[reports]`
Similar to the loadfiles, you can `BLACKLIST` certain files and link redactions with the `REDACTIONS_DIR`

### `[aggregates]`
A common request at the Broad is to create aggregate datasets. For example, an oncologist studying brain cancers might be interested in both GBM (glioblastoma multiforme) and LGG (Lower Grade Glioma). This section allows you to define aggregate projects by specifying a name, and the projects they consist of. In this example, an aggregate is created by combining THCA & UVM.