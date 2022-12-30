Here, we have a full working example to install and run the GBS pipeline on a slurm server.

## Setting up the project
I personally prefer to have my pipelines separated from the project data and hence, I prefer to clone the pipeline into a subfolder in my home directory. Further, I clone here the dev branch, as (of today, 2022.12.30) it contains some big improvements over the last stable release version 0.16.1. If you go through this example later, you probably can use the latest stable main release

```
mkdir ~/Snakemake
cd ~/Snakemake
git clone --branch dev https://github.com/fischuu/Pipeline-GBS.git
```
Then, we need to setup the project folder, you might need to adjust the path to your local server infrastructure

```
mkdir -p /scratch/project_2001746/GBS_Example
```

## Download the testing data
To download a small test dataset with ten samples, just run
```
<t.b.a.>
```

The corresponding reference genome for the samples is also available online and be downloaded like this

```
<t.b.a>
```
(I need to clarify the license for those testing data first, before I can add it here)
