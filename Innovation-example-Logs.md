```
## ProcessLoopUMIFastq
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27
-server \
-Xms8g \
-Xmx8g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-standard.jar \
org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirmkJSCx/3 \
# Todo: re copy this step's logs
.




## Trimgalore (Standard)
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
/opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore \
--paired \
--gzip \
-q \
1 \
--suppress_warn \
--stringency \
3 \
--length \
25 \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpEE5Ne1/stgbb0c263a-c0a1-4307-a186-0341cd9d2f4a/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_R1_001.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpEE5Ne1/stg173c7b7d-7f2d-42bf-b378-4f7b2cc8344d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_R2_001.fastq.gz \
-a \
GATCGGAAGAGCACACGTCTGAACTCCAGTCACCTTGTCGAATATCTCGTATGCCGTCTTCTGCTTG \
-a2 \
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \

# Why are these in here 2x?
-length \
25 \
--paired \
-q \
1 \
--suppress_warn




## BWA (Standard)
/opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
mem \
-t \
4 \
-PM \
-R \
'@RG	ID:ZS-msi-4506-pl-T01 LB:zero  SM:ZS-msi-4506-pl-T01  PL:Illumina PU:CTGATCGT  CN:BergerLab_MSKCC' \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7oaNIi/stgda744ab4-7e04-4e9d-8ca6-80aa1cc98e00/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_R1_001_cl.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7oaNIi/stg7b2be0c3-cc07-4d1c-ab2e-85d7f308429e/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_R2_001_cl.fastq.gz \
> \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard.sam > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirLdyqes/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard.sam




## AddOrReplaceReadGroups (Standard)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
RGCN=BergerLab_MSKCC \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmplDGip8/stg9701349f-7acc-4a3d-a78f-6f0bab2fc97b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard.sam \
RGID=ZS-msi-4506-pl-T01 \
RGLB=zero \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG.bam \
RGPL=Illumina \
RGPU=CTGATCGT \
RGSM=ZS-msi-4506-pl-T01 \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT
# todo: COMPRESSION_LEVEL=0



## MarkDuplicates (standard)
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-Xmx4g \
-jar \
# Todo: Use picard-2.8.1.jar
/home/johnsoni/Innovation-Pipeline/vendor_tools/MarkDuplicates-1.96.jar \
ASSUME_SORTED=true \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpCJ7h0i/stg4e7ec7eb-9e68-4697-8dba-9bedb93ffed9/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG.bam \
M=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG.metrics \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD.bam \
TMP_DIR=/scratch
# todo:
COMPRESSION_LEVEL=0
VALIDATION_STRINGENCY=LENIENT
DUPLICATE_SCORING_STRATEGY=SUM_OF_BASE_QUALITIES




## Abra (Standard)
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xmx20g \
-Djava.io.tmpdir=/scratch \
-jar \
/opt/common/CentOS_6-dev/abra/2.07/abra2-2.07.jar \
--in \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpQ2XQRq/stg0eee5f3b-841d-43d5-9daa-dc29002a4356/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR.bam \
--ref \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
--targets \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpQ2XQRq/stg8cf98a9b-00e6-4204-b615-27c2a62ac59c/pan-cancer-panel.sorted.bed \
--threads \
5




## FixMateInformation (standard)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx24g \
-jar \
/opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
COMPRESSION_LEVEL=0 \
CREATE_INDEX=true \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpKgQIlt/stgd1c56082-7197-4d6c-8916-0c9aebdd0eec/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR.bam



## Fulcrum extract read names
/bin/sh \
-c \
'samtools' 'view' '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpEM4UbO/stg9afe1c1b-2f2f-499c-be18-f2a3003b343c/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam' | 'awk' '{ print $1 "\t" $3 "\t" $4 "\t" $4 + length($10) - 1 }' > 'Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_readNames.bed'




## Waltz CountReads (standard)
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms4g \
-Xmx4g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Waltz-2.0.jar \
org.mskcc.juber.waltz.countreads.CountReads \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpX9cKgx/stg8f8a0638-65f2-4510-bdf0-2743bc4bcc5a/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
20 \
/home/patelju1/resources/gene-list/juber-hg19-gene-list.bed \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpX9cKgx/stg087f383e-2e8e-4103-835a-547a7e614f1a/pan-cancer-panel.sorted.bed




## Fulcrum AnnotateBamWithUmis
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xms8g \
-Xmx45g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
--tmp-dir=/scratch \
AnnotateBamWithUmis \
-f \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpfreoAi/stgf410a51c-360c-4d35-8763-22a917173596/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_Duplex_UMI_for_readNames.fastq \
-i \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpfreoAi/stg02a490f5-9993-4618-a3ba-5c75e528b484/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU.bam




## Fulcrum SortBam
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
--tmp-dir=/scratch \
SortBam \
--input \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpRC1BJ4/stg2ec20b2f-94f6-4504-8b1d-600103a9637b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU.bam \
--output \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB.bam \
--sort-order \
Queryname




## Fulcrum SetMateInformation
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
--tmp-dir=/scratch \
SetMateInformation \
-i \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpJ7ZOi1/stgbe7f198f-bee5-463f-8784-95207de9b567/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI.bam




## Marianas DuplexUMIBamToCollapsedFastqFirstPass
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms8g \
-Xmx8g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-true-duplex-1-1.jar \
org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqFirstPass \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpxXWrHe/stgc2d84148-4b1f-4ec4-a87d-6d3782388f38/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpxXWrHe/stgda5f5792-aa63-434d-b210-b2370a25d210/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup.txt \
1 \
3 \
90 \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
.




## Marianas DuplexUMIBamToCollapsedFastqFirstPass
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms8g \
-Xmx8g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-standard.jar \
org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqFirstPass \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpmhvyUT/stg3775b380-ed93-4552-99b0-bfeda00a6d78/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpmhvyUT/stg3050153d-d825-4551-8ab5-3047890e3579/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup.txt \
1 \
3 \
90 \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
.




## Marianas sort
/bin/sh \
-c \
'sort' -S 8G -k 6,6n -k 8,8n /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmplWoOZa/stgd15d96ec-e916-42c1-b665-a5f11d16840a/first-pass.txt > first-pass.mate-position-sorted.txt
INFO:cwltool:[job marianas-sort.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirBjRt3r$ /bin/sh \
-c \
'sort' -S 8G -k 6,6n -k 8,8n /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmplWoOZa/stgd15d96ec-e916-42c1-b665-a5f11d16840a/first-pass.txt > first-pass.mate-position-sorted.txt




## Marianas sort
/bin/sh \
-c \
'sort' -S 8G -k 6,6n -k 8,8n /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprTbI7F/stga2d7aea0-4270-487b-a380-5228a5132fde/first-pass.txt > first-pass.mate-position-sorted.txt
INFO:cwltool:[job marianas-sort.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirX4LqG1$ /bin/sh \
-c \
'sort' -S 8G -k 6,6n -k 8,8n /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprTbI7F/stga2d7aea0-4270-487b-a380-5228a5132fde/first-pass.txt > first-pass.mate-position-sorted.txt
[job marianas-sort.cwl] completed success





## Marianas DuplexUMIBamToCollapsedFastqSecondPass
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms8g \
-Xmx8g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-true-duplex-1-1.jar \
org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqSecondPass \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpUyxBdL/stgb090d2e7-381f-420b-9de7-3fed5a4d05e5/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpUyxBdL/stge3b78e21-ff1d-4c7f-9c5e-474ee7ba2121/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup.txt \
1 \
3 \
90 \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
.




## Fulcrum GroupReadsByUmi
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
--tmp-dir=/scratch \
GroupReadsByUmi \
-i \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpmed5Nd/stgdbc1f53b-f49b-4af5-85af-49fb8381a791/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI.bam \
-m \
20 \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU.bam \
-s \
paired \
-f \
Grouped-mapQ20-histogram




## Marianas DuplexUMIBamToCollapsedFastqSecondPass
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms8g \
-Xmx8g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-standard.jar \
org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqSecondPass \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpr4W1ym/stg21d56888-fc6c-4376-9b2f-22cacf89b6da/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpr4W1ym/stgcfccf777-74c4-4e37-9d68-f01f666caab1/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup.txt \
1 \
3 \
90 \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
.





gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpgR2WVV/stgdb4a8a16-8c52-4c40-904b-9208cf5610f0/collapsed_R1_.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirq9Xluo/collapsed_R1_.fastq.gz

gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7paFUn/stgc2c3989a-98fd-4166-909a-a5df7ea64985/collapsed_R1_.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirQA1I0l/collapsed_R1_.fastq.gz

gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7paFUn/stgc2c3989a-98fd-4166-909a-a5df7ea64985/collapsed_R1_.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirQA1I0l/collapsed_R1_.fastq.gz




## gzip Post Marianas
gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp2RT4US/stg795ee10a-7901-4e3e-aa40-a3b533589992/collapsed_R2_.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirrwj63b/collapsed_R2_.fastq.gz




## Rename file Post Marianas
/bin/sh \
-c \
'mv' '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp0MFdKy/stg005114bd-8c07-4434-b19c-13d6f2735493/collapsed_R1_.fastq.gz' 'Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1_.fastq.gz'



## Rename file Post Marianas
/bin/sh \
-c \
'mv' '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpDpzOtB/stg68bb9e2f-2381-46dc-a0d6-61406bd0a945/collapsed_R1_.fastq.gz' 'Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1_.fastq.gz'




## Fulcrum CallDuplexConsensusReads
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
    -jar \
    /home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
    --tmp-dir=/scratch \
    CallDuplexConsensusReads \
    -i \
    /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpuKIP_H/stga6b438c5-c39c-48be-a873-368305edc62b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU.bam \
    -o \
    Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR.bam




## Fulcrum FilterConsensusReads
/bin/sh \
-c \
'/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java' '-jar' '/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar' '--tmp-dir=/scratch' 'FilterConsensusReads' '-i' '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpQguSkG/stgaaead9b6-5616-4388-8237-b97c3d57cf81/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR.bam' '-N' '30' -M 2 1 0 '-o' 'Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR.bam' '-r' '/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta'




## Fulcrum DupSeqMetrics
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xms8g \
-Xmx8g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/fgbio-0.5.0.jar \
--tmp-dir=/scratch \
CollectDuplexSeqMetrics \
-i \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp6wDy9r/stga4e7cd33-995a-449e-9cf1-794ee3389bb3/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU \
-u \
true




## Post Fulcrum samtools sort
/bin/sh \
-c \
'samtools' 'sort' '-n' '/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpxJKenW/stg9f1f5388-3fe3-4613-ac00-d7ffed5e54ae/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR.bam' > 'Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT.bam'





## Post Fulcrum samtools fastq
/bin/sh \
    -c \
    'samtools' fastq -1 Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R1.fastq -2 Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R2.fastq /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpBKMrC7/stgaa315f57-d4c4-4078-883a-92d6ac7daa4b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT.bam
INFO:cwltool:[job innovation-samtools-fastq.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirjgMaiv$ /bin/sh \
    -c \
    'samtools' fastq -1 Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R1.fastq -2 Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R2.fastq /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpBKMrC7/stgaa315f57-d4c4-4078-883a-92d6ac7daa4b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT.bam








## gzip
gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpIrLs4o/stg02583519-cc5b-402d-983e-71a779d669e0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R2.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirAtqHZC/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R2.fastq.gz




## gzip
gzip \
-c \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpv6dr7M/stga3b3a92f-e34e-4f5d-9cd7-a78b2c416fab/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R1.fastq > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirc2PgZS/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R1.fastq.gz




## Trimgalore (standard)
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
/opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore \
--paired \
--gzip \
-q \
1 \
--suppress_warn \
--stringency \
3 \
--length \
25 \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprshpVl/stgea267d96-82c7-4725-a143-af1d5f3b4a47/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1_.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprshpVl/stg7bb4addd-c7df-4b33-9eba-c79a6f34ef68/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R2_.fastq.gz \
-a \
GATCGGAAGAGCACACGTCTGAACTCCAGTCACCTTGTCGAATATCTCGTATGCCGTCTTCTGCTTG \
-a2 \
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
-length \
25 \
--paired \
-q \
1 \
--suppress_warn




## Trimgalore (standard)
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
/opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore \
--paired \
--gzip \
-q \
1 \
--suppress_warn \
--stringency \
3 \
--length \
25 \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprshpVl/stgea267d96-82c7-4725-a143-af1d5f3b4a47/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1_.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmprshpVl/stg7bb4addd-c7df-4b33-9eba-c79a6f34ef68/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R2_.fastq.gz \
-a \
GATCGGAAGAGCACACGTCTGAACTCCAGTCACCTTGTCGAATATCTCGTATGCCGTCTTCTGCTTG \
-a2 \
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
-length \
25 \
--paired \
-q \
1 \
--suppress_warn




## Trimgalore (standard)
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
/opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore \
--paired \
--gzip \
-q \
1 \
--suppress_warn \
--stringency \
3 \
--length \
25 \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpIOXCYq/stg9c0bcde1-3aca-4dd9-b544-b5b0cccbbba0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1_.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpIOXCYq/stg1f368012-09d6-4e38-a4b2-c47a84991f4a/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R2_.fastq.gz \
-a \
GATCGGAAGAGCACACGTCTGAACTCCAGTCACCTTGTCGAATATCTCGTATGCCGTCTTCTGCTTG \
-a2 \
AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT \
-length \
25 \
--paired \
-q \
1 \
--suppress_warn






## BWA (Marianas duplex)
/opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
mem \
-t \
4 \
-PM \
-R \
'@RG	ID:ZS-msi-4506-pl-T01 LB:zero  SM:ZS-msi-4506-pl-T01  PL:Illumina PU:CTGATCGT  CN:BergerLab_MSKCC' \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpo2DRhJ/stg8a3214cb-a803-4f9e-9027-0cac8a9e39f1/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1__cl.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpo2DRhJ/stg2fc261b8-dbc3-4709-8a21-facaa225f691/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R2__cl.fastq.gz \
> \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex.sam > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirGV1F4T/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex.sam




## BWA (Fulcrum simplex duplex)
/opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
mem \
-t \
4 \
-PM \
-R \
'@RG	ID:ZS-msi-4506-pl-T01 LB:zero  SM:ZS-msi-4506-pl-T01  PL:Illumina PU:CTGATCGT  CN:BergerLab_MSKCC' \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpY9gOOV/stg22fc4fc4-f6e2-4330-b45e-9c3ed8fb4703/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_R1_cl.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpY9gOOV/stgd0f05e6d-6abc-411e-bd3f-06563d3b2959/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_R2_cl.fastq.gz \
> \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex.sam > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirm0anRd/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex.sam




## BWA (Marianas simplex duplex)
[job bwa-mem.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirouEAn6$ /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
mem \
-t \
4 \
-PM \
-R \
'@RG	ID:ZS-msi-4506-pl-T01 LB:zero  SM:ZS-msi-4506-pl-T01  PL:Illumina PU:CTGATCGT  CN:BergerLab_MSKCC' \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpgomI8i/stg9a0377aa-e7ec-45a1-a95c-5e790f650261/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R1__cl.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpgomI8i/stg69b32ecd-be14-4b64-b7e2-6a0fb6513972/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_R2__cl.fastq.gz \
> \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex.sam > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirouEAn6/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex.sam




## AddOrReplaceReadGroups (Marianas duplex)
[job AddOrReplaceReadGroups.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirZqvfS6$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
RGCN=BergerLab_MSKCC \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpNjPxDt/stg07c21b5c-57c5-472a-b7ce-4b11cf51631b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex.sam \
RGID=ZS-msi-4506-pl-T01 \
RGLB=zero \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG.bam \
RGPL=Illumina \
RGPU=CTGATCGT \
RGSM=ZS-msi-4506-pl-T01 \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT




## AddOrReplaceReadGroups (Fulcrum simplex duplex)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
RGCN=BergerLab_MSKCC \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpVyWr3W/stgeac90ea0-9099-4df3-932b-d4d546689e1e/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex.sam \
RGID=ZS-msi-4506-pl-T01 \
RGLB=zero \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG.bam \
RGPL=Illumina \
RGPU=CTGATCGT \
RGSM=ZS-msi-4506-pl-T01 \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT





## AddOrReplaceReadGroups (Marianas simplex duplex)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
RGCN=BergerLab_MSKCC \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpQBQkVE/stg1abf508d-073f-4120-9cb5-690f6898f27a/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex.sam \
RGID=ZS-msi-4506-pl-T01 \
RGLB=zero \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG.bam \
RGPL=Illumina \
RGPU=CTGATCGT \
RGSM=ZS-msi-4506-pl-T01 \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT




# BWA (Fulcrum duplex)
/opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
mem \
-t \
4 \
-PM \
-R \
'@RG	ID:ZS-msi-4506-pl-T01 LB:zero  SM:ZS-msi-4506-pl-T01  PL:Illumina PU:CTGATCGT  CN:BergerLab_MSKCC' \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpa9zm9R/stg12ad6124-b9de-4238-9b96-e43c78a9e0ec/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R1_cl.fastq.gz \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpa9zm9R/stgd61688bb-e4cd-4b98-8d65-d01814630ccc/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_R2_cl.fastq.gz \
> \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex.sam > /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirUVCerv/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex.sam




## AddOrReplaceReadGroups (Fulcrum duplex)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
RGCN=BergerLab_MSKCC \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp8aRCGe/stg4a96bc4b-ba28-4969-bf1c-e0bb8dc41ab0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex.sam \
RGID=ZS-msi-4506-pl-T01 \
RGLB=zero \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG.bam \
RGPL=Illumina \
RGPU=CTGATCGT \
RGSM=ZS-msi-4506-pl-T01 \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT





## MarkDuplicates (Marianas duplex)
[job MarkDuplicates.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdir6AWrhl$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/MarkDuplicates-1.96.jar \
ASSUME_SORTED=true \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7QEiJc/stgcdee577a-43fc-48af-9a7c-22ebbaf60d1f/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG.bam \
M=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG.metrics \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD.bam \
TMP_DIR=/scratch





## MarkDuplicates (Fulcrum simplex duplex)
[job MarkDuplicates.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirXcN8wX$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
Issued job 'file:///home/johnsoni/Innovation-Pipeline/cwl_tools/abra/2.07/abra.cwl' /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java B/X/jobZpP_D6 with job batch system ID: 100 and cores: 8, disk: 2.0 G, and memory: 19.5 G
Acquiring 20971520000 bytes of memory from a pool of 312020623360.
-Xmx4g \
Acquiring 80 fractional cores from a pool of 260 to satisfy a request of 8.000000 cores
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/MarkDuplicates-1.96.jar \
ASSUME_SORTED=true \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYlYxLO/stg998c013f-eef6-45e5-97e3-ebd42415275b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG.bam \
M=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG.metrics \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD.bam \
TMP_DIR=/scratch





## MarkDuplicates (Marianas simplex duplex)
[job MarkDuplicates.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirIl2_C6$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/MarkDuplicates-1.96.jar \
ASSUME_SORTED=true \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp90LtJ8/stg4bbe23cf-471e-486f-8912-41b25ce1e135/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG.bam \
M=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG.metrics \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD.bam \
TMP_DIR=/scratch





## MarkDuplicates (Fulcrum duplex)
[job MarkDuplicates.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirNZYXvF$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-Xmx4g \
-jar \
/home/johnsoni/Innovation-Pipeline/vendor_tools/MarkDuplicates-1.96.jar \
ASSUME_SORTED=true \
CREATE_INDEX=true \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmp7cq5pt/stga1444287-c71c-402f-bf11-bb3a883da207/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG.bam \
M=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG.metrics \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD.bam \
TMP_DIR=/scratch





## Abra (Fulcrum simplex duplex)
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xmx20g \
-Djava.io.tmpdir=/scratch \
-jar \
/opt/common/CentOS_6-dev/abra/2.07/abra2-2.07.jar \
--in \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpV1OVAn/stg27fa98be-bedb-4321-82db-d15b8f98946a/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR.bam \
--ref \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
--targets \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpV1OVAn/stg6ee9b014-3706-4499-8519-f4118a7cf0a5/pan-cancer-panel.sorted.bed \
--threads \
5





## FixMateInformation (Fulcrum simplex duplex)
[job FixMateInformation.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirdZBW4i$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx24g \
-jar \
/opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
COMPRESSION_LEVEL=0 \
CREATE_INDEX=true \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX.bam \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpJ8NxXO/stg6c740b30-301e-462c-ab2c-6eabf507c665/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR.bam





## Abra (Marianas duplex)
[job abra.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdiriF8Yok$ /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xmx20g \
-Djava.io.tmpdir=/scratch \
-jar \
/opt/common/CentOS_6-dev/abra/2.07/abra2-2.07.jar \
--in \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpHw5TcO/stg93a48ae2-982b-4f49-92a6-44d07b225d68/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR.bam \
--ref \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
--targets \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpHw5TcO/stg3beba24e-3248-41b9-9407-a7fcb7d3a9ce/pan-cancer-panel.sorted.bed \
--threads \
5





## FixMateInformation (Marianas duplex)
[job FixMateInformation.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirWjBifu$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx24g \
-jar \
/opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
COMPRESSION_LEVEL=0 \
CREATE_INDEX=true \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX.bam \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpkYIvoo/stg3f861311-bdde-4fc0-bedc-92abf6e60cef/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR.bam




## Waltz CountReads (Fulcrum simplex duplex)
[job CountReads.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirEF9Eos$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms4g \
-Xmx4g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Waltz-2.0.jar \
org.mskcc.juber.waltz.countreads.CountReads \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpNwbblU/stg4ca18046-9eff-4ca1-9099-fbb239814e9d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX.bam \
20 \
/home/patelju1/resources/gene-list/juber-hg19-gene-list.bed \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpNwbblU/stg9b29059c-8c3e-4adc-82da-f1a4332fe0cd/pan-cancer-panel.sorted.bed










## Abra (Marianas simplex duplex)
[job abra.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdir_SuFa6$ /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xmx20g \
-Djava.io.tmpdir=/scratch \
-jar \
/opt/common/CentOS_6-dev/abra/2.07/abra2-2.07.jar \
--in \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYojiqO/stgc97c5646-5981-446a-8de2-d30ada6d038c/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR.bam \
--ref \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
--targets \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYojiqO/stg1af2c8b9-9302-43fc-b4b8-c3d155a314bd/pan-cancer-panel.sorted.bed \
--threads \
5





## FixMateInformation (Marianas simplex duplex)
[job FixMateInformation.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirRHqo2o$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx24g \
-jar \
/opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
COMPRESSION_LEVEL=0 \
CREATE_INDEX=true \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX.bam \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpwbNnab/stg597cc0e7-2cd1-419e-bfc1-c51130eecd3c/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR.bam





## Waltz CountReads (Marianas duplex)
[job CountReads.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirgni6qw$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms4g \
-Xmx4g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Waltz-2.0.jar \
org.mskcc.juber.waltz.countreads.CountReads \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpfI59gi/stg358f9b98-2551-4040-8848-24646904e715/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX.bam \
20 \
/home/patelju1/resources/gene-list/juber-hg19-gene-list.bed \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpfI59gi/stg5bd2a1b5-82b9-419d-bd2b-1dba325da0e0/pan-cancer-panel.sorted.bed





## FixMateInformation (Fulcrum duplex again?)
/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
-Xmx20g \
-Djava.io.tmpdir=/scratch \
-jar \
/opt/common/CentOS_6-dev/abra/2.07/abra2-2.07.jar \
--in \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpgRSHTh/stg0f497e32-c33e-46af-814f-06182c29f336/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD.bam \
-o \
Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR.bam \
--ref \
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
--targets \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpgRSHTh/stg600f84ae-3181-47c4-a6c4-38aa13920dae/pan-cancer-panel.sorted.bed \
--threads \
5




## FixMateInformation (Fulcrum duplex)
[job FixMateInformation.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirblz7Vq$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
-Xmx24g \
-jar \
/opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
COMPRESSION_LEVEL=0 \
CREATE_INDEX=true \
O=Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX.bam \
SO=coordinate \
TMP_DIR=/scratch \
VALIDATION_STRINGENCY=LENIENT \
I=/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpdQZOFE/stg767470f5-72cb-4eaa-bde9-6063273cd19d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR.bam





## Waltz ???
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
-server \
-Xms4g \
-Xmx4g \
-cp \
/home/johnsoni/Innovation-Pipeline/vendor_tools/Waltz-2.0.jar \
org.mskcc.juber.waltz.countreads.CountReads \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpjE1xqV/stgb5ce55e2-bca9-4350-bf5e-a0434ce2cf30/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX.bam \
20 \
/home/patelju1/resources/gene-list/juber-hg19-gene-list.bed \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpjE1xqV/stge2fffd3e-cea3-42a7-b8ae-84f17b406654/pan-cancer-panel.sorted.bed





## Aggregate Bam Metrics (Standard Bams)
[job innovation-aggregate-bam-metrics.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdir2gDoqu$ /home/johnsoni/Innovation-Pipeline/python_tools/innovation_aggregate_bam_metrics.py \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stg72259aa6-c2b4-49cf-8b25-79cd15f1d874/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam.covered-regions \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stg5599331c-b324-4a70-af16-a71d538a97ea/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam.fragment-sizes \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stg5497f041-9c9e-42b1-9603-6c2960fd5065/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX.bam.read-counts \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stgbc4314bf-fda0-4e8e-bdd5-fbe447714d36/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stge4bb1972-6961-4f1a-b746-6ea168edc655/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-pileup-without-duplicates.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stg5ae5249e-51f9-4d84-bd35-9f0121c748fd/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-intervals.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpvdAIIX/stg6acb2f33-a1f1-42fb-966b-b81642086d59/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX-intervals-without-duplicates.txt


## Aggregate Bam Metrics (Marianas Duplex)
[job innovation-aggregate-bam-metrics.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirSEWzxJ$ /home/johnsoni/Innovation-Pipeline/python_tools/innovation_aggregate_bam_metrics.py \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stg2de0d880-e4af-4e45-a293-b1922b469383/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX.bam.covered-regions \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stg317d99af-dec0-4eea-9245-af45fd5482f1/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX.bam.fragment-sizes \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stgbe7d5714-8568-465b-a9bd-cd738b09d1ae/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX.bam.read-counts \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stg8adec81d-2389-4b4a-a8c6-695f0eed34e0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX-pileup.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stgd7f7f7fe-743d-464a-8125-ac9df505cdbe/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX-pileup-without-duplicates.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stg211e2e9f-ffb1-4977-b9f7-d2cb5fbd12ad/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX-intervals.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpYXX8fb/stged23dab0-440a-4d05-89d0-d64b20c5a76b/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_duplex_RG_MD_abraIR_FX-intervals-without-duplicates.txt


## Aggregate Bam Metrics (Fulcrum Duplex)
[job innovation-aggregate-bam-metrics.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirpza50h$ /home/johnsoni/Innovation-Pipeline/python_tools/innovation_aggregate_bam_metrics.py \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg265eec7d-218e-4132-abb1-77f7bb3b7736/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX.bam.covered-regions \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg0211288b-f147-43c4-8624-ccd1897f0342/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX.bam.fragment-sizes \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg4bd3fefb-c8f9-4ecc-9859-30bdbb7dea56/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX.bam.read-counts \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg1f44d86f-7706-41e8-b1d8-a1cd660d2110/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX-pileup.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stgc1354204-382f-47d5-96b2-7103a487b516/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX-pileup-without-duplicates.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg6ffb1b3f-3f5b-402a-ad3d-6a242210eeb1/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX-intervals.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpl0uW7W/stg0879af9c-8a8e-46d1-970e-1a052419d55d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_fulcFCR_samtSRT_postFulcrum_duplex_RG_MD_abraIR_FX-intervals-without-duplicates.txt


## Aggregate Bam Metrics (Marianas Simplex Duplex)
[job innovation-aggregate-bam-metrics.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirCABJ_y$ /home/johnsoni/Innovation-Pipeline/python_tools/innovation_aggregate_bam_metrics.py \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stge0df61b2-129b-420f-a82f-a446dafacf6d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX.bam.covered-regions \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stg87ae0d38-c1da-43da-8fa7-9a4de0715eaa/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX.bam.fragment-sizes \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stgb60e7260-8385-4039-b125-6648b01397d0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX.bam.read-counts \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stg77a92621-c508-4510-baed-9e16aa0c5d39/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX-pileup.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stgdd0a00af-e290-42f9-9007-ce8af436d90f/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX-pileup-without-duplicates.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stg671f1409-b7b2-423c-badb-bf37715060ca/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX-intervals.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpOVRQHR/stga0dbdb0c-4f7c-43c5-bdbb-4f15d0f45c88/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_marianas_simplex_duplex_RG_MD_abraIR_FX-intervals-without-duplicates.txt

## Aggregate Bam Metrics (Fulcrum Simplex Duplex)
[job innovation-aggregate-bam-metrics.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/out_tmpdirfPGDK9$ /home/johnsoni/Innovation-Pipeline/python_tools/innovation_aggregate_bam_metrics.py \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stgb0a4c4fa-85d0-40f4-ae48-1b668bd3a2b1/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX.bam.covered-regions \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stg5bab48c1-3ab2-4402-9780-a31bed08ef5d/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX.bam.fragment-sizes \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stgcf4fc4ff-78f3-4f63-bff3-49a5dc7b8fd0/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX.bam.read-counts \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stg7cc68d58-5089-42ff-abd9-d7701706f790/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX-pileup.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stgda09a754-c512-486c-a022-830e2f8e0f47/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX-pileup-without-duplicates.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stg63aed37a-a1c4-49f7-a8df-41fe3b3f215f/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX-intervals.txt \
/ifs/work/bergerm1/Innovation/sandbox/ian/pipeline_test_02-27/tmpp5WdbN/stg363aa0f5-be47-49d9-aab1-95cfbb9d5afc/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41_standard_RG_MD_abraIR_FX_fulcABWU_fulcSB_fulcSMI_fulcGRBU_fulcCDCR_samtSRT_postFulcrum_simplex_duplex_RG_MD_abraIR_FX-intervals-without-duplicates.txt
```