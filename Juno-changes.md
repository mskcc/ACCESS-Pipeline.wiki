### 1
most of what was discussed is documented at http://mskcchpc.org/display/CLUS/Juno+Cluster+Guide - and they will upload the slides there soon. These are the bits relevant to us:
1. Toil 3.8 on Luna uses `bsub -R rusage[mem=ramMin]` which is a soft limit, and the hard limit was 1.3x the soft limit. In Juno, `rusage[mem=ramMin]` is a hard GB limit per-slot, instead of per-job. And many of our CWLs request 2 or more slots. In new Toil, we should use `ramMax` because it makes sense. But also divide whatever is in each CWL by the `coresMin` requested
2. `/scratch` should now be `/fscratch` to take advantage of NVMe SSDs.
3. Juno has 10 CentOS7 nodes and 1 CentOS6 nodes. By default, bsub will only submit to the CentOS6 nodes. For access to the CentOS7 nodes, we gotta do `bsub -app anyOS -R select[type==CentOS7]`.
4. Walltime (`-W`) is now a hard cutoff, which defaults to 6 hours, and it will be used by the scheduler to prioritize jobs. We need to start specifying a walltime cutoff per CWL.
5. `bjobs -l` will no longer work for jobs in EXIT or DONE state. We gotta make sure Toil is not using that. AFAIK Toil uses `bacct` which should work fine on Juno.

### 2
cwltoil supports the `EnvVarRequirement` tag in CWL - https://github.com/DataBiosphere/toil/blob/releases/3.17.0/src/toil/cwl/cwltoil.py#L873 - so we should be able to request different walltime per tool/workflow by setting `TOIL_LSF_ARGS: "-W XX"` in each CWL. Walltime can also be a factor of input size. E.g. for Abra CWL the walltime can be 6hrs multiplied by the number of BAMs passed into it:
```
requirements:
  EnvVarRequirement:
    envDef:
      TOIL_LSF_ARGS: |
        ${ var walltime = inputs.in.size * 6;
           return '-W ' + walltime.toString();
         }
```

### 3
The login node Juno.mskcc.org is back online and ready for work.

It now has cgroups enabled which will not allow more than 1 CPU per session and 5GB memory. This is to prevent users from computing directly on the login node which should only be for submitting and monitoring jobs.  We will have additional  compute servers available that you can compute directly on or use for data transfers as we move them from luna to Juno.

### 4
```
# Use /fscratch/username or /scratch/username as TMPDIR instead of /tmp
if [ -d "/fscratch" ]; then
    mkdir -p /fscratch/$USER
    export TMPDIR=/fscratch/$USER
elif [ -d "/scratch" ]; then
    mkdir -p /scratch/$USER
    export TMPDIR=/scratch/$USER
fi
```

### 5
```
# Set PATH to include tools under /opt/common if found
kernel=`uname -r`
if [[ $kernel == 3* && -d "/opt/common/CentOS_7-dev/bin" ]]; then
    export PATH=/opt/common/CentOS_7-dev/bin:/opt/common/CentOS_6-dev/bin/current:/opt/common/CentOS_6-dev/python/python-2.7.10/bin:$PATH
elif [[ $kernel == 2* && -d "/opt/common/CentOS_6-dev/bin/current" ]]; then
    export PATH=/opt/common/CentOS_6-dev/bin/current:/opt/common/CentOS_6-dev/python/python-2.7.10/bin:$PATH
elif [ -d "/opt/common/bin" ]; then
    export PATH=/opt/common/bin:$PATH
fi
```

### 6
I'm convinced it is the `type==X86_64` requirement which has been in Toil since 5 years ago - https://github.com/DataBiosphere/toil/blob/e59a099/batchSystems/lsf.py#L69 - And Juno hosts do not have that `type`:
```
$ lshosts jx01
HOST_NAME      type    model  cpuf ncpus maxmem maxswp server RESOURCES
jx01        CentOS7 Intel_E5  60.0    40   256G      -    Yes (fscratch pic)
```
On Luna, we do:
```
$ lshosts u01
HOST_NAME      type    model  cpuf ncpus maxmem maxswp server RESOURCES
u01          X86_64 Intel_EM  60.0    32   256G   128G    Yes ()
```
The sys admins have also said to remove type==X86_64 from resource request.

### 7
Also, I get these errors when I run roslin/toil on juno
```
Untitled 
WARNING:toil.batchSystems.singleMachine:Limiting maxMemory to physically available memory (270177976320).
INFO:toil:Running Toil version 3.17.0-585383ed5c4453b556269818571d3c7419c613b0.
INFO:toil.realtimeLogger:Starting real-time logging.
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx01>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx02>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx03>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx04>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx05>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx06>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx07>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx08>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx09>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx10>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<ju14>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<juno>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<pyr>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx01>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx02>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx03>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx04>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx05>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx06>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx07>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx08>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx09>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx10>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<ju14>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<juno>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<pyr>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx01>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx02>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx03>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx04>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx05>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx06>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx07>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx08>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx09>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<jx10>
Cannot get parameter information from lsf.conf or ego.conf for LIM from host<ju14>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<juno>
Cannot get parameter information from lsf.conf or ego.conf for LIM from client host<pyr>
Collapse 
```

might be important?
```
workspace$ env | grep LSF
LSF_SERVERDIR=/common/juno/OS7/10.1/linux3.10-glibc2.17-x86_64/etc
LSF_LIBDIR=/common/juno/OS7/10.1/linux3.10-glibc2.17-x86_64/lib
TOIL_LSF_ARGS=-sla Short -n 1 -W 1:30 -app anyOS -R select[type==CentOS7]
LSF_BINDIR=/common/juno/OS7/10.1/linux3.10-glibc2.17-x86_64/bin
LSF_ENVDIR=/common/juno/OS7/conf
```

### 8
25 % of the JUNO nodes should be allocated to short jobs of 90minutes or less. How long are your jobs? For testing surely we can keep things under 90 minutes. There is also a Medium queue of 4 hours. Can you try submitting to one of those.

### 9
(not Juno-specific)
[chris]
no, like another job on the same node at that time

if it lies about how much memory it needs but hasnt yet reached the 20% greater kill threshold
potentially linux will arbitrarily kill one process to get mem back and prevent system lockup

ian [10:17 AM]
oh, so another job could potentially cause my job to be killed if they combine to go over the hosts mem limit? (edited)

hair [10:17 AM]
right