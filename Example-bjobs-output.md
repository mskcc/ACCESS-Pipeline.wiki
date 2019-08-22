# Explanation for `bjobs -l` output.

Basically just took the formatted output and put in some comments

Job ID
```
Job <17743174>
```

Job Name
```
Job Name <toil_job_157>
```

Job's user
```
User <johnsoni>
```

Job's project (just another name as far as I can tell)
```
Project <default>, 
```

Job's application?
```
Application <anyOS>
```

Status of job (RUN, EXIT, DONE, PEND...)
```
Status <RUN>
```

Queue job is running on
```
Queue <general>
```

Priority 
```
Job Priority <12>
```

Command used to submit job
```
Command <
   /home/johnsoni/virtualenvs/pipeline_1.2.3-toil-ionox0-0.0.9/bin/_toil_worker
   file:///home/johnsoni/pipeline_1.2.3/ACCESS-Pipeline/cwl_tools/gatk/FindCoveredIntervals.cwl
   file:/home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ_copy_7/5500-FZ-1.2.3-toil-ionox0-0.0.9/tmp/jobstore-54b4f038-c2c5-11e9-928c-ec0d9a88a1fe
   kind-file_home_johnsoni_pipeline_1.2.3_ACCESS-Pipeline_cwl_tools_gatk_FindCoveredIntervals.cwl/instanceHzdDS2
   >
```

?
```
Share group charged </johnsoni>
```

?
```
Esub <memlimit>
```

### Outputs related to specified timestamp after job was submitted

Job submitted to queue (goes into PEND state)
```
Wed Aug 21 18:32:32: 
   Submitted from host <jx07>,
   CWD <$HOME/juno_ACCESS/5500-FZ/5500-FZ_copy_7/.>,
   Specified CWD <$HOME/juno_ACCESS/5500-FZ/5500-FZ_copy_7/./.>,
   Output File </home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ_copy_7/5500-FZ-1.2.3-toil-ionox0-0.0.9/tmp/toil-11a9eb84-7b55-4acb-a1f9-24e4a795adce-9025d0e5-f767-4f24-b18b-af706f406287/toil_job_157_batch_lsf_17743174_std_output.log>,
   Error File </home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ_copy_7/5500-FZ-1.2.3-toil-ionox0-0.0.9/tmp/toil-11a9eb84-7b55-4acb-a1f9-24e4a795adce-9025d0e5-f767-4f24-b18b-af706f406287/toil_job_157_batch_lsf_17743174_std_error.log>,
   2 Task(s), Requested Resources < select[(mem > 12)&&(type==CentOS7)] rusage[mem=12]>;
```

Job started running
```
Wed Aug 21 19:31:53:
   Started 2 Task(s) on Host(s) <2*jx18>,
   Allocated 2 Slot(s) on Host(s) <2*jx18>,
   Execution Home </home/johnsoni>, 
   Execution CWD </home/johnsoni/juno_ACCESS/5500-FZ/5500-FZ_copy_7/./.>;
```

Job resource usage collected
```
Wed Aug 21 20:05:44: Resource usage collected.
                     The CPU time used is 1988 seconds.
                     MEM: 8 Gbytes;  SWAP: 0 Gbytes;  NTHREAD: 49
                     PGID: 32086;  PIDs: 32086 32087 32089 32535 32570
```

Time limit before job will be killed (from `-W` param)
```
RUNLIMIT
1200.0 min
```

Stack (`-S`) and memory limit (`-M`)
```
STACKLIMIT MEMLIMIT
   1 G      12 G
```

Memory usage at end of job
```
MEMORY USAGE:
MAX MEM: 8 Gbytes;  AVG MEM: 7 Gbytes
```


?
```
SCHEDULING PARAMETERS:
            r15s   r1m  r15m  ut      pg    io   ls    it    tmp    swp    mem
loadSched   -     -     -     -       -     -    -     -     -      -      -
loadStop    -     -     -     -       -     -    -     -     -      -      -
```

Details of requested resources
```
RESOURCE REQUIREMENT DETAILS:

Combined: select[
   (((mem>12)&&(type == CentOS7 )) &&
   (type == any )) && (type == any &&healthy=1)]
order[!-slots:-maxslots]
rusage[mem=12.00]
span[hosts=1]
affinity[thread(1)*1]

Effective:
select[
   (
      (
         (
            (mem>12) &&
            (type == CentOS7 )
         ) &&
         (type == any)
      ) &&
      (type == any )
   ) && 
   (type == any && healthy=1)
] 
order[!-slots:-max slots]
rusage[mem=12.00] 
span[hosts=1] 
affinity[thread(1)*1]
```




***



# Another example, from `accessbot` user

```
Job <17740813>,
Job Name <toil_job_12>,
User <access-bot>,
Project <default>,
Application <anyOS>,
Status <EXIT>,
Queue <general>,
Job Priority <12>,

Command <
   /home/johnsoni/virtualenvs/pipeline_1.2.4--lsf_debug_logs/bin/_toil_worker
   file:///home/johnsoni/pipeline_1.1.14/ACCESS-Pipeline/cwl_tools/bwa-mem/bwa-mem.cwl
   file:/home/accessbot/ACCESS-Projects/5500-FZ/5500-FZ_copy/5500-FZ-1.1.14/tmp/jobstore-061604e4-be06-11e9-8e21-ec0d9a88a18a
   k/6/jobqTe3qj>,

Share group charged </access-bot>,
Esub <memlimit>

Wed Aug 21 17:33:17:
Submitted from host <jx03>,
CWD </home/accessbot/ACCESS-Projects/5500-FZ/5500-FZ_copy/.>,

Specified CWD </home/accessbot/ACCESS-Projects/5500-FZ/5500-FZ_copy/./.>,

Output File <12_lsf_std_output>,
Error File <12_lsf_std_error>,
4 Task(s),
Requested Resources <
   select[(mem > 7) && (type==CentOS7)]
   rusage[mem=7]
>;

Wed Aug 21 17:33:19:
Started 4 Task(s) on Host(s) <4*jx17>,
Allocated 4 Slot(s) on Host(s) <4*jx17>,
Execution Home </home/access-bot>,
Execution CWD </scratch/lsftmp>;

Wed Aug 21 17:33:26: Exited with exit code 1. The CPU time used is 0.8 seconds.
Wed Aug 21 17:33:26: Completed <exit>.

RUNLIMIT
1200.0 min

STACKLIMIT MEMLIMIT
   1 G       7 G

SCHEDULING PARAMETERS:
            r15s   r1m  r15m   ut      pg    io   ls    it    tmp    swp    mem
loadSched   -      -     -     -       -     -    -     -     -      -      -
loadStop    -      -     -     -       -     -    -     -     -      -      -

RESOURCE REQUIREMENT DETAILS:

Combined: 
select[
   (((mem>7)&&(type == CentOS7 )) &&
   (type == any )) &&
   (type == any &&healthy=1)]

order[!-slots:-maxslots]
rusage[mem=7.00]
span[hosts=1]
affinity[thread(1)*1]

Effective:
select[
   ((((mem>7)&&(type == CentOS7 )) && 
   (type == any)) && 
   (type == any )) && 
   (type == any && healthy=1)]
   
order[!-slots:-maxslots]
rusage[mem=7.00]
span[hosts=1]
affinity[thread(1)*1]
```