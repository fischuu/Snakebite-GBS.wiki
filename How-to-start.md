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

