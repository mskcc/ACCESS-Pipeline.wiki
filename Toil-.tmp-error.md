Sometimes toil or cwltool will fail with errors that aren't related to the code you've written, but rather the way you've set up the python environment.

Each toil release requires a specific version of cwltool, and in this instance, we have a difficult to understand error that results from incompatible toil and cwl versions???

The useful point here is that files that end in `.tmp` may contain logging information for failed jobs

```
(pipeline_1.1.14) accessbot@juno /home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ-1.1.14/tmp > cat ./jobstore-2888ebd4-bd4a-11e9-a01d-ec0d9a88a15a/tmp/u/v/job9ntS9h/g/tmpgSv_cO.tmp
```
Result:
```
INFO:toil.worker:---TOIL WORKER OUTPUT LOG---
INFO:toil:Running Toil version 3.15.1a1-c11e76d477d5a1e8374e2d3c35c6c25d6358131f-dirty.
DEBUG:toil:Configuration: {'maxLocalJobs': 40, 'rescueJobsFrequency': 3600, 'logLevel': 'DEBUG', 'minNodes': None, 'maxMemory': 9223372036854775807, 'jobStore': 'file:/home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ-1.1.14/tmp/jobstore-2888ebd4-bd4a-11e9-a01d-ec0d9a88a15a', 'linkImports': True, 'manualMemArgs': False, 'nodeOptions': None, 'nodeTypes': [], 'servicePollingInterval': 60, 'workDir': '/home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ-1.1.14/tmp', 'stats': True, 'disableCaching': True, 'maxPreemptableServiceJobs': 9223372036854775807, 'environment': {}, 'parasolMaxBatches': 10000, 'cleanWorkDir': 'onSuccess', 'disableChaining': False, 'maxCores': 9223372036854775807, 'sseKey': None, 'targetTime': 1800, 'forceDockerAppliance': False, 'cwl': False, 'scaleInterval': 60, 'deadlockWait': 60, 'defaultPreemptable': False, 'clusterStats': None, 'defaultCores': 1, 'cseKey': None, 'betaInertia': 0.1, 'metrics': False, 'maxNodes': [10], 'scale': 1, 'writeLogs': '/home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ-1.1.14/log', 'runCwlInternalJobsOnWorkers': False, 'disableAutoDeployment': False, 'badWorker': 0.0, 'defaultDisk': 10737418240, 'mesosMasterAddress': '10.0.201.14:5050', 'restart': True, 'useAsync': True, 'preemptableCompensation': 0.0, 'parasolCommand': 'parasol', 'workflowID': '77134c67-13dc-4044-acf1-a38b3123b92f', 'maxDisk': 9223372036854775807, 'maxServiceJobs': 9223372036854775807, 'readGlobalFileMutableByDefault': False, 'badWorkerFailInterval': 0.01, 'statePollingWait': 1, 'debugWorker': False, 'maxLogFileSize': 20000000000, 'defaultMemory': 10737418240, 'workflowAttemptNumber': 1, 'maxJobDuration': 9223372036854775807, 'clean': 'never', 'provisioner': None, 'batchSystem': 'lsf', 'retryCount': 2, 'writeLogsGzip': None, 'nodeStorage': 50}
DEBUG:toil.worker:Parsed job wrapper
DEBUG:toil.worker:Got a command to run: _toil q/P/jobsdmYZF/g/tmpNWSsZJ-_serialiseJob-stream /home/johnsoni/virtualenvs/pipeline_1.1.14/lib/python2.7/site-packages toil.cwl.cwltoil True
DEBUG:toil.job:Loading user module ModuleDescriptor(dirPath='/home/johnsoni/virtualenvs/pipeline_1.1.14/lib/python2.7/site-packages', name='toil.cwl.cwltoil', fromVirtualEnv=True).
DEBUG:rdflib:RDFLib Version: 4.2.2
DEBUG:toil.job:Failed getting RuntimeContext from module cwltool.context.
Traceback (most recent call last):
  File "/home/johnsoni/miniconda2/lib/python2.7/site-packages/toil/worker.py", line 298, in workerScript
    job = Job._loadJob(jobGraph.command, jobStore)
  File "/home/johnsoni/miniconda2/lib/python2.7/site-packages/toil/job.py", line 906, in _loadJob
    return cls._unpickle(userModule, fileHandle, jobStore.config)
  File "/home/johnsoni/miniconda2/lib/python2.7/site-packages/toil/job.py", line 935, in _unpickle
    runnable = unpickler.load()
  File "/home/johnsoni/miniconda2/lib/python2.7/site-packages/toil/job.py", line 926, in filter_main
    return getattr(importlib.import_module(module_name), class_name)
  File "/home/johnsoni/miniconda2/lib/python2.7/importlib/__init__.py", line 37, in import_module
    __import__(name)
ImportError: No module named context
ERROR:toil.worker:Exiting the worker because of a failed job on host jx10
WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' u/v/job9ntS9h with ID u/v/job9ntS9h to 0
```