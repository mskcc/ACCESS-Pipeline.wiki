### 1. 
First, check to see which nodes your jobs are running on:

 ```
✘ johnsoni@luna  ~  bjobs -l -u gedvilae | grep -P '[xu]\d{2}' | grep Started

Wed May  8 11:09:30: Started 8 Task(s) on Host(s) <8*u08>, Allocated 8 Slot(s)
Mon May  6 19:30:40: Started 1 Task(s) on Host(s) <u30>, Allocated 1 Slot(s) on
Tue May  7 21:45:55: Started 8 Task(s) on Host(s) <8*x29>, Allocated 8 Slot(s)
Tue May  7 21:33:46: Started 8 Task(s) on Host(s) <8*x26>, Allocated 8 Slot(s)
```

### 2. 
Then, check the load indices for those nodes:
```
johnsoni@luna  ~  lsload -l

HOST_NAME               status  r15s   r1m  r15m   ut    pg    io  ls    it   tmp   swp   mem   root    var nfsops uptime    css e10g_tot e10g_pct e1g_tot e1g_pct e1g_in e1g_out e10g_in e10g_out scratch
x34                         ok   0.0   0.0   0.8   0%   0.0     0   0  2e+5   55G  101G  249G   2e+7   7e+6    1.0   3e+7  247.0        -        -       -       -      -       -       -        -    8e+8
u34                         ok   0.0   0.0   0.9   0%   0.0     2   0 45312  107G  127G  250G   2e+7   7e+6    0.0   3e+7  117.0      0.7    100.0       -       -      -       -     0.4      0.2    9e+8
s04                         ok   0.0   0.0   0.0   0%   0.0     1   0  1e+5  107G  128G  375G   2e+7   5e+6    0.0   1e+7  143.0      0.5    100.0       -       -      -       -     0.3      0.2    1e+9
s17                         ok   0.0   0.0   1.0   0%   0.0     1   0  4e+5  107G  120G  375G   2e+7   7e+6    0.0   3e+7  146.0      0.6    100.0       -       -      -       -     0.3      0.3    7e+8
t01                         ok   0.0   0.0   0.0   0%   0.0     2   0  1080  107G  127G  1.4T   2e+7   4e+6    0.0   3e+7  186.0      0.4    100.0       -       -      -       -     0.2      0.2    2e+9
luna                        ok   1.6   4.1   4.3   4%   0.0     6  18     1 7504M   99G  338G   1e+7   6e+6  216.0   3e+7 1776.0   2542.5    100.0       -       -      -       -  2455.9     86.6    9e+8
s12                         ok  20.6  20.5  11.6  60%   0.0    12   0  4e+5  107G  101G  247G   2e+7   7e+6  501.0   3e+7 6664.0    235.6    100.0       -       -      -       -   109.3    126.3    9e+8
u01                         ok  21.5  16.3  16.6  52%   0.0   352   0 31136  107G  101G  171G   2e+7   7e+6    5.0   3e+7 4773.0    488.7    100.0       -       -      -       -   484.8      3.9    9e+8
s16                         ok  21.7  15.9  17.0  52%   0.0   371   0  2e+5  107G  127G  312G   2e+7   6e+6    5.0   1e+7 5940.0    382.1    100.0       -       -      -       -   377.1      5.0    9e+8
u08                         ok  22.6  18.7  18.1  65%   0.0   236   0  1e+5  107G  104G  173G   2e+7   7e+6 1089.0   3e+7   7e+4     1e+4     99.9       -       -      -       -  8241.7   3316.4    7e+8
u33                     unavail
x33                     unavail
```

If your jobs are running on nodes towards the end of the list (higher run-queue length (r15s r15m), `io`)), then that may be causing delays.

In addition, lower values for mem (resident memory), may be contributing. 

### 3. 
Additionally, check the grafana dashboard for cluster and node stats:
https://hpc-grafana.mskcc.org/d/JT25_YnZk/hpc-home-dashboard?orgId=1