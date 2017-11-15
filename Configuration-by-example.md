Most of the tools in this repository support a large number of options, and specifying all of them as command line flags can get tedious and error prone. To simplify that process, each tool also accepts a [configuration file](https://docs.python.org/2/library/configparser.html#module-ConfigParser) in which the respective command line flag appears as a configuration variable. This page explains how the hierarchy of default values, configuration files and command line flags interoperate, and how the tools use them to decide which cases/projects/programs etc to operate upon during execution.  We highlight sections of a [config file excerpted directly from the repository](https://github.com/broadinstitute/gdctools/blob/master/tests/tcgaSmoketest.cfg) and discuss how it is used within the [regression test Makefile](https://github.com/broadinstitute/gdctools/blob/master/tests/Makefile).  Much of this discussion is drawn directly from the comments within the [GDCtool.py::config_*](https://github.com/broadinstitute/gdctools/blob/master/gdctools/GDCtool.py) family of methods.

## How The Runtime Configuration is Determined
The runtime configuration (or more simply *configuration*) of each GDCtool is the cumulative state describing how each tool will operate.  Using *gdc_mirror* as an example, the configuration defines the cases, projects or programs of data that will downloaded, where it will be written, et cetera.  The configuration for each GDCtool comes from several *scopes*:

  - built in defaults
  - configuration files
  - command line flags

in order of increasing precedence (CLI flags being highest, i.e. setting ```--cases <something>``` at the command line will override a ```CASES:``` entry in a configuration file).  After scoping the values of every configuration variable, each tool then intersects the *explicitly-supplied* and *implicitly-derived* values to ultimately decide what to process (e.g. cases/projects/programs to download, dice, etc).  Implicit values for configuration variables are derived from explicit values as follows:

 - specifying a case implies selection of the project & program to which it belongs
 - specifying a project implies selection of the program to which it belongs
 - specifying ONLY a program implicitly specifies all projects & cases within that program
 - specifying ONLY a project implicitly specifies all cases for that project AND the program to which it belongs

As concrete example, consider the config file snippet
```
PROJECTS: TCGA-ACC, TCGA-LAML
CASES: TCGA-OR-A5L1,TCGA-OR-A5K2,TCGA-IG-A3YB,TCGA-L5-A4OI,TCGA-AB-2959,TCGA-AB-2850,TCGA-D3-A3C7,TCGA-EE-A3J8
```
The CASES variable specifies that 8 TCGA cases should be processed, which just so happens to be 2 cases from each of the TCGA-ACC, TCGA-LAML, TCGA-ESCA and TCGA-SKCM projects, respectively; while the PROJECTS variable indicates that 2 TCGA projects should be processed.  If this were part of a config file supplied to *gdc_mirror*, then the intersection rule would limit the projects it downloads to only 2 and result in only 4 cases being downloaded.  If we supplied the exact same config file to *gdc_dice* but also specified the ```--projects TCGA-ACC``` command line flag, then only 1 project and 2 cases would be diced.  Finally, note that nearly all GDCtools utilities need at least 1 case, project or program to be specified as a prerequisite to nominal operation.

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
TCGA-ACCSKCM: TCGA-ACC,TCGA-SKCM
```

Observe that many command line flags (and their corresponding config file variables) are shared by most of the tools, but some tools also offer options that pertain only to their execution.  Each command line flag supported  by a tool can also be set as a variable of the same name, within a config file section with the same name as the tool.  Finally, note that to enhance readability here we will use the terms ```option```, ```config variable```, ```variable``` and ```command line flag``` interchangeably. 

### `[DEFAULT]`
This section lists options common to all gdctools. `ROOT_DIR` is the enclosing folder where data will be stored (though this can be overridden by each tool). Note that `%(ROOT_DIR)` evaluates to the root directory, allowing other config options to make relative paths, such as `%(ROOT_DIR)/mirror`. `LOG_DIR` & `REFERENCE_DIR` specify where tool execution logs & reference data will be stored, respectively. `PROJECTS`, `PROGRAMS`, & `CASES` allow you to filter which data is retrieved from the GDC. In the above example we simplify and shorten the runtime of `make test` by choosing only 2 patients from each of 4 cohorts (ACC, LAML, OV, and SKCM): 1 blood tumor (TB), 1 MET (TM) and 2 primaries (TP). The `DATESTAMPS` provides a quick way to check what dates are present for a given set of gdctool data (i.e when a mirror, dicer, etc. was run with this config).

### `[mirror]`
You can change where the mirror root directory with `DIR`, and the logs directory with `LOG_DIR`.

### `[dice]`
You can change where the mirror root directory with `DIR`, and the logs directory with `LOG_DIR`.

### `[loadfiles]`
In addition to the root dir, you can add a text file that lists samples to ignore when generating loadfiles.

### `[reports]`
Similar to the loadfiles, you can `BLACKLIST` certain files and link redactions with the `REDACTIONS_DIR`

### `[aggregates]`
A common request at the Broad is to create aggregate datasets. For example, an oncologist studying brain cancers might be interested in both GBM (glioblastoma multiforme) and LGG (Lower Grade Glioma). This section allows you to define aggregate projects by specifying a name, and the projects they consist of. In this example, an aggregate is created by combining ACC & OV.