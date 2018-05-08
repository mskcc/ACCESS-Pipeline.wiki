1. Why are resource requirements specified in MB? For example `ramMin: 30000` == 30GB
2. Why is there a TMPDIR environment variable, and `--tmp-dir-prefix` argument for cwltool?
3. Why don't the arguments for Toil match the arguments for Cwltool? E.g. `--workDir` vs `--tmp-outdir-prefix`?
4. What is the difference between Cwltool and Toil output directories, and temp directories? E.g. tmp12345 vs out12345
5. Why is stderr.log getting all output that's in stdout.log?
6. 