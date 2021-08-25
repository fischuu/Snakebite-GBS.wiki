# Slurm log-files

Each rule in this pipeline is executed as an own slurm job and the slurm logfiles are written to the folder specified in the variable `working-directory` in the server-configuration file (in the default section). That means, the first step to trace an error is to open the corresponding slurm log file. The Job-id is written in the error report email that was sent by the email.

This log file often gives already a hint what is going on and how to fix it.

# Stdout and stderr output

In addition to the slurm logs, the pipeline stores also for selected rules the standard console output and error messages, the location of the log file is given also in the previous mentioned slurm-log file, it is labeled as `log: ` followed by the path and file name. This output also might lead to clues how to fix the error.

# Manual reproduction of the error

If the log files do not provide any useful insights on how to fix the problem, the next step is to manually recreate the error and try to fix it live. Depending on the server configuration, for this we need to spawn first an interactive session with a sufficient amount of resources and there we need to activate the singularity image that was used in the failed rule. The address of the singularity image is also written in the previous mentioned slurm log file. Further, we need to bind the required folders to this session, for this take the `singularity-args` variable from the shell script that fires the snakemake pipeline. In essence, to start the singularity session you can type 

`singularity shell -B FOLDER /path/to/thesingularity/file.sing`

Once that container runs successfully, you can copy+paste the commands from the rule one-by-one and see which one fails and what you need to change to make it run successfully. Once you figured that out either adjust your input files or the pipeline to your needs (please consider a pull request).