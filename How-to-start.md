# GPB run with reference genome available

We first assume that we have a project-folder that contains (a) a folder called `FASTQ` and further a folder called `reference`. Within the `FASTQ` folder, have have further a sub-folder called `RAW` and that contains the unprocessed, raw reads that came straight from the sequencing machine, i.e. reads from the same sample are still distributes across various lanes. In the `reference` subfolder we have some fasta-file that contains the reference genome.

The next step is to pull the latest version of the GBS-pipeline. For that, e.g. just type `git clone https://github.com/fischuu/Pipeline-GBS.git` within the project folder. That command pulls the latest stable release version from the GBP-pipeline and creates the corresponding folder inside the project folder, called `Pipeline-GBS`.

Before running the pipeline, we need to change a few configuration scripts as well as create some own ones. The first place to visit, though, is the execution script called `runGBSPipeline-example.sh`. The recommendation is to copy this file to a more sensible file and change just a copy, e.g. run `cp runGBSPipeline-example.sh runGBSPipeline-trainingRun.sh`

After opening the file (e.g. `vim runGBSPipeline-trainingRun.sh`) we see that we need first to create some files called `rawsamples`, `barcodesID.txt` and `sampleInfo.txt`. In a later version of the pipeline those three files will be merged into a single one, but in the current development stage of it, all three are still required. The `rawsamples` is just a text file that contains in each row the sample name from our rawdata and could be obtain e.g. by running the command

`find /projectFolder/FASTQ/RAW/ -name '*R1_001.fastq.gz' | xargs -n1 basename | sed 's/_R1_001.fastq.gz//g' >  /projectFolder/rawsamples`

