```
[job umi_clipping] /scratch/tmpDahiJ9$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
    /scratch/tmpDahiJ9/super_small_R1_001.fastq.gz \
    3 \
    .
```


```
[job trimgalore] /scratch/tmpX1rs9k$ /opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
    /opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore \
    -a \
    GATCGGAAGAGCACACGTCTGAACTCCAGTCACTCGACAAGATATCTCGTATGCCGTCTTCTGCTTG \
    -a2 \
    AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTCTTGTCGAAGATCTCGGTGGTCGCCGTATCATT \
    --gzip \
    -length \
    25 \
    --paired \
    -q \
    1 \
    --stringency \
    3 \
    --suppress_warn \
    /scratch/tmphBMR9X/stgece7c782-84f9-47b2-b170-60efbe74196d/super_small_R1_001.fastq.gz \
    /scratch/tmphBMR9X/stg3688b2b1-f4c5-4b1d-88ea-32473b7d19d5/super_small_R2_001.fastq.gz
```


```
[job bwa_mem] /scratch/tmpZ67bI6$ /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
    mem \
    -t \
    4 \
    -PM \
    -R \
    '@RG	ID:super_small	LB:3	SM:super_small	PL:Illumina	PU:bc405-bc405	CN:BergerLab_MSKCC' \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    /scratch/tmpyB_6GH/stg0060d77a-137a-4456-9217-c9c231eb45fc/super_small_R1_001_cl.fastq.gz \
    /scratch/tmpyB_6GH/stg648a8777-546f-483b-8db9-24152e0da315/super_small_R2_001_cl.fastq.gz > /scratch/tmpZ67bI6/super_small_001_cl_aln.sam
```


```
[job picard.AddOrReplaceReadGroups] /scratch/tmpjfSxBa$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
    -Xmx4g \
    -jar \
    /home/johnsoni/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
    RGCN=BergerLab_MSKCC \
    RGID=super_small \
    RGLB=3 \
    O=super_small_001_cl_aln_srt.bam \
    RGPL=Illumina \
    RGPU=bc405-bc405 \
    RGSM=super_small \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/scratch/tmptfAkOF/stgef2e13ce-1332-4bfd-828e-291275118410/super_small_001_cl_aln.sam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
```


```
[job picard.MarkDuplicates] /scratch/tmpgSZKSF$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx4g \
    -jar \
    /home/johnsoni/vendor_tools/picard-2.8.1.jar \
    MarkDuplicates \
    M=super_small_001_cl_aln_srt.md_metrics \
    O=super_small_001_cl_aln_srt_MD.bam \
    ASSUME_SORTED=true \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    DUPLICATE_SCORING_STRATEGY=SUM_OF_BASE_QUALITIES \
    I=/scratch/tmpjN94z7/stg6515ea6f-9a77-4377-a812-0ee479aa2908/super_small_001_cl_aln_srt.bam \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
```


```
[job find_covered_intervals] /scratch/tmpjIrPZa$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx20g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    FindCoveredIntervals \
    --input_file \
    /scratch/tmp9hNcIn/stg72c55cc2-7c21-4756-9e1a-ae8c5fd8cfcb/super_small_001_cl_aln_srt_MD.bam \
    --intervals \
    14 \
    --read_filter \
    FailsVendorQualityCheck \
    --reference_sequence \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    --read_filter \
    BadMate \
    --read_filter \
    UnmappedRead \
    --read_filter \
    BadCigar \
    --coverage_threshold \
    20 \
    --minBaseQuality \
    20 \
    --minMappingQuality \
    20 \
    --out \
    super_small.fci.list
```


```
[job list2bed] /scratch/tmp_yd9OD$ list2bed \
    --input_file \
    /scratch/tmpkDmA2N/stg5ecf3f2d-16aa-47e3-b5eb-9a78de23051a/super_small.fci.list \
    --output_file \
    super_small.fci.bed.srt \
    --sort
```


```
[job abra] /scratch/tmpZj2d1c$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx60g \
    -Djava.io.tmpdir=/scratch \
    -jar \
    /home/johnsoni/vendor_tools/abra-0.92-SNAPSHOT-jar-with-dependencies.jar \
    --in \
    /scratch/tmpwTvpgy/stg8414c12b-e9a1-4773-8518-3107fa4cb335/super_small_001_cl_aln_srt_MD.bam \
    --kmer \
    43,53,63,83,93 \
    --mad \
    1000 \
    --out \
    super_small_001_cl_aln_srt_MD_IR.bam \
    --ref \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    --targets \
    /scratch/tmpwTvpgy/stg985c80b1-9dbd-442f-b6b7-2a1ca049dd38/super_small.fci.bed.srt \
    --threads \
    12 \
    --working \
    /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_7946579
```


```
[job picard_fixmate_information] /scratch/tmpSVcpFO$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx24g \
    -jar \
    /opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/scratch/tmpCoBnUd/stga10c47bc-0d6f-4ce6-8c47-c4dbddc10533/super_small_001_cl_aln_srt_MD_IR.bam \
    O=super_small_001_cl_aln_srt_MD_IR_FX.bam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
```

```
[job bqsr] /scratch/tmpvcQH2K$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx30g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    BaseRecalibrator \
    -I \
    /scratch/tmpgaRi_T/stg1591050b-11f7-4b36-8f7b-992885a51f55/super_small_001_cl_aln_srt_MD_IR_FX.bam \
    -knownSites \
    /scratch/tmpgaRi_T/stg38c0eb32-b169-4080-94a6-1e58269249b0/dbsnp_137.b37.vcf \
    -knownSites \
    /scratch/tmpgaRi_T/stg46b052ed-6cab-453f-97b5-9f011c813de4/Mills_and_1000G_gold_standard.indels.b37.vcf \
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
[job gatk_print_reads] /scratch/tmpQnpw7t$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx4g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    PrintReads \
    --BQSR \
    /scratch/tmpjI522H/stgca2fbfbe-f0c4-40a3-a6e4-e61254d1891a/recal.matrix \
    -EOQ \
    --baq \
    RECALCULATE \
    --input_file \
    /scratch/tmpjI522H/stgedde71dd-d886-4ec6-a142-4d9ffa61d66e/super_small_001_cl_aln_srt_MD_IR_FX.bam \
    -nct \
    8 \
    --out \
    super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    --reference_sequence \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
```