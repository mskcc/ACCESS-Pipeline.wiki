```
## Trimgalore
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl
/opt/common/CentOS_6/trim_galore/Trim_Galore_v0.2.5/trim_galore
--paired
--gzip
-q 1
--suppress_warn
--stringency 3
-length 25
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2
-a GATCGGAAGAGCACACGTCTGAACTCCAGTCACCGTATCTCATATCTCGTATGCCGTCTTCTGCTTG
-a2 AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATCATT
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_R1_mrg.fastq.gz
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_R2_mrg.fastq.gz




## BWA
/opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa mem 
-t 4 
-PM 
-R '@RG	ID:MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000	LB:0	SM:MSK-L-035-bc-IGO-05500-DY-7	PL:Illumina	PU:bc210	CN:BergerLab_MSKCC'
/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_R1_mrg_cl.fastq.gz
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_R2_mrg_cl.fastq.gz
>
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln.sam




## AddOrReplaceReadGroups
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-Xmx4g
-jar
/opt/common/CentOS_6/picard/picard-tools-1.96//AddOrReplaceReadGroups.jar
I=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln.sam
O=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt.bam
SO=coordinate
RGID=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000 RGLB=0
RGPL=Illumina
RGPU=bc210
RGSM=MSK-L-035-bc-IGO-05500-DY-7
RGCN=MSKCC
TMP_DIR=/ifs/work/scratch/
COMPRESSION_LEVEL=0
CREATE_INDEX=true
VALIDATION_STRINGENCY=LENIENT




## MarkDuplicates
/opt/common/CentOS_6/java/jdk1.8.0_31/bin/java
-Xmx4g
-jar
/home/patelju1/software/picard-2.8.1.jar
MarkDuplicates
I=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt.bam
O=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD.bam
ASSUME_SORTED=true
METRICS_FILE=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD.metrics
TMP_DIR=/ifs/work/scratch/
COMPRESSION_LEVEL=0
CREATE_INDEX=true
VALIDATION_STRINGENCY=LENIENT
DUPLICATE_SCORING_STRATEGY=SUM_OF_BASE_QUALITIES




## FindCoveredIntervals
/opt/common/CentOS_6/python/python-2.7.8/bin/python
/home/patelju1/software/IMPACT-Pipeline-2016-05-06-MD-bq/support-scripts//Run_FindCoveredIntervals.py
-i MSK-L-035_IndelRealignerInput.list
-of MSK-L-035_targetsToRealign
-t 4
-r /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
-g /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar
-j /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-q sol
-bsub /common/lsf/9.1/linux2.6-glibc2.3-x86_64/bin/bsub
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2




## (Actual FindCoveredIntervals)
Cluster_CMD==> 
/common/lsf/9.1/linux2.6-glibc2.3-x86_64/bin/bsub 
-q sol 
-J FindCoveredIntervals_18747 
-o FindCoveredIntervals_18747.stdout 
-e FindCoveredIntervals_18747.stderr 
-We 24:00 
-R "rusage[mem=20]" 
-M 25 
-n 4 
-cwd /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1 
-K /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java 
-Xmx20g 
-jar /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar 
-T FindCoveredIntervals 
-R /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta 
-I MSK-L-009_IndelRealignerInput.list 
-minBQ 20 
-minMQ 20 
-cov 20 
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1/MSK-L-009_targetsToRealign_covered.list 
-rf FailsVendorQualityCheck 
-rf BadMate 
-rf UnmappedRead 
-rf BadCigar




## Abra
/opt/common/CentOS_6/python/python-2.7.8/bin/python
/home/patelju1/software/IMPACT-Pipeline-2016-05-06-MD-bq/bin/Run_ABRArealignment.py 
-i MSK-L-039_IndelRealignerInput.list 
-p MSK-L-039 
-t 12 
-k 43 53 63 83 93 
-r /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta 
-tr /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1/MSK-L-039_targetsToRealign_covered_srt.bed 
-j /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java 
-b /opt/common/CentOS_6/bwa/bwa-0.7.5a 
-a /opt/common/CentOS_6/abra/abra-0.92/abra-0.92-SNAPSHOT-jar-with-dependencies.jar 
-q sol 
-bsub /common/lsf/9.1/linux2.6-glibc2.3-x86_64/bin/bsub 
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1 
-temp /ifs/work/scratch/




## (Actual Abra)
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java 
-Xmx60g 
-jar /opt/common/CentOS_6/abra/abra-0.92/abra-0.92-SNAPSHOT-jar-with-dependencies.jar 
--in /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1/MSK-L-007-bc-IGO-05500-DY-5_bc217_5500-DY-1_L000_mrg_cl_aln_srt_MD.bam 
--out /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1/MSK-L-007-bc-IGO-05500-DY-5_bc217_5500-DY-1_L000_mrg_cl_aln_srt_MD_IR.bam 
--ref /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta 
--targets /home/patelju1/projects/Juber/HiSeq/run-5500-DY-1/MSK-L-007_targetsToRealign_covered_srt.bed 
--threads 12 
--mad 1000 
--kmer 43,53,63,83,93 
--working /ifs/work/scratch/abra_temp_15438_MSK-L-007



## FixMateInformation
## Todo: this step is supposed to be after FindCoveredIntervals & Abra!
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-Xmx24g
-jar
/opt/common/CentOS_6/picard/picard-tools-1.96//FixMateInformation.jar
I=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR.bam
O=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX.bam
SO=coordinate
TMP_DIR=/ifs/work/scratch/
COMPRESSION_LEVEL=0
CREATE_INDEX=true
VALIDATION_STRINGENCY=LENIENT




## BQSR
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-Xmx30g
-Djava.io.tmpdir=/ifs/work/scratch/
-jar /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar
-T BaseRecalibrator
-I MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX.bam
-R /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
-knownSites /ifs/e63data/bergerm1/Resources/DMP/pubdata/dbSNP/VERSIONS/dbsnp_v137/dbsnp_137.b37.vcf
-knownSites /ifs/e63data/bergerm1/Resources/DMP/pubdata/mills-and-1000g/VERSIONS/v20131014/Mills_and_1000G_gold_standard.indels.b37.vcf
-rf BadCigar
-o MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_recalReport.grp
-nct 3




## PrintReads
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-Xmx4g
-Djava.io.tmpdir=/ifs/work/scratch/
-jar /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar
-T PrintReads
-I MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX.bam
-R /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
-baq RECALCULATE
-BQSR MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_recalReport.grp
-nct 8
-EOQ
-o MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.bam




## HsMetrics
/opt/common/CentOS_6/java/jdk1.7.0_75/bin/java
-Xmx4g
-jar /opt/common/CentOS_6/picard/picard-tools-1.96//CalculateHsMetrics.jar
I=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.bam
O=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.HSmetrics.txt
BI=/ifs/depot/resources/dmp/data/mskdata/interval-lists/VERSIONS/cv5/picard_baits.interval_list
TI=/ifs/depot/resources/dmp/data/mskdata/interval-lists/VERSIONS/cv5/picard_targets.interval_list
REFERENCE_SEQUENCE=/ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta 
PER_TARGET_COVERAGE=MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.target.covg
TMP_DIR=/ifs/work/scratch/
VALIDATION_STRINGENCY=LENIENT




## Genotype
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl
/home/patelju1/software/IMPACT-Pipeline-2016-05-06-MD-bq/bin/dmp_genotype_allele.pl
-fmv /ifs/depot/resources/dmp/data/mskdata/ref-vcfs/VERSIONS/cv1/cosmic.final.vcf
-bam /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.bam
-rf /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
-s /opt/common/CentOS_6/samtools/samtools-0.1.19/samtools
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2
-of MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR_mpileup.alleledepth
-mof MSK-L-035-bc-IGO-05500-DY-7_bc210_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.mpileup
-bi MSK-L-035-bc-IGO-05500-DY-7
-mmq 20
-mbq 20
-q sol
-b /opt/common/CentOS_6/bedtools/bedtools-2.17.0/
-bsub /common/lsf/9.1/linux2.6-glibc2.3-x86_64/bin/bsub




## Pileup
/opt/common/CentOS_6/samtools/samtools-0.1.19/samtools mpileup
-f /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
-l PR-pt12-BCN01-IGO-05500-DY-11_bc214_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR_intervals_sorted_merged.bed
-C 0
-A
-B
-Q 20
-q 20
-d 50000
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/PR-pt12-BCN01-IGO-05500-DY-11_bc214_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.bam
>
/home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/PR-pt12-BCN01-IGO-05500-DY-11_bc214_5500-DY-2_L000_mrg_cl_aln_srt_MD_IR_FX_BR.mpileup




## QC
/opt/common/CentOS_6/perl/perl-5.20.2/bin/perl
/home/patelju1/software/IMPACT-Pipeline-2016-05-06-MD-bq/bin/dmp_compile_qc_metrics.pl
-i /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/RecalibrationInputBams.list
-t /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2/title_file.txt
-am /ifs/e63data/bergerm1/Resources/Tools/AllMetrics/VERSIONS/v1.2/AllMetrics_v1.2.r
-cn /ifs/e63data/bergerm1/Resources/Tools/dmp-cnv/production/bin/copynumber_tm.batchdiff.R
-ncn /ifs/e63data/bergerm1/Resources/Tools/dmp-cnv/production/bin/copynumber_testclass.batchdiff.R
-ce /ifs/depot/resources/dmp/data/mskdata/interval-lists/VERSIONS/cv5/genelist.with_aa.interval_list
-gcb /ifs/depot/resources/dmp/data/mskdata/gc-bias/VERSIONS/cv5/all_GC150bp.txt
-snlo /ifs/e63data/bergerm1/Resources/DMP/pubdata/std-normal-loess/VERSIONS/cv5/CombinedStdNormals
-snlon /ifs/e63data/bergerm1/Resources/DMP/pubdata/std-normal-loess/VERSIONS/cv5/CombinedStdNormals
-gia /ifs/depot/resources/dmp/data/mskdata/interval-lists/VERSIONS/cv5/gene_intervals.list.annotated
-tia /ifs/depot/resources/dmp/data/mskdata/interval-lists/VERSIONS/cv5/tiling_intervals.list.annotated
-ln /ifs/e63data/bergerm1/Resources/Tools/dmp-cnv/production/bin/loessnormalize_nomapq.R
-o /home/patelju1/projects/Juber/HiSeq/run-5500-DY-2
-q sol -bsub /common/lsf/9.1/linux2.6-glibc2.3-x86_64/bin/bsub
-p /opt/common/CentOS_6/perl/perl-5.20.2/bin/perl
-rh /opt/common/CentOS_6/R/R-3.1.2/bin
-rl /opt/common/CentOS_6/R/R-3.1.2/lib64/R/library/
-ms /home/patelju1/software/IMPACT-Pipeline-2016-05-06-MD-bq/support-scripts//dmp_generate_metrics_report.pl
```