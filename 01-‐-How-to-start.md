# Requirements
* Singularity installed (respective Docker or Apptainer)

If only conda or local module systems are available, it is also possible to run the pipeline but in that case some more manual configuration is required. 

# How to install the pipeline
The easiest way to obtain the pipeline is to clone or pull the github repository to your local drive


# Preparing a pipeline run

This here is the recommended way to run the pipeline, certainly there are different ways to achieve the same

## 1. Clone the pipeline locally

It is recommended to keep all github repositories under one main folder in the home folder. In case you follow a different structure, please change into the folder to where you plan to clone the pipeline. Afterwards, we set a environment variable that allows us the write the downstream steps more generic. 

```
# Switch to the git folder in your home folder
cd /users/fischerd/git

# Clone the pipeline via https
git clone https://github.com/fischuu/Snakebite-GBS.git

# If you have changed SSH Keys with GitHub, you can also clone via ssh
# Clone the pipeline cia ssh
# git clone git@github.com:fischuu/Snakebite-GBS.git

PIPELINEFOLDER="/users/fischerd/git/Snakebite-GBS"
```

## 2. Create a project folder
Create a project folder (where the raw data will be located and to where the results will be written) and set an environment variable. Setting this is not required, but allows to write the steps further down here more generic)
```
mkdir -p /projects/New_GBS_Project

# For convenience, we set again a ENV variable, so that the code will be more generic
PROJECTFOLDER="/projects/New_GBS_Project"
```


## 3. Prepare pre-created files

### 3a. Copy the pipeline scripts and configurations files into the project folder
```
cp $PIPELINEFOLDER/*.sh  $PROJECTFOLDER
cp $PIPELINEFOLDER/*.yaml  $PROJECTFOLDER
```

### 3b. In case you have a reference genome available, copy it to the Project
```
mkdir -p $PROJECTFOLDER/References
cp YourReference.fa $PROJECTFOLDER/References
```
**IMPORTANT** The variant calling is case-sensitive!!! That means, in case your reference genome is soft-masked (acgt-bases instead of ACGT), the variants will be called only on non-masked positions. You can demask yoour reference genome by running

```
cd $PROJECTFOLDER/References
awk '{print toupper($0)}' YourReference.fa > YourReference_unmasked.fa
```

## 4. Create the sample sheet
You can find an example of a sample sheet in the pipeline folder (`samplesheet.tsv`), it contain the following columns

|Column name|Description|
|---|---|
|rawsample|An unique identifier of the raw samples|
|sample_name|An unique identifier for the samples|
|lane|Lane number, for multi-lane data|
|read1|filename for the first read rawsample|
|read2|filename for the second read for that rawsample|
|useForMock|(YES/NO), shall that sample be used to create the mock reference|

Please notice, the column `useForMock` works such, that it operates on the sample_name level. That means, as soon as one sample is indicated to be used for the mock reference, **all** rawsample files of it are used, despite the labels in that column!

Some hints how to populate the samplesheet easily. We assume that your files are named consistently (meaning, file names are such that different levels can be split easily.) If your files are not labeled nicely, this would be a good timepoint to do some manual (or automatic) filename curation.

First, we create the column content for the rawsample like this

```
ls FASTQ/RAW/ | cut -d'_' -f1-5 | uniq > rawsample
```

Alternative, if there are different styles how file names are created, it might be better to use a 'double' delimiter, e.g. at `_S` for the sample name and `_R` for the rawfile name. In that case use `awk` like this `ls FASTQ/RAW | awk -F'_R' '{ print $1 }'`

Notice, as we have paired-end data without the `uniq` command we would have too many rows here. We make use of the feature of `uniq` that it removes similar consecutive names!

Then, we proceed with the other columns in a similar way (here, we operate then on the `rawsample`-file, to ensure the correct number of rows.

``` 
# Create the column files
  ls FASTQ/RAW | awk -F'_R' '{ print $1 }'| sort | uniq > rawsample
  awk -F'_S[0-9]' '{ print $1 }' rawsample > sample_name
  awk -F'_L' '{ print "L"$2 }' rawsample > lane
# Paste the proper file endings to the rawsamples
  sed -e 's/$/_R1_001.fastq.gz/' rawsample > read1
  sed -e 's/$/_R2_001.fastq.gz/' rawsample > read2
# Combine the files
  paste -d'\t' rawsample sample_name lane read1 read2 > samplesheet.tmp
# Add another column with 'NO's
  awk 'BEGIN {FS=","; OFS="\t"} {print $0,"NO"}' samplesheet.tmp > samplesheet.tsv
# Add the header line
  sed -i '1s/^/rawsample\tsample_name\tlane\tread1\tread2\tuseForMock\n/' samplesheet.tsv
# Remove the temporary files
  rm rawsample sample_name lane read1 read2 samplesheet.tmp
```

Then we still need to define some samples in the file `samplesheet.tsv` that should be used to build the mock reference, by setting the column `useForMock` to `YES` (mind the capitalisation!).

## 5. Edit the start-script 
Edit the start script `run_Snakebite-GBS.sh` and adjust the paths and files
```
vim $PROJECTFOLDER/run_Snakebite-GBS.sh
```

    * Lines 1+2: Set the variables for `pipelineFolder` and `projectFolder` like defined above (please use full paths, and **not** relative paths!)    
    * Line 4: Make sure, Snakemake version 7.* is available (in the example, snakemake is made available via module system`)
    * Lines 6-8: Adjust the folder to where temporary singularity/apptainer files will be written (or delete the lines, in case that is not required on your system)    
    * Line 11: In case you want to regenerate the flowchart, uncomment these lines. Make sure, that 'dot' is installed on your system
    * Line 18: Adjust the singularity paths to your system (remove non existing ones, add other required ones. In case you are unsure, just run the pipeline and look out for error messages that certain paths cannot be found, you can add these then here to the binding)

## 6. Edit the configuration file 
Edit the configuration file `Snakebite-GBS_config.yaml` in the project folder

If you go with the default naming and folder scheme, you only need to adjust the files as described below. If you change something else, we assume that you know what you do and how to do it

```
vim $PROJECTFOLDER/Snakebite-GBS_config.yaml
```
    * Lines 6+7: Adjust the paths, again do **not** use relative paths but absolute ones
    * Line 13: Provide the path to the reference genome (if available, otherwise keep empty)
    * Lines 16+17: Point to folders that can be used for temporary files 
    * Lines 21+22: Indicate the used enzymes, respective their reference sequence
    * Lines 25+26: Indicate the targeted fragment size (without primers and adapters, but the plain genomic length you were aiming at)
    * Line 56: **IMPORTANT** Write here the "read length - 25" (e.g. if you have 2x150bp, write 125; if you have 2x75 write 50). 

## 7. Edit the server configuration
Edit the server configuration `Snakebite-GBS_server-config.yaml`. Most of the resource allocations should be alriht, so in essence it is enough to adjust the header, default settings.

    * Line 4: Adjust the billing account for your run (or remove, if your system does not need this)
    * Line 9: Fix the folder to where (slurm) log and error file outputs will be written. Make sure this folder exists, not sure if this is created automatically, though.
    * Line 11: Adjust the email that needs to be informed about failed runs


## 8. The file sampleinfo.tsv
The file `sampleinfo.tsv` is optional and can contain additional information for the samples, that are then used to colour the clustering and dimension reduction plots, based on the different groups. If you decide using it, add the filename to the config-file.

The file needs to be tab-delimited and should contain the same sample names that are used on the samplesheet.tsv file in the first column. Further, it requires a header row, that stated "sample_name" in the first entry and then followed by other classification variables.

One way to create the file e.g. from the samplesheet.tsv file, in case the classification variables are included in the sample names is like this

```
# Create the tmp files that contain the required information
  sed '1d' samplesheet.tsv | cut -f2 | sort | uniq > samplenames
  cut -d '_' -f1 samplenames > group
# Combine the files
  paste -d'\t' samplenames group > sampleinfo.tsv
# Add the header line
  sed -i '1s/^/sample_name\tgroup\n/' sampleinfo.tsv
# Remove the temporary files
  rm samplenames group
```

# Start the pipeline
With all above parts completed, you are ready to fire the pipeline. Either, you can run it in one go by using the default target `rule all` like this:

```
bash run_Snakebite-GBS.sh
```

(Maybe you want to first try a dry-run, by adding the option `-np` to the call like this: 

```
bash run_Snakebite-GBS.sh -np
```

However, you can also run the various modules one-by-one by using the corresponding target rule names. In detail, the different modules execute then the following rules.

The suggestion is to run the pipeline module by module to trace errors easier. In the end, when all module were run, it is recommended to run the pipeline again to see if anything was forgotten. That way you make sure that the entire pipelines with all modules was executed.

Further, as you probably run the pipeline on a remote server, the job will terminate once you will close the connection to it. The recommended way to circumvent this, is to run the script in a screen session

```
screen -S GBSrun
bash run_Snakebite-GBS.sh -np
bash run_Snakebite-GBS.sh
```

Also for the modules indicated below, you can always first test, if the rule work by running first a dry-run with the `-np`-option.

## Preparations and Indexing

```
bash run_Snakebite-GBS.sh preparations
```

1. _rule star_create_index_: Create Genome Index for reference genome (STAR) (if provided)
2. _rule bwa_create_index_ Create Genome Index for reference genome (BWA) (if provided)
3. _rule Concatenate_lanes_: Concatenate multi-lane fastq files (BASH).
4. _rule R_createBarcodesID_file_: Create the required file barcodesID.txt (required for compatibility with GBS-SNP-CROP)

---
In addition to the rules above, the module contains the following rules, that provide dependencies for other rules from other modules

1. _rule IndexMockReferenceBWA_: Create the index for the mock reference (BWA)
2. _rule IndexMockReferenceSamtools_: Create the fasta index for the mock reference
3. _rule IndexClustersBWA_: Create the index for the cluster-level mock reference
4. _rule IndexClustersSamtools_: Create the fasta index for the cluster-level mock reference
5. _rule IndexFinalMockBWA_: Create the BWA index for the refined mock reference (BWA)
6. _rule IndexFinalMockSamtools_: Create the fasta index for the refined mock reference
7. _rule bwa_create_index_existingMock_: Create the BWA index for a mock reference that is already provided (e.g. in addition to a reference genome)



## Quality checks

You can run it like this:
```
 bash run_Snakebite-GBS.sh QC
```
1. rule fastqc_quality_control_raw_data: FastQC raw, lane-wise data
2. rule multiqc_quality_control_raw_data: MultiQC for raw, lane-wise data
3. rule qualDist_raw_data: Determine the quality score distribution for the raw, lane-wise data
4. rule fastqc_quality_control_concateated_data: FastQC lane-concatenated data
5. rule multiqc_quality_control_concateated_data: MultiQC for lane-concatenated data
6. rule qualDist_concateated_data: Determine the quality score distribution for the lane-concatenated data
7. rule fastqc_quality_control_trimmed_data: FastQC adapter and quality trimmed data
8. rule multiqc_quality_control_trimmed_data: MultiQC for adapter and quality trimmed data
9- rule qualDist_trimmed_data: Determine the quality score distribution for adapter and quality trimmed data


2. FastQC and MultiQC of concatenated data
3. FastQC and MultiQC of trimmed data

## Data preprocessing

You can run it like this:

```
 bash run_Snakebite-GBS.sh preprocessing
```

1. rule cutadapt_trim_reads: Trim adapters / enzymes (CUTADAPT)
2. rule TrimBasedOnQuality:: Trim based on quality (into folder FASTQ/CUTADAPT)
3. rule SubstituteLowQualityBases: Substitute low quality reads with N. (into folder FASTQ/SUBSTITUTED)

## Mock reference
This step you can execute by typing

```
bash run_Snakebite-GBS.sh mockreference
```

It contains the following rules
1. rule CreateClusterAndMockReference: Cluster based and mock reference are created
2. rule MockVsRef_alignment: Mock reference is aligned against the reference genome
3. rule MockVsRef_samtools_SamToSortedBam: Alignment from (2) is indexed and sorted
4. rule MockVsRef_AlignmentStats: Alignment statistics from (2) are extracted
5. rule MockVsRef_SortedBamToMpileup: A pileup is done for the alignment of the mock vs the reference genome
6. rule refine_mock_reference: Refine the mock reference (R).
7. rule FinalMockVsRef_alignment: THe refined mock reference is aligned against the reference genome
8. rule FinalMockVsRef_samtools_SamToSortedBam: Alignment from (7) is indexed and sorted
9. rule FinalMockVsRef_AlignmentStats: Alignment statistics from (7) are calculated
10.  

## Read alignments

```
bash run_Snakebite-GBS.sh readalignment
```

It contains the following rules:

1. RefGenome_AlignReads
2. RefGenome_SamToSortedBam
3. RefGenome_SortedBamToMpileup
4. RefGenome_AlignmentStats
5. MockRef_AlignReads
6. MockRefClusters_AlignReads
7. MockRef_SamToSortedBam
8. MockRefClusters_SamToSortedBam
9. MockRef_SortedBamToMpileup
10. MockRef_AlignmentStats
11. MockRefClusters_AlignmentStats
12. FinalMockRef_AlignReads
13. FinalMockRef_SamToSortedBam
14. FinalMockRef_SortedBamToMpileup
15. finalMockRef_AlignmentStats

## Call variants

The call variants module cna be called like this

```
bash run_Snakebite-GBS.sh callvariants
```

It will use the following rules
1. ParseMpileup_createCountFiles
2. ParseMpileup_createCountFiles_reference
3. create_verticalRef
4. create_verticalRef_reference
5. create_MasterMatrix_parallel
6. create_MasterMatrix_parallel_reference
7. aggregate_MasterMatrix
8. aggregate_MasterMatrix_reference
9. FilterVariants
10. FilterVariants_reference
11. CreateVCF
12. CreateVCF_reference
13. ParseMpileup_createCountFiles_finalMock
14.  create_verticalRef_finalMock
15.  create_MasterMatrix_parallel_finalMock
16. aggregate_MasterMatrix_finalMock
17. FilterVariants_finalMock
18. CreateVCF_finalMock

## Post processing

The post processing rules can be started like this

```
bash run_Snakebite-GBS.sh  postprocessing
```

Here, the ruleset is as follows

1. MockRef_getVariantFlanking
2. Ref_getVariantFlanking
3. AlignMockFlankingToReference
4. MockFlankingToReference_SamToSortedBam

## In-silico

Here, we run the in-silico simulation of the enzyme digestion on a given reference genome. Run

```
bash run_Snakebite-GBS.sh  insilico
```

## Reporting

The final report cna be created using the command. That is equivalent to running the whole pipeline.

```
bash run_Snakebite-GBS.sh  finalreport
```

The corresponding rule

1.  R_finalReport

## LiftOver

It is also possible to perform a liftover of the mock references based VCf to an existing reference genome separately like this

```
bash run_Snakebite-GBS.sh  liftOver
```
