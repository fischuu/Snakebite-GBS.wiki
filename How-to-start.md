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
3. Copy the file runGBSPipeline-example.sh into the project folder and rename it
```
cp ~/git/Pipeline-GBS/runGBSPipeline-example.sh  /projects/New_GBS_Project/runGBSPipeline.sh
```