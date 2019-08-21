Example breakdown of DEBUG level logging and jobs submitted at each stage of the pipeline, on a run of 11 samples.


***


Command used to grep logfile:

```
(pipeline_1.2.4--lsf_debug_logs)  accessbot@juno > ~/ACCESS-Projects/05500_GB > cat DS-puma_stderr.log | grep -i "successfully"
```


***


# ACCESS_Pipeline.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/u/jobhdBU5w
```

# standard_pipeline.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/I/jobBclONr
```

### Scatter for ProcessLoopUMIFastq.cwl within standard_pipeline.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' W/I/jobYuMf1W
```

# 11 instances of ProcessLoopUMIFastq.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' Y/o/jobZ3NLSR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' C/b/jobt0Gumx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' P/8/jobeM8Vm_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' 3/S/jobzumav9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' E/p/jobxEPi8L
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' N/r/jobJZG0pG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' g/T/jobBqJXJ_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' B/Q/jobWsvh8a
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' e/f/jobI988i5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' 0/s/jobOWEF2g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/ProcessLoopUMIFastq.cwl' U/4/jobt36DHf
```

### Gather for ProcessLoopUMIFastq.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLGather' l/8/jobX4H6rU
```


### Scatter for module_1.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/e/jobIEGmBy
```

# 11 instances of module_1.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/I/jobfTzze9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/g/jobAaeEtb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/e/job_vktso
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/n/jobcizsHW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/L/jobyHbiPr
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/4/jobaRkHlM
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/m/job9DzzZy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/u/jobO9iL8E
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 7/2/jobjtVBcL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' H/2/jobpSSPQJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/E/jobcxumCf
```

### 11 instances of trimgalore.cwl within module_1.cwl

Note: There are 22 instances of the `trimgalore.cwl` job because within a scatter, the job is submitted twice
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' Y/q/jobNWmojt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' o/f/jobKhmOaF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' I/S/jobbDzJBb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' D/Y/jobWj02BA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' X/A/jobaYFgAz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' X/G/jobTMCUy0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' q/p/job3JYnVL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' U/8/jobOCnuCT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' 7/F/jobsGSrsa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' v/O/job93hhrw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' 0/h/jobxtIT5h
```

Note: Because of scatter over module_1.cwl, trimgalore + bwa_mem + arrg + md will be intermixed and are not dependent on each other

### 11 instances of bwa-mem.cwl within module_1.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 5/1/jobH12tkb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' v/J/jobsxAUm5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' q/J/jobNK36EP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' c/3/jobtxWrBG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' R/Q/jobCYmW4j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' l/K/joboq5D9U
```

### 11 instances of AddOrReplaceReadGroups.cwl within module_1.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' Y/O/job5sNN8X
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' c/g/jobmJwCvE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 8/P/jobY06inc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' s/H/jobOavmYF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' A/O/jobzROv52
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/s/job0kFAUA
```

### 11 instances of MarkDuplicates.cwl within module_1.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' a/t/jobWuAGKZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' Y/O/job5sNN8X
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 5/1/jobH12tkb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' Y/q/jobNWmojt
```

```
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/5/jobf3nMs6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/e/job_vktso
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' H/l/joboNxinM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' R/J/jobUqwElN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' h/s/jobVZNsuj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' d/8/jobxL5gZC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' N/c/jobooF5PQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' s/H/jobOavmYF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 7/E/jobBe6xyJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' v/J/jobsxAUm5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' o/f/jobKhmOaF
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/k/jobtL_7l2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/g/jobAaeEtb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' A/w/jobYxSgXa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 6/g/jobkbxj1t
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' w/q/job_RHrKf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' A/O/jobzROv52
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' q/J/jobNK36EP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' I/S/jobbDzJBb
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 1/w/jobd7C2bK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/4/jobaRkHlM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' 1/3/job92pO5U
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' G/D/jobWhXdsy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' H/l/joboNxinM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' R/J/jobUqwElN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' c/3/jobtxWrBG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' l/K/joboq5D9U
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' X/A/jobaYFgAz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' X/G/jobTMCUy0
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' D/H/job2MOPGD
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' h/x/joblx5IAT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 7/2/jobjtVBcL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/I/jobfTzze9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 1/X/joboAaxYc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' v/0/jobrIP6u1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 7/E/jobBe6xyJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' Q/O/jobZ5m2_o
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 8/P/jobY06inc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' d/8/jobxL5gZC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' q/p/job3JYnVL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 1/g/jobsEG6Nb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' H/2/jobpSSPQJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' c/g/jobmJwCvE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' U/8/jobOCnuCT
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/c/jobDPOST6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/L/jobyHbiPr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' W/6/jobw2BnuA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' A/w/jobYxSgXa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' I/k/jobZyfiil
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' R/Q/jobCYmW4j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' D/Y/jobWj02BA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/w/job0uVqw_
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/u/jobO9iL8E
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' T/W/jobYh50Vf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 1/X/joboAaxYc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/s/job0kFAUA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' 7/F/jobsGSrsa
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' v/O/jobjvrb7h
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/m/job9DzzZy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' O/0/job7NZc18
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' J/Z/jobvUEAv7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' I/k/jobZyfiil
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' h/s/jobVZNsuj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' v/O/job93hhrw
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' H/e/jobnmvYcX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/n/jobcizsHW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/MarkDuplicates.cwl' f/7/jobTPVGb1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' O/0/job7NZc18
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 6/g/jobkbxj1t
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/trimgalore/trimgalore.cwl' 0/h/jobxtIT5h
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/4/jobCkPQV5
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/E/jobcxumCf
```

### Gather for module_1.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 7/o/jobK1VXRE
```

### Single instance of expression tool to group bams for IR step
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_bams.cwl' E/j/jobK81o_Z
```

### Scatter for module_2.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' j/m/jobKf2hId
```

# 4 Instances of module_2.cwl

4 different patients = 4 times to run module_2.cwl which groups by patient
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/d/jobsBTh4h
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/n/jobnMPIsb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/t/jobP3NFG5
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/i/job3Sfsgi
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/o/jobKG4KbL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/R/jobb9OyO2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/Y/jobySttcG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/Q/jobOSrhTp
```

### 4 instances of tmpdir creation step make_directory.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' e/Q/job0gGh3i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' z/o/jobJGft_J
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' R/h/job55vO0h
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' B/A/jobgMkXqZ
```

### 4 instances of FindCoveredIntervals.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' a/X/job0iBB_0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' 8/P/jobRC6QmQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' 8/V/job2dBmwX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' e/p/jobh4im2L
```

### 4 instances of Abra 

+ 11 instances of FixMateInformation.cwl
+ 11 instances of BaseQualityScoreRecalibration.cwl
+ 11 instances of PrintReads.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' O/7/jobQrgxtY
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' R/q/jobBlIWMA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/g/job7FbblG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/D/jobesD3bX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 5/u/jobNGFN5f
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/S/jobImx83W
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/D/jobesD3bX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' m/T/jobqsLsJD
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' I/y/jobSEEx5f
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/g/job7FbblG
DEBUG:toil.leader:Job ended successfully: 'CWLGather' z/o/job2CXbFt
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' R/q/jobBlIWMA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' O/7/jobQrgxtY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' R/h/job55vO0h
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed a/X/job0iBB_0
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/z/joboIEimd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/k/jobJLUrgM
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' v/R/job8wkDtR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' F/7/jobXOyltW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/n/jobzeLtYE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' k/x/jobD0yT8E
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' H/I/jobuvSaAC
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/n/jobzeLtYE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' 8/B/jobAjQ_yD
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/7/job8NASXz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' F/7/jobXOyltW
DEBUG:toil.leader:Job ended successfully: 'CWLGather' U/N/job1oGreQ
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' r/D/jobIJgGHH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' R/j/jobCGqnl8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/v/jobToADd8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' 5/R/jobO8tI7u
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/l/jobbXt5rv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/v/jobToADd8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' u/7/jobYTqemh
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/X/jobfRUm28
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' R/j/jobCGqnl8
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 8/W/jobXUIgIl
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' r/D/jobIJgGHH
DEBUG:toil.leader:Job ended successfully: 'CWLGather' U/N/job1oGreQ
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' v/R/job8wkDtR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' D/v/jobfYfGOa
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/k/jobJLUrgM
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/z/joboIEimd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/Y/jobySttcG
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' J/m/jobdsiPyb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/t/jobP3NFG5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' z/T/jobsqiIib
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' c/m/jobCrJg3_
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/r/job3FC_r0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/K/job2830Pk
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/Z/job6sodNL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 2/B/jobr4z2fu
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' V/D/jobSVbyAn
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/Z/job6sodNL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' p/k/jobmZqFtW
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' e/P/jobnJHu3V
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/K/job2830Pk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' Y/r/jobMciqB7
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 8/v/jobXQVSO0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/r/job3FC_r0
DEBUG:toil.leader:Job ended successfully: 'CWLGather' R/2/jobBWrPXI
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' c/m/jobCrJg3_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' z/T/jobsqiIib
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' z/o/jobJGft_J
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed 8/V/job2dBmwX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/l/jobgM4HRG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/U/jobpknxb9
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/0/job_6coyV
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/d/jobhALBXK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/z/jobMra5Ja
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/e/jobb1PjgY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' A/Z/jobYCEshL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/N/jobh8hIPY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/e/jobb1PjgY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' 7/H/job02x0Sc
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/O/jobY0KEqc
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/z/jobMra5Ja
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' 2/g/jobZ7LoM1
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' f/Z/jobn0EUyA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/d/jobhALBXK
DEBUG:toil.leader:Job ended successfully: 'CWLGather' W/a/jobwU02dg
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/f/jobXmHxaW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/r/jobWnlKch
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/N/jobqF03V4
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/N/jobApILUs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' A/y/jobFhmCh1
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' V/w/jobH7SE85
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/r/job7FVtor
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' h/t/jobsPSYZX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/p/jobrnbWid
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' f/x/jobb4iiNY
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 5/A/jobk8ruHP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/N/jobApILUs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' e/q/jobdNPEAn
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' C/v/jobJbxIrp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/p/jobrnbWid
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' I/M/jobvsthXR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/U/jobYBWn4O
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/r/jobWnlKch
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 2/P/job0B1rnx
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/5/job5l4mJN
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' h/t/jobsPSYZX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 8/k/jobL0UNu9
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' E/0/job7U2ZZY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/r/job7FVtor
DEBUG:toil.leader:Job ended successfully: 'CWLGather' U/e/jobKWWkDc
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' V/w/jobH7SE85
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' A/y/jobFhmCh1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' e/Q/job0gGh3i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed e/p/jobh4im2L
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Y/A/jobPhMmIm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/g/jobzCisHX
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' q/I/jobV14Awd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/K/jobV9ZX8t
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/a/job_nJZOQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/g/job8mLklv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' t/K/jobA9s9Vu
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/r/jobRKh891
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/g/job8mLklv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' r/T/job_XQEnT
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' V/D/jobIl6nmk
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/N/jobqF03V4
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 5/L/jobirVNu5
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/f/jobXmHxaW
DEBUG:toil.leader:Job ended successfully: 'CWLGather' W/a/jobwU02dg
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/0/job_6coyV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/s/jobH7sNox
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/U/jobpknxb9
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/l/jobgM4HRG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/R/jobb9OyO2
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/W/jobI3UCJv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/n/jobnMPIsb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' V/e/jobZ5hklX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' W/O/jobXBb9jm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/K/jobV9ZX8t
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' Q/a/jobsMeK14
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 8/b/jobgQdDal
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/a/job_nJZOQ
DEBUG:toil.leader:Job ended successfully: 'CWLGather' c/R/jobHoxeoD
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' V/n/jobeHH9lB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/A/jobxPpqzP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/E/jobATRHhe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/a/jobmo3Ebm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' x/M/jobuE0zbS
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' n/W/job6nHoMy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/a/jobmo3Ebm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' 0/Q/jobczz7ls
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/z/job_aCoqx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/E/jobATRHhe
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' F/E/job0TcHCF
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' S/3/jobTSsHbv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/A/jobxPpqzP
DEBUG:toil.leader:Job ended successfully: 'CWLGather' Z/T/job3St2qB
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' V/n/jobeHH9lB
DEBUG:toil.leader:Job ended successfully: 'CWLGather' c/R/jobHoxeoD
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' q/I/jobV14Awd
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 2/J/jobzTMkiD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/g/jobzCisHX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Y/A/jobPhMmIm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/o/jobKG4KbL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/C/job78yYX2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/d/jobsBTh4h
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' I/G/jobFqsGJi
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 3/J/jobJBy5ls
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/x/jobU7EsmC
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/m/job2ZuhEZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/0/jobFGAxLb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' R/5/job8rt5QN
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/j/job5QQtwv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/x/jobU7EsmC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' c/4/jobHRJdbN
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/h/jobmAwN0R
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/m/job2ZuhEZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 5/N/job2oMOGT
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' c/D/jobXdQTgf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/0/jobFGAxLb
DEBUG:toil.leader:Job ended successfully: 'CWLGather' M/O/jobxhQgOt
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 3/J/jobJBy5ls
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' I/G/jobFqsGJi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' B/A/jobgMkXqZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed 8/P/jobRC6QmQ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/p/jobiRE7Nx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/n/jobiTF874
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' O/X/job3JFMiL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/h/jobXtM9YR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/4/job8BIzsh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/Z/jobSoZPNp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' U/K/job6Vlj6u
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' D/e/jobnCeVbx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' s/4/job8BIzsh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' t/L/jobLS13gp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/BaseQualityScoreRecalibration.cwl' 8/j/jobBKiF9F
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' K/l/jobcQyMOz
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/o/jobjObq3f
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/Z/jobSoZPNp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/h/jobXtM9YR
DEBUG:toil.leader:Job ended successfully: 'CWLGather' x/U/jobdYdyMN
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/4/job4bPecH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/0/job5haX2Q
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/U/jobK_4N34
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/y/jobOxDvmn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' 2/Z/jobThA2_G
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/S/jobRdCbz8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/0/job5haX2Q
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' L/y/jobdff8LA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' W/p/jobbJxgeN
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/y/jobOxDvmn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/PrintReads.cwl' V/0/jobSqIb1z
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/8/job_3gkYQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/U/jobK_4N34
DEBUG:toil.leader:Job ended successfully: 'CWLGather' g/c/jobmXu7Ty
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/4/job4bPecH
DEBUG:toil.leader:Job ended successfully: 'CWLGather' x/U/jobdYdyMN
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' O/X/job3JFMiL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 1/X/job_QW1C0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/n/jobiTF874
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/p/jobiRE7Nx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/Q/jobOSrhTp
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' W/h/job0a16c4
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/i/job3Sfsgi
DEBUG:toil.leader:Job ended successfully: 'CWLGather' v/Q/jobpXfWqt
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' j/m/jobKf2hId
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_bams.cwl' E/j/jobK81o_Z
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 7/o/jobK1VXRE
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/e/jobIEGmBy
DEBUG:toil.leader:Job ended successfully: 'CWLGather' l/8/jobX4H6rU
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' W/I/jobYuMf1W
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/j/jobw2yHRA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 5/w/jobqQmbIS
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' p/D/jobcZyIDy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' R/J/jobLYoNdg
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' V/4/jobDTLKdd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/o/jobGVBmgF
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/f/jobq5foXI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/k/job5HRJ07
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/4/jobFnk2xF
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/P/jobjeaAVw
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/C/jobGaoDAo
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/F/jobEWyD3n
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/3/job6JGqEL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/O/jobchhkwp
```

# Waltz runs once per sample with Pool A bedfile 

To calculate pileups before collapsing

CountReads.cwl = 11 jobs
PileupMetrics.cwl = 11 jobs

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/C/jobetmCNW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' H/m/jobtftP4Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/f/jobb66r9N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/4/jobPJQQke
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' C/E/jobDC6ybM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' k/r/jobAKOQxh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/C/jobv28dZZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/Q/jobRn2O21
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/5/jobU_rijR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/h/job_ueWBQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/j/job7MuUUL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' O/g/jobUWIrSS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' M/A/jobxp_hdv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' O/g/jobUWIrSS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/f/jobb66r9N
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' D/w/jobw6dVu8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/o/jobGVBmgF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/K/jobYIGmMS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' D/f/jobaLAGlO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' j/r/jobOahK6A
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' H/m/jobtftP4Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/K/jobYIGmMS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' r/Z/joblh31Xd
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Y/m/jobYP2PUD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' V/4/jobDTLKdd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' I/Y/jobwd767C
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/C/jobetmCNW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/a/jobiVqtNG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' j/r/jobOahK6A
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/C/jobbg2NDX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' R/J/jobLYoNdg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 5/0/jobzScSYg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 0/P/jobA2WR64
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/s/jobxnkig9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/C/jobv28dZZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' I/Y/jobwd767C
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' I/g/jobQEpyDZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/4/jobFnk2xF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/a/jobiVqtNG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' y/Q/jobQuDOAZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/5/jobU_rijR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' g/B/jobDjTVDX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/P/jobjeaAVw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/r/jobgaWdXy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/s/jobxnkig9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' C/E/jobDC6ybM
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 5/l/jobA_C2eA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/F/jobEWyD3n
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' i/J/jobNEaZGL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/h/job_ueWBQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/r/jobgaWdXy
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' I/6/jobBrCl00
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/3/job6JGqEL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' a/y/job_fFJSq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' w/t/jobEnA_Cl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' n/Q/jobxcJYnc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' a/y/job_fFJSq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/j/job7MuUUL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 2/V/job5Z9IyL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/O/jobchhkwp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' l/3/jobdvs7DB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' n/Q/jobxcJYnc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/Q/jobRn2O21
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' j/K/jobU6OzZq
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/C/jobGaoDAo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Z/X/jobatGbvs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 3/E/jobAF1J46
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Z/X/jobatGbvs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' k/r/jobAKOQxh
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' T/p/jobZv01s6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/k/job5HRJ07
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/a/jobkO6YsH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' D/t/jobiyG2I8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/4/jobPJQQke
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/a/jobkO6YsH
```

### Gather after waltz runs
```
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' X/6/job1elV0U
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/f/jobq5foXI
DEBUG:toil.leader:Job ended successfully: 'CWLGather' n/a/joby6jgwe
```

# Collapsing

### Scatter step
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' w/i/jobx8g89K
```

### 11 workflows for collapsing
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' X/E/jobhenKyq
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/3/jobW6uYFY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/V/jobsdPDFL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/4/jobFFjGuS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/A/jobXDQU8y
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 8/p/jobHxyjGK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/h/job5Z9WYr
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/7/jobWSyicr
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/P/job_2yQXQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/N/jobpYIIKd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/z/job0DZlRE
```

### 11 UMIBamToCollapsedFastqFirstPass.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' 6/t/jobbru4XH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' 2/r/jobtDeX7S
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' i/J/jobwAz5iE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' r/G/jobx2Uzgc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' t/j/jobaI6127
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' J/e/jobZoru58
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' N/t/job8FcXBH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' 4/h/jobhCE92Z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' 1/N/jobSmRM3u
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' c/e/jobhtv3cx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqFirstPass.cwl' g/m/jobVQeD5D
```

### 11 UMIBamToCollapsedFastqSecondPass.cwl

+ 11 `marianas-sort.cwl`
+ 22 `innovation-gzip-fastq.cwl` (2x per samples because we are back to fastqs)
+ 22 `innovation-rename-file.cwl` (2x per samples because we are back to fastqs)

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' C/g/jobCg5UTF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c e/f/jobZkHPDs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv M/x/jobgmYDuj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c w/C/jobrgro0j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv O/F/jobjZAYT0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' c/U/jobZQw63_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' X/v/job8QNsjZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c M/s/jobxiNRA6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c p/u/jobEG4aPr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv D/g/jobkn3hs2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv W/L/jobOmRHfS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/z/joblU74xt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' e/3/job8MqDaH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 8/p/jobvE7xat
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c Z/t/job4zDlQO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv 7/4/jobe6_1qJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c N/o/jobDBWJR1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv O/h/jobism1W2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/e/jobkbt4Ig
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/U/job13VDwv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c Q/K/jobhNjWBO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv A/a/jobkSiQ3L
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv I/C/job4ZZ4jN
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/Q/jobdsUGFi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' W/1/job9apWrf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' z/2/jobUY0XEG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c K/v/job2T4Os1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv 4/R/jobFVontg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 4/d/job2n2qIi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv z/3/jobFHvJc3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/F/jobCMwo1s
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/p/jobn4pj93
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c F/x/jobx0uaYV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv u/u/jobrkvbBD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv y/L/jobRvqUa2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' c/g/jobkMy6Yh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' A/G/jobtZ7IiP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c h/S/job13BTqp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c r/A/job4rJLto
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv C/z/jobIwn0_g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/P/job0lJBS6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/c/jobwKIBcY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' X/d/jobntnIXV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 3/Z/jobY5iDPu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv H/9/job_DDDhg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 2/O/jobgcTyqj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv F/P/jobDofbyg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 8/P/jobBwny92
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/H/job4vwFWQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' S/o/job_U1mI3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c v/Q/jobREUfds
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c U/u/jobAdNvHi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c W/9/jobLMZFW8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv B/k/jobbRB9U9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/D/job_zL9XO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv n/W/jobOgrjgi
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/r/jobyILeqc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/A/jobwE5lUg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv E/Z/job6BeZqz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/f/jobNgzKz2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 0/n/joboXeyqL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' X/e/jobY2UVik
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c G/v/job_WE7_K
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c q/q/jobR78NUX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv D/w/jobB50Rld
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/Q/jobTxtVc6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/u/job3lxqDc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' C/h/job__u9ph
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' X/e/jobY2UVik
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 9/M/jobZHPo1y
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' c/U/jobZQw63_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv M/x/jobgmYDuj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv O/F/jobjZAYT0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c e/f/jobZkHPDs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c w/C/jobrgro0j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' C/g/jobCg5UTF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort 6/t/jobbru4XH
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/D/job2YENCR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/V/jobsdPDFL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/E/job8Coz7T
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' A/A/jobdA5gVt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 2/5/jobH1KCfT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/E/job8Coz7T
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/w/jobiEXJZp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/Q/jobdsUGFi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv A/a/jobkSiQ3L
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv I/C/job4ZZ4jN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/U/job13VDwv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c Q/K/jobhNjWBO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 8/p/jobvE7xat
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort J/e/jobZoru58
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' h/d/jobgE00HP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/z/job0DZlRE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' n/F/job61dksn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' n/t/jobO1cKHM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' A/A/jobdA5gVt
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' B/N/job8W1ye9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/F/jobCMwo1s
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv 4/R/jobFVontg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv z/3/jobFHvJc3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c K/v/job2T4Os1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 4/d/job2n2qIi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' W/1/job9apWrf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort i/J/jobwAz5iE
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/p/jobbiJQip
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/A/jobXDQU8y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' i/O/jobH6L2yf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' M/2/jobjuEGXC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 0/M/jobm_ZPAQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' B/C/job_eOqnU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' o/0/jobWpPGob
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' n/t/jobO1cKHM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' i/O/jobH6L2yf
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' A/C/jobG3FSLV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' w/F/jobNGNv8J
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' A/G/jobtZ7IiP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/e/jobkbt4Ig
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv 7/4/jobe6_1qJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv u/u/jobrkvbBD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv y/L/jobRvqUa2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv O/h/jobism1W2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c Z/t/job4zDlQO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/p/jobn4pj93
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c F/x/jobx0uaYV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c N/o/jobDBWJR1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' z/2/jobUY0XEG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' e/3/job8MqDaH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort t/j/jobaI6127
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' v/3/jobnTM2Yi
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/7/jobWSyicr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort r/G/jobx2Uzgc
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/G/jobr98fhn
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/3/jobW6uYFY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' K/c/jobD3daj9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' M/2/jobjuEGXC
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' n/b/jobGjcxpZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/z/joblU74xt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv W/L/jobOmRHfS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv D/g/jobkn3hs2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c p/u/jobEG4aPr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c M/s/jobxiNRA6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' X/v/job8QNsjZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort 2/r/jobtDeX7S
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' U/o/jobHE3c3q
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' J/l/jobfxCaY7
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 8/p/jobHxyjGK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 0/M/jobm_ZPAQ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' J/B/job1OZHVQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/c/jobwKIBcY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/P/job0lJBS6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv C/z/jobIwn0_g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 6/O/jobbiTQpc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c r/A/job4rJLto
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c h/S/job13BTqp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' c/g/jobkMy6Yh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort N/t/job8FcXBH
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 8/l/jobsL9j1G
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/P/job_2yQXQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/f/jobxzi8IA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' v/n/job5Xf1HZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' 6/O/jobbiTQpc
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' D/f/jobZhhECV
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/r/jobyILeqc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/D/job_zL9XO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv B/k/jobbRB9U9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c U/u/jobAdNvHi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c v/Q/jobREUfds
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 8/P/jobBwny92
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort 1/N/jobSmRM3u
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' j/a/jobU2jOzX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/4/jobFFjGuS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' R/R/job1chHJT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' y/f/jobxzi8IA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/E/joboBeQQ8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/f/jobNgzKz2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv E/Z/job6BeZqz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv n/W/jobOgrjgi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c f/A/jobwE5lUg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c W/9/jobLMZFW8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' S/o/job_U1mI3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort g/m/jobVQeD5D
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/z/job6yOrtD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' X/E/jobhenKyq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' I/w/jobpwYLBK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' U/F/jobtt0pNZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' 5/v/jobZYc5vU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' I/w/jobpwYLBK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' L/B/jobY8owpt
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/u/job3lxqDc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv q/Q/jobTxtVc6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv D/w/jobB50Rld
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c q/q/jobR78NUX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c G/v/job_WE7_K
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' 0/n/joboXeyqL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort c/e/jobhtv3cx
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' g/D/jobDWVyWS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/N/jobpYIIKd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/AddOrReplaceReadGroups.cwl' J/w/jobWLor0V
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl' U/F/jobtt0pNZ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' I/q/jobYRTS8e
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/H/job4vwFWQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv H/9/job_DDDhg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-rename-file/innovation-rename-file.cwl' mv F/P/jobDofbyg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 3/Z/jobY5iDPu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/innovation-gzip-fastq/innovation-gzip-fastq.cwl' gzip -c 2/O/jobgcTyqj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/UMIBamToCollapsedFastqSecondPass.cwl' X/d/jobntnIXV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas-sort/marianas-sort.cwl' sort 4/h/jobhCE92Z
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/C/jobsDYNg8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/h/job5Z9WYr
```

### Gather post collapsing workflow
```
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 0/i/job4FJfm4
```

### Group bams for 2nd IR step post collapsing
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_bams.cwl' g/k/jobnudhra
```

### Scatter for module_2.cwl post collapsing
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' w/Z/jobjzRQtl
```

# 4x Module_2.cwl post collapsing
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 1/h/jobrWcUY8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/1/jobo4S8VQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/F/jobMsGMic
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/u/jobCXX_TM
```

### 4x Util step to make tmp dir
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' 5/T/jobO5fMpJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' T/z/jobFEbzFy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' 3/M/jobSfYHGU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' J/X/jobAvh2Lw
```

### 4x FindCoveredIntervals.cwl post collapsing
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' m/g/job7y9Peb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' 8/0/jobyVqcez
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' 9/l/jobZhzTP3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl' 8/9/job3cJtHj
```

### 4x Abra.cwl post collapsing
+ 11x FixMateInformation.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' 7/L/job3ZrMQM
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' X/B/job_aFIgK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/I/jobVkf4LI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/v/jobiOY9zk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' f/S/job5xzDiA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/n/jobecDW4s
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/I/jobVkf4LI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' F/O/jobvmaILs
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Q/H/jobXpX7Gf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/v/jobiOY9zk
DEBUG:toil.leader:Job ended successfully: 'CWLGather' t/q/jobhP3rSj
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' X/B/job_aFIgK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' 7/L/job3ZrMQM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed 8/9/job3cJtHj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' T/z/jobFEbzFy
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/6/jobXfFqk6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/F/jobMsGMic
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' r/x/jobY1KgPH
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/4/job0Iy5QJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/M/jobtJpxoe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/1/job0PfQr2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/0/jobevI9Do
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' s/I/jobStVQey
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' f/Z/jobIeDNsL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/T/jobafybie
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/m/joblVSFan
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/6/jobW9s5xC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' K/Q/jobHmgGgV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/l/jobKfElJ3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/0/jobevI9Do
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' I/t/jobNmXv8I
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' M/m/job4F89EJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/6/jobW9s5xC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' p/R/jobt0SljN
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/V/jobTPLKPI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/m/joblVSFan
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' R/p/jobuFEvvx
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' V/f/jobdpx4e3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/M/jobtJpxoe
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' R/V/job1uNi3C
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/K/jobode2bF
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/1/job0PfQr2
DEBUG:toil.leader:Job ended successfully: 'CWLGather' G/l/jobZ4dRAV
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' S/4/job0Iy5QJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' r/x/jobY1KgPH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' 5/T/jobO5fMpJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed m/g/job7y9Peb
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/a/jobp42BjD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/1/jobo4S8VQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 8/x/jobhGDW_t
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/E/jobQ6EsvK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/T/jobafybie
DEBUG:toil.leader:Job ended successfully: 'CWLGather' M/2/job42uFPK
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' f/Z/jobIeDNsL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' s/I/jobStVQey
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' J/X/jobAvh2Lw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed 9/l/jobZhzTP3
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Q/J/jobqthshr
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 1/h/jobrWcUY8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' g/b/jobLdjm6g
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' u/U/jobyicrRh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' h/7/jobcIXV73
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/y/job6oWqkB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/i/jobmTnrYq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' t/8/jobh78Knk
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/B/jobfa6vbl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' h/7/jobcIXV73
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' z/b/jobOqkFhw
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/G/job8rRDHx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/y/job6oWqkB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/FixMateInformation.cwl' 2/j/jobwHecrr
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 5/o/jobsdC7ql
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/i/jobmTnrYq
DEBUG:toil.leader:Job ended successfully: 'CWLGather' S/p/joblY6WSB
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' u/U/jobyicrRh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/abra/abra.cwl' g/b/jobLdjm6g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/make_directory.cwl' 3/M/jobSfYHGU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/list2bed.cwl' list2bed 8/0/jobyVqcez
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' U/4/job7sRBfv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/u/jobCXX_TM
DEBUG:toil.leader:Job ended successfully: 'CWLGather' i/j/joblNrYjw
```

### Scatter for SeparateBams.cwl
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' d/3/job5njeEf
```

### 11x SeparateBams.cwl
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' Q/h/jobRATPW5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' M/i/jobEN43wh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' Y/1/jobOjAkCa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' V/T/jobbB8gsM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' P/R/job6Fh0hr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' t/C/jobBPWIgC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' a/t/job0ZcW0X
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' W/c/jobvRRxjk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' 6/g/jobbdbek4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' B/c/job2wXVU8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/marianas/SeparateBams.cwl' H/N/joboxs6Sf
DEBUG:toil.leader:Job ended successfully: 'CWLGather' H/h/job7o2sxv
```

# Put fastqs / bams in Sample-level directories
```
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' m/N/joblx7u3I
```

11x - once per sample
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' 4/i/job4aoTsN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' W/f/jobuunCvi
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' 0/l/jobZ4gbSp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' 2/r/jobfgrhVA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' y/C/job7FqOpy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' V/T/jobtnADft
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' U/v/jobdWhQQE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' y/u/joblmEWc5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' n/R/jobRuyHum
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' b/p/jobFom1Tp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/make_sample_output_dirs.cwl' s/v/jobE15oJC
DEBUG:toil.leader:Job ended successfully: 'CWLGather' R/z/jobgVEB7d
```


# QC - Waltz runs

3 bedfiles * 4 types of bam * 11 samples = 132 waltz runs

(pool A + pool B + pool A Exons) * (Simplex, Duplex, Unfiltered, Standard) * 12 samples 

= 132 waltz_workflow.cwl jobs 
```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/6/jobYsj4XX
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/2/jobAP8fgd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/N/jobdyA30A
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 7/A/jobkzg5xY
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' y/i/jobha9pyj
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' o/R/jobVCTzOo
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 5/j/jobqT3qrV
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' q/0/jobwQ3P6K
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' f/A/jobrG6rn_
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' n/Q/job7hxGoP
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' g/9/jobzqBVE6
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' z/Q/job2vVWkM
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' h/X/jobjLFcQL
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 8/N/jobzTqfkC
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' h/r/job4HZ9XH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/E/jobR5iJ_G
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/W/jobq7fmNp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/W/job0IImSH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/z/job3Jtqau
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/l/jobcJfbER
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/L/jobagTbaS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/N/jobyCDzPW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/V/job9Sxxyf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/n/jobJu1ohn
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/8/jobmJ1Iq7
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/G/jobEoHTSW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/Y/jobJX2Mat
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' f/2/jobWRWqMb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' e/B/jobZdt9kh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/V/job8HEtar
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/T/jobDHNvGh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/I/jobMA2yO9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' v/7/jobrkOZbz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 1/x/jobVY3u7n
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/j/jobchLj2K
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/4/job01gf5J
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/r/jobSs3saP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/e/jobeIxZ55
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/g/jobYzK3AG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/N/jobX8kZZc
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/C/jobruiIf9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/E/jobzRAcMT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/G/jobhSxSa1
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/I/jobr362V9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/a/job8wKHB4
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/Z/jobA68hDu
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/R/jobkv0A_0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/f/job2XT_CL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/D/jobnkb3r9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/x/job7KPpod
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/h/jobnICrsA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/6/jobOB5TwL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/T/joblwEA56
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/q/jobp9NmXp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/Z/jobq238AS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/S/jobnXjAeq
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' c/j/jobAWOn2O
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/J/jobzo13s2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/a/jobsNHqin
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/d/jobBo6qy6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/g/jobhwCP04
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/z/jobnb5EMK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/v/jobVopbQP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/8/job8HaOuK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/R/jobEzdRmJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/k/jobaNkzBf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/G/jobIauBeR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/c/jobsYEOZT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/D/jobwswvPe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/r/jobeATwq1
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' M/r/job_KIp7z
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/Z/jobpVRhqo
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/V/jobZw2RI3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/Z/job_ndINf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' v/V/jobC3t1YX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/N/jobd7sh2T
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/G/jobBQYLue
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/d/jobthLzAH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/n/jobRAVyoD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/7/jobm2iUT_
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/2/job0d4kJ7
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/o/jobDporlh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/p/jobOwjmJv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/y/jobANMUe2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/v/jobGV492B
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/X/jobUOw2Sa
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/b/jobjNJYot
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/V/jobdKEBCx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' A/Q/jobbKYkp6
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/g/jobfdLpbD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' f/U/jobGqm_8N
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/7/job7YQVlJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/1/jobR6M04B
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/T/jobt9WxkC
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/H/jobJuPJRs
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/q/jobnwPngh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/u/job2STlbJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/g/jobkTzj_5
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/Z/jobobB1eY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/z/job8OTMyt
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/j/jobbz8SxO
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/b/jobexWWFB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/S/jobgzsUMl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' e/O/joboRcTpf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/y/jobp4ebAx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/1/jobY4izvM
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/g/jobDFDVHv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/k/jobQYQnRV
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/N/jobJR6_I7
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/a/jobckPSQz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/7/job4H4Arp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/x/joba2wo5E
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/N/job1YcrCh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/i/jobqQgNvf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/5/job3Oo5OW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 8/j/jobGPUTyZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/t/jobWjTJxZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/x/job8O9MbB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/I/jobViF0Gs
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/P/jobcx3ATa
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/X/jobAyu5fp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' V/7/job8FGYUT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/E/jobyjl2Hy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 5/d/jobwowiBN
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/H/jobmvCVKe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/K/job1yAsoy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' n/j/jobvrvLF4
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/S/jobRnT0aM
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/1/joboi4tU9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/c/jobWz5kCP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/4/jobzUetBk
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/O/job_n5kPW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/K/jobJ8dNEU
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/A/jobVM7iWL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/B/jobdMJPfx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/k/jobyS6VHq
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/W/jobFI52C8
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/W/jobMArbxy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/n/job7klaI1
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/y/jobYOzTDR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/7/jobsdFsav
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/8/jobOLnhPU
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/U/jobzN4y_T
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' n/7/job94V_ox
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/j/jobgWKfQt
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/S/jobpcAUsA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/0/jobIkZJwE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/O/joboFxJ77
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/Y/jobEtSubU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' o/N/jobw4lxK4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' M/t/job_D4dcN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/U/jobIn0DR_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/Z/job1gStAf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/I/jobH9KPE7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' F/U/jobwuuuxV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/G/jobCG7bdw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/8/jobvQFFGE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' K/9/jobjBywcB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/0/jobYPDtTY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' W/4/job1WdYZF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' D/S/jobQCjAt_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/o/jobrvJlVd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/m/jobA9BKyL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' A/q/jobEhqztc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/X/jobI4IgsR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' V/1/jobm9FIlZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/L/jobfqPUiL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/5/jobQPzpKx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' N/i/jobzQENSU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' W/X/jobBmyJVA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 7/h/jobd3u9N8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/H/jobhzSB9B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/p/jobmnxhsw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' y/h/jobgwUfoa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' W/W/jobe4C6DV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' d/B/job0ejKoa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/j/jobP3Wsrt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' e/O/jobMBZMcl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' z/9/jobM5ZRLT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/0/jobtp8cm8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/L/jobCknIWB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/u/jobNlpfkV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/2/jobv0LJi_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/9/jobkFNwml
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/d/jobQuAip3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/9/jobJZKoBy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' s/A/jobllLZ2P
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' K/k/job3mba77
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' N/5/jobN0Yewy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/d/jobCEqseN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' I/u/jobOokGh6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/n/jobhFJYxx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/S/jobYuhCDR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' B/g/job5OEtYb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/0/jobiGIZb_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/s/jobJikvpW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/i/jobvzR8P3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' d/v/jobXPH6QP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/c/jobkDfp8l
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' D/8/jobs94q9Z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/6/job45AJVc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/H/job3Bkp28
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' R/J/jobjp0VeL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/7/joboeeH40
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 6/c/jobcsMpbr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/K/joba2hFvw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/W/jobmcfXsR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' b/6/jobcd8_9i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/4/jobYDJhmX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' m/0/jobqS6D7p
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/w/jobe0tu1E
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/l/jobQtRy8C
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' P/z/jobbimMgn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/q/jobXfBHPz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' U/o/jobYTSBWK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' H/B/joblx7SWv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/U/jobyCIpE2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/R/jobEV8UBG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/9/jobwS0Bls
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/picard/CollectMultipleMetrics.cwl' p/v/jobs3YfX_
DEBUG:toil.leader:Job ended successfully: 'CWLGather' C/Q/jobasvVc4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/J/jobMQk1pQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' k/5/jobTG0bCV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/H/jobHdmtgR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/4/joblzTPqA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/r/jobI_stMh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/6/job9YyJ8B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 2/p/jobWsaq4_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' L/J/jobTe1DuD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/J/job3HzFz3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/1/job33Rlxz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/i/jobsYU4Lz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' v/5/jobBKsZN_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' U/6/jobkDqDSC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/9/jobfRrRO9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/B/jobzKwRRH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/q/jobB40OkL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/c/job51UJzz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' i/M/jobGlWLww
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/S/job3vCr00
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/u/job49HsOs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' w/H/jobP31AHg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/r/jobbRdvr1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' q/G/jobYKWrAZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 9/p/jobl2z9iZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 6/L/jobbKDhyf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/3/jobUEF1lK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' p/6/jobZznTpM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/n/job7KP1xU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/S/jobfwTyj3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/H/jobcbwk8O
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/n/jobybAtdJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/4/jobLhSGN_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/1/jobFQAcqo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Z/p/job7Ceq3B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' A/U/jobGDi515
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' w/T/jobsi3NkM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 6/Y/jobCMWZtI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 1/Y/jobXwx8mv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/7/job0vT89L
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/v/jobogBk_Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/s/jobMkjbhA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 8/0/job1IQnA6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' N/L/jobJFT8gf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' s/j/jobnmYyM8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' x/k/jobNq9KY_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/s/jobTPn9E0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' J/P/jobYlv12e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/Z/jobJPLDj0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/0/job4hCFsO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 1/O/jobQYVuQA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/x/jobCX4sjo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' r/P/jobWpih1j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/6/jobF9W3Gv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/q/jobOSE5YH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/H/job3Ttjwl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/P/jobhUBhid
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/z/jobW42Mnp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' f/h/jobSxQugE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/Q/jobGBk8Lz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/f/job5q0L3G
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/Z/jobpoj96N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' r/S/jobsuO0Gl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/8/jobXDH69J
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' b/i/jobV8Vt9P
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/W/jobMLrU5w
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/y/jobil2R8d
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' g/z/job1oWN4Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/f/joblXKznQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' J/M/job4UvHDv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/l/job51Fxkv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/z/job3wQmrd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/6/jobiCF9LV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/e/job9uRr8e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' b/P/job6Z7Le1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/C/jobsmxazK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/G/jobGkaqJJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/m/jobfuNRVl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 3/o/jobyaO_H1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/i/jobMHpKku
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/d/jobEL7nb4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Z/K/jobnp457i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/o/jobUlEiXW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/K/jobYJrYEl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/q/jobCZbZlm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/W/jobKWiKKR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/8/jobAK_CS9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/z/jobHtdPCw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/d/jobR0Ym19
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 5/s/jobvAUJLU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/i/jobqrBa90
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/N/job2L54KM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/k/jobeQiRJQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Y/y/jobUSDMSF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 0/P/jobtQN1Qz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/E/jobvC9Lqk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/3/jobwVWqjC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' s/7/jobq4_Vws
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/H/jobvJPzi7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/z/jobs5QhVv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' g/I/job6V119u
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/j/jobJ_zQbD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/I/jobncCxSu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/u/jobZD_Tbn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/i/jobNlfj_N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/t/jobS4X22Q
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' e/r/jobQexeyQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/U/jobh5sNk8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' F/3/jobSCILwj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' h/W/jobgaJQUy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/P/jobUxCb6m
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 9/L/jobDnzILK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' e/Y/jobVUEnER
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/L/jobcKzKrN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' L/U/jobHaHweM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/o/jobhu2IAI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/Z/jobz0kUot
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' o/t/jobyct4Qf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' B/P/jobSWwP46
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/E/jobOsItd_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' s/7/jobxbsH1C
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/A/jobOHmtlO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/u/jobt8nZSl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' K/6/jobLxm06r
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/S/jobMJQJUa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' x/i/jobNK8cBD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/p/jobNPpP53
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/I/jobDJGUat
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/f/jobjw0Swj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 4/t/jobfWZKMW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' o/4/jobmrKnBR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/8/jobkHoMqu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' X/s/jobArhctk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/6/jobF7f409
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' n/1/jobHXqJet
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' H/7/jobxBU344
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/O/jobfojUR7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/b/jobel5uh4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/q/jobz2YWW6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 6/W/jobghSO30
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/k/jobk8_qdb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' q/0/jobKrfNxR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' V/2/jobqtB9Jv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/U/job_HIhnD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/I/jobiEjEgk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' z/W/job7Rdir5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' j/T/job_XacOK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' X/M/jobwW7u7D
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/2/job0HNhFn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/f/jobR6NAQK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/N/jobgeryjf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 1/j/jobzsYyKH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/1/job1A5_YN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/A/jobE9vfbv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/P/job4hhXhZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/R/jobxsSrr5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 1/t/jobYO_Zas
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/z/jobIK1hAI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/B/jobPY0RI8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/K/jobBLJUtf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/K/jobBfqJ8H
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/c/jobHk3Wml
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' m/S/jobj9GToq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' U/m/jobQg4eCV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/O/jobkBwQRW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/1/jobk0gfMF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 8/k/jobHwmgYP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/G/job_IaTMo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/K/jobc8igdf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/7/job11Ltui
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' w/S/jobtqs2kw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 8/Q/jobwAJF73
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' y/p/jobMiPKFp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 8/a/jobGp3G1_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/p/job9ioKO9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' h/S/jobSi5hhR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/7/jobFMyOc3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/b/jobNplbg6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' p/U/jobg5xj_z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/v/job8QE2Wm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' f/W/jobnw9LKU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/W/job87eqEP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' n/2/jobUTbDLR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/2/jobw2mLRk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' H/s/jobPdGycY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' y/i/jobnhVYcC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' H/1/job8fFHMS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 4/M/jobVKrko5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' W/d/jobveerT8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' t/N/jobk2YBU7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/J/jobxS7uVI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/V/jobUqxZoU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' t/N/jobVNXxzF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' q/c/jobpDRQJR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 0/a/job4QYc_q
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/h/jobcp2SEW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/o/jobawLnH1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' S/y/jobz5LSHO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' y/Q/jobh2aJ3Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' h/1/jobJobngF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' y/h/jobPzMB4Z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' B/q/job6h33Bp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' T/r/jobCqGW_D
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' U/z/jobFWVe6g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 3/J/jobWKqKMC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/3/jobBr2fcu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' j/i/jobKiN7Xw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/k/jobOOdk5r
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' V/x/jobWhyhCs
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' Q/D/jobjB9DMB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/M/jobqFAVYm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' z/3/jobx9uZLj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 6/Q/jobI73mQ1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/6/job3jgRhl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/H/jobpo7IQk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' f/J/jobpZQbjC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' u/j/jobNWIEqT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' m/D/jobu_uFST
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 7/k/jobXD3CVp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/K/job4oJRQo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' w/B/jobCMHeML
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' J/O/jobQIk33A
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' D/O/jobxBqWmy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' T/E/jobw0svrl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' k/P/jobBZjeKP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' V/m/job0IInML
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' s/z/jobp_5iBQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' L/W/jobfEithr
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' D/k/jobTdgTzA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 4/X/job4F0TJQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' i/p/jobsDXzVI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' d/Z/jobyNWB_j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' X/z/jobr9rvsI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/U/jobMgmORG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' B/M/jobUqClvv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' G/L/jobP_eC3L
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' z/A/jobB1Xpxu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' m/x/jobaR_H4e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 5/h/jobet4C9R
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' h/4/jobeuc4SG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' n/a/job8_Z0wf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 8/m/joby9icqh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' F/8/jobtQqwU7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' m/o/jobdIjn6B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' K/H/jobmY_qSK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' M/L/job2WBtgR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 8/5/jobuqUYId
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 9/o/jobSsk4fG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' x/j/jobx59teS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' X/V/job_zZ05Q
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/J/jobpLHrDo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 7/P/jobEne9Nt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' p/D/job9hP0lZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' F/x/job3p5iIT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' O/8/jobU1bHdo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' H/J/jobccDTCM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' r/E/jobBV9bap
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' B/q/jobMMp7DM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' i/B/job0JAK6Z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' P/K/jobegtctc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 9/d/jobjCwmkt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' e/H/jobEHYyFg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' x/V/jobzIKQfa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' V/v/jobdDnvFz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' q/7/jobMxIto5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' V/C/job6nMQC9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 8/r/jobnfhGl2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' A/Z/jobrtjruQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' B/t/job0vPIS5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' b/H/job9J7xlO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' G/a/job0f38Rw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' v/z/jobRJGUVR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' o/i/job17lMpe
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' I/D/jobR07wgt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/8/job_nBqRG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' H/o/job0__y1e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' Q/H/job0HWPNp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 8/Q/jobIKwnPu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' I/j/jobk5vNOY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' c/d/jobmreq1Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/c/jobtxMWgY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 8/l/job0csi1f
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' S/J/jobTkyC_o
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 1/9/job2HUdSc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 7/e/jobcv8EOm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' b/i/jobKt6tAP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 6/J/jobfXfeg5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' b/4/jobcmxbVc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 2/q/jobszAQE5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' K/L/jobiGlZzG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' f/W/jobCd70EF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' M/X/jobzZAudD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' I/y/jobR8LbCZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 1/V/job8GXN8D
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' F/n/joboLDlz1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' e/A/jobsJvukB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' C/e/jobEsthbA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' S/Q/jobCyYbWL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' h/H/jobnVyo8f
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' l/J/job4r0Djv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' y/T/jobm0FYio
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' c/I/jobIy4Voq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' I/A/jobyk47IP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' h/N/jobeC0Xk_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' u/Z/jobeafN3z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' C/P/jobDrxB9e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' o/I/job3JVC5x
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' d/f/jobrZn1aD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' Q/F/jobNB3T8k
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 7/M/jobu5ht17
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' j/G/job2zAgnP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' s/W/job6O48th
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' T/C/jobgAf3a4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' A/y/jobMPyhLC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' t/R/jobRqZPTx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' k/9/jobEnBveF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' I/l/job9_Oo9N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' o/U/jobM5gKSU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' P/6/jobwibyPE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' C/w/jobqziuB5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' a/V/jobVd6Xlx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' l/n/jobZiLzr5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' l/b/job9q41il
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/Y/jobEtSubU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' r/X/jobD2foJl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/O/joboFxJ77
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/I/job6QR43w
```

```
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/E/jobR5iJ_G
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' M/t/job_D4dcN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' o/N/jobw4lxK4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/U/jobIn0DR_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' S/9/jobq8imEZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/W/jobq7fmNp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/Z/job1gStAf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/I/jobH9KPE7
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/4/jobC6nIE3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/W/job0IImSH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' F/U/jobwuuuxV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/G/jobCG7bdw
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/M/jobNv3EY5
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/z/job3Jtqau
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/8/jobvQFFGE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/0/jobYPDtTY
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/p/jobwLrqdd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/l/jobcJfbER
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' K/9/jobjBywcB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' W/4/job1WdYZF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/o/jobrvJlVd
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/k/jobkGnnWX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' h/o/jobNlTg8B
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/L/jobagTbaS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/N/jobyCDzPW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' A/q/jobEhqztc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/X/jobI4IgsR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/L/jobfqPUiL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/m/jobA9BKyL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' e/v/jobfZnTBs
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/8/jobf83vR2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/n/jobJu1ohn
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/V/job9Sxxyf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' T/B/jobvlMI5n
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' N/i/jobzQENSU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/5/jobQPzpKx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/q/job8IuzPA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/c/job4algKk
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/8/jobmJ1Iq7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/H/jobhzSB9B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 7/h/jobd3u9N8
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/7/jobUW3_Rl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/G/jobEoHTSW
DEBUG:toil.leader:Job ended successfully: 'CWLGather' o/1/jobmkvnbf
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 7/A/jobkzg5xY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' W/X/jobBmyJVA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/p/jobmnxhsw
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' b/7/jobOCxTAn
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/Y/jobJX2Mat
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' d/B/job0ejKoa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' W/W/jobe4C6DV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' A/F/jobrtxOGJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' f/2/jobWRWqMb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/j/jobP3Wsrt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/0/jobtp8cm8
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' m/n/jobA9Zbys
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' e/B/jobZdt9kh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/u/jobNlpfkV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/d/jobQuAip3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' F/H/jobSs7K74
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/i/jobe7qU1A
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/T/jobDHNvGh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/9/jobkFNwml
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/L/jobCknIWB
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' F/e/jobXx52VZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/V/job8HEtar
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' S/Q/jobPoiIx_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/2/jobv0LJi_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/9/jobJZKoBy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/d/jobCEqseN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' s/A/jobllLZ2P
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/W/job3i0TZ_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/l/jobIm8K_l
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 1/x/jobVY3u7n
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/I/jobMA2yO9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/n/jobhFJYxx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' N/5/jobN0Yewy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' B/g/job5OEtYb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/S/jobYuhCDR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' e/f/jobNDwiYj
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' n/T/job4WjCUJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' v/7/jobrkOZbz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/j/jobchLj2K
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/i/jobvzR8P3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/s/jobJikvpW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/c/jobkDfp8l
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' j/X/jobry69Ei
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/4/job01gf5J
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/H/job3Bkp28
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' d/v/jobXPH6QP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' D/8/jobs94q9Z
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' S/U/jobf3R4QL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/y/jobOE56a0
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/e/jobeIxZ55
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/g/jobYzK3AG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/7/joboeeH40
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/0/jobiGIZb_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/K/joba2hFvw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/6/job45AJVc
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' U/S/jobNO7vzW
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/4/jobJ8lizm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/r/jobSs3saP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/C/jobruiIf9
DEBUG:toil.leader:Job ended successfully: 'CWLGather' F/U/jobGTRwCT
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' y/i/jobha9pyj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/W/jobmcfXsR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 6/c/jobcsMpbr
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/N/jobM2h58M
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/N/jobX8kZZc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' T/l/jobQtRy8C
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/4/jobYDJhmX
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' P/z/jobbimMgn
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/Q/jobJ4ZQtm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/a/job8wKHB4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/w/jobe0tu1E
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/q/jobXfBHPz
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/Z/jobj_0dkU
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/R/jobkv0A_0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' m/0/jobqS6D7p
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/R/jobEV8UBG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/9/jobwS0Bls
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/M/jobm56qXO
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 1/J/job2GZPLy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/E/jobzRAcMT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' g/6/jobOB5TwL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/J/jobMQk1pQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' U/o/jobYTSBWK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/E/jobxpxi7H
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/f/job2XT_CL
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/U/jobyCIpE2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' k/5/jobTG0bCV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/r/jobI_stMh
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' U/c/jobEdbDvl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/h/jobnICrsA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/H/jobHdmtgR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/4/joblzTPqA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' v/5/jobBKsZN_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/z/jobobjOWv
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Y/a/jobMFTFqi
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/q/jobp9NmXp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/T/joblwEA56
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' N/O/jobSRr8tJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/J/job3HzFz3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' U/6/jobkDqDSC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/9/jobfRrRO9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Y/6/job9YyJ8B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/q/jobB40OkL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' z/D/job53A_XI
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' e/q/jobTbG1Ef
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/Z/jobq238AS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/S/jobnXjAeq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' i/M/jobGlWLww
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/i/jobsYU4Lz
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/C/jobke7Zde
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/x/job7KPpod
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/c/job51UJzz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/S/job3vCr00
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/1/job33Rlxz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/B/jobzKwRRH
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' L/c/jobbtO7nr
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' L/8/jobgmBI4Z
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/g/jobhwCP04
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' c/j/jobAWOn2O
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' w/H/jobP31AHg
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' q/G/jobYKWrAZ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' j/p/jobw4Jh0b
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/Z/jobA68hDu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 6/L/jobbKDhyf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 9/p/jobl2z9iZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' L/J/jobTe1DuD
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' h/R/job1qfsyU
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/f/jobah3tCG
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' S/8/job8HaOuK
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/I/jobr362V9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/r/jobbRdvr1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/u/job49HsOs
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' R/e/jobmWP14w
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/z/jobnb5EMK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' O/n/job7KP1xU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' p/6/jobZznTpM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/n/jobybAtdJ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 8/E/job0gojDe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/G/jobIauBeR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' A/U/jobGDi515
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/1/jobFQAcqo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/H/jobcbwk8O
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' w/j/jobyF8H9E
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/J/jobzo13s2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/3/jobUEF1lK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' w/T/jobsi3NkM
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/4/jobLhSGN_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/J/jobF0ViBU
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' a/U/jobqgm6XJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' B/k/jobaNkzBf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/d/jobBo6qy6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 1/Y/jobXwx8mv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/7/job0vT89L
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/x/jobmFHnGp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/c/jobsYEOZT
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Z/p/job7Ceq3B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/s/jobMkjbhA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' A/i/jobjg7cXb
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/r/jobeATwq1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 8/0/job1IQnA6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' N/L/jobJFT8gf
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/e/jobtSYg81
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/V/jobZw2RI3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/v/jobogBk_Y
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 6/Y/jobCMWZtI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' x/k/jobNq9KY_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/E/jobuMbl9q
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' d/U/jobXlxZDS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' M/r/job_KIp7z
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' L/a/jobsNHqin
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' H/x/jobv6UJzH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' J/P/jobYlv12e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 1/O/jobQYVuQA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' G/s/jobTPn9E0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/Z/jobJPLDj0
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' s/j/jobnmYyM8
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Z/0/jobLourPS
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 0/O/jobpt7r1U
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' v/V/jobC3t1YX
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/N/jobd7sh2T
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/x/jobCX4sjo
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/Q/job_QoL79
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/G/jobBQYLue
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' r/P/jobWpih1j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/P/jobhUBhid
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/Y/jobrLdfpl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/d/jobthLzAH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' f/h/jobSxQugE
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/z/jobW42Mnp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/Z/jobpoj96N
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' f/G/jobf4A6oH
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/Z/job_ndINf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/H/job3Ttjwl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' r/S/jobsuO0Gl
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' F/P/job1HWWOh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' I/Z/jobpVRhqo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/f/job5q0L3G
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/6/jobF9W3Gv
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 5/h/jobI_gQ93
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/o/jobDporlh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/y/jobil2R8d
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' b/i/jobV8Vt9P
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 9/D/jobxgeHlg
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/4/jobX1I2SW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/v/jobVopbQP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' h/8/jobXDH69J
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/W/jobMLrU5w
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/0/job4hCFsO
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' m/A/jobUQuhww
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' T/K/jobqF4U8e
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/p/jobOwjmJv
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/D/jobwswvPe
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/f/joblXKznQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' g/z/job1oWN4Y
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 5/l/jobY7_zDz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/v/jobGV492B
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 4/6/jobiCF9LV
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' J/M/job4UvHDv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' b/P/job6Z7Le1
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' C/C/jobdcmDwl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' N/y/jobANMUe2
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/q/jobOSE5YH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/C/jobsmxazK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' q/w/jobCz9rBD
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/R/jobEzdRmJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/Q/jobGBk8Lz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/G/jobGkaqJJ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/O/job9lAjOp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/2/job0d4kJ7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/e/job9uRr8e
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 7/m/jobfuNRVl
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/s/jobdjOZXe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/V/jobdKEBCx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Z/K/jobnp457i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' i/l/job51Fxkv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 3/o/jobyaO_H1
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Q/7/jobfR9sSH
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/Y/jobHnrkAY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' x/b/jobjNJYot
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/g/jobfdLpbD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' G/N/jobhGDvUa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/i/jobMHpKku
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/o/jobUlEiXW
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' E/E/jobF8tmmS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' f/U/jobGqm_8N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' D/q/jobCZbZlm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/K/jobYJrYEl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/8/jobAK_CS9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/W/jobKWiKKR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/S/jobfwTyj3
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' b/b/jobCyDWy4
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 0/8/jobL0ZBxS
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' G/1/jobR6M04B
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' W/T/jobt9WxkC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' S/d/jobR0Ym19
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/z/jobHtdPCw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/i/jobqrBa90
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/k/jobeQiRJQ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/N/job2L54KM
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/V/job3Blipm
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/D/jobvR_dq8
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' W/O/jobAfFbhd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/D/jobnkb3r9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/H/jobJuPJRs
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/u/job2STlbJ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' F/z/job3wQmrd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Y/y/jobUSDMSF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/E/jobvC9Lqk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' s/7/jobq4_Vws
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' U/3/job6igndK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' J/2/jobYhEYGI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' w/g/jobkTzj_5
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' i/n/jobRAVyoD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/3/jobwVWqjC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/H/jobvJPzi7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/z/jobs5QhVv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' g/I/job6V119u
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/j/jobJ_zQbD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/I/jobncCxSu
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/q/jobBU0mOD
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' F/7/jobZ5S1Mj
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/q/job6kXGfI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/Z/jobobB1eY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/z/job8OTMyt
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/j/jobbz8SxO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' A/d/joblW6TOG
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 5/s/jobvAUJLU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/i/jobNlfj_N
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' e/r/jobQexeyQ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' y/4/jobJwsOgo
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/X/jobUOw2Sa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' F/3/jobSCILwj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' R/U/jobh5sNk8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' f/P/jobUxCb6m
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' h/W/jobgaJQUy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 9/L/jobDnzILK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 2/p/jobWsaq4_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/d/jobEL7nb4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/L/jobcKzKrN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/u/jobZD_Tbn
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/q/jobDevpWk
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/A/job2HFxx_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' j/Q/job5v7Iff
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/z/joboDCixK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/u/jobUnxw8V
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/Z/jobz0kUot
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' L/U/jobHaHweM
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' e/O/joboRcTpf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' l/y/jobp4ebAx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/G/jobhSxSa1
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/b/jobexWWFB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/7/jobm2iUT_
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 0/n/jobecMcAN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 0/P/jobtQN1Qz
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/7/job4H4Arp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' o/t/jobyct4Qf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' s/7/jobxbsH1C
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/j/jobLBVw2C
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' A/Q/jobbKYkp6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' M/A/jobOHmtlO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' x/i/jobNK8cBD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/o/jobhu2IAI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 0/p/jobNPpP53
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/u/jobt8nZSl
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' M/E/jobyKMRWR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/P/jobumxAP0
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/8/jobq3uBFb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' B/P/jobSWwP46
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' o/4/jobmrKnBR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/N/job1YcrCh
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/S/jobgzsUMl
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' z/1/jobY4izvM
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' w/R/job5iagjx
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/g/jobDFDVHv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' X/s/jobArhctk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 4/t/jobfWZKMW
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' K/6/jobLxm06r
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' n/1/jobHXqJet
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' b/G/job1SntQh
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' B/0/job7rhsVF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/E/jobOsItd_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/I/jobDJGUat
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/t/jobWjTJxZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' U/k/jobQYQnRV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' x/f/jobGNDLZm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/x/joba2wo5E
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' H/7/jobxBU344
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' c/f/jobjw0Swj
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' A/b/jobel5uh4
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/O/jobfojUR7
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 6/W/jobghSO30
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/k/jobk8_qdb
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/s/job15PJHj
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/M/jobDLB8on
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/S/jobJiORiH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 3/U/job_HIhnD
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' Q/6/jobF7f409
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' E/I/jobViF0Gs
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 8/j/jobGPUTyZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' K/P/jobcx3ATa
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/T/jobrzpzhe
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/x/job8O9MbB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/I/jobiEjEgk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' q/0/jobKrfNxR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' j/T/job_XacOK
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' f/g/jobFi8DiN
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/X/jobAyu5fp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' z/W/job7Rdir5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' X/M/jobwW7u7D
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/2/job0HNhFn
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' p/8/jobkHoMqu
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' R/N/jobgeryjf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' Q/1/job1A5_YN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/f/jobR6NAQK
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 1/j/jobzsYyKH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' E/P/job4hhXhZ
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 9/P/jobEexFKz
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' Q/7/jobjih4ZX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' k/7/jobQWNvax
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 1/t/jobYO_Zas
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' i/q/jobPAOpGd
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' V/7/job8FGYUT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' r/E/jobyjl2Hy
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 2/N/jobJR6_I7
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/H/jobmvCVKe
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' B/I/jobmMlVTO
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' J/z/jobIK1hAI
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 5/d/jobwowiBN
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 9/B/jobPY0RI8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' u/K/jobBLJUtf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' U/m/jobQg4eCV
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' G/N/job10epZv
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' g/f/jobTMcGwZ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' n/j/jobvrvLF4
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 3/1/joboi4tU9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' m/S/jobj9GToq
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/R/jobxsSrr5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' v/A/jobE9vfbv
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' g/t/jobGjgnP2
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/W/jobH3YiSk
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/K/jobJ8dNEU
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' p/K/job1yAsoy
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' q/K/jobBfqJ8H
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' c/1/jobk0gfMF
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 8/k/jobHwmgYP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/c/jobHk3Wml
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' T/O/jobkBwQRW
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/m/jobDEgoGl
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 3/j/job1d2Jm9
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/O/job_n5kPW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' T/4/jobzUetBk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' h/S/jobSi5hhR
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' V/2/jobqtB9Jv
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/b/jobNplbg6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' V/p/job9ioKO9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' z/G/job_IaTMo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' r/7/job11Ltui
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' I/t/jobS4X22Q
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 8/Q/jobwAJF73
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/K/jobc8igdf
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' z/l/job4yC8Sp
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' A/b/jobxxB0S6
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' O/m/job64HYok
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' o/J/jobTQ62xe
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 4/B/job7hQZ_X
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 8/a/jobGp3G1_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 5/v/job8QE2Wm
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/i/jobqQgNvf
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/7/jobsdFsav
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' j/A/jobVM7iWL
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' a/7/job7YQVlJ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' k/k/jobyS6VHq
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' N/P/joby9AOfp
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' y/n/job7klaI1
DEBUG:toil.leader:Job ended successfully: 'CWLGather' p/3/job7bsNS1
DEBUG:toil.leader:Job ended successfully: 'CWLGather' Q/F/jobTXpr0L
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' q/0/jobwQ3P6K
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' g/9/jobzqBVE6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/7/jobFMyOc3
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' f/W/jobnw9LKU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' p/U/jobg5xj_z
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/W/job87eqEP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' y/p/jobMiPKFp
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' u/9/jobD1Edvp
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' c/D/jobnO9a_i
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/2/jobw2mLRk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' H/s/jobPdGycY
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' t/y/jobYOzTDR
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/8/jobOLnhPU
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 1/h/jobl_o7vQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' o/W/jobMArbxy
DEBUG:toil.leader:Job ended successfully: 'CWLGather' Z/b/jobT1kqRJ
DEBUG:toil.leader:Job ended successfully: 'CWLGather' Q/C/jobSwj3Iq
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' f/A/jobrG6rn_
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 8/N/jobzTqfkC
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 0/w/jobBWYbtJ
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' n/Q/job7hxGoP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' H/1/job8fFHMS
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' W/d/jobveerT8
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' 4/M/jobVKrko5
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' a/V/jobUqxZoU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/J/jobxS7uVI
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' B/q/job6h33Bp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' E/S/jobMJQJUa
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' g/c/jobbb2Ojp
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' m/r/jobybsAko
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 6/r/jobtF_6sB
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/0/jobIkZJwE
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 9/j/jobgWKfQt
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' m/S/jobpcAUsA
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' 7/g/jobvtcTD1
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' b/a/jobckPSQz
DEBUG:toil.leader:Job ended successfully: 'CWLGather' P/Z/jobJkS_5E
DEBUG:toil.leader:Job ended successfully: 'CWLGather' P/l/job0lLLzY
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 5/j/jobqT3qrV
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' o/R/jobVCTzOo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' 1/y/jobgvqM7g
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' w/S/jobtqs2kw
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' y/k/jobOOdk5r
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' e/Y/jobVUEnER
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' 2/M/jobqFAVYm
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' J/w/jobq7_obb
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' l/u/jobaDJLc2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' q/S/jobRnT0aM
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Y/q/jobnwPngh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' d/Z/jobyNWB_j
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' b/H/jobpo7IQk
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' u/q/jobz2YWW6
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' j/6/job3jgRhl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' t/J/jobpLHrDo
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' t/u/job5wmekW
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' a/a/jobIXeQXq
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' n/7/job94V_ox
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' C/U/jobzN4y_T
DEBUG:toil.leader:Job ended successfully: 'CWLGather' b/G/jobELeB6L
DEBUG:toil.leader:Job ended successfully: 'CWLGather' w/3/job7r3Pp_
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_waltz_files.cwl' P/Y/jobLyUk3v
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' z/Q/job2vVWkM
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' h/r/job4HZ9XH
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' P/K/jobegtctc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' y/i/jobnhVYcC
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' l/c/jobtxMWgY
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' n/2/jobUTbDLR
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' C/M/job2Lj9F7
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/X/jobaP7lBT
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' J/5/job3Oo5OW
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 4/B/jobdMJPfx
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' e/q/job8IuzPA
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/PileupMetrics.cwl' G/N/jobhGDvUa
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/waltz/CountReads.cwl' l/o/jobawLnH1
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/h/job6aub1o
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' c/f/jobJNorjw
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 0/c/jobWz5kCP
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 6/W/jobFI52C8
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 6/j/jobNOuRgU
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' h/X/jobjLFcQL
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' c/L/jobLQTp3X
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/e/jobtEZ3ua
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/E/jobQsUq4x
```


# Aggregate bam metrics
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh X/t/job1GUKTc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh o/t/job32j9nm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh Z/4/jobeoSNp1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh T/e/jobaBbJa1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh 5/E/jobk6JV9m
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh b/Y/jobbZgfly
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh H/4/jobUm6RCb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh l/O/jobQdGTnm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh k/Y/jobegpCfd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh g/s/jobvu9STp
```

# Base quality plot
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/base_quality_plot.cwl' base_quality_plot H/C/jobG9j7uh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh 9/9/jobqY5Qpm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh g/1/jobwSbg7k
```

# Find hotspots in normals
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bioinfo_utils/find_hotspots_in_normals.cwl' find_hotspots_in_normals D/f/jobO611YX
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/X/jobsVqid3
```

# Tables module
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/tables_module.cwl' tables_module f/e/jobaHcvf9
```

# Calculate noise
```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh C/n/jobPiUfSo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh i/a/jobeAcYVU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh 8/e/job8mhKev
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl' plot_noise F/P/job65QdAZ
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh A/w/jobsjG2jt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl' plot_noise F/8/job48u3jB
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl' plot_noise 5/s/jobnd2o9T
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl' plot_noise t/D/jobr_Dh3s
```

# Fingerprinting

Single step

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/fingerprinting.cwl' fingerprinting 2/b/jobwaFs_H
```

# Make umi qc tables

Single step

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/umi_qc/make_umi_qc_tables.cwl' make_umi_qc_tables.sh 1/E/jobMVl6Pz
```

# Plots module

Single step

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/plots_module.cwl' plots_module.r H/j/jobNU3h54
```

# Combine QC PDFs

Single step

```
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/combine_qc_pdfs.cwl' combine_qc_pdfs e/G/jobClpxjP
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_qc_files.cwl' r/F/jobAJDS8d
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh C/n/jobPiUfSo
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh A/w/jobsjG2jt
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh 8/e/job8mhKev
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/combine_qc_pdfs.cwl' combine_qc_pdfs e/G/jobClpxjP
```

```
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' r/X/jobsVqid3
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Q/E/jobQsUq4x
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/plots_module.cwl' plots_module.r H/j/jobNU3h54
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/plot_noise.cwl' plot_noise 5/s/jobnd2o9T
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/base_quality_plot.cwl' base_quality_plot H/C/jobG9j7uh
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/fingerprinting.cwl' fingerprinting 2/b/jobwaFs_H
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/tables_module.cwl' tables_module f/e/jobaHcvf9
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/umi_qc/make_umi_qc_tables.cwl' make_umi_qc_tables.sh 1/E/jobMVl6Pz
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/noise/calculate_noise.cwl' calculate_noise.sh i/a/jobeAcYVU
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh l/O/jobQdGTnm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh g/s/jobvu9STp
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh k/Y/jobegpCfd
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh 9/9/jobqY5Qpm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh o/t/job32j9nm
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh g/1/jobwSbg7k
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh H/4/jobUm6RCb
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh b/Y/jobbZgfly
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh Z/4/jobeoSNp1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh T/e/jobaBbJa1
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh X/t/job1GUKTc
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/python/aggregate_bam_metrics.cwl' aggregate_bam_metrics.sh 5/E/jobk6JV9m
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' P/B/jobjIo87y
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' u/e/jobtEZ3ua
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' c/L/jobLQTp3X
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' d/N/jobdyA30A
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/combine_files_from_directories.cwl' C/Q/jobasvVc4
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' 4/2/jobAP8fgd
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' b/g/jobApCegr
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' P/6/jobYsj4XX
DEBUG:toil.leader:Job ended successfully: 'CWLGather' R/z/jobgVEB7d
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' m/N/joblx7u3I
DEBUG:toil.leader:Job ended successfully: 'CWLGather' H/h/job7o2sxv
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' d/3/job5njeEf
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/flatten_array_bam.cwl' i/j/joblNrYjw
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' w/Z/jobjzRQtl
INFO:toil.leader:Job ended successfully: 'file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/expression_tools/group_bams.cwl' g/k/jobnudhra
DEBUG:toil.leader:Job ended successfully: 'CWLGather' 0/i/job4FJfm4
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' w/i/jobx8g89K
DEBUG:toil.leader:Job ended successfully: 'CWLGather' n/a/joby6jgwe
DEBUG:toil.leader:Job ended successfully: 'CWLScatter' p/D/jobcZyIDy
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' C/p/jobUduKg2
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' 5/w/jobqQmbIS
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' p/j/jobw2yHRA
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' Z/I/jobBclONr
DEBUG:toil.leader:Job ended successfully: 'ResolveIndirect' d/N/jobk6oCfQ
DEBUG:toil.leader:Job ended successfully: 'CWLWorkflow' O/u/jobhdBU5w
```


# Finished
```
INFO:toil.leader:Finished toil run successfully.
```