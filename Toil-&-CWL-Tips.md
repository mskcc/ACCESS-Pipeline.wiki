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
Output should look like:
```
luna.cbio.private 2018-10-15 12:06:19,003 MainThread INFO toil.lib.bioio: Root logger is at level 'INFO', 'toil' logger at level 'INFO'.
luna.cbio.private 2018-10-15 12:06:19,004 MainThread INFO toil.utils.toilStats: Parsed arguments
luna.cbio.private 2018-10-15 12:06:19,004 MainThread INFO toil.utils.toilStats: Checking if we have files for toil
luna.cbio.private 2018-10-15 12:06:19,004 MainThread INFO toil.utils.toilStats: Checked arguments
Batch System: lsf
Default Cores: 1  Default Memory: 10485760K
Max Cores: 9.22337e+18
Total Clock: 106608.01  Total Runtime: 86634.11
Worker
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
     1659 |     0.00    0.80  264.87 12595.59 439424.40 |     0.00    0.46   449.05 42240.74 744968.80 |  -35336.69     0.16   -184.17  4230.65 -305544.39 |      48K    223K   1020K  40235K 1692300K
Job
 Worker Jobs  |     min    med    ave    max
              |    1077   1077   1077   1077
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
     1077 |     0.04    1.18  407.06 12593.43 438404.73 |     0.01    0.28   691.17 42240.35 744394.14 |  -35336.83     0.27   -284.11  4230.49 -305989.41 |     135K    268K   1633K  40235K 1759734K
 ResolveIndirect
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
      205 |     0.04    0.07    0.16     2.29     31.95 |     0.01    0.02     0.02     0.14      3.60 |       0.02     0.05      0.14     2.28      28.35 |     190K    266K    256K    314K   52487K
 CWLGather
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       40 |     0.05    0.17    0.29     1.90     11.62 |     0.01    0.02     0.02     0.05      0.80 |       0.03     0.14      0.27     1.88      10.82 |     188K    265K    250K    316K   10039K
 CWLWorkflow
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
      205 |     0.09    0.40    0.98    13.70    200.82 |     0.04    0.15     0.16     1.08     31.78 |       0.04     0.26      0.82    12.62     169.04 |     190K    270K    257K    316K   52826K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       99 |     0.29    0.49    0.59     2.50     58.11 |     0.14    0.26     0.29     1.04     28.95 |       0.14     0.22      0.29     1.48      29.16 |     135K    135K    135K    136K   13459K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |     0.34    0.52    0.74     2.63      8.18 |     0.20    0.30     0.41     1.17      4.54 |       0.14     0.20      0.33     1.45       3.65 |     136K    136K    136K    136K    1496K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/consolidate_files.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        8 |     0.31    0.59    0.71     1.80      5.69 |     0.18    0.35     0.37     0.63      2.94 |       0.13     0.27      0.34     1.17       2.75 |     136K    136K    136K    136K    1091K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/group_qc_files.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |     0.97    0.97    0.97     0.97      0.97 |     0.66    0.66     0.66     0.66      0.66 |       0.32     0.32      0.32     0.32       0.32 |     140K    140K    140K    140K     140K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/group_bams.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        2 |     0.60    1.14    0.87     1.14      1.75 |     0.23    0.29     0.26     0.29      0.53 |       0.31     0.91      0.61     0.91       1.22 |     136K    136K    136K    136K     273K
 CWLScatter
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       40 |     0.16    1.56    1.97    11.09     78.96 |     0.05    0.29     0.32     0.73     12.81 |       0.10     1.08      1.65    10.57      66.16 |     188K    267K    252K    317K   10081K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/combine_qc_pdfs.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |     1.59    1.59    1.59     1.59      1.59 |     0.61    0.61     0.61     0.61      0.61 |       0.98     0.98      0.98     0.98       0.98 |     141K    141K    141K    141K     141K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/expression_tools/flatten_array_bam.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        2 |     0.53    1.97    1.25     1.97      2.49 |     0.21    0.86     0.53     0.86      1.07 |       0.32     1.11      0.71     1.11       1.42 |     136K    136K    136K    136K     272K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       12 |     1.64    3.91    3.86     7.51     46.26 |     0.79    1.07     1.04     1.36     12.52 |       0.42     3.05      2.81     6.44      33.74 |    8373K   8405K   8494K   8950K  101937K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       22 |     2.39    3.93    4.39    10.61     96.48 |     1.26    2.51     2.34     4.99     51.41 |       0.84     1.54      2.05     6.29      45.07 |     137K    137K    137K    137K    3020K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        4 |     6.36    8.65    7.94     9.85     31.74 |     4.53    7.17     6.32     7.90     25.27 |       0.69     2.36      1.62     2.68       6.48 |     147K    149K    149K    151K     596K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        8 |     9.81   13.45   12.39    14.42     99.10 |     1.31    2.27     2.20     3.51     17.61 |       8.50    10.07     10.19    12.34      81.49 |     141K    141K    141K    141K    1130K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/plots_module.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |    33.92   33.92   33.92    33.92     33.92 |     6.52    6.52     6.52     6.52      6.52 |      27.40    27.40     27.40    27.40      27.40 |     173K    173K    173K    173K     173K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/tables_module.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |    58.81   58.81   58.81    58.81     58.81 |    50.47   50.47    50.47    50.47     50.47 |       8.34     8.34      8.34     8.34       8.34 |     158K    158K    158K    158K     158K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       99 |     6.04   65.27  183.10  1337.69  18126.96 |     5.81   52.47   170.25  1224.79  16854.45 |       0.19     1.75     12.85   132.70    1272.51 |     680K   1539K   1374K   1591K  136051K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |    30.47   73.00   82.29   156.68    905.17 |    29.62   71.10    76.01   154.32    836.16 |       0.85     1.90      6.27    38.47      69.01 |    2906K   2911K   2911K   2918K   32028K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |    51.83   75.66   80.60   117.62    886.63 |    46.72   63.58    65.84    92.53    724.21 |       5.10     7.78     14.77    56.80     162.42 |    2996K   3068K   3271K   3816K   35989K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       99 |     8.50  108.49  527.95  5370.57  52266.90 |     6.71   88.16   512.51  5314.31  50738.11 |       0.32     4.16     15.44   130.97    1528.79 |    1163K   1555K   1520K   2266K  150556K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        4 |   104.60  116.95  114.73   127.98    458.90 |   100.08  111.08   109.67   123.42    438.68 |       4.51     5.27      5.06     5.87      20.22 |     141K    141K    141K    141K     567K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       22 |    80.17  128.28  135.29   217.77   2976.40 |    78.82  126.53   132.13   203.89   2906.85 |       1.13     2.08      3.16    13.88      69.54 |     137K    137K    137K    137K    3021K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/python/fingerprinting.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |   255.50  255.50  255.50   255.50    255.50 |   221.60  221.60   221.60   221.60    221.60 |      33.91    33.91     33.91    33.91      33.91 |     407K    407K    407K    407K     407K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       22 |   218.49  456.54 1042.21  3967.33  22928.66 |   278.95  588.69  1249.33  4783.78  27485.27 |    -816.45  -103.93   -207.12    11.72   -4556.61 |    2725K   3118K   3328K   4336K   73225K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       22 |   177.34  462.91  823.13  3041.91  18108.82 |   197.26  570.27   921.85  3090.84  20280.78 |    -324.44   -44.52    -98.73    -3.23   -2171.96 |    4443K   6581K   6662K   8814K  146572K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |   262.55  721.92 1875.30  4409.99  20628.31 |   301.04  852.57  2207.56  4919.24  24283.18 |    -820.18  -162.24   -332.26    73.97   -3654.87 |    3371K   4160K   3980K   4426K   43782K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/abra/abra.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       12 |   461.68  940.84 1766.41  5283.59  21196.96 |  1272.82 3909.30  5567.66 17077.13  66811.88 |  -11793.55 -1913.03  -3801.24  -811.14  -45614.92 |   24551K  28811K  30034K  40235K  360413K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |   638.75  946.85  942.35  1203.81  10365.82 |  1091.04 1824.82  1744.54  2185.22  19189.94 |   -1085.07  -801.69   -802.19  -452.28   -8824.12 |   11650K  12437K  12423K  13391K  136661K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |   835.45 1178.66 2992.97  8215.30  32922.72 |   794.35 1103.94  2861.84  7939.68  31480.21 |      41.10   134.07    131.14   275.63    1442.51 |    2894K   2902K   2901K   2906K   31918K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/umi_qc/make_umi_qc_tables.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
        1 |  1238.77 1238.77 1238.77  1238.77   1238.77 |  1216.56 1216.56  1216.56  1216.56   1216.56 |      22.21    22.21     22.21    22.21      22.21 |     442K    442K    442K    442K     442K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |   893.12 1253.59 3067.90  6903.52  33746.92 |  5890.19 8007.57 18067.74 42240.35 198745.09 |  -35336.83 -6819.07 -14999.83 -4996.07 -164998.17 |    4031K   4365K   4332K   4468K   47656K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |   739.41 1575.74 4308.57 10378.16  47394.28 |   455.61  879.91  2579.79  6189.57  28377.65 |     283.80   695.83   1728.78  4230.49   19016.63 |     137K    137K    137K    137K    1513K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       12 |  1356.72 1937.17 1985.20  2816.02  23822.45 |  1410.28 2115.70  2166.01  3177.04  25992.16 |    -468.32  -146.16   -180.81    32.84   -2169.71 |    8371K   8403K   8492K   8948K  101914K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |  1043.61 1955.74 2180.78  4436.23  23988.59 |  1024.04 1935.22  2103.18  4227.08  23135.03 |      19.57    31.68     77.60   293.28     853.56 |    3005K   3115K   3900K   5600K   42908K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       11 |  1144.42 2211.64 2408.73  4315.56  26496.01 |  1124.64 2050.51  2337.90  4168.18  25716.93 |      15.72    46.56     70.83   161.13     779.08 |    2994K   3066K   3269K   3814K   35968K
 file:///home/johnsoni/pipeline_0.0.39/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl
    Count |                                       Time* |                                        Clock |                                              Wait |                                    Memory
        n |      min    med*     ave      max     total |      min     med      ave      max     total |        min      med       ave      max      total |      min     med     ave     max    total
       22 |   895.76 3098.13 3587.34 12593.43  78921.51 |  2127.02 7910.31  8123.06 16959.13 178707.34 |  -11049.84 -3827.96  -4535.72    19.49  -99785.83 |    5659K   5950K   5854K   6128K  128807K
```