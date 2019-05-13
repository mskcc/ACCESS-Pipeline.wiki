Toil jobs save stats files that hold useful statistics about the resources used for each job. The `toil stats` command parses these files and displays summary information across all jobs in a workflow run. 

#### Command used:
```
(pipeline_1.1.1)  johnsoni@luna  /ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmp/jobstore-4a1cf8fe-62ef-11e9-9ee1-ec0d9a88a15a/tmp  cat ./j/v/stats4H52Wj.new
```

Note: the `wait` statistic that comes from this json file after using `toil stats <jobstore>` is equivalent to:

`"time" - "clock"`

#### Result (formatted):
```
{
   "workers":{
      "logsToMaster":[
         {
            "text":"Job B/O/jobUWB5Gs/g/tmpt3QA32.tmp used 45.15% (44.5 GB [47831527424B] used, 98.7 GB [105931341824B] requested) at the end of its run.",
            "level":10
         }
      ],
      "memory":"12656272",
      "clock":"1481.076843",
      "time":"846.416936874"
   },
   "jobs":[
      {
         "class_name":"file:///home/johnsoni/pipeline_1.1.1/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl",
         "time":"841.915087938",
         "clock":"1480.489932",
         "memory":"12656272"
      }
   ],
   "logs":{
      "messages":[
         "INFO:toil.worker:---TOIL WORKER OUTPUT LOG---",
         "INFO:toil:Running Toil version 3.15.1a1-d605ffe2e62115a702abdf5dbb11c9c29fe1e802.",
         "DEBUG:toil:Configuration: {'maxLocalJobs': 32, 'rescueJobsFrequency': 3600, 'logLevel': 'DEBUG', 'minNodes': None, 'maxMemory': 9223372036854775807, 'jobStore': 'file:/ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmp/jobstore-4a1cf8fe-62ef-11e9-9ee1-ec0d9a88a15a', 'linkImports': True, 'nodeOptions': None, 'nodeTypes': [], 'servicePollingInterval': 60, 'workDir': '/ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmp', 'stats': True, 'disableCaching': True, 'maxPreemptableServiceJobs': 9223372036854775807, 'environment': {}, 'parasolMaxBatches': 10000, 'cleanWorkDir': 'onSuccess', 'disableChaining': False, 'nodeStorage': 50, 'maxCores': 9223372036854775807, 'maxDisk': 9223372036854775807, 'cwl': False, 'scaleInterval': 30, 'deadlockWait': 60, 'defaultPreemptable': False, 'clusterStats': None, 'defaultCores': 1, 'cseKey': None, 'betaInertia': 1.2, 'metrics': False, 'maxNodes': [10], 'scale': 1, 'writeLogs': '/ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/log', 'disableAutoDeployment': False, 'badWorker': 0.0, 'defaultDisk': 10737418240, 'mesosMasterAddress': '10.0.200.227:5050', 'restart': True, 'useAsync': True, 'preemptableCompensation': 0.0, 'parasolCommand': 'parasol', 'workflowID': '9069d7d3-5e8d-49ac-9125-0bc7fffe7763', 'alphaPacking': 0.0, 'maxServiceJobs': 9223372036854775807, 'readGlobalFileMutableByDefault': False, 'badWorkerFailInterval': 0.01, 'statePollingWait': 1, 'debugWorker': False, 'maxLogFileSize': 20000000000, 'defaultMemory': 10737418240, 'workflowAttemptNumber': 1, 'sseKey': None, 'clean': 'never', 'provisioner': None, 'batchSystem': 'lsf', 'retryCount': 2, 'writeLogsGzip': None, 'maxJobDuration': 9223372036854775807}",
         "DEBUG:toil.worker:Parsed job wrapper",
         "DEBUG:toil.worker:Got a command to run: _toil B/O/jobUWB5Gs/g/tmpt3QA32.tmp /home/johnsoni/virtualenvs/pipeline_1.1.1/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg toil.cwl.cwltoil True",
         "DEBUG:toil.job:Loading user module ModuleDescriptor(dirPath='/home/johnsoni/virtualenvs/pipeline_1.1.1/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg', name='toil.cwl.cwltoil', fromVirtualEnv=True).",
         "DEBUG:rdflib:RDFLib Version: 4.2.2",
         "WARNING:toil.fileStore:Starting job B/O/jobUWB5Gs/g/tmpt3QA32.tmp with less than 10% of disk space remaining.",
         "[job BaseQualityScoreRecalibration.cwl] /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/out_tmpdircKOxpP$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \\",
         "    -Xmx30g \\",
         "    -jar \\",
         "    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \\",
         "    -T \\",
         "    BaseRecalibrator \\",
         "    -I \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg6be6375a-3dea-46a4-9af6-88447d3413c3/C-PD3RCD-L001-d_cl_aln_srt_MD_IR_FX.bam \\",
         "    -knownSites \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7e73ec2e-2ee4-4a2b-a149-e16bc5cb3aae/dbsnp_137.b37.vcf \\",
         "    -knownSites \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7885e4df-3f13-4b4f-8467-f85056d9ec8a/Mills_and_1000G_gold_standard.indels.b37.vcf \\",
         "    -nct \\",
         "    3 \\",
         "    --out \\",
         "    recal.matrix \\",
         "    -R \\",
         "    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \\",
         "    -rf \\",
         "    BadCigar",
         "INFO:cwltool:[job BaseQualityScoreRecalibration.cwl] /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/out_tmpdircKOxpP$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \\",
         "    -Xmx30g \\",
         "    -jar \\",
         "    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \\",
         "    -T \\",
         "    BaseRecalibrator \\",
         "    -I \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg6be6375a-3dea-46a4-9af6-88447d3413c3/C-PD3RCD-L001-d_cl_aln_srt_MD_IR_FX.bam \\",
         "    -knownSites \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7e73ec2e-2ee4-4a2b-a149-e16bc5cb3aae/dbsnp_137.b37.vcf \\",
         "    -knownSites \\",
         "    /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7885e4df-3f13-4b4f-8467-f85056d9ec8a/Mills_and_1000G_gold_standard.indels.b37.vcf \\",
         "    -nct \\",
         "    3 \\",
         "    --out \\",
         "    recal.matrix \\",
         "    -R \\",
         "    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \\",
         "    -rf \\",
         "    BadCigar",
         "Picked up _JAVA_OPTIONS: -Djava.io.tmpdir=/ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmp/",
         "INFO  10:55:01,309 HelpFormatter - -------------------------------------------------------------------------------- ",
         "INFO  10:55:01,310 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 ",
         "INFO  10:55:01,310 HelpFormatter - Copyright (c) 2010 The Broad Institute ",
         "INFO  10:55:01,311 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk ",
         "INFO  10:55:01,313 HelpFormatter - Program Args: -T BaseRecalibrator -I /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg6be6375a-3dea-46a4-9af6-88447d3413c3/C-PD3RCD-L001-d_cl_aln_srt_MD_IR_FX.bam -knownSites /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7e73ec2e-2ee4-4a2b-a149-e16bc5cb3aae/dbsnp_137.b37.vcf -knownSites /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7885e4df-3f13-4b4f-8467-f85056d9ec8a/Mills_and_1000G_gold_standard.indels.b37.vcf -nct 3 --out recal.matrix -R /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta -rf BadCigar ",
         "INFO  10:55:01,317 HelpFormatter - Executing as johnsoni@u32.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.7.0_75-b13. ",
         "INFO  10:55:01,317 HelpFormatter - Date/Time: 2019/04/24 10:55:01 ",
         "INFO  10:55:01,317 HelpFormatter - -------------------------------------------------------------------------------- ",
         "INFO  10:55:01,318 HelpFormatter - -------------------------------------------------------------------------------- ",
         "INFO  10:55:02,714 GenomeAnalysisEngine - Strictness is SILENT ",
         "INFO  10:55:02,923 GenomeAnalysisEngine - Downsampling Settings: No downsampling ",
         "INFO  10:55:02,930 SAMDataSource$SAMReaders - Initializing SAMRecords in serial ",
         "INFO  10:55:03,013 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.08 ",
         "INFO  10:58:26,537 RMDTrackBuilder - Writing Tribble index to disk for file /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7e73ec2e-2ee4-4a2b-a149-e16bc5cb3aae/dbsnp_137.b37.vcf.idx ",
         "INFO  10:58:38,858 RMDTrackBuilder - Writing Tribble index to disk for file /ifs/work/bergerm1/Innovation/projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmpWpmP4f/stg7885e4df-3f13-4b4f-8467-f85056d9ec8a/Mills_and_1000G_gold_standard.indels.b37.vcf.idx ",
         "INFO  10:58:40,477 MicroScheduler - Running the GATK in parallel mode with 3 total threads, 3 CPU thread(s) for each of 1 data thread(s), of 32 processors available on this machine ",
         "INFO  10:58:40,520 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files ",
         "INFO  10:58:40,523 GenomeAnalysisEngine - Done preparing for traversal ",
         "INFO  10:58:40,523 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] ",
         "INFO  10:58:40,523 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining ",
         "INFO  10:58:40,524 ProgressMeter -        Location |     reads | elapsed |     reads | completed | runtime |   runtime ",
         "INFO  10:58:40,544 BaseRecalibrator - The covariates being used here:  ",
         "INFO  10:58:40,545 BaseRecalibrator - \tReadGroupCovariate ",
         "INFO  10:58:40,545 BaseRecalibrator - \tQualityScoreCovariate ",
         "INFO  10:58:40,545 BaseRecalibrator - \tContextCovariate ",
         "INFO  10:58:40,545 ContextCovariate - \t\tContext sizes: base substitution model 2, indel substitution model 3 ",
         "INFO  10:58:40,545 BaseRecalibrator - \tCycleCovariate ",
         "INFO  10:58:40,550 ReadShardBalancer$1 - Loading BAM index data ",
         "INFO  10:58:40,551 ReadShardBalancer$1 - Done loading BAM index data ",
         "INFO  10:59:10,533 ProgressMeter -     1:156845511    600199.0    30.0 s      49.0 s        5.1%     9.9 m       9.4 m ",
         "INFO  10:59:40,535 ProgressMeter -      2:48033687   1428227.0    60.0 s      42.0 s        9.6%    10.4 m       9.4 m ",
         "INFO  11:00:10,538 ProgressMeter -      3:37081667   2178275.0    90.0 s      41.0 s       17.1%     8.8 m       7.3 m ",
         "INFO  11:00:40,540 ProgressMeter -       4:1808330   2751784.0   120.0 s      43.0 s       22.3%     9.0 m       7.0 m ",
         "INFO  11:01:12,366 ProgressMeter -     4:191037305   3451848.0     2.5 m      43.0 s       28.4%     8.9 m       6.3 m ",
         "INFO  11:01:42,368 ProgressMeter -      6:36483117   4114073.0     3.0 m      44.0 s       35.4%     8.5 m       5.5 m ",
         "INFO  11:02:12,369 ProgressMeter -      7:32894503   4776324.0     3.5 m      44.0 s       40.8%     8.6 m       5.1 m ",
         "INFO  11:02:43,899 ProgressMeter -      8:29813436   5514830.0     4.1 m      44.0 s       45.9%     8.8 m       4.8 m ",
         "INFO  11:03:13,901 ProgressMeter -      9:98221888   6175306.0     4.6 m      44.0 s       52.8%     8.6 m       4.1 m ",
         "INFO  11:03:43,902 ProgressMeter -     10:43613925   6750617.0     5.1 m      44.0 s       55.6%     9.1 m       4.0 m ",
         "INFO  11:04:14,557 ProgressMeter -     11:94212890   7438757.0     5.6 m      44.0 s       61.6%     9.0 m       3.5 m ",
         "INFO  11:04:44,559 ProgressMeter -     12:58815037   8290410.0     6.1 m      43.0 s       64.8%     9.4 m       3.3 m ",
         "INFO  11:05:14,570 ProgressMeter -     13:71484710   8953400.0     6.6 m      44.0 s       69.5%     9.4 m       2.9 m ",
         "INFO  11:05:44,574 ProgressMeter -     15:67473840   9639575.0     7.1 m      43.0 s       76.6%     9.2 m       2.2 m ",
         "INFO  11:06:14,577 ProgressMeter -     16:68847517   1.0350937E7     7.6 m      43.0 s       79.9%     9.5 m     114.0 s ",
         "INFO  11:06:44,578 ProgressMeter -     17:41245372   1.1367493E7     8.1 m      42.0 s       81.9%     9.8 m     106.0 s ",
         "INFO  11:07:14,580 ProgressMeter -     19:41759703   1.2165075E7     8.6 m      42.0 s       87.1%     9.8 m      76.0 s ",
         "INFO  11:07:44,582 ProgressMeter -      X:40241184   1.2811192E7     9.1 m      42.0 s       94.2%     9.6 m      33.0 s ",
         "INFO  11:08:02,838 BaseRecalibrator - Calculating quantized quality scores... ",
         "INFO  11:08:02,914 BaseRecalibrator - Writing recalibration report... ",
         "INFO  11:08:03,401 BaseRecalibrator - ...done! ",
         "INFO  11:08:03,401 BaseRecalibrator - BaseRecalibrator was able to recalibrate 13533384 reads ",
         "INFO  11:08:03,402 ProgressMeter -            done   1.3533386E7     9.4 m      41.0 s      100.0%     9.4 m       0.0 s ",
         "INFO  11:08:03,402 ProgressMeter - Total runtime 562.88 secs, 9.38 min, 0.16 hours ",
         "INFO  11:08:03,402 MicroScheduler - 95111296 reads were filtered out during the traversal out of approximately 108644682 total reads (87.54%) ",
         "INFO  11:08:03,403 MicroScheduler -   -> 121649 reads (0.11% of total) failing BadCigarFilter ",
         "INFO  11:08:03,403 MicroScheduler -   -> 85602696 reads (78.79% of total) failing DuplicateReadFilter ",
         "INFO  11:08:03,404 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter ",
         "INFO  11:08:03,405 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter ",
         "INFO  11:08:03,405 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter ",
         "INFO  11:08:03,405 MicroScheduler -   -> 9320943 reads (8.58% of total) failing MappingQualityZeroFilter ",
         "INFO  11:08:03,405 MicroScheduler -   -> 66008 reads (0.06% of total) failing NotPrimaryAlignmentFilter ",
         "INFO  11:08:03,406 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter ",
         "INFO  11:08:05,282 HttpMethodDirector - I/O exception (java.net.SocketException) caught when processing request: Network is unreachable ",
         "INFO  11:08:05,283 HttpMethodDirector - Retrying request ",
         "INFO  11:08:06,290 HttpMethodDirector - I/O exception (java.net.SocketException) caught when processing request: Network is unreachable ",
         "INFO  11:08:06,290 HttpMethodDirector - Retrying request ",
         "INFO  11:08:07,297 HttpMethodDirector - I/O exception (java.net.SocketException) caught when processing request: Network is unreachable ",
         "INFO  11:08:07,297 HttpMethodDirector - Retrying request ",
         "INFO  11:08:08,302 HttpMethodDirector - I/O exception (java.net.SocketException) caught when processing request: Network is unreachable ",
         "INFO  11:08:08,302 HttpMethodDirector - Retrying request ",
         "INFO  11:08:09,309 HttpMethodDirector - I/O exception (java.net.SocketException) caught when processing request: Network is unreachable ",
         "INFO  11:08:09,310 HttpMethodDirector - Retrying request ",
         "[job BaseQualityScoreRecalibration.cwl] completed success",
         "INFO:cwltool:[job BaseQualityScoreRecalibration.cwl] completed success",
         "DEBUG:toil.fileStore:LOG-TO-MASTER: Job B/O/jobUWB5Gs/g/tmpt3QA32.tmp used 45.15% (44.5 GB [47831527424B] used, 98.7 GB [105931341824B] requested) at the end of its run.",
         "DEBUG:toil.worker:Stopping running chain of jobs: length of stack: 0, services: 0, checkpoint: False",
         "INFO:toil.worker:Worker log can be found at /ifs/work/bergerm1/Innovation/sandbox/ian/Projects/Ian/5500-FS/5500_FS_HY-nsclc_group_2-1.1.1/tmp/toil-9069d7d3-5e8d-49ac-9125-0bc7fffe7763-59ca427f3b24a790089f452e0000001f/tmpxxbFJm. Set --cleanWorkDir to retain this log",
         "INFO:toil.worker:Finished running the chain of jobs on this node, we ran for a total of 846.419109 seconds"
      ],
      "names":[
         "'file:///home/johnsoni/pipeline_1.1.1/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' l/t/job6_qGx0"
      ]
   }
}
```