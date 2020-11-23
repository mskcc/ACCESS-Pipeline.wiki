Various errors I've encountered with CWL / lsf. Try a quick search through this page if you can find your error. 

### Disk quota exceeded
If you see "Disk quota exceeded" in your error message then you have run out of disk space. 

`/home/<username>` directories only have a 100G limit on Juno, and `/juno/work` space is limited on a per-user and per-group basis. Please contact HPC to raise your disk quota, or delete any unnecessary files in filesystem you are using. You can also use this dashboard from HPC to see how much your user / group is using in each subdirectory of `/juno/work`:

https://hpc-grafana.mskcc.org/d/000000027/storage-quota?orgId=1&refresh=5m&var-cluster=juno&var-path=work&var-group=access

### Python2 vs Python3 errors
```
AttributeError: 'int' object has no attribute 'copy'
```
```
TypeError: a bytes-like object is required, not 'str'
```
^Or any errors relating to "bytes", these are usually related to using the wrong version of python, or improper use of the `.decode()` / `.encode()` functions

### Java OutOfMemory error 
Did you provide large enough limits for `ResourceRequirement` and java args? (`--server` will limit usage to 30GB by default):
```
P/W/jobdOa6G4    ('Resource file: ', '/home/johnsoni/cmo/cmo/data/cmo_resources.json')
P/W/jobdOa6G4    Calling command:
P/W/jobdOa6G4    /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java -server -jar /home/johnsoni/software/fulcrum/fgbio-0.3.0.jar --tmp-dir=/scratch AnnotateBamWithUmis -i /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg40a75601-b74e-4ceb-ad9c-1a4847b6591f/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD.bam -f /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg4b3e628c-4e1d-4178-8f50-78def5fe3743/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_Duplex_UMI_for_readNames.fastq -o TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_fulcrumAnnotated.bam
P/W/jobdOa6G4    2018-02-06 01:20:10,015 call_cmd INFO EXECUTING: /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java -server -jar /home/johnsoni/software/fulcrum/fgbio-0.3.0.jar --tmp-dir=/scratch AnnotateBamWithUmis -i /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg40a75601-b74e-4ceb-ad9c-1a4847b6591f/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD.bam -f /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg4b3e628c-4e1d-4178-8f50-78def5fe3743/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_Duplex_UMI_for_readNames.fastq -o TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_fulcrumAnnotated.bam
P/W/jobdOa6G4    [2018/02/06 01:20:23 | FgBioMain | Info] Executing AnnotateBamWithUmis from fgbio version 0.3.0 as johnsoni@u10.cbio.private on JRE 1.8.0_25-b17 with snappy
P/W/jobdOa6G4    [2018/02/06 01:20:23 | AnnotateBamWithUmis | Info] Reading in UMIs from FASTQ.
P/W/jobdOa6G4    [2018/02/07 02:05:17 | FgBioMain | Info] AnnotateBamWithUmis failed. Elapsed time: 1,485.11 minutes.
P/W/jobdOa6G4    Exception in thread "main" java.lang.OutOfMemoryError: GC overhead limit exceeded
P/W/jobdOa6G4     at scala.collection.immutable.HashMap$HashTrieMap.updated0(HashMap.scala:358)
P/W/jobdOa6G4     at scala.collection.immutable.HashMap.$plus(HashMap.scala:62)
P/W/jobdOa6G4     at scala.collection.immutable.HashMap.$plus(HashMap.scala:36)
P/W/jobdOa6G4     at scala.collection.mutable.MapBuilder.$plus$eq(MapBuilder.scala:29)
P/W/jobdOa6G4     at scala.collection.mutable.MapBuilder.$plus$eq(MapBuilder.scala:25)
P/W/jobdOa6G4     at scala.collection.TraversableOnce.$anonfun$toMap$1(TraversableOnce.scala:317)
P/W/jobdOa6G4     at scala.collection.TraversableOnce$$Lambda$228/1241938981.apply(Unknown Source)
P/W/jobdOa6G4     at scala.collection.Iterator.foreach(Iterator.scala:929)
P/W/jobdOa6G4     at scala.collection.Iterator.foreach$(Iterator.scala:929)
P/W/jobdOa6G4     at scala.collection.AbstractIterator.foreach(Iterator.scala:1417)
P/W/jobdOa6G4     at scala.collection.TraversableOnce.toMap(TraversableOnce.scala:316)
P/W/jobdOa6G4     at scala.collection.TraversableOnce.toMap$(TraversableOnce.scala:314)
P/W/jobdOa6G4     at scala.collection.AbstractIterator.toMap(Iterator.scala:1417)
P/W/jobdOa6G4     at com.fulcrumgenomics.umi.AnnotateBamWithUmis.execute(AnnotateBamWithUmis.scala:81)
P/W/jobdOa6G4     at com.fulcrumgenomics.cmdline.FgBioMain.makeItSo(FgBioMain.scala:99)
P/W/jobdOa6G4     at com.fulcrumgenomics.cmdline.FgBioMain.makeItSoAndExit(FgBioMain.scala:80)
P/W/jobdOa6G4     at com.fulcrumgenomics.cmdline.FgBioMain$.main(FgBioMain.scala:48)
P/W/jobdOa6G4     at com.fulcrumgenomics.cmdline.FgBioMain.main(FgBioMain.scala)
P/W/jobdOa6G4    2018-02-07 02:05:17,614 call_cmd CRITICAL Non Zero Exit Code 1 from /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java -server -jar /home/johnsoni/software/fulcrum/fgbio-0.3.0.jar --tmp-dir=/scratch AnnotateBamWithUmis -i /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg40a75601-b74e-4ceb-ad9c-1a4847b6591f/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD.bam -f /ifs/work/bergerm1/Innovation/sandbox/ian/temp-results-EM_2_5/tmpG0H4uO/stg4b3e628c-4e1d-4178-8f50-78def5fe3743/TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_Duplex_UMI_for_readNames.fastq -o TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_fulcrumAnnotated.bam
P/W/jobdOa6G4    2018-02-07 02:05:17,618 call_cmd CRITICAL Bailing out!
P/W/jobdOa6G4    [job AnnotateBamWithUmis.cwl] Job error:
P/W/jobdOa6G4    ../tools/fulcrum/AnnotateBamWithUmis.cwl:79:3: Error collecting output for parameter 'output_bam':
P/W/jobdOa6G4    :1:1:   Did not find output file with glob pattern: '[u'TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_fulcrumAnnotated.bam']'
P/W/jobdOa6G4    ERROR:cwltool:[job AnnotateBamWithUmis.cwl] Job error:
P/W/jobdOa6G4    ../tools/fulcrum/AnnotateBamWithUmis.cwl:79:3: Error collecting output for parameter 'output_bam':
P/W/jobdOa6G4    :1:1:   Did not find output file with glob pattern: '[u'TD-grail-162-30ng_IGO_05500_EM_1_S1_standard_RG_MD_fulcrumAnnotated.bam']'
P/W/jobdOa6G4    [job AnnotateBamWithUmis.cwl] completed permanentFail
P/W/jobdOa6G4    WARNING:cwltool:[job AnnotateBamWithUmis.cwl] completed permanentFail
P/W/jobdOa6G4    WARNING:toil.fileStore:LOG-TO-MASTER: Job used more disk than requested. Consider modifying the user script to avoid the chance of failure due to incorrectly requested resources. Job 7/c/jobsKPEis/g/tmpE4_uAY.tmp used 2725.64% (54.5 GB [58532675584B] used, 2.0 GB [2147483648B] requested) at the end of its run.
P/W/jobdOa6G4    Traceback (most recent call last):
P/W/jobdOa6G4      File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/worker.py", line 340, in main
P/W/jobdOa6G4        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
P/W/jobdOa6G4      File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/job.py", line 1289, in _runner
P/W/jobdOa6G4        returnValues = self._run(jobGraph, fileStore)
P/W/jobdOa6G4      File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/job.py", line 1234, in _run
P/W/jobdOa6G4        return self.run(fileStore)
P/W/jobdOa6G4      File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/cwl/cwltoil.py", line 310, in run
P/W/jobdOa6G4        raise cwltool.errors.WorkflowException(status)
P/W/jobdOa6G4    WorkflowException: permanentFail
P/W/jobdOa6G4    ERROR:toil.worker:Exiting the worker because of a failed job on host u10.cbio.private
P/W/jobdOa6G4    WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'cmo_fulcrum_annotate_bam_with_umis' cmo_fulcrum_annotate_bam_with_umis P/W/jobdOa6G4 with ID P/W/jobdOa6G4 to 0
P/W/jobdOa6G4    WARNING:toil.jobGraph:We have increased the default memory of the failed job 'cmo_fulcrum_annotate_bam_with_umis' cmo_fulcrum_annotate_bam_with_umis P/W/jobdOa6G4 to 53687091200 bytes
Job 'cmo_fulcrum_annotate_bam_with_umis' cmo_fulcrum_annotate_bam_with_umis P/W/jobdOa6G4 with ID P/W/jobdOa6G4 is completely failed
No jobs left to run so exiting.
Finished the main loop
Waiting for service manager thread to finish ...
... finished shutting down the service manager. Took 0.0064218044281 seconds
Waiting for stats and logging collator thread to finish ...
... finished collating stats and logs. Took 2.55398797989 seconds
Finished toil run with 10 failed jobs
Failed jobs at end of the run: 'cmo_fulcrum_annotate_bam_with_umis'...
```


### Expression Tool error
The expression tools use javascript (Node must be installed) to organize intermediate files between steps. This results in some errors of the following form when the javascript is incorrect. For example, in this error, `self.dirname` was undefined. There are only very specific fields that can be referenced from any particular scope in the expressions in an ExpressionTool (as well as in `inputs` and `outputs` `valueFrom` fields, which are also parsed by the javascript interpreter. More info can be found here: [CWL Javascript expressions](http://www.commonwl.org/user_guide/13-expressions/), [CWL Javascript expressions](https://www.commonwl.org/v1.0/CommandLineTool.html#Expressions), [CWL ExpressionTools](https://www.commonwl.org/v1.0/Workflow.html#ExpressionTool).
```
:toil.worker:Next available file descriptor: 8
INFO:toil:Running Toil version 3.8.0a1-00e1d79d29564886f5e43a9cd00e2ddec31e35c5-dirty.
DEBUG:toil:Configuration: {'rescueJobsFrequency': 3600, 'logLevel': 'DEBUG', 'maxMemory': 9223372036854775807, 'jobStore': 'file:/ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmp/jobstore-2a5ba1c0-0dd5-11e8-8645-8cdcd4013cd4', 'defaultPreemptable': False, 'disableHotDeployment': False, 'maxPreemptableServiceJobs': 9223372036854775807, 'servicePollingInterval': 60, 'workDir': '/ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmp', 'stats': False, 'disableCaching': True, 'sseKey': None, 'nodeOptions': None, 'environment': {}, 'minNodes': 0, 'cleanWorkDir': 'never', 'maxCores': 9223372036854775807, 'minPreemptableNodes': 0, 'maxPreemptableNodes': 0, 'maxDisk': 9223372036854775807, 'scaleInterval': 30, 'deadlockWait': 60, 'preemptableNodeType': None, 'nodeType': None, 'clusterStats': None, 'defaultCores': 1, 'parasolMaxBatches': 10000, 'cseKey': None, 'betaInertia': 1.2, 'maxNodes': 10, 'scale': 1, 'writeLogs': '/ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/log', 'badWorker': 0.0, 'defaultDisk': 10737418240, 'mesosMasterAddress': 'localhost:5050', 'restart': False, 'useAsync': True, 'preemptableCompensation': 0.0, 'parasolCommand': 'parasol', 'workflowID': 'fdc4ed05-ba30-40e2-8f10-0bc061f7b0d2', 'alphaPacking': 0.8, 'maxServiceJobs': 9223372036854775807, 'readGlobalFileMutableByDefault': False, 'badWorkerFailInterval': 0.01, 'maxLogFileSize': 64000, 'defaultMemory': 53687091200, 'preemptableNodeOptions': None, 'workflowAttemptNumber': 0, 'maxJobDuration': 9223372036854775807, 'clean': 'onSuccess', 'provisioner': None, 'batchSystem': 'singleMachine', 'retryCount': 0, 'writeLogsGzip': None}
DEBUG:toil.worker:Parsed jobGraph
DEBUG:toil.worker:Got a command to run: _toil 3/Y/jobiv0jgl/g/tmpRl0x6O.tmp /opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg toil.cwl.cwltoil False
DEBUG:toil.job:Loading user module ModuleDescriptor(dirPath='/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg', name='toil.cwl.cwltoil', fromVirtualEnv=False).
DEBUG:rdflib:RDFLib Version: 4.2.2
DEBUG:toil.job:Getting CWLJob from module toil.cwl.cwltoil.
DEBUG:toil.job:Getting IndirectDict from module toil.cwl.cwltoil.
DEBUG:toil.job:Getting CommentedMap from module ruamel.yaml.comments.
DEBUG:toil.job:Getting FileID from module toil.fileStore.
DEBUG:toil.job:Getting Promise from module toil.job.
DEBUG:toil.jobStores.fileJobStore:Path to job store directory is '/ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmp/jobstore-2a5ba1c0-0dd5-11e8-8645-8cdcd4013cd4'.
DEBUG:toil.job:Getting StepValueFrom from module toil.cwl.cwltoil.
DEBUG:toil.job:Getting Config from module toil.common.
DEBUG:toil.job:Getting defaultdict from module collections.
DEBUG:toil.job:Getting list from module __builtin__.
DEBUG:toil.job:Getting CommandLineTool from module cwltool.draft2tool.
DEBUG:toil.job:Getting Names from module avro.schema.
DEBUG:toil.job:Getting RecordSchema from module avro.schema.
DEBUG:toil.job:Getting Field from module avro.schema.
DEBUG:toil.job:Getting PrimitiveSchema from module avro.schema.
DEBUG:toil.job:Getting PreservedScalarString from module ruamel.yaml.scalarstring.
DEBUG:toil.job:Getting UnionSchema from module avro.schema.
DEBUG:toil.job:Getting EnumSchema from module avro.schema.
DEBUG:toil.job:Getting ArraySchema from module avro.schema.
DEBUG:toil.job:Getting CommentedSeq from module ruamel.yaml.comments.
DEBUG:toil.job:Getting LineCol from module ruamel.yaml.comments.
DEBUG:toil.job:Getting Comment from module ruamel.yaml.comments.
DEBUG:toil.job:Getting CommentToken from module ruamel.yaml.tokens.
DEBUG:toil.job:Getting Mark from module ruamel.yaml.error.
DEBUG:toil.job:Getting Format from module ruamel.yaml.comments.
DEBUG:toil.job:Getting Builder from module cwltool.builder.
DEBUG:toil.job:Getting StdFsAccess from module cwltool.stdfsaccess.
DEBUG:toil.job:Getting ModuleDescriptor from module toil.resource.
DEBUG:toil.job:Getting set from module __builtin__.
DEBUG:toil.fileStore:LOG-TO-MASTER: Job 3/Y/jobiv0jgl/g/tmpRl0x6O.tmp used 0.00% (2.0 KB [2048B] used, 2.0 GB [2147483648B] requested) at the end of its run.
Traceback (most recent call last):
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/worker.py", line 340, in main
    job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/job.py", line 1289, in _runner
    returnValues = self._run(jobGraph, fileStore)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/job.py", line 1234, in _run
    return self.run(fileStore)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/cwl/cwltoil.py", line 280, in run
    cwljob = resolve_indirect(self.cwljob)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/cwl/cwltoil.py", line 124, in resolve_indirect
    ev[k] = v.do_eval(res, res[k])
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/toil-3.8.0a1-py2.7.egg/toil/cwl/cwltoil.py", line 96, in do_eval
    None, None, {}, context=ctx)
  File "build/bdist.linux-x86_64/egg/cwltool/expression.py", line 217, in do_eval
    raise WorkflowException("Expression evaluation error:\n%s" % e)
WorkflowException: Expression evaluation error:
No JSON object could be decoded
script was:
01 "use strict";
02 var inputs = {
03     "mismatches": "1",
04     "min_consensus_percent": "90",
05     "first_pass_file": {
06         "checksum": "sha1$908f110486d12381d3660caafb949b1e9141c7e6",
07         "basename": "first-pass.mate-position-sorted.txt",
08         "location": "file:///ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmpXfoi1g/first-pass.mate-position-sorted.txt",
09         "path": [
10             "E/y/tmp2POKb8.tmp",
11             "first-pass.mate-position-sorted.txt"
12         ],
13         "class": "File",
14         "size": 377542
15     },
16     "wobble": "2",
17     "reference_fasta_fai": "/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta.fai",
18     "reference_fasta": "/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta",
19     "pileup": {
20         "class": "File",
21         "path": [
22             "Q/M/tmpekTckJ.tmp",
23             "sample-pileup.txt"
24         ],
25         "location": "file:///home/johnsoni/Innovation-Pipeline/test/test-data/waltz/PileupMetrics-standard/sample-pileup.txt",
26         "basename": "sample-pileup.txt",
27         "dirname": "file:///home/johnsoni/Innovation-Pipeline/test/test-data/waltz/PileupMetrics-standard",
28         "nameroot": "sample-pileup",
29         "nameext": ".txt"
30     },
31     "first_pass_output_dir": {
32         "checksum": "sha1$908f110486d12381d3660caafb949b1e9141c7e6",
33         "basename": "first-pass.mate-position-sorted.txt",
34         "location": "file:///ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmpXfoi1g/first-pass.mate-position-sorted.txt",
35         "path": [
36             "E/y/tmp2POKb8.tmp",
37             "first-pass.mate-position-sorted.txt"
38         ],
39         "class": "File",
40         "size": 377542
41     },
42     "input_bam": {
43         "class": "File",
44         "path": [
45             "t/N/tmppuFeKI.tmp",
46             "from_MD.bam"
47         ],
48         "location": "file:///home/johnsoni/Innovation-Pipeline/test/test-data/picard/from_MD.bam",
49         "basename": "from_MD.bam",
50         "dirname": "file:///home/johnsoni/Innovation-Pipeline/test/test-data/picard",
51         "nameroot": "from_MD",
52         "nameext": ".bam"
53     }
54 };
55 var self = {
56     "checksum": "sha1$908f110486d12381d3660caafb949b1e9141c7e6",
57     "basename": "first-pass.mate-position-sorted.txt",
58     "location": "file:///ifs/work/bergerm1/Innovation/sandbox/ian/test_marianas_processumibam/tmpXfoi1g/first-pass.mate-position-sorted.txt",
59     "path": [
60         "E/y/tmp2POKb8.tmp",
61         "first-pass.mate-position-sorted.txt"
62     ],
63     "class": "File",
64     "size": 377542
65 };
66 var runtime = {
67     "tmpdir": null,
68     "outdir": null
69 };
70 (function(){return (( self.dirname ));})()
stdout was: 'undefined
'
stderr was: ''
```

### schema_salad.validate.ValidationException
[Schema Salad](https://github.com/common-workflow-language/schema_salad) is the specification for how cwl documents should be formatted, and what fields are allowed in which places. These errors come from times when you don't obey such rules. 
```
schema_salad.validate.ValidationException: ("mapSubject '%s' value '%s' is not a dictand does not have a mapPredicate", 'standard_pipeline.cwl', None)

# This is caused by:

cwltool:overrides:
  standard_pipeline.cwl:

# Which is missing a value for the standard_pipeline.cwl key 
```

### Duplicate Keys in a yaml file
This somewhat uninformative error arises from (among other reasons) the case when you've included two of the same key in a cwl or yaml file, for example you included the `inputs:` section twice, or one of the inputs twice. 
```
Traceback (most recent call last):
  File "../python_tools/pipeline_kickoff/create_inputs_from_title_file.py", line 579, in <module>
    main()
  File "../python_tools/pipeline_kickoff/create_inputs_from_title_file.py", line 575, in main
    write_inputs_file(args, title_file)
  File "../python_tools/pipeline_kickoff/create_inputs_from_title_file.py", line 479, in write_inputs_file
    include_tool_resources(fh, tool_resources_file_path)
  File "../python_tools/pipeline_kickoff/create_inputs_from_title_file.py", line 387, in include_tool_resources
    resource_overrides = ruamel.yaml.round_trip_load(stream)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/main.py", line 144, in round_trip_load
    return load(stream, RoundTripLoader, version, preserve_quotes=preserve_quotes)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/main.py", line 95, in load
    return loader._constructor.get_single_data()
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/constructor.py", line 88, in get_single_data
    return self.construct_document(node)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/constructor.py", line 98, in construct_document
    for dummy in generator:
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/constructor.py", line 1226, in construct_yaml_map
    self.construct_mapping(node, data)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/constructor.py", line 1149, in construct_mapping
    maptyp._yaml_add_comment(key_node.comment, key=key)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/comments.py", line 580, in _yaml_add_comment
    self.yaml_key_comment_extend(key, comment)
  File "/Users/johnsoni/Desktop/virtualenv/cwltool_test/lib/python2.7/site-packages/ruamel/yaml/comments.py", line 203, in yaml_key_comment_extend
    l[1].extend(comment[0])
TypeError: 'NoneType' object is not iterable
```

### Scatter different lengths lists error
Are you sure that your scatter params are all lists of the same length? Check you inputs file to make sure they are.
```
DEBUG:toil.fileStore:LOG-TO-MASTER: Job 9/s/job7mvBRS/g/tmpcFYQs3.tmp used 0.00% (4.5 KB [4608B] used, 10.0 GB [10737418240B] requested) at the end of its run.
Traceback (most recent call last):
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/worker.py", line 313, in workerScript
    job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1327, in _runner
    returnValues = self._run(jobGraph, fileStore)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1272, in _run
    return self.run(fileStore)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 583, in run
    copyjob[sc] = cwljob[sc][i]
IndexError: list index out of range
```

### Toil bsub job error
Toil tries to parse the job id from the results of bsub after it submits a job. In some cases when the job can't be submitted this error represents Toil failing to parse the job id. 
```
w01.cbio.private 2018-04-21 19:51:49,080 Thread-401 DEBUG toil.batchSystems.lsf: bjobs detected job pending for job: 18985694
w01.cbio.private 2018-04-21 19:51:49,370 Thread-401 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: Running ['bsub', '-cwd', '.', '-o', '/dev/null', '-e', '/dev/null', '-J', 'toil_job_50', '-R', 'select[type==X86_64 && mem > 29] rusage[mem=29]', '-M', '29', '-n', '1', '-S', '1', u'/home/johnsoni/test10/bin/_toil_worker file:///home/johnsoni/Innovation-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl file:/ifs/work/bergerm1/Innovation/sandbox/ian/EF_4_20-collapsing/tmp/jobstore-3b7bd450-45bd-11e8-973f-645106ef9e4c 3/Q/jobLs4uB2']
Failed in an LSF library call: Failed in sending/receiving a message: Operation not permitted. Job not submitted.
w01.cbio.private 2018-04-21 19:51:49,497 Thread-401 DEBUG toil.batchSystems.lsf: BSUB:
Exception in thread Thread-401:
Traceback (most recent call last):
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/threading.py", line 810, in __bootstrap_inner
    self.run()
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/batchSystems/abstractGridEngineBatchSystem.py", line 219, in run
    activity |= self.createJobs(newJob)
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/batchSystems/abstractGridEngineBatchSystem.py", line 121, in createJobs
    batchJobID = self.submitJob(subLine)
  File "/home/johnsoni/test10/lib/python2.7/site-packages/toil-3.15.0-py2.7.egg/toil/batchSystems/lsf.py", line 80, in submitJob
    result = int(line.strip().split()[1].strip('<>'))
IndexError: list index out of range
```

### Trying to call python script directly
You are trying to run a python script without specifying python.
either use:
#!/opt/common/CentOS_6-dev/python/python-2.7.10/bin/python
or:
python <script.py>
```
DEBUG:toil.jobStores.fileJobStore:Path to job store directory is '/ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/tmp/jobstore-16cb345c-387a-11e8-a966-645106ef9e4c'.
[job reverse_clip.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/out_tmpdirIocuOV$ /home/johnsoni/Innovation-Pipeline/python_tools/reverse_clip.py \
    /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/tmp902KrO/stg20ee6552-e53e-49b6-84c1-f7a528398aa4/indexed14-105258897-105259017_mapped_paired_samtSRT_R1.fastq \
    /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/tmp902KrO/stge326a059-4aa5-4669-aa89-e46d3e1d8fcc/indexed14-105258897-105259017_mapped_paired_samtSRT_R2.fastq
INFO:cwltool:[job reverse_clip.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/out_tmpdirIocuOV$ /home/johnsoni/Innovation-Pipeline/python_tools/reverse_clip.py \
    /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/tmp902KrO/stg20ee6552-e53e-49b6-84c1-f7a528398aa4/indexed14-105258897-105259017_mapped_paired_samtSRT_R1.fastq \
    /ifs/work/bergerm1/Innovation/sandbox/ian/tdg_04-04_22-36/tmp902KrO/stge326a059-4aa5-4669-aa89-e46d3e1d8fcc/indexed14-105258897-105259017_mapped_paired_samtSRT_R2.fastq
Exception while running job
Traceback (most recent call last):
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/job.py", line 233, in _execute
    job_script_contents=job_script_contents,
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/job.py", line 445, in _job_popen
    cwd=cwd)
  File "/home/johnsoni/python/lib/python2.7/subprocess.py", line 710, in __init__
    errread, errwrite)
  File "/home/johnsoni/python/lib/python2.7/subprocess.py", line 1335, in _execute_child
    raise child_exception
OSError: [Errno 8] Exec format error
```

### Expression Tool error:
```
# One possible cause for this error might be the following:

#expression: |
#  "${
#    var found;


# Should be:


#expression: |
#  ${
#    var found;
```
```
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/worker.py", line 309, in workerScript
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/worker.py", line 309, in workerScript
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1328, in _runner
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1328, in _runner
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH        returnValues = self._run(jobGraph, fileStore)
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH        returnValues = self._run(jobGraph, fileStore)
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1273, in _run
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/job.py", line 1273, in _run
luna.cbio.private 2018-03-12 17:58:32,889 MainThread WARNING toil.leader: j/2/jobAtfhKH        return self.run(fileStore)
2018-03-12 17:58:32,889 - toil.leader - WARNING - j/2/jobAtfhKH        return self.run(fileStore)
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 555, in run
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 555, in run
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH        cwljob = resolve_indirect(self.cwljob)
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH        cwljob = resolve_indirect(self.cwljob)
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 172, in resolve_indirect
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 172, in resolve_indirect
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH        res = _resolve_indirect_inner(inner)
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH        res = _resolve_indirect_inner(inner)
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 152, in _resolve_indirect_inner
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH      File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 152, in _resolve_indirect_inner
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH        r[k] = v[1].get(v[0])
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH        r[k] = v[1].get(v[0])
luna.cbio.private 2018-03-12 17:58:32,890 MainThread WARNING toil.leader: j/2/jobAtfhKH    AttributeError: 'unicode' object has no attribute 'get'
2018-03-12 17:58:32,890 - toil.leader - WARNING - j/2/jobAtfhKH    AttributeError: 'unicode' object has no attribute 'get'
```

### No comments in json files
```
Traceback (most recent call last):
  File "/home/johnsoni/virtualenv/bin/cmo_process_loop_umi_fastq", line 4, in <module>
    __import__('pkg_resources').run_script('cmo==1.9.2', 'cmo_process_loop_umi_fastq')
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/pkg_resources/__init__.py", line 750, in run_script
    self.require(requires)[0].run_script(script_name, ns)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/pkg_resources/__init__.py", line 1527, in run_script
    exec(code, namespace, namespace)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cmo-1.9.2-py2.7.egg/EGG-INFO/scripts/cmo_process_loop_umi_fastq", line 5, in <module>
    import cmo
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cmo-1.9.2-py2.7.egg/cmo/__init__.py", line 1, in <module>
    from . import bwa
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cmo-1.9.2-py2.7.egg/cmo/bwa.py", line 2, in <module>
    from . import util
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cmo-1.9.2-py2.7.egg/cmo/util.py", line 19, in <module>
    json_config = json.load(open(resource_file))
  File "/home/johnsoni/python/lib/python2.7/json/__init__.py", line 291, in load
    **kw)
  File "/home/johnsoni/python/lib/python2.7/json/__init__.py", line 339, in loads
    return _default_decoder.decode(s)
  File "/home/johnsoni/python/lib/python2.7/json/decoder.py", line 364, in decode
    obj, end = self.raw_decode(s, idx=_w(s, 0).end())
  File "/home/johnsoni/python/lib/python2.7/json/decoder.py", line 380, in raw_decode
    obj, end = self.scan_once(s, idx)
ValueError: Expecting property name: line 301 column 1 (char 14292)

# Json error - did you try to put a comment in a json file? That might give this json error

baseCommand: [samtools]

samtools view asdf.bam | awk '{ print $1 "\t" $3 "\t" $4 "\t" $4 + length($10) - 1 }' > asdf_readNames.bed
```

### log file not found
Did you run out of disk space? Did you accidentally delete the outputs or log folder?
```
# EF Failure:
IOError: [Errno 2] No such file or directory: u'/ifs/work/bergerm1/Innovation/sandbox/ian/EF_04-05_10-11/log/file:---home-johnsoni-Innovation--Pipeline-cwl_tools-marianas-ProcessLoopUMIFastq.cwl_-opt-common-CentOS_6-java-jdk1.8.0_31-bin-java_q-n-jobGoLIED571.log'

# DY Failure:
IOError: [Errno 2] No such file or directory: u'/ifs/work/bergerm1/Innovation/sandbox/ian/DY_04-04_22-21/log/file:---home-johnsoni-Innovation--Pipeline-cwl_tools-marianas-ProcessLoopUMIFastq.cwl_-opt-common-CentOS_6-java-jdk1.8.0_31-bin-java_O-N-jobzqLre35645.log'
RuntimeError: The directory specified by --workDir or TOIL_WORKDIR (/ifs/work/bergerm1/Innovation/sandbox/ian/DY_04-04_22-21/tmp) does not exist.

# see:
https://github.com/nodejs/node/issues/5131

# see also core.3893

# Theory is that these errors are related to trying to write a large log file
# Try running large runs without --logDebug, use --logWarn or no parameter

# Other theory is that sandbox is too full atm:
# what is the limit for sandbox? is there a limit for ~?
```

### KeyError - misnamed input
```
luna.cbio.private 2018-03-20 16:55:02,460 MainThread DEBUG chardet.charsetprober: EUC-TW Taiwan confidence = 0.01
Workflow checker warning:
../../workflows/module-1.cwl:151:16: Source 'bai' of type ["null", "File"] is partially incompatible
../../workflows/module-1.cwl:84:5:   with sink 'bai' of type "File"
luna.cbio.private 2018-03-20 16:55:03,462 MainThread WARNING cwltool: Workflow checker warning:
../../workflows/module-1.cwl:151:16: Source 'bai' of type ["null", "File"] is partially incompatible
../../workflows/module-1.cwl:84:5:   with sink 'bai' of type "File"
Traceback (most recent call last):
  File "/home/johnsoni/virtualenv/bin/toil-cwl-runner", line 11, in <module>
    sys.exit(main())
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 923, in main
    strict=useStrict)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/load_tool.py", line 352, in load_tool
    makeTool, kwargs if kwargs else {})
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/load_tool.py", line 322, in make_tool
    tool = makeTool(processobj, **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 247, in toilMakeTool
    return cwltool.workflow.defaultMakeTool(toolpath_object, **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 40, in defaultMakeTool
    return Workflow(toolpath_object, **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 526, in __init__
    self.steps.append(WorkflowStep(step, n, **kwargs))
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 681, in __init__
    self.embedded_tool = kwargs.get("makeTool")(toolpath_object["run"], **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/toil/cwl/cwltoil.py", line 247, in toilMakeTool
    return cwltool.workflow.defaultMakeTool(toolpath_object, **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 40, in defaultMakeTool
    return Workflow(toolpath_object, **kwargs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 547, in __init__
    static_checker(workflow_inputs, workflow_outputs, step_inputs, step_outputs)
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 585, in static_checker
    step_inputs_val = check_all_types(src_dict, step_inputs, "source")
  File "/home/johnsoni/virtualenv/lib/python2.7/site-packages/cwltool/workflow.py", line 655, in check_all_types
    srcs_of_sink = [src_dict[parm_id]]
KeyError: u'file:///home/johnsoni/Innovation-Pipeline/workflows/test-data-generator.cwl#scatter/0f92c516-e716-4124-a0ae-ba8f66532362/sort_bam/bam'

######## The cause of this^ error was:

#sort_bam:
#  run: ../cwl_tools/samtools/sort-by-coordinate.cwl
#  in:
#    bam: module_1/bam
#  out: [output_bam]
#
#index_bam:
#  run: ../cwl_tools/samtools/index.cwl
#  in:
#    input_bam: sort_bam/bam        <---- Misnamed input!
#  out: [bam, bai]
```


### Check you version of cwltool
Is your virtual environment active? Are you using the correct versions of Toil & Cwltool?
```
 johnsoni@luna  ~/Innovation-Pipeline/test/workflows/innovation_pipeline  cwltool --outdir . ../../../workflows/innovation_pipeline.cwl inputs.yaml
/opt/common/CentOS_6-dev/python/python-2.7.10/bin/cwltool 1.0.20170413194156
Resolved '../../../workflows/innovation_pipeline.cwl' to 'file:///home/johnsoni/Innovation-Pipeline/workflows/innovation_pipeline.cwl'
inputs.yaml:118:3: invalid field `waltz_path`, expected one of: 'abra_path', 'arrg_path', 'bwa_path', 'cutadapt_path', 'fastqc_path', 'fx_path', 'gatk_path', 'java_7', 'java_8', 'marianas_path', 'perl_5', 'picard_path', 'trimgalore_path'
invalid field `run_tools`, expected one of: 'fastq1', 'fastq2', 'java_8', 'marianas_path', 'output_project_folder', 'sample_sheet', 'umi_length'
[job umi_clipping] /scratch/tmpWFJoz6$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
    /scratch/tmptUxHFy/stg13f40d32-8d10-4077-99a3-38911e3df58e/test_sample_bc_clipping-reversed_R1_001.fastq.gz \
    3 \
    .
Exception in thread "main" java.io.FileNotFoundException: /scratch/tmptUxHFy/stg13f40d32-8d10-4077-99a3-38911e3df58e/test_sample_bc_clipping-reversed_R2_001.fastq.gz (No such file or directory)
	at java.io.FileInputStream.open(Native Method)
	at java.io.FileInputStream.<init>(FileInputStream.java:138)
	at org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq.main(ProcessLoopUMIFastq.java:56)
[job umi_clipping] Job error:
../../../cwl_tools/marianas/ProcessLoopUMIFastq.cwl:71:3: Error collecting output for parameter 'composite_umi_frequencies':
../../../cwl_tools/marianas/ProcessLoopUMIFastq.cwl:74:7:   Did not find output file with glob pattern: '[u'**/composite-umi-frequencies.txt']'
[job umi_clipping] completed permanentFail
Workflow cannot make any more progress.
Final process status is permanentFail

# Is your virt env active? are you using at least cwltool==1.0.20180306140409 ?
```

### Pip install network issue
Sometimes network issues prevent pip from installing packages
```
(msk)  johnsoni@lski2427  ~  pip install toil'[cwl]'==3.15.0
Collecting toil[cwl]==3.15.0
  Could not find a version that satisfies the requirement toil[cwl]==3.15.0 (from versions: )
No matching distribution found for toil[cwl]==3.15.0

# This might just be a temporary network issue^
# Try again after a few minutes
```

### Incorrect type matching
The `inputs` sections `type` fields must match with whatever types are actually used as inputs
```
../../../../../../ifs/work/bergerm1/Innovation/sandbox/ian/roslin-pipelines/variant/1.3.1/bin/cwl/module-1.scatter.chunk--mod.cwl:109:3:   Source 'add_rg_ID' of type "string" is incompatible
:1:1:     with sink 'add_rg_ID' of type {"items": "string", "type": "array"}
../../../../../../ifs/work/bergerm1/Innovation/sandbox/ian/roslin-pipelines/variant/1.3.1/bin/cwl/module-1.scatter.chunk--mod.cwl:110:3:   Source 'add_rg_PU' of type "string" is incompatible
:1:1:     with sink 'add_rg_PU' of type {"items": "string", "type": "array"}
```


### `input` in ExpressionTool
```
'dict' object has no attribute 'startswith'
```
might mean you're doing:
```
outputs:

  bam_with_bai:
    type: File
    outputBinding:
      glob: $(inputs.input) <-----
    secondaryFiles:
    - .bai
```
and you should be doing:
```
outputs:

  bam_with_bai:
    type: File
    outputBinding:
      glob: $(inputs.input.basename) <-----
    secondaryFiles:
    - .bai
```

### pkg_resources.DistributionNotFound
Did you activate your virtualenvironment?
`source ~/virtualenv/bin/activate`
```
Traceback (most recent call last):
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/bin/toil-cwl-runner", line 9, in <module>
    load_entry_point('toil==3.12.0', 'console_scripts', 'toil-cwl-runner')()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/pkg_resources/__init__.py", line 568, in load_entry_point
    return get_distribution(dist).load_entry_point(group, name)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2720, in load_entry_point
    return ep.load()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2379, in load
    self.require(*args, **kwargs)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2396, in require
    items = working_set.resolve(reqs, env, installer)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/site-packages/pkg_resources/__init__.py", line 849, in resolve
    raise DistributionNotFound(req, requirers)
pkg_resources.DistributionNotFound: The 'galaxy-lib==17.9.3' distribution was not found and is required by the application
```
### expression: JS comments can't have [' " {} () ...]
```
Substitution error, unfinished block starting at position 0: ${
```
See: https://github.com/common-workflow-language/cwltool/pull/739


### pysam install with setup.py
```
File "/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/easy_install-nmIiuS/pysam-0.14.1/setup.py", line 122, in get_pysam_version

AttributeError: 'module' object has no attribute '__version__'
```
To fix, install pysam explicitly:
```
pip install pysam==0.14.0
```
### Trimgalore
```
open3: exec of  -f fastq -e 0.1 -q 1 -O 3 -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCACTCGACAAGATCTCGTATGCCGTCTTCTGCTTG /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmpfBWLOa/stg7bdf6611-679c-4558-ab09-3cfd7e5e9b8f/test_patient_1_test_sample_1_N_R1_001.fastq.gz failed at /Users/johnsoni/Desktop/vendor_tools/Trim_Galore_v0.2.5/trim_galore line 425.
```
Either Cutadapt is not installed, and need to run the following command in your pipeline's virtual environment,
```
pip install --upgrade cutadapt
```
Or you need to check the hard-coded paths to cutadapt and fastQC in your trimgalore script, and point them to the correct locations.
### Trimgalore divisionbyzero
```
Illegal division by zero at /Users/johnsoni/Desktop/vendor_tools/Trim_Galore_v0.2.5/trim_galore line 522.
```
This is because our tests are so small that no reads get trimmed. This will most likely be fixed when we upgrade Trimgalore, but for now, the best test dataset is `umi-T_N-PanCancer`, which should not throw this error.

### readlink error (running locally on mac)
```
[job umi_qc_tables] /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmpYBOpUF$ make_umi_qc_tables.sh \
    /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmplf07fS/stg09228222-a138-472c-a989-567e48e51a27/pan-cancer-panel-v2_2-A-on-target-positions.txt \
    /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmplf07fS/stgdb78d3d7-fc58-450f-b35d-9e9a296abf4a/pan-cancer-panel-v2_2-B-on-target-positions.txt \
    /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmplf07fS/stg528232fb-0a37-4420-b513-283e6f4321f1/Sample_XX-tdm1-005-pl-T02-30ng-a_
++ readlink -e /private/var/folders/5f/pg1s16_n7mj19gbf0d_0yyb8ntsw74/T/tmplf07fS/stg09228222-a138-472c-a989-567e48e51a27/pan-cancer-panel-v2_2-A-on-target-positions.txt
readlink: illegal option -- e
```
Need to install a linux-style `readlink` command, and use these binaries in place of the mac-style ones. 
See: http://biercoff.com/readlink-f-unrecognized-option-problem-solution-on-mac/

### Full Disk Error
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

This error may have been due to "no space left on device" in /home/johnsoni (as seen when trying to sed the lsf log file)

### Git tag not found
```
Initialized empty Git repository in /home/gedvilae/ACCESS-Pipeline/.git/
remote: Counting objects: 5650, done.
remote: Compressing objects: 100% (47/47), done.
remote: Total 5650 (delta 26), reused 21 (delta 7), pack-reused 5593
Receiving objects: 100% (5650/5650), 151.06 MiB | 6.69 MiB/s, done.
Resolving deltas: 100% (3501/3501), done.
warning: Remote branch 0.0.27 not found in upstream origin, using HEAD instead
```

Use `git fetch --tags`, and the `git checkout 0.0.35` (replace 0.0.35 with the version you're looking for)

### SSL error for installing package from pip
```
Could not fetch URL <some python package>: There was a problem confirming the ssl certificate: [SSL: TLSV1_ALERT_PROTOCOL_VERSION] tlsv1 alert protocol version (_ssl.c:590) - skipping
```
Use a later version of python (e.g. 2.7.14 instead of 2.7.10, use `brew install python2`). I had this issue on MacOS, so it might be related to the python version that ships on Mac. 

### no module named Azure.common
If you tried to use the toil command:
```
(pipeline_0.0.38)  ✘ johnsoni@luna  ~/TEST_RUNS  toil
```
And got this error:
```
Traceback (most recent call last):
  File "/home/johnsoni/virtualenvs/pipeline_0.0.38/bin/toil", line 11, in <module>
    load_entry_point('toil-ionox0==0.0.1', 'console_scripts', 'toil')()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.38/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/utils/toilMain.py", line 12, in main
    modules = loadModules()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.38/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/utils/toilMain.py", line 38, in loadModules
    from toil.utils import (toilKill,
  File "/home/johnsoni/virtualenvs/pipeline_0.0.38/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/utils/toilLaunchCluster.py", line 20, in <module>
    from toil.jobStores.azureJobStore import credential_file_path
  File "/home/johnsoni/virtualenvs/pipeline_0.0.38/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/jobStores/azureJobStore.py", line 42, in <module>
    from azure.common import AzureMissingResourceHttpError, AzureException
ImportError: No module named azure.common
```
This is a known Toil 3.15.0 issue. The fix is to install azure into your virtualenv:
```
pip install azure
```

### Node GCC error
Node can't find the right version of GCC
```
INFO:cwltool:[job ProcessLoopUMIFastq.cwl] /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/out_tmpdir9XX49n$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/patelju1/software/Marianas-1.6.0.jar \
    org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
    /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/out_tmpdir9XX49n/DS-fast-114-pl-T02_IGO_05500_ES_5_S5_R1_001.fastq.gz \
    3 \
    .
node: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.18' not found (required by node)
node: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.15' not found (required by node)
node: /usr/lib64/libstdc++.so.6: version `GLIBCXX_3.4.20' not found (required by node)
Get http:///var/run/docker.sock/v1.19/images/json?filter=node%3Aslim: dial unix /var/run/docker.sock: permission denied. Are you trying to connect to a TLS-enabled daemon without TLS?
[job ProcessLoopUMIFastq.cwl] Job error:
Error collecting output for parameter 'clipping_dir':
:1:1: Expression evaluation error:
:1:1: cwltool requires Node.js engine to evaluate Javascript expressions, but couldn't find it.  Tried nodejs, node, docker run node:slim
ERROR:cwltool:[job ProcessLoopUMIFastq.cwl] Job error:
Error collecting output for parameter 'clipping_dir':
:1:1: Expression evaluation error:
:1:1: cwltool requires Node.js engine to evaluate Javascript expressions, but couldn't find it.  Tried nodejs, node, docker run node:slim
[job ProcessLoopUMIFastq.cwl] completed permanentFail
WARNING:cwltool:[job ProcessLoopUMIFastq.cwl] completed permanentFail
Traceback (most recent call last):
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/worker.py", line 313, in workerScript
    job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1327, in _runner
    returnValues = self._run(jobGraph, fileStore)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1272, in _run
    return self.run(fileStore)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/cwl/cwltoil.py", line 467, in run
    raise cwltool.errors.WorkflowException(status)
WorkflowException: permanentFail
ERROR:toil.worker:Exiting the worker because of a failed job on host x27.cbio.private
WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/johnsoni/pipeline_0.0.41/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' 7/9/jobVfeeNU with ID 7/9/jobVfeeNU to 0
<=========
 
Traceback (most recent call last):
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/bin/pipeline_runner", line 11, in <module>
    load_entry_point('access-pipeline==0.0.41', 'console_scripts', 'pipeline_runner')()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/access_pipeline-0.0.41-py2.7.egg/python_tools/pipeline_kickoff/pipeline_runner.py", line 214, in main
    run_toil(args, output_directory, jobstore_path, logdir, tmpdir)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.41/lib/python2.7/site-packages/access_pipeline-0.0.41-py2.7.egg/python_tools/pipeline_kickoff/pipeline_runner.py", line 202, in run_toil
    subprocess.check_call(cmd, shell=True)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/subprocess.py", line 540, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command 'toil-cwl-runner --logFile /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/log/cwltoil.log --jobStore file:///ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/tmp//jobstore-c148534c-e397-11e8-9c39-70106fb1697e --batchSystem lsf --workDir /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/tmp/ --outdir /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41 --writeLogs /ifs/work/tsuilab/projects/ACCESS/ES/5500-ES-DS-fast-0.0.41/log --logLevel INFO --stats   --cleanWorkDir onSuccess  --defaultDisk 10G  --preserve-environment PATH PYTHONPATH  --no-container   --defaultMem 10G  --disableCaching   --maxLogFileSize 20000000  /home/johnsoni/pipeline_0.0.41/ACCESS-Pipeline/workflows/ACCESS_pipeline.cwl DS-fast_inputs.yaml ' returned non-zero exit status 1
```
Did you forget to source the `workspace_init.sh`?
```
source ~/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh
```

### GLIBC_2.14 error
```
INFO:cwltool:[job list2bed.cwl] /ifs/work/bergerm1/Innovation/projects/Ian/5500-EF/5500-EF-BL-tdm1-0.0.47/out_tmpdirh2rwas$ list2bed \
    --input_file \
    /ifs/work/bergerm1/Innovation/projects/Ian/5500-EF/5500-EF-BL-tdm1-0.0.47/tmpWe7seE/stg1a914892-ec76-4650-b3b8-b0d3b281d2e9/BL-tdm1-004.fci.list \
    --output_file \
    BL-tdm1-004.fci.bed.srt \
    --sort
Traceback (most recent call last):
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/bin/list2bed", line 11, in <module>
    load_entry_point('access-pipeline==0.0.47', 'console_scripts', 'list2bed')()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pkg_resources/__init__.py", line 484, in load_entry_point
    return get_distribution(dist).load_entry_point(group, name)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2725, in load_entry_point
    return ep.load()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2343, in load
    return self.resolve()
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2349, in resolve
    module = __import__(self.module_name, fromlist=['__name__'], level=0)
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/access_pipeline-0.0.47-py2.7.egg/python_tools/workflow_tools/list2bed.py", line 7, in <module>
    import pybedtools
  File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pybedtools-0.7.10-py2.7-linux-x86_64.egg/pybedtools/__init__.py", line 10, in <module>
    from .cbedtools import (Interval, IntervalFile, overlap, Attributes,
ImportError: /lib64/libc.so.6: version `GLIBC_2.14' not found (required by /home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/pybedtools-0.7.10-py2.7-linux-x86_64.egg/pybedtools/cbedtools.so)
```
This means pybedtools was build with glibc 2.14, and is now trying to run with 2.12 (or some other version). You need to uninstall and reinstall pybedtools:
```
pip uninstall pybedtools
pip install pybedtools==0.7.10
```

### NoSuchFileException
In my experience, this has actually been caused by a file with the same name already existing as a result from a previous run, in the same temporary or scratch directory that is currently being used
```
  File "/home/johnsoni/virtualenvs/pipeline_0.1.0/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/jobStores/fileJobStore.py", line 289, in readFile
    self._checkJobStoreFileID(jobStoreFileID)
  File "/home/johnsoni/virtualenvs/pipeline_0.1.0/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/jobStores/fileJobStore.py", line 446, in _checkJobStoreFileID
    raise NoSuchFileException(jobStoreFileID)
NoSuchFileException: File '7/k/tmpFaTcTi-x-MSK-L-119_T.MSK-L-119_N.combined-variants.vep.vcf' does not exist
```
Check that the temporary directories that you are using do not already have results from an old test run:

1. $TMPDIR env var (either /scratch or /scratch/johnsoni)
2. tmp_dir variable in inputs.yaml (/scratch/johnsoni)

Just clear out all of the results that they are holding. 


### Specified memory too low
```
w01.cbio.private 2018-12-12 07:11:32,054 Thread-401 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: Running ['bsub', '-cwd', '.', '-o', '/dev/null', '-e', '/dev/null', '-J', 'toil_job_205', '-R', 'select[type==X86_64 && mem > 0] rusage[mem=0]', '-M', '0', '-n', '1', u'/home/johnsoni/virtualenvs/pipeline_0.1.0/bin/_toil_worker file:///home/johnsoni/Innovation-Pipeline/cwl_tools/expression_tools/group_bams.cwl file:/ifs/work/bergerm1/Innovation/sandbox/ian/Abra_2.17_bwa_P_TEST_FC_cholangiocarcinoma/5500_FC-ML_fgfr2-0.0.44-3-gb4ba768/tmp/jobstore-fc72c3ba-fd8e-11e8-8549-70106fb1697e V/w/job0L2ag2']
0: MEMLIMT value should be a positive integer. Job not submitted.
w01.cbio.private 2018-12-12 07:11:32,087 Thread-401 DEBUG toil.batchSystems.lsf: BSUB:
Exception in thread Thread-401:
Traceback (most recent call last):
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/threading.py", line 810, in __bootstrap_inner
    self.run()
  File "/home/johnsoni/virtualenvs/pipeline_0.1.0/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/batchSystems/abstractGridEngineBatchSystem.py", line 219, in run
    activity |= self.createJobs(newJob)
  File "/home/johnsoni/virtualenvs/pipeline_0.1.0/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/batchSystems/abstractGridEngineBatchSystem.py", line 121, in createJobs
    batchJobID = self.submitJob(subLine)
  File "/home/johnsoni/virtualenvs/pipeline_0.1.0/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/batchSystems/lsf.py", line 80, in submitJob
    result = int(line.strip().split()[1].strip('<>'))
IndexError: list index out of range
```
In my case, this was caused by a `ramMin` specification below 1024:
```
requirements:
  InlineJavascriptRequirement: {}
  ResourceRequirement:
    # Note: 1024 is the lowest value possible here because Toil will use `floor(ramMin / 1024)`
    ramMin: 2000
```
Toil divides by 1024 and then uses floor(), so anything less than 1024 will result in `-M 0` for bsub. 

The difficulty with this error is that the leader job will continue to run after this error occurs, and so it may seem like there wasn't an error at all as the workflow will never end. 

### Control queue max mem limit
```
Error in rusage section: The merged job-level and application-level rusage value is outside the range set by RESRSV_LIMIT defined in lsb.queues. Job not submitted.
```
This can be caused by trying to use more memory for a job than is permitted for that queue.

### Abra 0.92 SIGSEGV
```
u10.cbio.private 2019-01-02 12:54:37,228 MainThread WARNING toil.leader: e/9/jobKWefdL    Wed Jan 02 12:48:50 EST 2019 : Processing region: 1_812317_812534
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    record: 73000000
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    Elapsed_msecs_in_NativeAssembler	Region:	1_812317_812534	Length:	217	ReadCount:	61	Elapsed	978	Assembled	false	43
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    Wed Jan 02 12:48:51 EST 2019 : Processing region: 1_859276_859378
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    Elapsed_msecs_in_NativeAssembler	Region:	1_859276_859378	Length:	102	ReadCount:	27	Elapsed	161	Assembled	false	43
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    Wed Jan 02 12:48:51 EST 2019 : Processing region: 1_869069_869228
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    # A fatal error has been detected by the Java Runtime Environment:
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    #  SIGSEGV (0xb) at pc=0x00002b434448441c, pid=5664, tid=47568307357440
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,229 MainThread WARNING toil.leader: e/9/jobKWefdL    # JRE version: Java(TM) SE Runtime Environment (7.0_75-b13) (build 1.7.0_75-b13)
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # Java VM: Java HotSpot(TM) 64-Bit Server VM (24.75-b04 mixed mode linux-amd64 )
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # Problematic frame:
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # C  [libAbra.so+0x2541c]  is_node_in_list(node*, linked_node*)+0x25
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # Core dump written. Default location: /ifs/work/bergerm1/ACCESS-Projects/5500-FN/TD-ACCESSOpt-0.0.47/out_tmpdirh3qZ99/core or core.5664
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # An error report file with more information is saved as:
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # /ifs/work/bergerm1/ACCESS-Projects/5500-FN/TD-ACCESSOpt-0.0.47/out_tmpdirh3qZ99/hs_err_pid5664.log
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    # If you would like to submit a bug report, please visit:
u10.cbio.private 2019-01-02 12:54:37,230 MainThread WARNING toil.leader: e/9/jobKWefdL    #   http://bugreport.sun.com/bugreport/crash.jsp
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    # The crash happened outside the Java Virtual Machine in native code.
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    # See problematic frame for where to report the bug.
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    #
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    Abra JNI entry point v0.92, prefix: 1_869069_869228, read_length: 97, kmer_size: 43, min_node_freq: 2, min_base_qual: 60, min_edge_ratio 0.020000
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    Assembling: -> /scratch//Abra_workdir__C-006615_1546445759381/1_869069_869228_contigs.fasta_k43
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    [job abra.cwl] completed permanentFail
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    WARNING:cwltool:[job abra.cwl] completed permanentFail
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    WARNING:toil.fileStore:LOG-TO-MASTER: Job used more disk than requested. Consider modifying the user script to avoid the chance of failure due to incorrectly requested resources. Job g/i/jobyjd_hA/g/tmpHGJufB.tmp used 854.26% (759.4 GB [815355303936B] used, 88.9 GB [95445581824B] requested) at the end of its run.
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL    Traceback (most recent call last):
u10.cbio.private 2019-01-02 12:54:37,231 MainThread WARNING toil.leader: e/9/jobKWefdL      File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/worker.py", line 313, in workerScript
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL      File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1327, in _runner
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL        returnValues = self._run(jobGraph, fileStore)
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL      File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1272, in _run
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL        return self.run(fileStore)
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL      File "/home/johnsoni/virtualenvs/pipeline_0.0.47/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/cwl/cwltoil.py", line 467, in run
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL        raise cwltool.errors.WorkflowException(status)
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL    WorkflowException: permanentFail
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL    ERROR:toil.worker:Exiting the worker because of a failed job on host u33.cbio.private
u10.cbio.private 2019-01-02 12:54:37,232 MainThread WARNING toil.leader: e/9/jobKWefdL    WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/hasanm/pipeline_0.0.47/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' e/9/jobKWefdL with ID e/9/jobKWefdL to 1
u10.cbio.private 2019-01-02 12:54:37,627 MainThread INFO toil.leader: Issued job 'file:///home/hasanm/pipeline_0.0.47/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' e/9/jobKWefdL with job batch system ID: 1 and cores: 8, disk: 88.9 G, and memory: 58.6 G
```
See https://github.com/mozack/abra/issues/20

### pip SSL error
```
(cwltool)  johnsoni@lski2427  ~/Desktop/Code/cwltool   ij/tmpdir_lock  pip install pytest                        
Collecting pytest
  Using cached https://files.pythonhosted.org/packages/9e/bf/2974be45c498a0ebc2708bfada25d5d1874ab3315a4e76ce7d38e29724fa/pytest-4.1.1-py2.py3-none-any.whl
Collecting six>=1.10.0 (from pytest)
  Could not fetch URL https://pypi.python.org/simple/six/: There was a problem confirming the ssl certificate: [SSL: TLSV1_ALERT_PROTOCOL_VERSION] tlsv1 alert protocol version (_ssl.c:590) - skipping
  Could not find a version that satisfies the requirement six>=1.10.0 (from pytest) (from versions: )
No matching distribution found for six>=1.10.0 (from pytest)
You are using pip version 9.0.1, however version 19.0.1 is available.
You should consider upgrading via the 'pip install --upgrade pip' command.
```
Python sites deprecated TLS 1.0 and 1.1, need to upgrade pip (without using pip):
https://stackoverflow.com/questions/49748063/pip-install-fails-for-every-package-could-not-find-a-version-that-satisfies/49748494#49748494
```
curl https://bootstrap.pypa.io/get-pip.py | python
```

### tmp dir exists error
```
tmp ERROR


INFO:toil.leader:Issued job 'file:///home/johnsoni/pipeline_0.1.0-DEV/ACCESS-Pipeline/cwl_tools/mutect/mutect.cwl' /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java K/p/jobWJ8SMY with job batch system ID: 302 and cores: 1, disk: 2.0 G, and memory: 31.2 G
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_0.1.0-DEV/ACCESS-Pipeline/cwl_tools/mutect/mutect.cwl' /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java Y/j/jobWWOvYj
WARNING:toil.leader:The job seems to have left a log file, indicating failure: 'file:///home/johnsoni/pipeline_0.1.0-DEV/ACCESS-Pipeline/cwl_tools/mutect/mutect.cwl' /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java Y/j/jobWWOvYj
WARNING:toil.leader:Y/j/jobWWOvYj    INFO:toil.worker:---TOIL WORKER OUTPUT LOG---
WARNING:toil.leader:Y/j/jobWWOvYj    INFO:toil:Running Toil version 3.18.0-84239d802248a5f4a220e762b3b8ce5cc92af0be-dirty.
WARNING:toil.leader:Y/j/jobWWOvYj    Got workflow error
WARNING:toil.leader:Y/j/jobWWOvYj    Traceback (most recent call last):
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/executors.py", line 165, in run_jobs
WARNING:toil.leader:Y/j/jobWWOvYj        job.run(runtime_context)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/job.py", line 378, in run
WARNING:toil.leader:Y/j/jobWWOvYj        os.makedirs(self.tmpdir)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/os.py", line 157, in makedirs
WARNING:toil.leader:Y/j/jobWWOvYj        mkdir(name, mode)
WARNING:toil.leader:Y/j/jobWWOvYj    OSError: [Errno 17] File exists: '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_0.1.0-DEV-TEST/tmp'
WARNING:toil.leader:Y/j/jobWWOvYj    ERROR:cwltool:Got workflow error
WARNING:toil.leader:Y/j/jobWWOvYj    Traceback (most recent call last):
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/executors.py", line 165, in run_jobs
WARNING:toil.leader:Y/j/jobWWOvYj        job.run(runtime_context)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/job.py", line 378, in run
WARNING:toil.leader:Y/j/jobWWOvYj        os.makedirs(self.tmpdir)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/os.py", line 157, in makedirs
WARNING:toil.leader:Y/j/jobWWOvYj        mkdir(name, mode)
WARNING:toil.leader:Y/j/jobWWOvYj    OSError: [Errno 17] File exists: '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_0.1.0-DEV-TEST/tmp'
WARNING:toil.leader:Y/j/jobWWOvYj    WARNING:toil.fileStore:LOG-TO-MASTER: Job used more disk than requested. Consider modifying the user script to avoid the chance of failure due to incorrectly requested resources. Job O/s/jobVSal6r/g/tmpwjnvfM-_serialiseJob-stream used 352.18% (7.0 GB [7563003904B] used, 2.0 GB [2147483648B] requested) at the end of its run.
WARNING:toil.leader:Y/j/jobWWOvYj    Traceback (most recent call last):
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/toil_ionox0-0.0.4-py2.7.egg/toil/worker.py", line 314, in workerScript
WARNING:toil.leader:Y/j/jobWWOvYj        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/toil_ionox0-0.0.4-py2.7.egg/toil/job.py", line 1351, in _runner
WARNING:toil.leader:Y/j/jobWWOvYj        returnValues = self._run(jobGraph, fileStore)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/toil_ionox0-0.0.4-py2.7.egg/toil/job.py", line 1296, in _run
WARNING:toil.leader:Y/j/jobWWOvYj        return self.run(fileStore)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/toil_ionox0-0.0.4-py2.7.egg/toil/cwl/cwltoil.py", line 565, in run
WARNING:toil.leader:Y/j/jobWWOvYj        self.cwltool, cwljob, runtime_context, cwllogger)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/executors.py", line 90, in execute
WARNING:toil.leader:Y/j/jobWWOvYj        self.run_jobs(process, job_order_object, logger, runtime_context)
WARNING:toil.leader:Y/j/jobWWOvYj      File "/home/johnsoni/virtualenvs/pipeline_0.1.0-DEV/lib/python2.7/site-packages/cwltool-1.0.20180820141117-py2.7.egg/cwltool/executors.py", line 173, in run_jobs
WARNING:toil.leader:Y/j/jobWWOvYj        raise WorkflowException(Text(err))
WARNING:toil.leader:Y/j/jobWWOvYj    WorkflowException: [Errno 17] File exists: '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_0.1.0-DEV-TEST/tmp'
WARNING:toil.leader:Y/j/jobWWOvYj    ERROR:toil.worker:Exiting the worker because of a failed job on host u21.cbio.private
WARNING:toil.leader:Y/j/jobWWOvYj    WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/johnsoni/pipeline_0.1.0-DEV/ACCESS-Pipeline/cwl_tools/mutect/mutect.cwl' /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java Y/j/jobWWOvYj with ID Y/j/jobWWOvYj to 2
```
Unresolved

### Networkx dependency install issue
```
Searching for networkx==2.1
Reading https://pypi.org/simple/networkx/
Downloading https://files.pythonhosted.org/packages/11/42/f951cc6838a4dff6ce57211c4d7f8444809ccbe2134179950301e5c4c83c/networkx-2.1.zip#sha256=64272ca418972b70a196cb15d9c85a5a6041f09a2f32e0d30c0255f25d458bb1
Best match: networkx 2.1
Processing networkx-2.1.zip
Writing /scratch/easy_install-kpR3aF/networkx-2.1/setup.cfg
Running networkx-2.1/setup.py -q bdist_egg --dist-dir /scratch/easy_install-kpR3aF/networkx-2.1/egg-dist-tmp-2T5RdI
/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/dist.py:484: UserWarning: The version specified (<function version at 0x7f20062667d0>) is an invalid version, this may not work as expected with newer versions of setuptools, pip, and PyPI. Please see PEP 440 for more details.
  "details." % self.metadata.version
Traceback (most recent call last):
  File "setup.py", line 115, in <module>
    'clean': CleanCommand,
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/__init__.py", line 145, in setup
    return distutils.core.setup(**attrs)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/core.py", line 151, in setup
    dist.run_commands()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/dist.py", line 953, in run_commands
    self.run_command(cmd)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/dist.py", line 972, in run_command
    cmd_obj.run()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/install.py", line 67, in run
    self.do_egg_install()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/install.py", line 117, in do_egg_install
    cmd.run()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 418, in run
    self.easy_install(spec, not self.no_deps)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 660, in easy_install
    return self.install_item(None, spec, tmpdir, deps, True)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 707, in install_item
    self.process_distribution(spec, dist, deps)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 752, in process_distribution
    [requirement], self.local_index, self.easy_install
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/pkg_resources/__init__.py", line 782, in resolve
    replace_conflicting=replace_conflicting
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/pkg_resources/__init__.py", line 1065, in best_match
    return self.obtain(req, installer)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/pkg_resources/__init__.py", line 1077, in obtain
    return installer(requirement)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 679, in easy_install
    return self.install_item(spec, dist.location, tmpdir, deps)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 705, in install_item
    dists = self.install_eggs(spec, download, tmpdir)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 890, in install_eggs
    return self.build_and_install(setup_script, setup_base)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 1158, in build_and_install
    self.run_setup(setup_script, setup_base, args)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/easy_install.py", line 1144, in run_setup
    run_setup(setup_script, args)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 253, in run_setup
    raise
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/contextlib.py", line 35, in __exit__
    self.gen.throw(type, value, traceback)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 195, in setup_context
    yield
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/contextlib.py", line 35, in __exit__
    self.gen.throw(type, value, traceback)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 166, in save_modules
    saved_exc.resume()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 141, in resume
    six.reraise(type, exc, self._tb)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 154, in save_modules
    yield saved
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 195, in setup_context
    yield
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 250, in run_setup
    _execfile(setup_script, ns)
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/sandbox.py", line 45, in _execfile
    exec(code, globals, locals)
  File "/scratch/easy_install-kpR3aF/networkx-2.1/setup.py", line 139, in <module>
    
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/__init__.py", line 145, in setup
    return distutils.core.setup(**attrs)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/core.py", line 151, in setup
    dist.run_commands()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/dist.py", line 953, in run_commands
    self.run_command(cmd)
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/dist.py", line 971, in run_command
    cmd_obj.ensure_finalized()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/cmd.py", line 109, in ensure_finalized
    self.finalize_options()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/bdist_egg.py", line 100, in finalize_options
    ei_cmd = self.ei_cmd = self.get_finalized_command("egg_info")
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/cmd.py", line 312, in get_finalized_command
    cmd_obj.ensure_finalized()
  File "/opt/common/CentOS_6-dev/python/python-2.7.10/lib/python2.7/distutils/cmd.py", line 109, in ensure_finalized
    self.finalize_options()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/egg_info.py", line 199, in finalize_options
    self.egg_version = self.tagged_version()
  File "/home/hasanm/variant-calling/virtenvs/MMH-helloworld/lib/python2.7/site-packages/setuptools/command/egg_info.py", line 133, in tagged_version
    return safe_version(version + self.vtags)
TypeError: unsupported operand type(s) for +: 'function' and 'str'
```
Solution is to install networkx explicitly with pip:
```
pip install networkx==2.1
```

### Missing output directory (caused by two outputs with the same name)
Currently, CWL / Toil have an interesting behavior where if you have two steps that output directories with the same name, they may either be deleted, or one will overwrite the other when the outputs are being copied to the final output location after the workflow finishes. 

##### Example:
Step 1
```
  waltz_standard_a_exon_level_consolidate_bam_metrics:
    run: ../../cwl_tools/expression_tools/consolidate_files.cwl
    in:
      output_directory_name:
        valueFrom: $('waltz_standard_a_exon_level')
      files: waltz_standard_a_exon_level/waltz_output_files
    out:
      [directory]
```
Another step
```
  standard_aggregate_bam_metrics_pool_a_exon_level:
    run: ../../cwl_tools/python/aggregate_bam_metrics.cwl
    in:
      waltz_input_files: waltz_standard_a_exon_level_files
      output_dir_name:
        valueFrom: $('waltz_standard_a_exon_level')
    out: [output_dir]
```
In this case, with Ian's particular version of cwltool and Toil, the second step was supposed to have its output directory copied to the outputs folder. Instead, there was no error, but the directory did not exist. 

### Can't specify Toil outputs directory to be subdirectory of tmp_dir in inputs.yaml
(or `TMPDIR` environment variable for that matter)

```
2019-04-03 19:31:57,482 - toil.leader - WARNING - n/V/jobAbgfHC    DEBUG:toil.worker:Parsed job wrapper
phoenix-h1 2019-04-03 19:31:57,483 MainThread WARNING toil.leader: n/V/jobAbgfHC    DEBUG:toil.worker:Got a command to run: _toil o/s/jobEPHLWS/g/tmpGLeMoh.tmp /home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg toil.cwl.cwltoil False
2019-04-03 19:31:57,483 - toil.leader - WARNING - n/V/jobAbgfHC    DEBUG:toil.worker:Got a command to run: _toil o/s/jobEPHLWS/g/tmpGLeMoh.tmp /home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg toil.cwl.cwltoil False
phoenix-h1 2019-04-03 19:31:57,483 MainThread WARNING toil.leader: n/V/jobAbgfHC    DEBUG:toil.job:Loading user module ModuleDescriptor(dirPath='/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg', name='toil.cwl.cwltoil', fromVirtualEnv=False).
2019-04-03 19:31:57,483 - toil.leader - WARNING - n/V/jobAbgfHC    DEBUG:toil.job:Loading user module ModuleDescriptor(dirPath='/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg', name='toil.cwl.cwltoil', fromVirtualEnv=False).
phoenix-h1 2019-04-03 19:31:57,484 MainThread WARNING toil.leader: n/V/jobAbgfHC    DEBUG:rdflib:RDFLib Version: 4.2.2
2019-04-03 19:31:57,484 - toil.leader - WARNING - n/V/jobAbgfHC    DEBUG:rdflib:RDFLib Version: 4.2.2
phoenix-h1 2019-04-03 19:31:57,484 MainThread WARNING toil.leader: n/V/jobAbgfHC    DEBUG:toil.fileStore:LOG-TO-MASTER: Job o/s/jobEPHLWS/g/tmpGLeMoh.tmp used 1.03% (216.3 MB [226788864B] used, 20.5 GB [22045261824B] requested) at the end of its run.
2019-04-03 19:31:57,484 - toil.leader - WARNING - n/V/jobAbgfHC    DEBUG:toil.fileStore:LOG-TO-MASTER: Job o/s/jobEPHLWS/g/tmpGLeMoh.tmp used 1.03% (216.3 MB [226788864B] used, 20.5 GB [22045261824B] requested) at the end of its run.
phoenix-h1 2019-04-03 19:31:57,485 MainThread WARNING toil.leader: n/V/jobAbgfHC    Traceback (most recent call last):
2019-04-03 19:31:57,485 - toil.leader - WARNING - n/V/jobAbgfHC    Traceback (most recent call last):
phoenix-h1 2019-04-03 19:31:57,486 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/worker.py", line 313, in workerScript
2019-04-03 19:31:57,486 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/worker.py", line 313, in workerScript
phoenix-h1 2019-04-03 19:31:57,486 MainThread WARNING toil.leader: n/V/jobAbgfHC        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
2019-04-03 19:31:57,486 - toil.leader - WARNING - n/V/jobAbgfHC        job._runner(jobGraph=jobGraph, jobStore=jobStore, fileStore=fileStore)
phoenix-h1 2019-04-03 19:31:57,487 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1327, in _runner
2019-04-03 19:31:57,487 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1327, in _runner
phoenix-h1 2019-04-03 19:31:57,488 MainThread WARNING toil.leader: n/V/jobAbgfHC        returnValues = self._run(jobGraph, fileStore)
2019-04-03 19:31:57,488 - toil.leader - WARNING - n/V/jobAbgfHC        returnValues = self._run(jobGraph, fileStore)
phoenix-h1 2019-04-03 19:31:57,488 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1272, in _run
2019-04-03 19:31:57,488 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/job.py", line 1272, in _run
phoenix-h1 2019-04-03 19:31:57,489 MainThread WARNING toil.leader: n/V/jobAbgfHC        return self.run(fileStore)
2019-04-03 19:31:57,489 - toil.leader - WARNING - n/V/jobAbgfHC        return self.run(fileStore)
phoenix-h1 2019-04-03 19:31:57,489 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/cwl/cwltoil.py", line 459, in run
2019-04-03 19:31:57,489 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/cwl/cwltoil.py", line 459, in run
phoenix-h1 2019-04-03 19:31:57,489 MainThread WARNING toil.leader: n/V/jobAbgfHC        (output, status) = cwltool.main.single_job_executor(**opts)
2019-04-03 19:31:57,489 - toil.leader - WARNING - n/V/jobAbgfHC        (output, status) = cwltool.main.single_job_executor(**opts)
phoenix-h1 2019-04-03 19:31:57,490 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/main.py", line 57, in single_job_executor
2019-04-03 19:31:57,490 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/main.py", line 57, in single_job_executor
phoenix-h1 2019-04-03 19:31:57,490 MainThread WARNING toil.leader: n/V/jobAbgfHC        return executor(t, job_order_object, **kwargs)
2019-04-03 19:31:57,490 - toil.leader - WARNING - n/V/jobAbgfHC        return executor(t, job_order_object, **kwargs)
phoenix-h1 2019-04-03 19:31:57,490 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 29, in __call__
2019-04-03 19:31:57,490 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 29, in __call__
phoenix-h1 2019-04-03 19:31:57,491 MainThread WARNING toil.leader: n/V/jobAbgfHC        return self.execute(*args, **kwargs)
2019-04-03 19:31:57,491 - toil.leader - WARNING - n/V/jobAbgfHC        return self.execute(*args, **kwargs)
phoenix-h1 2019-04-03 19:31:57,491 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 69, in execute
2019-04-03 19:31:57,491 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 69, in execute
phoenix-h1 2019-04-03 19:31:57,492 MainThread WARNING toil.leader: n/V/jobAbgfHC        self.run_jobs(t, job_order_object, logger, **kwargs)
2019-04-03 19:31:57,492 - toil.leader - WARNING - n/V/jobAbgfHC        self.run_jobs(t, job_order_object, logger, **kwargs)
phoenix-h1 2019-04-03 19:31:57,492 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 98, in run_jobs
2019-04-03 19:31:57,492 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/executors.py", line 98, in run_jobs
phoenix-h1 2019-04-03 19:31:57,492 MainThread WARNING toil.leader: n/V/jobAbgfHC        for r in jobiter:
2019-04-03 19:31:57,492 - toil.leader - WARNING - n/V/jobAbgfHC        for r in jobiter:
phoenix-h1 2019-04-03 19:31:57,493 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/command_line_tool.py", line 379, in job
2019-04-03 19:31:57,493 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/command_line_tool.py", line 379, in job
phoenix-h1 2019-04-03 19:31:57,493 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class([builder.files, builder.bindings], ("File", "Directory"), _check_adjust)
2019-04-03 19:31:57,493 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class([builder.files, builder.bindings], ("File", "Directory"), _check_adjust)
phoenix-h1 2019-04-03 19:31:57,494 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
2019-04-03 19:31:57,494 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
phoenix-h1 2019-04-03 19:31:57,494 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(d, cls, op)
2019-04-03 19:31:57,494 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(d, cls, op)
phoenix-h1 2019-04-03 19:31:57,494 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
2019-04-03 19:31:57,494 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
phoenix-h1 2019-04-03 19:31:57,495 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(d, cls, op)
2019-04-03 19:31:57,495 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(d, cls, op)
phoenix-h1 2019-04-03 19:31:57,495 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 48, in visit_class
2019-04-03 19:31:57,495 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 48, in visit_class
phoenix-h1 2019-04-03 19:31:57,496 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(rec[d], cls, op)
2019-04-03 19:31:57,496 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(rec[d], cls, op)
phoenix-h1 2019-04-03 19:31:57,497 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
2019-04-03 19:31:57,497 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
phoenix-h1 2019-04-03 19:31:57,497 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(d, cls, op)
2019-04-03 19:31:57,497 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(d, cls, op)
phoenix-h1 2019-04-03 19:31:57,498 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 48, in visit_class
2019-04-03 19:31:57,498 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 48, in visit_class
phoenix-h1 2019-04-03 19:31:57,498 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(rec[d], cls, op)
2019-04-03 19:31:57,498 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(rec[d], cls, op)
phoenix-h1 2019-04-03 19:31:57,499 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
2019-04-03 19:31:57,499 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 51, in visit_class
phoenix-h1 2019-04-03 19:31:57,500 MainThread WARNING toil.leader: n/V/jobAbgfHC        visit_class(d, cls, op)
2019-04-03 19:31:57,500 - toil.leader - WARNING - n/V/jobAbgfHC        visit_class(d, cls, op)
phoenix-h1 2019-04-03 19:31:57,501 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 46, in visit_class
2019-04-03 19:31:57,501 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/pathmapper.py", line 46, in visit_class
phoenix-h1 2019-04-03 19:31:57,502 MainThread WARNING toil.leader: n/V/jobAbgfHC        op(rec)
2019-04-03 19:31:57,502 - toil.leader - WARNING - n/V/jobAbgfHC        op(rec)
phoenix-h1 2019-04-03 19:31:57,502 MainThread WARNING toil.leader: n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/command_line_tool.py", line 186, in check_adjust
2019-04-03 19:31:57,502 - toil.leader - WARNING - n/V/jobAbgfHC      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/cwltool-1.0.20180306140409-py2.7.egg/cwltool/command_line_tool.py", line 186, in check_adjust
phoenix-h1 2019-04-03 19:31:57,502 MainThread WARNING toil.leader: n/V/jobAbgfHC        raise WorkflowException("Invalid filename: '%s' contains illegal characters" % (f["basename"]))
2019-04-03 19:31:57,502 - toil.leader - WARNING - n/V/jobAbgfHC        raise WorkflowException("Invalid filename: '%s' contains illegal characters" % (f["basename"]))
phoenix-h1 2019-04-03 19:31:57,503 MainThread WARNING toil.leader: n/V/jobAbgfHC    WorkflowException: Invalid filename: 'TEST.vcf~' contains illegal characters
2019-04-03 19:31:57,503 - toil.leader - WARNING - n/V/jobAbgfHC    WorkflowException: Invalid filename: 'TEST.vcf~' contains illegal characters
phoenix-h1 2019-04-03 19:31:57,504 MainThread WARNING toil.leader: n/V/jobAbgfHC    ERROR:toil.worker:Exiting the worker because of a failed job on host p07.dmp.private
2019-04-03 19:31:57,504 - toil.leader - WARNING - n/V/jobAbgfHC    ERROR:toil.worker:Exiting the worker because of a failed job on host p07.dmp.private
phoenix-h1 2019-04-03 19:31:57,504 MainThread WARNING toil.leader: n/V/jobAbgfHC    WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC with ID n/V/jobAbgfHC to 2
2019-04-03 19:31:57,504 - toil.leader - WARNING - n/V/jobAbgfHC    WARNING:toil.jobGraph:Due to failure we are reducing the remaining retry count of job 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC with ID n/V/jobAbgfHC to 2
phoenix-h1 2019-04-03 19:31:57,514 MainThread DEBUG toil.leader: Added job: 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC to active jobs
2019-04-03 19:31:57,514 - toil.leader - DEBUG - Added job: 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC to active jobs
phoenix-h1 2019-04-03 19:31:57,580 MainThread DEBUG toil.leader: Built the jobs list, currently have 1 jobs to update and 0 jobs issued
2019-04-03 19:31:57,580 - toil.leader - DEBUG - Built the jobs list, currently have 1 jobs to update and 0 jobs issued
phoenix-h1 2019-04-03 19:31:57,582 MainThread DEBUG toil.leader: Updating status of job 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC with ID n/V/jobAbgfHC: with result status: 0
2019-04-03 19:31:57,582 - toil.leader - DEBUG - Updating status of job 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' n/V/jobAbgfHC with ID n/V/jobAbgfHC: with result status: 0
```


### Mutect libAbra.so does not exist
Same issue occurs for a file with `bamschedule` in its name.

The cause of these errors is related to either `TMPDIR` environment variable, or `--outDir` Toil parameter.

Specifically, you must make sure that both of these directories exist, and are not populated with files for other runs/users that might have the same name. If possible delete the temp directory and try again. As of 4/3/19 we need a better solution for creating per-user temp directories and clearing them before each run. 
```
2019-04-03 14:05:58,613 - toil.leader - WARNING - The job seems to have left a log file, indicating failure: 'file:///home/jayakumg/software/dev/cwl/cwl-impact/ACCESS-DMP-VC/cwl_tools/mutect/mutect.cwl' t/1/jobEQjjK2
.
.
.
.
.
6 2019-04-03 14:05:58,653 - toil.leader - WARNING - t/1/jobEQjjK2      File "/home/jayakumg/software/system/anaconda2/envs/ACCESS_VC/lib/python2.7/site-packages/toil_ionox0-0.0.1-py2.7.egg/toil/jobStores/fileJobStore.py", line 446, in _
    106 checkJobStoreFileID
    107 phoenix-h1 2019-04-03 14:05:58,654 MainThread WARNING toil.leader: t/1/jobEQjjK2        raise NoSuchFileException(jobStoreFileID)
    108 2019-04-03 14:05:58,654 - toil.leader - WARNING - t/1/jobEQjjK2        raise NoSuchFileException(jobStoreFileID)
    109 phoenix-h1 2019-04-03 14:05:58,655 MainThread WARNING toil.leader: t/1/jobEQjjK2    NoSuchFileException: File 'h/y/tmpVRgxr_-x-libAbra.so' does not exist
    110 2019-04-03 14:05:58,655 - toil.leader - WARNING - t/1/jobEQjjK2    NoSuchFileException: File 'h/y/tmpVRgxr_-x-libAbra.so' does not exist
```

###  job was passed a promise that wasn't yet resolved when it ran
```
x23.cbio.private 2019-05-21 15:21:59,669 MainThread WARNING toil.leader: N/f/jobM9hviv    ERROR:toil.worker:Exiting the worker because of a failed job on host x23.cbio.private
x23.cbio.private 2019-05-21 15:22:01,978 MainThread WARNING toil.leader: N/f/jobM9hviv    RuntimeError: (RuntimeError(RuntimeError("This job was passed a promise that wasn't yet resolved when it ran. The job 'file:///home/johnsoni/Innovation-Pipeline/cwl_tools/python/tables_module.cwl' tables_module that fulfills this promise hasn't yet finished. This means that there aren't enough constraints to ensure the current job always runs after 'file:///home/johnsoni/Innovation-Pipeline/cwl_tools/python/tables_module.cwl' tables_module. Consider adding a follow-on indirection between this job and its parent, or adding this job as a child/follow-on of 'file:///home/johnsoni/Innovation-Pipeline/cwl_tools/python/tables_module.cwl' tables_module.",), <class 'toil.job.Promise'>, ('file:/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_8/EZ_SeraCare_QC_Test-x.x.x/tmp/jobstore-ea098a2a-7bfa-11e9-a980-ec0d9a8263ae', 'L/S/tmp9Pp8bl.tmp')), <class 'toil.job.Promise'>, ('file:/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_8/EZ_SeraCare_QC_Test-x.x.x/tmp/jobstore-ea098a2a-7bfa-11e9-a980-ec0d9a8263ae', u'g/J/tmpgr4Tib.tmp'))
```

### User defined signal 2
User programs will have difficult to understand error messages if lsf interacts with you jobs. In this case a job exceeded the walltime limit:
```
ja05 2019-06-05 19:21:55,551 Thread-721 DEBUG toil.batchSystems.lsf: Checking job exit code for job via bjobs: 13307314
ja05 2019-06-05 19:21:55,585 Thread-721 DEBUG toil.batchSystems.lsf: bjobs failed to detect job - trying bacct: 13307314
ja05 2019-06-05 19:21:59,956 Thread-721 DEBUG toil.batchSystems.lsf: Can't determine exit code for job or job still running: 13307314
ja05 2019-06-05 19:22:00,957 Thread-721 DEBUG toil.batchSystems.abstractGridEngineBatchSystem: No activity, sleeping for 1s
ja05 2019-06-05 19:22:00,958 Thread-721 DEBUG toil.batchSystems.lsf: Checking job exit code for job via bjobs: 13307314
ja05 2019-06-05 19:22:01,000 Thread-721 DEBUG toil.batchSystems.lsf: bjobs failed to detect job - trying bacct: 13307314
User defined signal 2
```
Check bhist for the job that failed to see the real reason:
```
$ bhist -la
------------------------------------------------------------------------------

Job <13297266>, Job Name <Juno_EZ_Test>, User <johnsoni>, Project <Juno_EZ_Test
                     >, Application <defaultOS7>, Command <pipeline_runner --wo
                     rkflow /home/johnsoni/pipeline_juno/ACCESS-Pipeline/workfl
                     ows/ACCESS_pipeline.cwl --inputs_file inputs_SeraCare.yaml
                      --output_location /home/johnsoni/juno_projects/5500-EZ --
                     batch_system lsf --logLevel DEBUG >, Job Description <Juno
                     _EZ_Test>, Esub <memlimit>
Tue Jun  4 19:22:03: Submitted from host <juno>, to Queue <general>, CWD <$HOME
                     /juno_projects/5500-EZ>, Specified CWD <$HOME/juno_project
                     s/5500-EZ/.>, Output File (overwrite) <Juno_EZ_Test_stdout
                     .log>, Error File (overwrite) <Juno_EZ_Test_stderr.log>, R
                     equested Resources <rusage[mem=5]>;
Tue Jun  4 19:22:03: Dispatched 1 Task(s) on Host(s) <ja05>, Allocated 1 Slot(s
                     ) on Host(s) <ja05>, Effective RES_REQ <select[(((type ==
                     CentOS7 ) && (type == any))) && (type == any &&healthy=1)]
                      order[!-slots:-maxslots] rusage[mem=5.00] span[hosts=1] a
                     ffinity[thread(1)*1] >;
Tue Jun  4 19:22:03: Starting (Pid 3598);
Tue Jun  4 19:22:03: Running with execution home </home/johnsoni>, Execution CW
                     D </home/johnsoni/juno_projects/5500-EZ/.>, Execution Pid
                     <3598>;
Wed Jun  5 19:22:04: Exited with exit code 140. The CPU time used is 75428.0 se
                     conds;
Wed Jun  5 19:22:04: Completed <exit>; TERM_RUNLIMIT: job killed after reaching
                      LSF run time limit;

 RUNLIMIT
 1440.0 min of juno

 MEMLIMIT
      5 G

MEMORY USAGE:
MAX MEM: 1 Gbytes

Summary of time in seconds spent in various states by  Wed Jun  5 19:22:04
  PEND     PSUSP    RUN      USUSP    SSUSP    UNKWN    TOTAL
  0        0        86401    0        0        0        86401
```

### R compiled for CentOS6 vs 7
Juno head node and most workers use CentOS7, need to specify to use correct version of R
```
/opt/common/CentOS_6-dev/R/R-3.2.2/lib64/R/bin/exec/R: error while loading shared libraries: libicuuc.so.42: cannot open shared object file: No such file or directory
/opt/common/CentOS_6-dev/R/R-3.2.2/lib64/R/bin/exec/R: error while loading shared libraries: libRblas.so: cannot open shared object file: No such file or directory
```
^This version of R was compiled with CentOS6, and thus will not work on Juno


### recompile Pandas / numpy

```
WARNING:toil.leader:l/z/jobojt4nY    Traceback (most recent call last):
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/bin/plot_noise", line 11, in <module>
WARNING:toil.leader:l/z/jobojt4nY        load_entry_point('access-pipeline===0.0.44-3-gb4ba768', 'console_scripts', 'plot_noise')()
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pkg_resources/__init__.py", line 489, in load_entry_point
WARNING:toil.leader:l/z/jobojt4nY        return get_distribution(dist).load_entry_point(group, name)
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2843, in load_entry_point
WARNING:toil.leader:l/z/jobojt4nY        return ep.load()
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2434, in load
WARNING:toil.leader:l/z/jobojt4nY        return self.resolve()
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pkg_resources/__init__.py", line 2440, in resolve
WARNING:toil.leader:l/z/jobojt4nY        module = __import__(self.module_name, fromlist=['__name__'], level=0)
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/access_pipeline-0.0.44_3_gb4ba768-py2.7.egg/python_tools/workflow_tools/qc/plot_noise.py", line 12, in <module>
WARNING:toil.leader:l/z/jobojt4nY        import pandas as pd
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pandas-0.20.0-py2.7-linux-x86_64.egg/pandas/__init__.py", line 26, in <module>
WARNING:toil.leader:l/z/jobojt4nY        from pandas._libs import (hashtable as _hashtable,
WARNING:toil.leader:l/z/jobojt4nY      File "/home/johnsoni/virtualenvs/pipeline_test_7/lib/python2.7/site-packages/pandas-0.20.0-py2.7-linux-x86_64.egg/pandas/_libs/__init__.py", line 3, in <module>
WARNING:toil.leader:l/z/jobojt4nY        from .tslib import iNaT, NaT, Timestamp, Timedelta, OutOfBoundsDatetime
WARNING:toil.leader:l/z/jobojt4nY      File "pandas/_libs/src/numpy.pxd", line 865, in init pandas._libs.tslib (pandas/_libs/tslib.c:117321)
WARNING:toil.leader:l/z/jobojt4nY    ValueError: numpy.ufunc has the wrong size, try recompiling. Expected 192, got 216
```
solution:
```
pip uninstall numpy pandas
pip install pandas==0.20.0
```
(Let pandas decide what version of numpy it needs)
Also, if that doesn't work make sure version of numpy in requirements.txt is compatible with version of pandas, and then run:
```
pip uninstall numpy pandas
pip install .
```