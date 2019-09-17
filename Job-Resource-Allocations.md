```
ProcessLoopUMIFastq               1 core, single threaded
Trimgalore                        2 cores, threads not specified
BWA mem –                         4 cores, 4 threads
AddOrReplaceReadGroups –          2 cores, threads not specified
MarkDuplicates –                  2 cores, threads not specified
FindCoveredIntervals –            2 cores, threads not specified
Abra –                            8 cores, 12 threads
FixMateInformation –              5 cores, threads not specified
BaseQualityScoreRecalibration –   8 cores, 3 threads
PrintReads –                      8 cores, 8 threads

Waltz PileupMetrics –             1 core, single threaded
UMIBamToCollapsedFastqFirstPass – 1 core, single threaded
Marianas sort 
UMIBamToCollapsedFastqSecondPass  1 core, single threaded

FindCoveredIntervals              - same as before…
Abra
FixMateInformation
SeparateBams
QC
```