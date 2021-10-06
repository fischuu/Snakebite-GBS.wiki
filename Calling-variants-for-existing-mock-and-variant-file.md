In case we would like to apply our pipeline to a new sequencing dataset using a mock reference and a variant call file from a previous run, e.g. to re-evaluate the variants in the new file instead of creating a new mock reference or calling new variants, we can refer to a submodule of the pipeline instead of running all rules. for this, you need first to provide the file locations to the mock reference and the variant call file you want to use in the configuration file and then start the pipeline with the corresponding rule keyword MockRefVCF like this:

```
startPipeline.sh MockRefVCF
```
