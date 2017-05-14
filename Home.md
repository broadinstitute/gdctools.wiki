
# Welcome to the GDCtools Wiki pages

GDCtools is a set of Python and UNIX CLI utilities to simplify interaction with the [NIH/NCI Genomics Data Commons](https://gdc.cancer.gov/).  The GDC is the next-generation storage warehouse for genomic data.  It was inspired by lessons learned and technologies developed during [The Cancer Genome Atlas project (TCGA)](https://en.wikipedia.org/wiki/The_Cancer_Genome_Atlas), in the hope of extending them to a wide range of future genomics projects funded through the National Cancer Institute (NCI) of the National Institutes of Health (NIH).

This GDCtools package is the offshoot of efforts at the Broad Institute to connect the [GDAC Firehose pipeline and portal](http://firebrowse.org) developed in TCGA to use the GDC as its primary source of data.  The ultimate goal of this package, though, goes beyond simply connecting Firehose to the GDC: we aim to provide a set of Python bindings and UNIX cli wrappers to the GDC application programming interface (API) that are vastly simpler to use for the majority of common operations.  For more context on the origin and use of GDCtools, see the [README](https://github.com/broadinstitute/gdctools/blob/master/README.md) and [this pictorial overview](https://docs.google.com/viewer?url=https://github.com/broadinstitute/gdctools/files/825892/GDCtools-overview.pdf).

Corresponding Author: Michael S. Noble  (mnoble@broadinstitute.org)  
Contributing Authors: Timothy DeFreitas (timdef@broadinstitute.org)
                      David Heiman      (dheiman@broadinstitute.org)