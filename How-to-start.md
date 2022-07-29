# How to install the pipeline
The easiest way to obtain the pipeline is to clone the github repository to your local drive

# Requirements
* Singularity installed (conda and local installations available under development)

# Preparing a pipeline run

This here is the recommended way to run the pipeline, certainly there are different ways to achieve the same

1. Clone the pipeline locally
```
cd ~/git
git clone git@github.com:fischuu/Pipeline-GBS.git
```

2. Create a project folder (where the raw data is located and to where the results will be written)
```
mkdir -p /projects/New_GBS_Project
```
3. Copy the file runGBSPipeline-example.sh into the project folder
```
cp ~/git/Pipeline-GBS/runGBSPipeline.sh  /projects/New_GBS_Project/runGBSPipeline.sh
```

4. Edit the start-stript and adjust the paths and files
    * Make sure, snakemake is available (in the example, snakemake is installed to the conda environment `bioconda/3`)
    * Set the variables for `pipelineFolder` and `projectFolder` like defined above (please use full paths, and **not** relative paths!)
    * Make sure that the tool `dot` is installed on your computer (don't worry about it, if it is not, you will receive an error...)

5. Copy the Configuration file to the project folder and edit it
```
cp ~/git/Pipeline-GBS/GBS-pipeline_config.yaml /projects/New_GBS_Project/
```
    * Adjust the paths
    * If you have a reference genome available, put the path to it (maybe even copy it into the project folder
        ```
         mkdir -p /projects/New_GBS_Project/References
         cp YourReference.fa /projects/New_GBS_Project/References
         ```

6. Create the sample sheet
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