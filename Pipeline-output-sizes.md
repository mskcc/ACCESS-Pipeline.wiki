Note: Here is the command to check the available space for your user on Luna:
```
cat /common/cluster/status/quota.log | grep <username>
```

Here are some examples of the ACCESS-Pipeline outputs folder, and how large it is, both with and without the intermediate files deleted. 

### All of our projects as of Feb 4th:
```
50T	/ifs/work/bergerm1/ACCESS-Projects
```

### All of the individual projects:
```
johnsoni@luna  /ifs/work/bergerm1/ACCESS-Projects  du -sh ./*
3.7T	./5500-ES
1.3M	./5500-ET
766G	./5500-EW
393G	./5500-EZ
282G	./5500-FB
6.7T	./5500-FC
3.6T	./5500-FD
1.4T	./5500-FE
6.7T	./5500-FF
11T	./5500-FG
41G	./5500_FH
11T	./5500-FH
9.5T	./5500-FJ
13T	./5500-FN
9.2T	./5500-FP
```

### An example run with 6 samples
Note: `tmp` directory is very large, and should be deleted after the run succeeds
```
 johnsoni@luna  ~/Projects/Ian/06302R_06302S/MB-grail-0.0.47  du -sh ./*
16M	./covered_intervals_results
2.5K	./duplex_bams
3.6G	./log
247K	./mark_duplicates_results
1.1G	./QC_Results
22G	./s_C_67RDP9_L007_d
34K	./s_C_67RDP9_L007_d_info.txt
20G	./s_C_67RDP9_L009_d
34K	./s_C_67RDP9_L009_d_info.txt
24G	./s_C_67RDP9_L013_d
34K	./s_C_67RDP9_L013_d_info.txt
19G	./s_C_67RDP9_L014_d
34K	./s_C_67RDP9_L014_d_info.txt
2.5K	./simplex_bams
24G	./s_SeraCare_0_5VAF_06302R
34K	./s_SeraCare_0_5VAF_06302R_info.txt
24G	./s_SeraCare_2_5VAF_06302R
34K	./s_SeraCare_2_5VAF_06302R_info.txt
2.5K	./standard_bams
1.3T	./tmp
451K	./trimming_results
2.5K	./unfiltered_bams
```

### Example projects from Ian's projects folder (before deleting `tmp`):
```
(pipeline_0.0.57)  johnsoni@luna  ~/Projects/Ian  du -sh ./*
2.7T	./06302R_06302S
2.4T	./5500-EF
681G	./5500-EM
5.8T	./5500-EZ
```
Update on 4/3/2019 (after `tmp` dir removal):
```
johnsoni@luna  ~/Projects/Ian  du -sh ./5500*
182G	./5500-EF
681G	./5500-EM
388G	./5500-EZ
700G	./5500-FF
136G	./5500-FJ
388G	./5500-FN
980G	./5500-FP
2.5K	./5500-FQ
137K	./5500-FR
```
4-23-19
```
8.7T	./06302R_06302S
182G	./5500-EF
681G	./5500-EM
388G	./5500-EZ
700G	./5500-FF
136G	./5500-FJ
388G	./5500-FN
980G	./5500-FP
137K	./5500-FR
5.0T	./5500-FS
169G	./6000-EK
788G	./6000-FD
185G	./6000-FF
86M	./Miniseq
```

### Example individual project from Ian's 5500-EF run:
```
(pipeline_0.0.47)  johnsoni@luna  ~/Projects/Ian/5500-EF/5500-EF-BL-tdm1-0.0.47  du -sh ./*
6.2G	./BL-tdm1-004-bc-N01
34K	./BL-tdm1-004-bc-N01_info.txt
18G	./BL-tdm1-004-pl-T01
34K	./BL-tdm1-004-pl-T01_info.txt
17G	./BL-tdm1-004-pl-T02
34K	./BL-tdm1-004-pl-T02_info.txt
5.1G	./BL-tdm1-009-bc-N01
34K	./BL-tdm1-009-bc-N01_info.txt
26G	./BL-tdm1-009-pl-T01
34K	./BL-tdm1-009-pl-T01_info.txt
31G	./BL-tdm1-009-pl-T02
34K	./BL-tdm1-009-pl-T02_info.txt
8.3G	./BL-tdm1-025-bc-N01
34K	./BL-tdm1-025-bc-N01_info.txt
17G	./BL-tdm1-025-pl-T01
34K	./BL-tdm1-025-pl-T01_info.txt
20G	./BL-tdm1-025-pl-T02
34K	./BL-tdm1-025-pl-T02_info.txt
4.6M	./covered_intervals_results
2.5K	./duplex_bams
32G	./log
637K	./mark_duplicates_results
1.5G	./QC_Results
2.5K	./simplex_bams
2.5K	./standard_bams
du: cannot access `./tmp': No such file or directory
1.3M	./trimming_results
2.5K	./unfiltered_bams
```