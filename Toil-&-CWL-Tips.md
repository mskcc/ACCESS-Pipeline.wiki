For comprehensive Toil explanation see:
https://media.nature.com/original/nature-assets/nbt/journal/v35/n4/extref/nbt.3772-S1.pdf

Disclaimer: These are not the ideal ways to obtain info about Toil jobs while it is running. I'm still trying to find out how to use the `--stats` parameter for these purposes.

### See logs for just one job (by using the full log file, requires knowing the job's toil-generated ID)
```
cat cwltoil.log | grep jobVM1fIs
```

### Grep for full commands from toil logs
This gives you a more concise view of the commands being run (note that this information is only available from Toil when running with `--logDebug`, or when using the `pipeline_submit` script with `--logLevel DEBUG`)
```
pcregrep -M "\[job .*\.cwl.*$\n(.*        .*$\n)*" cwltoil.log
          ^allows for multiline matching
```

### Find Bams that have been generated for specific step while pipeline is running:
```
find . | grep -P '^./out_tmpdir.*_MD\.bam$'
```

### Print graphical representation of the workflow:
```
cwltool --print-dot workflows/innovation_pipeline.cwl | dot -Tpdf -o innovation_pipeline.pdf && open innovation_pipeline.pdf
```

### Get current running jobs:
```
bjobs -l | grep -P "\.cwl"
```
or
```
cat log/cwltoil.log | grep -i "issued job"
```

### See what jobs have run
```
cat log/cwltoil.log | grep -oP "\[job .*.cwl\]" | sort | uniq
```

### Run cwltool in debug mode
```
cwltool --debug --tmpdir-prefix /home/johnsoni/TEST_RUNS/ --cachedir /home/johnsoni/TEST_RUNS/ ../Innovation-Pipeline/workflows/innovation_pipeline.cwl inputs.yaml
```
`--cachedir` and `--tmpdir-prefix` will give you the ability to restart a failed test run by specifying the same command again after it fails. You will notice a `XXXXXX.pending` folder in the cachedir, which represents a step that hadn't yet been completed, but can be restarted. 


### Sort bams by steps
This is useful for debugging a full pipeline run before deleting all of the intermediate outputs with the `pipeline_postprocessing` script.
```
find . | grep -v log | grep bam | awk '{ print length($0) " " $0; }' | sort -r -n | cut -d ' ' -f 2-
```

### Get status of a workflow
```
(pipeline_0.0.38)  ✘ johnsoni@luna ~/TEST_RUNS $> toil status /home/johnsoni/TEST_RUNS_3/TEST_run/tmp/jobstore-09ae0acc-c800-11e8-9d09-70106fb1697e
luna.cbio.private 2018-10-04 15:01:44,184 MainThread INFO toil.lib.bioio: Root logger is at level 'INFO', 'toil' logger at level 'INFO'.
luna.cbio.private 2018-10-04 15:01:44,185 MainThread INFO toil.utils.toilStatus: Parsed arguments
luna.cbio.private 2018-10-04 15:01:47,081 MainThread INFO toil.utils.toilStatus: Traversing the job graph gathering jobs. This may take a couple of minutes.
Of the 286 jobs considered, there are 179 jobs with children, 107 jobs ready to run, 0 zombie jobs, 0 jobs with services, 0 services, and 0 jobs with log files currently in file:/home/johnsoni/TEST_RUNS_3/TEST_run/tmp/jobstore-09ae0acc-c800-11e8-9d09-70106fb1697e.
```

### Get stats after a workflow is done
You can find the jobstore in the `tmp` directory of the workflow output folder. This only works once the workflow is finished.
```
(pipeline_0.0.39)  johnsoni@luna $ toil stats /ifs/work/bergerm1/Innovation/sandbox/ian/FF_pipeline_test-0.0.39/5500-FF_lane-2/tmp/jobstore-87c9be72-cfb9-11e8-a048-70106fb1697e
```