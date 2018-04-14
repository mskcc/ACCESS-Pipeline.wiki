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

- "Change jobs standard error/out for LSF to /scratch/lsftmp/ to avoid some situations where temp files would fill and crash nodes"

- What is the storage limit for `/home/userxxx`?