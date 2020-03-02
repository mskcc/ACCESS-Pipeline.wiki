Please read through the documentation at:

http://hpc.mskcc.org/compute-accounts/getting-started/ 

and here:

http://mskcchpc.org/display/CLUS/Running+Jobs

Also make use of the reporting dashboard, for any cluster-usage related queries:

https://hpc-grafana.mskcc.org/d/JT25_YnZk/hpc-home-dashboard?orgId=1

### CPU usage policies
```
We’d like to reiterate some ‘good citizen’ policies that exist for CMO compute systems.  
Interactive servers, such as SELENE and PHOS, are shared by many users.  
Please limit your work to no more than One CPU/Memory intensive job per user.  
More specifically, one user can run on up to 6-cores (6 single threaded jobs, or one 6-threaded job) for less than 6 hours, and on only 4 cores for jobs > 24 hours.  
Otherwise users should be using the LSF scheduler to schedule their jobs or use interactive sessions.
```

```
Please remember that running jobs on public head nodes and login nodes is not permitted.  
Applications that run on the login/head nodes consume significant resources and affect everyone else work in a negative way.  
Users are asked to submit all jobs, or use interactive sessions via the LSF scheduler.

It is OK to test an application briefly if your testing or debugging prior to a full job submission, but if we find applications like R, Python scripts, Delly, Homer2, MATLAB etc…. 
Running for extended periods of time on the login/head node, they will be killed.
```

- no more than 200T should be stored by any one person in /ifs/work

- What is the storage limit for `/home/userxxx`?

### /scratch vs /tmp
`/scratch` should be used instead of `/tmp` for all jobs running on all nodes. The `/tmp` directory does not have a large size limit, and nodes will get stuck if this fills up. For any tools that need tmp space please use `/scratch`. For example, `-Djava.io.tmpdir=/scratch`, `--tmpdir=/scratch`, etc...

### Soft and Hard memory limits
```
Can anyone explain the difference between `-R "rusage[mem=1024]"` and `-M 1024`?


cyriac [8:12 PM]
(Edit: specific to the Luna cluster) Mostly from http://mskcchpc.org/display/CLUS/Running+Jobs:
Soft memory limits `-R rusage[mem=GB]` and Hard memory limits `-M GB` should be requested.
- If none are requested, the default hard limit is `8 GB`.
- If hard is requested but soft is not, `soft = hard`.
- If soft is requested but hard is not, then `hard = (1.3*soft+1) GB` 
```

### Disk usage quotas
```
Random question, if I create a folder on `/ifs/work`, but in a folder owned by a different user, does that storage usage get assigned to me, or the other user?

edington [1:30 PM]
On the isilon storage (anything  in /ifs)  quotas are determined by group ownership of the files regardless of location. On the GPFS files systems like /juno, /warm or lilac: /data,  quotas are determined by location (or fileset) regardless of group ownership.
In the case of /ifs/work the files would be assigned to your user and group quotas.
```
Try this command to check your quota:
```
cat /common/...ask ian for this part.../quota.log | grep <your username>
```

```
The quota that you see in the email is soft quota and is not hard quota, so the jobs won't be killed immediately/whenever the email was sent.

However, the jobs will be killed eventually under the below 2 conditions (whichever comes first ):

if the usage reaches hard quota, which is 1.05 times the soft quota.
if 7 days pass after reaching soft quota and the usage does not go below soft quota.
```


### Configuration for Juno

If you want to get into the details, the configuration files for Juno are located here:
```
/common/juno/OS7/conf/lsbatch/juno/configdir
```
This is where Juno-specific things such as per-core vs per-memory reservations are specified, as well as the SLA policies and which users are a part of them.