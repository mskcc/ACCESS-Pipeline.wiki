```
[job ProcessLoopUMIFastq.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirbXwOFF$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/Innovation-Pipeline/vendor_tools/Marianas-standard.jar \
    org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirbXwOFF/Pan_Cancer_F4_IGO_05500_DY_43_S45_R1_001.fastq.gz \
    3 \
    .
```

```
[job trimgalore.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirefqQbx$ /opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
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
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpRXJ8sv/stgfd17ae8a-53ca-460c-8be5-822c59ff5ce2/MSK-L-035-cf_IGO_05500_DY_24_S29_R1_001.fastq.gz \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpRXJ8sv/stg3316b7c3-8ad0-4176-9e9c-c643cc7be14a/MSK-L-035-cf_IGO_05500_DY_24_S29_R2_001.fastq.gz \
    -a \
    GATCGGAAGAGCACACGTCTGAACTCCAGTCACCTGTACCAATATCTCGTATGCCGTCTTCTGCTTG \
    -a2 \
    AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTTGGTACAGAGATCTCGGTGGTCGCCGTATCATT \
    -length \
    25 \
    --paired \
    -q \
    1 \
    --suppress_warn
```

```
[main] CMD: /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa mem -t 4 -PM -R @RG	ID:PR_pt15_CF01	LB:5	SM:PR_pt15_CF01	PL:Illumina	PU:CGAATACG	CN:BergerLab_MSKCC /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpo1noWH/stg17d4e55a-6923-4161-8905-c391c61f32c7/PR_pt15_CF01_IGO_05500_DY_29_S24_R1_001_cl.fastq.gz /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpo1noWH/stg3d645f48-547b-4d0b-9ae1-3770fb45aa5b/PR_pt15_CF01_IGO_05500_DY_29_S24_R2_001_cl.fastq.gz > PR_pt15_CF01_IGO_05500_DY_29_S24_standard.sam
```

```
INFO:cwltool:[job AddOrReplaceReadGroups.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdir8i3c6a$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
    -Xmx4g \
    -jar \
    /home/johnsoni/Innovation-Pipeline/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
    RGCN=BergerLab_MSKCC \
    RGID=Normal_Pan_Cancer_M6 \
    RGLB=7 \
    O=Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG.bam \
    RGPL=Illumina \
    RGPU=CGCAACTA \
    RGSM=Normal_Pan_Cancer_M6 \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmp9uTq1N/stgaf822ced-39a2-4c7d-8952-ba06937728e8/Pan_Cancer_M6_IGO_05500_DY_46_S46_standard.sam \
    SO=coordinate \
    TMP_DIR=/scratch \
    VALIDATION_STRINGENCY=LENIENT
```

```
INFO:cwltool:[job MarkDuplicates.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdiri88T16$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx4g \
    -jar \
    /home/johnsoni/Innovation-Pipeline/vendor_tools/picard-2.8.1.jar \
    MarkDuplicates \
    M=Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG.md_metrics \
    O=Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG_MD.bam \
    ASSUME_SORTED=true \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    DUPLICATE_SCORING_STRATEGY=SUM_OF_BASE_QUALITIES \
    I=/ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpYQISsS/stg48772730-dd8b-4a3c-83a8-6b7830e848d9/Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG.bam \
    TMP_DIR=/scratch \
    VALIDATION_STRINGENCY=LENIENT
```

```
INFO:cwltool:[job FindCoveredIntervals.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdir1WkUd8$ /bin/sh \
    -c \
    '/opt/common/CentOS_6/java/jdk1.8.0_25/bin/java' 
'-Xmx20g' 
'-Djava.io.tmpdir=/scratch' 
'-jar' 
'/opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar' 
'-T' 
'FindCoveredIntervals' 
'--input_file' 
'/ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpX3o6lx/stgd5fde21d-6762-42fd-b1cf-a25accd9885b/Pan_Cancer_F10_IGO_05500_DY_38_S41_standard_RG_MD.bam' 
'--reference_sequence' 
'/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta' 
'--coverage_threshold' 
'20' 
'--minBaseQuality' 
'20' 
'--minMappingQuality' 
'20' 
'--out' 
'Pan_Cancer_F10.fci.list' 
--read_filter FailsVendorQualityCheck -rf BadMate -rf UnmappedRead -rf BadCigar
```

```
[job list2bed.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdir36ywbq$ /home/johnsoni/Innovation-Pipeline/python_tools/list2bed.py \
    --input_file \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpnMVwSK/stg9d9f9933-5a9a-442e-bc37-7e24e9420afc/Pan_Cancer_F10.fci.list \
    --output_file \
    Pan_Cancer_F10.fci.bed \
    --sort
```

```
INFO:cwltool:[job FixMateInformation.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirLfzdEI$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
    -Xmx24g \
    -jar \
    /opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpE3u6Rc/stge0630fb1-b867-466a-b30a-a4ffa0464c33/Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG_MD_abraIR.bam \
    O=Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG_MD_abraIR_FX.bam \
    SO=coordinate \
    TMP_DIR=/scratch \
    VALIDATION_STRINGENCY=LENIENT
```

```
[job BaseQualityScoreRecalibration.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirYLxIcT$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
    -Xmx30g \
    -Djava.io.tmpdir=/scratch \
    -jar \
    /home/johnsoni/Innovation-Pipeline/vendor_tools/GenomeAnalysisTK.jar \
    -T \
    BaseRecalibrator \
    -I \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpuYWSRR/stgf81c7172-088a-480b-8f30-07adb67930ee/Pan_Cancer_F4_IGO_05500_DY_43_S45_standard_RG_MD_abraIR_FX.bam \
    -knownSites \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpuYWSRR/stgc2b0b278-c603-417b-8bd9-ff53200145f2/dbsnp_138.b37.excluding_sites_after_129.vcf \
    -knownSites \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmpuYWSRR/stge274b8d0-22a8-4e20-9a39-5a3ed12ff665/Mills_and_1000G_gold_standard.indels.b37.vcf \
    -nct \
    3 \
    --out \
    recal.matrix \
    -R \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    -rf \
    BadCigar
```

```
[job PrintReads.cwl] /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/out_tmpdirUJR4pF$ /opt/common/CentOS_6/java/jdk1.8.0_25/bin/java \
    -Xmx4g \
    -Djava.io.tmpdir=/ifs/work/scratch/ \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    PrintReads \
    --BQSR \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmphuGhdM/stgefc88ffe-a744-4ebf-b50e-1542d21d3beb/recal.matrix \
    -EOQ \
    --baq \
    RECALCULATE \
    --input_file \
    /ifs/work/bergerm1/Innovation/sandbox/ian/DY_03-21_32/tmphuGhdM/stg3ed20c4f-6328-4d6d-a572-e4661b79ef1c/Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG_MD_abraIR_FX.bam \
    -nct \
    8 \
    --out \
    Pan_Cancer_M6_IGO_05500_DY_46_S46_standard_RG_MD_abraIR_FX_PR.bam \
    --reference_sequence \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
```

