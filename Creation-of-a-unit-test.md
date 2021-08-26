# Deciding for a dataset

Creation of a unit test is useful, when the pipeline is extended and/or changed to see if really only the target files are affected from the changes. For that, it is recommended to use a small dataset with e.g. 10 samples and to run the pipeline. Then, we could e.g. create md5 sums for all output files like this

`find -type f -not -path './.snakemake/*' -not -path './benchmark/*' -not -path "./logs/*" -not -path "./Pipeline-GBS/*" -exec md5sum "{}" + > checksums.md5`

and then, upon another run of the pipeline we can just check, if the files are the same by comparing the checksums with

`md5sum -c checksums.md5`

and we see if files have changed compared to the expectation.