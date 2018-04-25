This error may have been due to "no space left on device" in /home/johnsoni (as seen when trying to sed the lsf log file)


```
w01.cbio.private 2018-04-24 22:29:53,098 Thread-401 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: No activity, sleeping for 1s
w01.cbio.private 2018-04-24 22:29:53,099 Thread-401 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: Received queue sentinel.
w01.cbio.private 2018-04-24 22:29:53,099 MainThread DEBUG toil.common: ... finished shutting down the batch system in 2.17313098907 seconds.
Traceback (most recent call last):
  File "/home/johnsoni/test10/bin/toil-cwl-runner", line 11, in <module>
    load_entry_point('toil==3.15.0', 'console_scripts', 'toil-cwl-runner')()
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/cwl/cwltoil.py", line 1015, in main
    outobj = toil.start(wf1)
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/common.py", line 751, in start
    return self._runMainLoop(rootJobGraph)
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/common.py", line 1040, in _runMainLoop
    jobCache=self._jobCache).run()
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/leader.py", line 246, in run
    raise FailedJobsException(self.config.jobStore, self.toilState.totalFailedJobs, self.jobStore)
toil.leader.FailedJobsException: The job store 'file:/ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix/tmp/jobstore-43925586-4727-11e8-9102-645106ef9e4c' contains 49 failed jobs: 'CWLScatter' R/X/job2NtpiP, 'CWLWorkflow' 6/A/jobfV1oF9, 'CWLGather' x/v/job_dujKW, 'CWLScatter' j/z/jobkBoxHm, 'CWLWorkflow' E/0/jobCcR91J, 'CWLWorkflow' G/n/joby6Wm2D, 'CWLWorkflow' o/F/job6Y1aD7, 'CWLWorkflow' h/5/jobsdNujG, 'ResolveIndirect' R/2/jobtjvQfl, 'CWLScatter' L/U/jobilkIpv, 'CWLGather' K/y/jobG58ilz, 'CWLGather' e/T/jobgGHcMC, 'CWLWorkflow' i/Q/jobWwDh05, 'CWLScatter' T/j/jobDEY1OA, 'ResolveIndirect' A/2/jobkuAHck, 'CWLWorkflow' Y/B/jobfDDAon, 'CWLScatter' 8/k/joboGoU24, 'CWLScatter' e/c/joblZXsTQ, 'CWLScatter' W/w/jobPEzOIx, 'ResolveIndirect' V/C/jobcDW8g4, 'CWLWorkflow' F/s/joby7cieh, 'CWLWorkflow' 7/z/jobtYjFep, 'CWLScatter' d/r/jobUWi6A9, 'CWLWorkflow' g/S/jobZHosSI, 'CWLGather' S/V/job4TQlTt, 'ResolveIndirect' B/X/jobsBzl9O, 'CWLWorkflow' P/q/jobWtt1l5, 'ResolveIndirect' 6/4/jobn11X2_, 'CWLGather' k/u/jobGQgOSV, 'CWLScatter' D/t/job2QhcXb, 'CWLScatter' Q/X/jobhfVBam, 'CWLWorkflow' o/I/jobpdeK_l, 'CWLWorkflow' K/V/joba7lk_j, 'CWLWorkflow' W/7/jobbll3uf, 'CWLWorkflow' q/l/jobnNb8pO, 'ResolveIndirect' Y/C/jobkAGG0K, 'CWLWorkflow' D/G/job9uJeu4, 'CWLGather' 5/J/jobxrsRmM, 'CWLGather' z/K/job1iv_XT, 'CWLWorkflow' a/Q/jobbLblMC, 'CWLScatter' i/m/jobwnirOQ, 'CWLScatter' 2/9/jobJSV9Dj, 'CWLWorkflow' X/R/jobXhmx0a, 'ResolveIndirect' j/q/jobfcIEun, 'CWLWorkflow' O/x/jobFRXJpg, 'CWLWorkflow' x/O/jobG5_Xdj, 'file:///home/johnsoni/Innovation-Pipeline/cwl_tools/expression_tools/group_bams.cwl' E/3/jobA0xjNl, 'ResolveIndirect' E/V/jobLbvI44, 'CWLWorkflow' J/O/joblFXqIr
Traceback (most recent call last):
  File "/home/johnsoni/test10/bin/pipeline_runner", line 11, in <module>
    load_entry_point('innovation-pipeline-tools==0.0.0', 'console_scripts', 'pipeline_runner')()
  File "/home/johnsoni/test10/lib/python2.7/site-packages/innovation_pipeline_tools-0.0.0-py2.7.egg/python_tools/pipeline_kickoff/pipeline_runner.py", line 138, in main
    output_directory, jobstore_path, logdir = create_directories(args)
  File "/home/johnsoni/test10/lib/python2.7/site-packages/innovation_pipeline_tools-0.0.0-py2.7.egg/python_tools/pipeline_kickoff/pipeline_runner.py", line 132, in run_toil
    print "Running Toil with command: {}".format(cmd)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/subprocess.py", line 540, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command 'toil-cwl-runner --preserve-environment PATH PYTHONPATH --defaultDisk 10G --defaultMem 10G --no-container --disableCaching --cleanWorkDir onSuccess --maxLogFileSize 20000000 --logDebug --outdir /ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix --batchSystem lsf --writeLogs /ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix/log --logFile /ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix/log/cwltoil.log --workDir /ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix --jobStore file:///ifs/work/bergerm1/Innovation/sandbox/ian/DY_4_23-arfix_abfix/tmp//jobstore-43925586-4727-11e8-9102-645106ef9e4c ../../Innovation-Pipeline/workflows/standard_pipeline.cwl ./inputs.yaml' returned non-zero exit status 1
```