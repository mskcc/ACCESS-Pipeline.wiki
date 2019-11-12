```
w01.cbio.private 2019-02-01 18:11:14,116 Thread-401 ERROR toil.batchSystems.lsf: Detected job failed for job: 33167048
w01.cbio.private 2019-02-01 18:11:14,117 Thread-401 DEBUG toil.batchSystems.lsf: Checking job exit code for job via bjobs: 33170772
w01.cbio.private 2019-02-01 18:11:14,118 MainThread DEBUG toil.batchSystems.abstractGridEngineBatchSystem: UpdatedJobsQueue Item: (25, 1)
w01.cbio.private 2019-02-01 18:11:14,131 MainThread WARNING toil.leader: Job failed with exit value 1: 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg
w01.cbio.private 2019-02-01 18:11:14,196 MainThread DEBUG toil.leader: Job 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg continues to exist (i.e. has more to do)
w01.cbio.private 2019-02-01 18:11:14,197 Thread-401 DEBUG toil.batchSystems.lsf: bjobs failed to detect job - trying bacct: 33170772
w01.cbio.private 2019-02-01 18:11:14,216 MainThread WARNING toil.leader: No log file is present, despite job failing: 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg
w01.cbio.private 2019-02-01 18:11:14,217 MainThread WARNING toil.jobGraph: Due to failure we are reducing the remaining retry count of job 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg with ID p/7/jobsx6yUg to 2
w01.cbio.private 2019-02-01 18:11:14,225 MainThread DEBUG toil.leader: Added job: 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg to active jobs
w01.cbio.private 2019-02-01 18:11:14,227 MainThread DEBUG toil.leader: Built the jobs list, currently have 1 jobs to update and 4 jobs issued
w01.cbio.private 2019-02-01 18:11:14,228 MainThread DEBUG toil.leader: Updating status of job 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg with ID p/7/jobsx6yUg: with result status: 1
w01.cbio.private 2019-02-01 18:11:14,238 MainThread DEBUG toil.batchSystems.abstractGridEngineBatchSystem: Issued the job command: /home/johnsoni/virtualenvs/pipeline_0.0.57/bin/_toil_worker file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl file:/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_0.0.57-TEST/0.0.57-TEST-0.0.57/tmp/jobstore-a7b4915c-2631-11e9-b7c3-70106fb1697e p/7/jobsx6yUg with job id: 33
w01.cbio.private 2019-02-01 18:11:14,239 MainThread INFO toil.leader: Issued job 'file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' p/7/jobsx6yUg with job batch system ID: 33 and cores: 4, disk: 20.5 G, and memory: 29.3 G
w01.cbio.private 2019-02-01 18:11:32,019 Thread-401 DEBUG toil.batchSystems.lsf: Can't determine exit code for job or job still running: 33170772
w01.cbio.private 2019-02-01 18:11:32,020 Thread-401 DEBUG toil.batchSystems.lsf: Checking job exit code for job via bjobs: 33170784
w01.cbio.private 2019-02-01 18:11:32,103 Thread-401 DEBUG toil.batchSystems.lsf: bjobs failed to detect job - trying bacct: 33170784
w01.cbio.private 2019-02-01 18:11:49,653 Thread-401 DEBUG toil.batchSystems.lsf: Can't determine exit code for job or job still running: 33170784
w01.cbio.private 2019-02-01 18:11:49,654 Thread-401 DEBUG toil.batchSystems.lsf: Checking job exit code for job via bjobs: 33170826
w01.cbio.private 2019-02-01 18:11:49,731 Thread-401 DEBUG toil.batchSystems.lsf: bjobs failed to detect job - trying bacct: 33170826
w01.cbio.private 2019-02-01 18:12:10,249 Thread-401 DEBUG toil.batchSystems.lsf: Can't determine exit code for job or job still running: 33170826
w01.cbio.private 2019-02-01 18:12:14,546 Thread-401 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: Running ['bsub', '-cwd', '.', '-o', '/dev/null', '-e', '/dev/null', '-J', 'toil_job_33', '-R', 'select[type==X86_64 && mem > 29] rusage[mem=29]', '-M', '29', '-n', '4', u'/home/johnsoni/virtualenvs/pipeline_0.0.57/bin/_toil_worker file:///home/johnsoni/pipeline_0.0.57/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl file:/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_0.0.57-TEST/0.0.57-TEST-0.0.57/tmp/jobstore-a7b4915c-2631-11e9-b7c3-70106fb1697e p/7/jobsx6yUg']
```

Without logDebug:
```
w01.cbio.private 2018-11-05 08:38:20,608 MainThread INFO toil.leader: Issued job 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s with job batch system ID: 1227 and cores: 1, disk: 30.3 G, and memory: 7.8 G
w01.cbio.private 2018-11-05 08:59:37,781 MainThread INFO toil.leader: Job ended successfully: 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s
w01.cbio.private 2018-11-05 10:11:47,765 MainThread INFO toil.leader: Issued job 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s with job batch system ID: 1545 and cores: 1, disk: 30.3 G, and memory: 7.8 G
w01.cbio.private 2018-11-05 11:42:06,956 MainThread WARNING toil.leader: Job failed with exit value 1: 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s
w01.cbio.private 2018-11-05 11:42:06,985 MainThread WARNING toil.leader: No log file is present, despite job failing: 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s
w01.cbio.private 2018-11-05 11:42:06,987 MainThread WARNING toil.jobGraph: Due to failure we are reducing the remaining retry count of job 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s with ID 4/Q/job3PDg1s to 1
w01.cbio.private 2018-11-05 11:42:06,989 MainThread WARNING toil.jobGraph: We have increased the default memory of the failed job 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s to 10737418240 bytes
w01.cbio.private 2018-11-05 11:42:07,063 MainThread INFO toil.leader: Issued job 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s with job batch system ID: 1739 and cores: 1, disk: 30.3 G, and memory: 10.0 G
w01.cbio.private 2018-11-05 12:18:36,809 MainThread INFO toil.leader: Job ended successfully: 'file:///home/hasanm/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/Q/job3PDg1s
```