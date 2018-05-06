Disclaimer: These are not the ideal ways to obtain info about Toil jobs while it is running. I'm still trying to find out how to use the `--stats` parameter for these purposes.

### Grep the `cwltoil.log` file to get summary of steps completed:
```
cat log/cwltoil.log | grep -P "\[job .*.cwl\]"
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
cat log/cwltoil.log | grep -i "issued job"
```

### Use the `_tools` directory to see current jobs from bsub:
```
bjobs -l | grep _tools
```

### See what jobs have run
```
cat log/cwltoil.log | grep -oP "\[job .*.cwl\]" | sort | uniq
```