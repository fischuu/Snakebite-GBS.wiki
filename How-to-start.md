# GPB run with reference genome available

We first assume that we have a project-folder that contains (a) a folder called `FASTQ` and further a folder called `reference`. Within the `FASTQ` folder, have have further a sub-folder called `RAW` and that contains the unprocessed, raw reads that came straight from the sequencing machine, i.e. reads from the same sample are still distributes across various lanes. In the `reference` subfolder we have some fasta-file that contains the reference genome.

The next step is to pull the latest version of the GBS-pipeline. For that, e.g. just type `git clone https://github.com/fischuu/Pipeline-GBS.git` within the project folder. That command pulls the latest stable release version from the GBP-pipeline and creates the corresponding folder inside the project folder, called `Pipeline-GBS`.

Before running the pipeline, we need to change a few configuration scripts as well as create some own ones. The first place to visit, though, is the execution script called `runGBSPipeline-example.sh`. The recommendation is to copy this file to a more sensible file and change just a copy, e.g. run `cp runGBSPipeline-example.sh runGBSPipeline-trainingRun.sh`

After opening the file (e.g. `vim runGBSPipeline-trainingRun.sh`) we see that we need first to create some files called `rawsamples`, `barcodesID.txt` and `sampleInfo.txt`. In a later version of the pipeline those three files will be merged into a single one, but in the current development stage of it, all three are still required. The `rawsamples` is just a text file that contains in each row the sample name from our rawdata and could be obtain e.g. by running the command

`find /projectFolder/FASTQ/RAW/ -name '*R1_001.fastq.gz' | xargs -n1 basename | sed 's/_R1_001.fastq.gz//g' >  /projectFolder/rawsamples`

The pipeline only process files that are mentioned in this file, so please make sure that this file is correct (i.e. correct number of lines, `wc -l rawsamples` and `vim rawsamples` for a manual check of the content). The next file that is needed is the `barcodesID.txt` file. The format is that three tab-separated columns are expected with one sample per row (important: use here the sample name that is used after merging the lanes!). The first column is the index cobination used for sequencing and the third column indicates if a certain sample should be used to build the mock reference (here, please use capital `YES` and `NO` to indicate this). A command to create the folder could be e.g.

If you have access to the sampleSheet of the dataset, the barcodesID.txt can be easily created by running e.g.

`grep -i "Identifier" /path/to/SampleSheet.csv | \
 awk 'BEGIN {FS=","; OFS="\t"} {print $8"+"$6, $1 ,"NO"}' > /projectFolder/barcodesID.txt`

It is important to note that the sample name given in barcodesID.txt is also used for concatenating the lanes from the rawsamples, please keep that in mind when you assign sample names, that these need to be "good" subset names.

The `sampleInfo.txt` contains the metainformation from the samples and is mainly used to run the downdstream analysis of the vcf calling (e.g. colouring the PCA plots in the final report). The format is that each row contains a sample, the first column contains the column name (as in `barcodesID.txt` and then a arbitrary number of columns indicating various groups (e.g. family number, health status, sex, ...). Columns need to be tab-separated and a header line needs to be present assigning variable names. The first column is expected to be called `samples`.

With that we have the required files created and we can adjust the snakemake command to our project. In the example file, we have the lines 

`module load bioconda/3
source activate Snakemake`

which is based on our local server infrastrucure. I have installed snakemake in an own snakemake environment called Snakemake. Hence, these two lines only take care that Snakemake is available, if it is .e.g install just in your `bin` folder and is on the PATH, that would be an alternative that makes these two lines obsolete.

From the snakemake command, there are a few important (and some not so important) settings needed. First of all, the `-s`-option should point to the `GBS-pipeline.smk`  (with full path) of the pipeline. The `-j` defines how many jobs can be executed parallel on the cluster, please ask your admin and be kind... The `--singularity-args` are also cluster depending. Please make sure that all required folders will be bound to the singularity images, especially also the `/tmp` folder needs to point to some folder on the cluster. Naturally, also the data folders need to be available. In case the pipeline runs into disc space issues, one possible explanation could be that the temp-folder is pointing to the wrong place. The `--configfile` points to the configuration file with full path of the pipeline (explained later) and the `--cluster-config` to the cluster configuration. Currently, the pipeline work only with slurm and singularity support out-of-the-box, all other configuration need to be adjusted more manually.

Before running the pipeline the two aforementioned configuration scripts need to be created. First, open the `cluster-config`. Under `__default__` are the default configurations for the slurm system. These names and parameters need to be adjusted to your local enviroment. In case you rename variables, please make sure that they are properly passed to the snakemake script that we edited beforehand (I think you notice the way, how cluster settings are passed to the snakemake script...). In principle, in this script we define the resource allocations for the different steps of the pipeline. Hence, be as generous as you need to be to have enough resources available to run the script without being too greedy (greediness leads here to longer waiting times, waste of resources and maybe even loss of money in case you pay for allocated resources...). It is important to note that the pipeline won't start, if the working directory does not exist, as the slurm scheduler write the log files into it. So please check if you created it before starting the pipeline (actually, not sure if I fixed that and automatically create that folder, need to check this - this note is here as a reminder for that...). In addition to the `log`-folder it is also important to create the `tmp`-folder as it is defined in the config files.

The last thing before starting the pipeline is to define the runtime paramters in the configuration file (e.g. `GBS-pipeline_config.yaml`). Please make sure folders and files exist, the various parameters are explained in the underlying GBS-SNP-CROP pipeline wiki, located here: [https://github.com/halelab/GBS-SNP-CROP/wiki/GBS-SNP-CROP-User-Manual-(v.4.1)](https://github.com/halelab/GBS-SNP-CROP/wiki/GBS-SNP-CROP-User-Manual-(v.4.1)).

Once we have configured the pipeline we can start a dry-run and see if 'in theory' the pipeline would run well. For that, just start the shell script with the option `-np` like this

`bash runGBSPipeline-trainingRun.sh -np`

If everything works well the final output of this gives you an overview of rules that will be executed, how they are named and how many rules in total you need to run.

As the pipeline runs for quite some time (depening on the size of your dataset, though), it is advisable to run the snakemake process in a screen session. For that, type first `screen` to start a new screen session, and then start the pipeline with `bash runGBSPipeline-trainingRun.sh` (meaning, without the dry-run option...). Just check if things are starting properly and then you can disconnect from your screen session by `CTRL+a` followed by `d`. TO reattach a detached screen session, first get the session id by running `screen -ls`, get the id and then run `session -r 12431`, with `12431` being here an example ID, adjust that to the correct one.

You can monitor the process of the pipeline then with the standard slurm commands (e.g. `squeue -u <USERNAME>`) and also from the feedback of the snakemake process.

# Troubleshooting
A common problem is that the pipeline has not finished according to the snakemake process, but there are no running jobs anymore. That situation happens, when slurm terminates a job due to too less resources (e.g. time or memory), but snakemake does not make a 'death-check'. In that case, you need to find the rule that had a non-zero exit code and increase the resource allocation. Also, check the logs, what resource was exhausted or if there were other reasons the rule failed (e.g. missing files, typos, etc.). And of course, even with carefule coding and testing, there is always the chance for a bug in the script. In that case, please do not hesitate to open an issue here on github or contact me directly via email.