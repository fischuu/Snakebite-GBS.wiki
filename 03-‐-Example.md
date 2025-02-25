Here, we have a full working example to install and run the GBS pipeline on a slurm server.

## Setting up the project
I personally prefer to have my pipelines separated from the project data and hence, I prefer to clone the pipeline into a subfolder in my home directory. Further, I clone here the dev branch, as (of today, 2022.12.30) it contains some big improvements over the last stable release version 0.16.1. If you go through this example later, you probably can use the latest stable main release

```
mkdir ~/git
cd ~/git
git clone --branch dev https://github.com/fischuu/Snakebite-GBS.git
```

If you plan to clone the latest stable release version, please run instead

```
mkdir ~/git
cd ~/git
git clone https://github.com/fischuu/Snakebite-GBS.git
```

Then, we need to setup the project folder, you might need to adjust the path to your local server infrastructure

```
PROJFOLDER="/scratch/project_2001746/GBS_Example"
mkdir -p $PROJFOLDER
```

## Download the testing data
Within the project folder, we then need to prepare the structure. Naturally, there are different ways to do that, I prefer the convention the write folders all capitalised and files with small letters. Hence, we create first a skeleton for the files to come, first the raw fastq files and secondly the Reference genome. Of course, the reference genome is optional.

```
cd $PROJFOLDER
mkdir -p FASTQ/RAW
mkdir REFERENCES
```

To download a small test dataset with ten samples, just run
```
<t.b.a.>
```

The corresponding reference genome for the samples is also available online and be downloaded like this
```
<t.b.a>
```
(I need to clarify the license for those testing data first, before I can add it here)

## Configuring the pipeline run
The pipeline is shipped with a set of preconfigured configuration files, which can be copied into the Example folder and which can then be adjusted for the local situation

```
cp ~/Snakemake/Snakebite-GBS/Snakebite-GBS_config.yaml .
cp ~/Snakemake/Snakebite-GBS/Snakebite-GBS_server-config.yaml .
cp ~/Snakemake/Snakebite-GBS/run_Snakebite-GBS.sh .
```

### run_Snakebite-GBS.sh
This script is the coordinator of the pipeline and needs to executed to start the pipeline.
The relevant parts of this script are the few top lines here
```
pipelineFolder="~/git/Snakebite-GBS"
projectFolder="/scratch/project_2001746/GBS_Example"

module load snakemake

export APPTAINER_TMPDIR="/scratch/project_2001746/tmp"
export APPTAINER_CACHEDIR="/scratch/project_2001746/tmp"
```
The first two variables `pipelineFolder` and `projectFolder` are the two folders that we created already above here in that example. The remaining ones, however, are specific for my server and you might need to adjust it to your local environment.

The line `module load snakemake` ensures that snakemake is available and we have installed it via the module system on our server. Alternatively, you can also install it directly to your system or into a conda environment, please visit the Snakemake manual for further instructions on this

https://snakemake.readthedocs.io/en/stable/getting_started/installation.html

Further, the pipeline downloads during runtime automatically docker containers that contain all the required tools. Our server runs apptainer and has only very small `/tmp` folders, hence the conversion from docker to apptainer sometimes fails because running of of disc space. Hence, we need to define system variables for Apptainer. You might need those in case you have also small `/tmp` folders, or need to adjust it e.g. to `SINGULARITY_TMPDIR` and `SINGULARITY_CACHEDIR` in case you run Singularity. Here, you need to test a little, most likely you can even remove those two lines.

With that, the starting script is ready to go.