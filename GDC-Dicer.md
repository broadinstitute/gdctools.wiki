# `gdc_dice`

`gdc_dice` transforms the raw data files from a `gdc_mirror` and organizes them into a more analysis friendly format. During this process, the dicer performs a variety of preprocessing steps, including splitting multiple-sample files (such as MAFs), into one-file-per-sample, so that aggregations can be made across any sample set. It also ensures consistency of file formats within a data type.  Note that presently this tool requires *matplotlib* to be installed on your system.

## Usage

```
gdc_dice [-c CONFIG [CONFIG ...]] [OPTIONS] [datestamp]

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
  -m MIRROR_DIR, --mirror-dir MIRROR_DIR
                        Root folder of mirrored GDC data
  -d DICE_DIR, --dice-dir DICE_DIR
                        Root of diced data tree
  --dry-run             Show expected operations, but don't perform dicing
  -f, --force-dice      Skip detection of already diced files, and redice
                        everything
```

Many of the configuration options are shared with the mirror, and using the same configuration file for both is highly recommended.

For more details on the config file format, see this [wiki page](https://github.com/broadinstitute/gdctools/wiki/Configuration-by-example).

## Dicer directory structure

The dicer structure is considerably flatter than the mirror, organizing diced data into folders based on the annotation name assigned to the data file. These names have semantic meaning relevant to the analysis, rather than the attributes assigned by the GDC. This results in the following format:

```
dice/
└── program
    ├── project
    │   ├── annot
    │   │   ├── samp_id.uuid.txt
    │   │   └── samp_id2.uuid2.txt
    │   ├── annot2
    │   │   └── samp_id.uuid.txt
    │   └── metadata
    │       ├── diced_metadata.tsv
    │       ├── heatmap.png
    │       └── sample_counts.tsv
    └── project2
        ├── annot
        ├── annot2
        └── metadata
```

Note that in addition to the diced metadata, a heatmap and sample counts table is created, showing how many samples are available for each data type. The file names also include the TCGA id & the uuid of the file it was diced from.

### Example: TCGA smoketest

Here is an abbreviated version of the diced directory structure produced by the gdctools smoketest:

```
dice
└── TCGA
    ├── TCGA-CHOL
    │   ├── CNV__snp6
    │   │   ├── TCGA-W5-AA2G-01A-11D-A416-01.285e7ce9-8463-4923-869c-dc9cc0408bb6.txt
    │   │   ├── TCGA-W5-AA2G-10A-01D-A419-01.0679dcba-7ae6-4afe-8e1c-6162ee12ba49.txt
    │   │   ├── TCGA-W5-AA30-01A-31D-A416-01.996216dc-cf63-4fb9-bf34-679b59e2638d.txt
    │   │   ├── TCGA-W5-AA30-10A-01D-A419-01.d516957a-a332-4edf-a9b7-6d82f43d285a.txt
    │   │   ├── TCGA-W5-AA30-11A-11D-A416-01.57eef3ef-282a-4674-a302-ab64dae40407.txt
    │   │   ├── TCGA-W6-AA0S-01A-11D-A416-01.bd6dceb7-7b88-45e4-879c-10f9b34ee835.txt
    │   │   ├── TCGA-W6-AA0S-10A-01D-A419-01.d8e77344-7fde-4efe-a9f9-eaab3b0b14d1.txt
    │   │   ├── TCGA-ZH-A8Y1-01A-11D-A416-01.cdad9785-8bbe-44c6-8e7c-4c458c320a87.txt
    │   │   └── TCGA-ZH-A8Y1-10A-01D-A419-01.0bc5d863-6bc8-488d-906e-9f8c1293b7f6.txt
    │   ├── CNV__unfiltered__snp6
    │   │   ├── TCGA-W5-AA2G-01A-11D-A416-01.6d183f76-b5cd-456c-8657-a1b55ee4bcb5.txt
    │   │   ├── TCGA-W5-AA2G-10A-01D-A419-01.edecdd0a-4994-4543-a49d-1e9fb1c021fa.txt
    │   │   ├── TCGA-W5-AA30-01A-31D-A416-01.eba4a0bf-d7ec-4bb2-80ca-a887be42e45e.txt
    │   │   ├── TCGA-W5-AA30-10A-01D-A419-01.fa4c93bf-cdbf-4dfd-b00d-faf7e17e5f28.txt
    │   │   ├── TCGA-W5-AA30-11A-11D-A416-01.03d42448-8b86-4ad2-8bc7-78ef79aa0567.txt
    │   │   ├── TCGA-W6-AA0S-01A-11D-A416-01.dd8226f3-d76c-4774-b106-20c26a58d828.txt
    │   │   ├── TCGA-W6-AA0S-10A-01D-A419-01.59f4cce4-e4c4-48cd-bc93-d9c4293282a9.txt
    │   │   ├── TCGA-ZH-A8Y1-01A-11D-A416-01.bc153476-5448-4c1f-8cf0-1dd7498c3316.txt
    │   │   └── TCGA-ZH-A8Y1-10A-01D-A419-01.2c2447c7-8dab-4a57-95d5-8daa3bb8135d.txt
    │   ├── SNV__mutect
    │   │   ├── TCGA-3X-AAV9-01A-72D-A417-09.d017f172-7c7e-47a4-b2ca-61baedb397f9.maf.txt
    │   │   ├── TCGA-3X-AAVA-01A-11D-A417-09.d017f172-7c7e-47a4-b2ca-61baedb397f9.maf.txt
    │   │   ├── TCGA-3X-AAVB-01A-31D-A417-09.d017f172-7c7e-47a4-b2ca-61baedb397f9.maf.txt
    │   │   ├── TCGA-3X-AAVC-01A-21D-A417-09.d017f172-7c7e-47a4-b2ca-61baedb397f9.maf.txt
    │   │   ├── TCGA-3X-AAVE-01A-11D-A417-09.d017f172-7c7e-47a4-b2ca-61baedb397f9.maf.txt
...
    │   ├── mRNA__geneExp__FPKM
    │   │   ├── TCGA-W5-AA2G-01A-11R-A41I-07.72fe22ad-c90b-465c-aab6-20171dc4c315.txt
    │   │   ├── TCGA-W5-AA30-01A-31R-A41I-07.b10bce36-9f7c-48c1-9bb4-ccb24e6a2182.txt
    │   │   ├── TCGA-W5-AA30-11A-11R-A41I-07.e8eb099e-bbda-4e67-bf90-48b138cb6718.txt
    │   │   ├── TCGA-W6-AA0S-01A-11R-A41I-07.c9827dbb-2922-429c-a053-11aa7fe0fd4a.txt
    │   │   └── TCGA-ZH-A8Y1-01A-11R-A41I-07.5baedce8-0a05-44f8-9619-34a44576480f.txt
    │   ├── metadata
    │   │   └── 2017_02_08
    │   │       ├── TCGA-CHOL.2017_02_08.diced_metadata.tsv
    │   │       ├── TCGA-CHOL.2017_02_08.high_res.heatmap.png
    │   │       ├── TCGA-CHOL.2017_02_08.low_res.heatmap.png
    │   │       └── TCGA-CHOL.2017_02_08.sample_counts.tsv
...
    ├── TCGA-LAML
    │   ├── CNV__snp6
    │   │   ├── TCGA-AB-2906-03A-01D-0756-21.f684bbb5-3672-4d78-98da-b51678e60a73.txt
    │   │   ├── TCGA-AB-2906-11A-01D-0756-21.49361eac-f930-44c3-8a1e-d19e95ae613c.txt
    │   │   ├── TCGA-AB-2954-03A-01D-0756-21.34162ff3-a216-4eac-816d-7d3849961e17.txt
    │   │   ├── TCGA-AB-2954-11A-01D-0756-21.e409d7c1-c5fa-407f-a87c-8c8ea16043f7.txt
    │   │   ├── TCGA-AB-2963-03A-01D-0756-21.baf09275-dd5f-4879-93d3-20ff312d9c89.txt
    │   │   ├── TCGA-AB-2963-11A-01D-0756-21.7dca1194-4b33-43be-ad87-31961f22a82b.txt
    │   │   ├── TCGA-AB-2979-03A-01D-0756-21.b54a9165-1709-4a1a-b667-103351761f52.txt
    │   │   ├── TCGA-AB-2979-11A-01D-0756-21.9da18d9d-6286-4233-8352-23483031a6b6.txt
    │   │   ├── TCGA-AB-3006-03A-01D-0756-21.da5ab878-f346-47bc-84bc-6d5a3249ef25.txt
    │   │   └── TCGA-AB-3006-11A-01D-0756-21.297dca8c-b0a8-471f-af7f-773d923398f7.txt
    │   ├── CNV__unfiltered__snp6
    │   │   ├── TCGA-AB-2906-03A-01D-0756-21.d762da70-f086-4bb0-aa88-a48009b15636.txt
    │   │   ├── TCGA-AB-2906-11A-01D-0756-21.d9963145-455f-4ef4-b42b-6ac36513f697.txt
    │   │   ├── TCGA-AB-2954-03A-01D-0756-21.39f02486-04a0-4902-9873-8c2f8bb8ac0b.txt
    │   │   ├── TCGA-AB-2954-11A-01D-0756-21.fcb835b0-3c96-4d40-8f3e-5d4c7155f7f1.txt
    │   │   ├── TCGA-AB-2963-03A-01D-0756-21.cbfb41fa-7a92-4cc1-a0e6-0d7ea9a99925.txt
    │   │   ├── TCGA-AB-2963-11A-01D-0756-21.654ce218-6114-4342-8b32-43fbb51402f0.txt
    │   │   ├── TCGA-AB-2979-03A-01D-0756-21.8849267e-a6e5-4008-a787-a6fed0402f22.txt
    │   │   ├── TCGA-AB-2979-11A-01D-0756-21.8a667e7e-ecd9-4db2-83b5-f7388841085c.txt
    │   │   ├── TCGA-AB-3006-03A-01D-0756-21.26875e76-32a4-4a54-a468-ae49e2ce1c31.txt
    │   │   └── TCGA-AB-3006-11A-01D-0756-21.11440d3e-ace3-4244-8735-aec888ff1c9a.txt
    │   ├── SNV__mutect
    │   │   ├── 2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2802-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2803-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2804-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2805-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2806-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
    │   │   ├── TCGA-AB-2807-03B-01W-0728-08.2764236f-1cde-42ec-bba1-695bd0060e2d.maf.txt
...
    │   ├── mRNA__geneExpNormed__FPKM
    │   │   ├── TCGA-AB-2963-03A-01T-0734-13.08cfe0ad-0bd8-4026-85b1-82eda1f0a508.txt
    │   │   └── TCGA-AB-2979-03B-01T-0760-13.043cf101-4241-44b3-8f0f-24f2260131e1.txt
    │   ├── mRNA__geneExp__FPKM
    │   │   ├── TCGA-AB-2963-03A-01T-0734-13.8b05425b-d60f-4515-b90a-386bd56b814a.txt
    │   │   └── TCGA-AB-2979-03B-01T-0760-13.5dc6af2d-f89f-4d3b-b72f-ec056c60c206.txt
    │   ├── metadata
    │   │   └── 2017_02_08
    │   │       ├── TCGA-LAML.2017_02_08.diced_metadata.tsv
    │   │       ├── TCGA-LAML.2017_02_08.high_res.heatmap.png
    │   │       ├── TCGA-LAML.2017_02_08.low_res.heatmap.png
    │   │       └── TCGA-LAML.2017_02_08.sample_counts.tsv
...
```