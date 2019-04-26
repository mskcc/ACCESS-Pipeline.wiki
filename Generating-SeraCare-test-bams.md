Subset to relevant regions:
```
samtools view \
  TD-seracare-5per_IGO_05500_EZ_29_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-simplex.bam \
  -h \
  14:105246550-105246552 \      # AKT1
  2:29443694-29443696 \         # ALK
  2:29443612-29443614 \         # ALK
  7:140453135-140453137 \       # BRAF
  17:41245586-41245588 \        # BRCA1
  13:32936787-32936789 \        # BRCA2
  7:55259514-55259516 \         # EGFR
  7:55249070-55249072 \         # EGFR
  7:55242450-55242490 \         # EGFR
  7:55242445-55242485 \         # EGFR
  7:55242464-55242504 \         # EGFR
  17:37880994-37880996 \        # ERBB2
  4:55599320-55599322 \         # KIT
  12:25398283-25398285 \        # KRAS
  12:25398284-25398286 \        # KRAS
  12:25380274-25380276 \        # KRAS
  3:178952084-178952086 \       # PIK3CA
  3:178952145-178952153 \       # PIK3CA
  1:115256528-115256530 \       # NRAS
# SVs:
  2:29447056-29447456 \      # EML4-ALK start
  2:42522516-42522916 \      # EML4-ALK end
  6:117647035-117647435 \    # CD74-ROS start
  5:149783907-149784307 \    # CD74-ROS end
  10:43610396-43610796 \     # NCOA4-RET start
  10:51583159-51583559 \     # NCOA4-RET end
  > \
  ~/SeraCare_0-5-SIMPLEX.bam
```

Sort:
```
for b in `ls`; do samtools sort $b > $b.sorted; done
```

Index:
```
for b in `ls`; do samtools index $b; done
```