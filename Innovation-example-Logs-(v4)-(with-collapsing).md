```
(test10)  johnsoni@luna  ~/Innovation-Pipeline/test/workflows/innovation_pipeline  cwltool --outdir ~ ../../../workflows/innovation_pipeline.cwl inputs.yaml
```
```
/home/johnsoni/test10/bin/cwltool 1.0.20180306140409
Resolved '../../../workflows/innovation_pipeline.cwl' to 'file:///home/johnsoni/Innovation-Pipeline/workflows/innovation_pipeline.cwl'
Workflow checker warning:
../../../workflows/module-1.cwl:144:16: Source 'bai' of type ["null", "File"] is partially incompatible
../../../workflows/module-1.cwl:61:5:   with sink 'bai' of type "File"
Workflow checker warning:
../../../workflows/BQSR/bqsr_workflow.cwl:176:27: Source 'out_bais' of type ["null", "File"] is partially incompatible
../../../workflows/BQSR/bqsr_workflow.cwl:159:11:   with sink 'bais' of type "File"
Workflow checker warning:
../../../workflows/innovation_pipeline.cwl:73:3: Source 'fci__intervals' of type ["null", {"type": "array", "items": "string"}] is partially incompatible
../../../workflows/innovation_pipeline.cwl:253:7:   with sink 'fci__intervals' of type {"type": "array", "items": "string"}
[workflow innovation_pipeline.cwl] start
[step standard_bam_generation] start
[workflow standard_bam_generation] start
[step umi_clipping] start
```
```
[job umi_clipping] /scratch/tmpf9HQ3e$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.fastqprocessing.ProcessLoopUMIFastq \
    /scratch/tmpf9HQ3e/super_small_R1_001.fastq.gz \
    3 \
    .
[job umi_clipping] completed success
[step umi_clipping] completed success
```
```
[step module_1] start
[workflow module_1] start
[step trimgalore] start
[job trimgalore] /scratch/tmpHW4Uvr$ /opt/common/CentOS_6/perl/perl-5.20.2/bin/perl \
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
    /scratch/tmpddYmE8/stga7235c0a-878c-4b7a-a888-3f0b4f689a5e/super_small_R1_001.fastq.gz \
    /scratch/tmpddYmE8/stg7e12c14c-4a2b-4c50-b2b3-d445a7159d27/super_small_R2_001.fastq.gz
[job trimgalore] completed success
[step trimgalore] completed success
```
```
[step bwa_mem] start
[job bwa_mem] /scratch/tmpk3_HbU$ /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
    mem \
    -t \
    4 \
    -PM \
    -R \
    '@RG	ID:super_small	LB:3	SM:super_small	PL:Illumina	PU:bc405-bc405	CN:BergerLab_MSKCC' \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    /scratch/tmpZZtPQf/stgf3400dac-5895-45d4-aab1-1f7bbdb2fe4c/super_small_R1_001_cl.fastq.gz \
    /scratch/tmpZZtPQf/stgb3dffda9-e60c-4179-9130-fce2056deab0/super_small_R2_001_cl.fastq.gz > /scratch/tmpk3_HbU/super_small_001_cl_aln.sam
[M::main_mem] read 14 sequences (1701 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 7, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] skip orientation FR as there are not enough pairs
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::worker2@3] performed mate-SW for 0 reads
[M::worker2@1] performed mate-SW for 0 reads
[M::worker2@2] performed mate-SW for 0 reads
[M::worker2@0] performed mate-SW for 0 reads
[main] Version: 0.7.5a-r405
[main] CMD: /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa mem -t 4 -PM -R @RG	ID:super_small	LB:3	SM:super_small	PL:Illumina	PU:bc405-bc405	CN:BergerLab_MSKCC /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta /scratch/tmpZZtPQf/stgf3400dac-5895-45d4-aab1-1f7bbdb2fe4c/super_small_R1_001_cl.fastq.gz /scratch/tmpZZtPQf/stgb3dffda9-e60c-4179-9130-fce2056deab0/super_small_R2_001_cl.fastq.gz
[main] Real time: 62.517 sec; CPU: 17.130 sec
[job bwa_mem] completed success
[step bwa_mem] completed success
[step picard.AddOrReplaceReadGroups] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
```
```
[job picard.AddOrReplaceReadGroups] /scratch/tmpx65GtT$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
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
    I=/scratch/tmpDp7keI/stg58c02db2-96c7-475d-8f6e-6d4292355c9a/super_small_001_cl_aln.sam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
[Tue Apr 17 09:49:24 EDT 2018] net.sf.picard.sam.AddOrReplaceReadGroups INPUT=/scratch/tmpDp7keI/stg58c02db2-96c7-475d-8f6e-6d4292355c9a/super_small_001_cl_aln.sam OUTPUT=super_small_001_cl_aln_srt.bam SORT_ORDER=coordinate RGID=super_small RGLB=3 RGPL=Illumina RGPU=bc405-bc405 RGSM=super_small RGCN=BergerLab_MSKCC TMP_DIR=[/tmp] VALIDATION_STRINGENCY=LENIENT COMPRESSION_LEVEL=0 CREATE_INDEX=true    VERBOSITY=INFO QUIET=false MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false
[Tue Apr 17 09:49:24 EDT 2018] Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.7.0_75-b13; Picard version: 1.96(1510)
INFO	2018-04-17 09:49:24	AddOrReplaceReadGroups	Created read group ID=super_small PL=Illumina LB=3 SM=super_small

[Tue Apr 17 09:49:24 EDT 2018] net.sf.picard.sam.AddOrReplaceReadGroups done. Elapsed time: 0.00 minutes.
Runtime.totalMemory()=2058354688
[job picard.AddOrReplaceReadGroups] completed success
[step picard.AddOrReplaceReadGroups] completed success
```
```
[step picard.MarkDuplicates] start
[job picard.MarkDuplicates] /scratch/tmpujvdQz$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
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
    I=/scratch/tmp5wGKzs/stg5d2d2501-726d-4fef-adf5-05b065eaba22/super_small_001_cl_aln_srt.bam \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
[Tue Apr 17 09:49:25 EDT 2018] picard.sam.markduplicates.MarkDuplicates INPUT=[/scratch/tmp5wGKzs/stg5d2d2501-726d-4fef-adf5-05b065eaba22/super_small_001_cl_aln_srt.bam] OUTPUT=super_small_001_cl_aln_srt_MD.bam METRICS_FILE=super_small_001_cl_aln_srt.md_metrics ASSUME_SORTED=true DUPLICATE_SCORING_STRATEGY=SUM_OF_BASE_QUALITIES TMP_DIR=[/tmp] VALIDATION_STRINGENCY=LENIENT COMPRESSION_LEVEL=0 CREATE_INDEX=true    MAX_SEQUENCES_FOR_DISK_READ_ENDS_MAP=50000 MAX_FILE_HANDLES_FOR_READ_ENDS_MAP=8000 SORTING_COLLECTION_SIZE_RATIO=0.25 REMOVE_SEQUENCING_DUPLICATES=false TAGGING_POLICY=DontTag REMOVE_DUPLICATES=false PROGRAM_RECORD_ID=MarkDuplicates PROGRAM_GROUP_NAME=MarkDuplicates READ_NAME_REGEX=<optimized capture of last three ':' separated fields as numeric values> OPTICAL_DUPLICATE_PIXEL_DISTANCE=100 VERBOSITY=INFO QUIET=false MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false GA4GH_CLIENT_SECRETS=client_secrets.json
[Tue Apr 17 09:49:25 EDT 2018] Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13; Picard version: 2.8.1-SNAPSHOT
INFO	2018-04-17 09:49:25	MarkDuplicates	Start of doWork freeMemory: 2042578440; totalMemory: 2058354688; maxMemory: 3817865216
INFO	2018-04-17 09:49:25	MarkDuplicates	Reading input file and constructing read end information.
INFO	2018-04-17 09:49:25	MarkDuplicates	Will retain up to 14684096 data points before spilling to disk.
WARNING	2018-04-17 09:49:25	AbstractOpticalDuplicateFinderCommandLineProgram	A field field parsed out of a read name was expected to contain an integer and did not. Read name: K00217:101:HL5KNBBXX:7:7777:7777:7777:TCG+CGA. Cause: String 'TCG+CGA' did not start with a parsable number.
INFO	2018-04-17 09:49:25	MarkDuplicates	Read 14 records. 0 pairs never matched.
INFO	2018-04-17 09:49:27	MarkDuplicates	After buildSortedReadEndLists freeMemory: 1927578632; totalMemory: 2058354688; maxMemory: 3817865216
INFO	2018-04-17 09:49:27	MarkDuplicates	Will retain up to 119308288 duplicate indices before spilling to disk.
INFO	2018-04-17 09:49:37	MarkDuplicates	Traversing read pair information and detecting duplicates.
INFO	2018-04-17 09:49:37	MarkDuplicates	Traversing fragment information and detecting duplicates.
INFO	2018-04-17 09:49:37	MarkDuplicates	Sorting list of duplicate records.
INFO	2018-04-17 09:49:37	MarkDuplicates	After generateDuplicateIndexes freeMemory: 1091136136; totalMemory: 2058354688; maxMemory: 3817865216
INFO	2018-04-17 09:49:37	MarkDuplicates	Marking 8 records as duplicates.
INFO	2018-04-17 09:49:37	MarkDuplicates	Found 0 optical duplicate clusters.
INFO	2018-04-17 09:49:37	MarkDuplicates	Reads are assumed to be ordered by: coordinate
INFO	2018-04-17 09:49:37	MarkDuplicates	Before output close freeMemory: 2044454736; totalMemory: 2058354688; maxMemory: 3817865216
INFO	2018-04-17 09:49:37	MarkDuplicates	After output close freeMemory: 2044640200; totalMemory: 2058354688; maxMemory: 3817865216
[Tue Apr 17 09:49:37 EDT 2018] picard.sam.markduplicates.MarkDuplicates done. Elapsed time: 0.20 minutes.
Runtime.totalMemory()=2058354688
[job picard.MarkDuplicates] completed success
[step picard.MarkDuplicates] completed success
[workflow module_1] completed success
[step module_1] completed success
```
```
[step group_bams_by_patient_2] start
[step group_bams_by_patient_2] completed success
```
```
[step module_2] start
[workflow module_2] start
[step ABRA_workflow] start
[workflow ABRA_workflow] start
[step find_covered_intervals] start
[job find_covered_intervals] /scratch/tmpp5eXU8$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx20g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    FindCoveredIntervals \
    --input_file \
    /scratch/tmpf0JWS8/stg50396ddc-1212-48ce-868f-554a9567abfa/super_small_001_cl_aln_srt_MD.bam \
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
INFO  09:49:44,731 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:49:44,734 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22
INFO  09:49:44,734 HelpFormatter - Copyright (c) 2010 The Broad Institute
INFO  09:49:44,734 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk
INFO  09:49:44,738 HelpFormatter - Program Args: -T FindCoveredIntervals --input_file /scratch/tmpf0JWS8/stg50396ddc-1212-48ce-868f-554a9567abfa/super_small_001_cl_aln_srt_MD.bam --intervals 14 --read_filter FailsVendorQualityCheck --reference_sequence /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta --read_filter BadMate --read_filter UnmappedRead --read_filter BadCigar --coverage_threshold 20 --minBaseQuality 20 --minMappingQuality 20 --out super_small.fci.list
INFO  09:49:44,744 HelpFormatter - Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13.
INFO  09:49:44,744 HelpFormatter - Date/Time: 2018/04/17 09:49:44
INFO  09:49:44,745 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:49:44,745 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:49:45,301 GenomeAnalysisEngine - Strictness is SILENT
INFO  09:49:45,424 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 1000
INFO  09:49:45,433 SAMDataSource$SAMReaders - Initializing SAMRecords in serial
INFO  09:49:45,449 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.02
INFO  09:49:45,461 IntervalUtils - Processing 107349540 bp from intervals
INFO  09:49:45,568 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files
INFO  09:49:45,670 GenomeAnalysisEngine - Done preparing for traversal
INFO  09:49:45,670 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING]
INFO  09:49:45,671 ProgressMeter -                 |      processed |    time |         per 1M |           |   total | remaining
INFO  09:49:45,671 ProgressMeter -        Location | active regions | elapsed | active regions | completed | runtime |   runtime
INFO  09:50:15,951 ProgressMeter -     14:15912705              0.0    30.0 s           50.1 w       14.8%     3.4 m       2.9 m
INFO  09:50:45,954 ProgressMeter -     14:35032495              0.0    60.0 s           99.7 w       32.6%     3.1 m       2.1 m
INFO  09:51:15,956 ProgressMeter -     14:70947427              0.0    90.0 s          149.3 w       66.1%     2.3 m      46.0 s
INFO  09:51:24,708 FindCoveredIntervals - Found 0 intervals
INFO  09:51:24,713 ProgressMeter -            done      1.0734954E8    99.0 s            0.0 s      100.0%    99.0 s       0.0 s
INFO  09:51:24,713 ProgressMeter - Total runtime 99.04 secs, 1.65 min, 0.03 hours
INFO  09:51:24,714 MicroScheduler - 2 reads were filtered out during the traversal out of approximately 4 total reads (50.00%)
INFO  09:51:24,715 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter
INFO  09:51:24,716 MicroScheduler -   -> 0 reads (0.00% of total) failing BadMateFilter
INFO  09:51:24,716 MicroScheduler -   -> 2 reads (50.00% of total) failing DuplicateReadFilter
INFO  09:51:24,716 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter
INFO  09:51:24,717 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter
INFO  09:51:24,718 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter
INFO  09:51:24,718 MicroScheduler -   -> 0 reads (0.00% of total) failing NotPrimaryAlignmentFilter
INFO  09:51:24,718 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter
INFO  09:51:25,280 GATKRunReport - Uploaded run statistics report to AWS S3
[job find_covered_intervals] completed success
[step find_covered_intervals] completed success
```
```
[step list2bed] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job list2bed] /scratch/tmp7XjB83$ list2bed \
    --input_file \
    /scratch/tmpkMbMXw/stgc942ef96-d16b-4af9-a74a-a1427399eb9e/super_small.fci.list \
    --output_file \
    super_small.fci.bed.srt \
    --sort
Namespace(input_file='/scratch/tmpkMbMXw/stgc942ef96-d16b-4af9-a74a-a1427399eb9e/super_small.fci.list', output_file='super_small.fci.bed.srt', sort=True)
Sorting...
[job list2bed] completed success
[step list2bed] completed success
```
```
[step abra] start
[job abra] /scratch/tmpKCF8LN$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx60g \
    -Djava.io.tmpdir=/scratch \
    -jar \
    /home/johnsoni/vendor_tools/abra-0.92-SNAPSHOT-jar-with-dependencies.jar \
    --in \
    /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam \
    --kmer \
    43,53,63,83,93 \
    --mad \
    1000 \
    --out \
    super_small_001_cl_aln_srt_MD_IR.bam \
    --ref \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    --targets \
    /scratch/tmpuDkGWE/stg07c782dd-82d2-4cd4-9141-28783ac1de79/super_small.fci.bed.srt \
    --threads \
    12 \
    --working \
    /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_61397156
Starting 0.92 ...
input0: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
output0: super_small_001_cl_aln_srt_MD_IR.bam
regions: /scratch/tmpuDkGWE/stg07c782dd-82d2-4cd4-9141-28783ac1de79/super_small.fci.bed.srt
reference: /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
bwa index: /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
working dir: /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_61397156
num threads: 12
max unaligned reads: 50000000
kmer0: 43
kmer1: 53
kmer2: 63
kmer3: 83
kmer4: 93
minEdgeFrequency: 0
minNodeFrequncy: 2
minContigLength: -1
maxPotentialContigs: 5000
minBaseQuality: 60
minReadCandidateFraction: 0.01
maxAverageRegionDepth: 1000
minEdgeRatio: 0.02

rna: null
rna output: null
paired end: true
use intermediate bam: false
Java version: 1.8.0_31
hostname: luna.cbio.private
Loading native library from: /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_61397156/libAbra.so
Loading reference map:  /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
	Chromosome: 1 length: 249250621
	Chromosome: 2 length: 243199373
	Chromosome: 3 length: 198022430
	Chromosome: 4 length: 191154276
	Chromosome: 5 length: 180915260
	Chromosome: 6 length: 171115067
	Chromosome: 7 length: 159138663
	Chromosome: 8 length: 146364022
	Chromosome: 9 length: 141213431
	Chromosome: 10 length: 135534747
	Chromosome: 11 length: 135006516
	Chromosome: 12 length: 133851895
	Chromosome: 13 length: 115169878
	Chromosome: 14 length: 107349540
	Chromosome: 15 length: 102531392
	Chromosome: 16 length: 90354753
	Chromosome: 17 length: 81195210
	Chromosome: 18 length: 78077248
	Chromosome: 19 length: 59128983
	Chromosome: 20 length: 63025520
	Chromosome: 21 length: 48129895
	Chromosome: 22 length: 51304566
	Chromosome: X length: 155270560
	Chromosome: Y length: 59373566
	Chromosome: MT length: 16569
	Chromosome: GL000207.1 length: 4262
	Chromosome: GL000226.1 length: 15008
	Chromosome: GL000229.1 length: 19913
	Chromosome: GL000231.1 length: 27386
	Chromosome: GL000210.1 length: 27682
	Chromosome: GL000239.1 length: 33824
	Chromosome: GL000235.1 length: 34474
	Chromosome: GL000201.1 length: 36148
	Chromosome: GL000247.1 length: 36422
	Chromosome: GL000245.1 length: 36651
	Chromosome: GL000197.1 length: 37175
	Chromosome: GL000203.1 length: 37498
	Chromosome: GL000246.1 length: 38154
	Chromosome: GL000249.1 length: 38502
	Chromosome: GL000196.1 length: 38914
	Chromosome: GL000248.1 length: 39786
	Chromosome: GL000244.1 length: 39929
	Chromosome: GL000238.1 length: 39939
	Chromosome: GL000202.1 length: 40103
	Chromosome: GL000234.1 length: 40531
	Chromosome: GL000232.1 length: 40652
	Chromosome: GL000206.1 length: 41001
	Chromosome: GL000240.1 length: 41933
	Chromosome: GL000236.1 length: 41934
	Chromosome: GL000241.1 length: 42152
	Chromosome: GL000243.1 length: 43341
	Chromosome: GL000242.1 length: 43523
	Chromosome: GL000230.1 length: 43691
	Chromosome: GL000237.1 length: 45867
	Chromosome: GL000233.1 length: 45941
	Chromosome: GL000204.1 length: 81310
	Chromosome: GL000198.1 length: 90085
	Chromosome: GL000208.1 length: 92689
	Chromosome: GL000191.1 length: 106433
	Chromosome: GL000227.1 length: 128374
	Chromosome: GL000228.1 length: 129120
	Chromosome: GL000214.1 length: 137718
	Chromosome: GL000221.1 length: 155397
	Chromosome: GL000209.1 length: 159169
	Chromosome: GL000218.1 length: 161147
	Chromosome: GL000220.1 length: 161802
	Chromosome: GL000213.1 length: 164239
	Chromosome: GL000211.1 length: 166566
	Chromosome: GL000199.1 length: 169874
	Chromosome: GL000217.1 length: 172149
	Chromosome: GL000216.1 length: 172294
	Chromosome: GL000215.1 length: 172545
	Chromosome: GL000205.1 length: 174588
	Chromosome: GL000219.1 length: 179198
	Chromosome: GL000224.1 length: 179693
	Chromosome: GL000223.1 length: 180455
	Chromosome: GL000195.1 length: 182896
	Chromosome: GL000212.1 length: 186858
	Chromosome: GL000222.1 length: 186861
	Chromosome: GL000200.1 length: 187035
	Chromosome: GL000193.1 length: 189789
	Chromosome: GL000194.1 length: 191469
	Chromosome: GL000225.1 length: 211173
	Chromosome: GL000192.1 length: 547496
	Chromosome: NC_007605 length: 171823
Done loading ref map.  Elapsed secs: 158
Tue Apr 17 09:54:07 EDT 2018 : Reading Input SAM Header and identifying read length
Tue Apr 17 09:54:07 EDT 2018 : Identifying header and determining read length
Min insert length: 2147483403
Max insert length: 243
Tue Apr 17 09:54:07 EDT 2018 : Max read length is: 122
Tue Apr 17 09:54:07 EDT 2018 : Min contig length: 123
Tue Apr 17 09:54:07 EDT 2018 : Read length: 122
Tue Apr 17 09:54:07 EDT 2018 : Loading target regions
Collapsed regions from 1 to 1
Num regions: 1
1	963754	963902	0
Tue Apr 17 09:54:07 EDT 2018 : Iterating over regions
Tue Apr 17 09:54:07 EDT 2018 : Waiting for all threads to complete
Tue Apr 17 09:54:07 EDT 2018 : Processing region: 1_963754_963902
Tue Apr 17 09:54:07 EDT 2018 : Preprocessing original reads for alignment: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
Tue Apr 17 09:54:07 EDT 2018 : Preprocessing: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
sam: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
Elapsed_msecs_in_NativeAssembler	Region:	1_963754_963902	Length:	148	ReadCount:	0	Elapsed	26	Assembled	false	43
Tue Apr 17 09:54:08 EDT 2018 : Done Preprocessing: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
Tue Apr 17 09:54:08 EDT 2018 : Done preprocessing original reads for alignment: /scratch/tmpuDkGWE/stg74cf6c9e-efb7-4d2d-a8d5-6de4d2b21724/super_small_001_cl_aln_srt_MD.bam
Clock time in Assembly: 0
Tue Apr 17 09:54:08 EDT 2018 : WARNING!  No contigs assembled.  Just making a copy of input converting to/from SAM/BAM as appropriate.
Done.
Elapsed seconds: 159
[job abra] completed success
[step abra] completed success
```
```
[step parallel_fixmate] start
[workflow parallel_fixmate] start
[step picard_fixmate_information] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job picard_fixmate_information] /scratch/tmpR3F1yj$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx24g \
    -jar \
    /opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/scratch/tmp9DScTi/stgfe8708c0-d36d-4894-bd66-28d2716015aa/super_small_001_cl_aln_srt_MD_IR.bam \
    O=super_small_001_cl_aln_srt_MD_IR_FX.bam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
[Tue Apr 17 09:54:09 EDT 2018] net.sf.picard.sam.FixMateInformation INPUT=[/scratch/tmp9DScTi/stgfe8708c0-d36d-4894-bd66-28d2716015aa/super_small_001_cl_aln_srt_MD_IR.bam] OUTPUT=super_small_001_cl_aln_srt_MD_IR_FX.bam SORT_ORDER=coordinate TMP_DIR=[/tmp] VALIDATION_STRINGENCY=LENIENT COMPRESSION_LEVEL=0 CREATE_INDEX=true    VERBOSITY=INFO QUIET=false MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false
[Tue Apr 17 09:54:09 EDT 2018] Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13; Picard version: 1.96(1510)
INFO	2018-04-17 09:54:09	FixMateInformation	Sorting input into queryname order.
INFO	2018-04-17 09:54:09	FixMateInformation	Sorting by queryname complete.
INFO	2018-04-17 09:54:09	FixMateInformation	Output will be sorted by coordinate
INFO	2018-04-17 09:54:09	FixMateInformation	Traversing query name sorted records and fixing up mate pair information.
INFO	2018-04-17 09:54:09	FixMateInformation	Finished processing reads; re-sorting output file.
[Tue Apr 17 09:54:09 EDT 2018] net.sf.picard.sam.FixMateInformation done. Elapsed time: 0.00 minutes.
Runtime.totalMemory()=2058354688
[job picard_fixmate_information] completed success
[step picard_fixmate_information] completed success
[workflow parallel_fixmate] completed success
[step parallel_fixmate] completed success
[workflow ABRA_workflow] completed success
[step ABRA_workflow] completed success
```
```
[step BQSR_workflow] start
[workflow BQSR_workflow] start
[step parallel_bqsr] start
[workflow parallel_bqsr] start
[step bqsr] start
[job bqsr] /scratch/tmpWYf44N$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx30g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    BaseRecalibrator \
    -I \
    /scratch/tmpQhUpYD/stgee4d7a0a-3ad2-426a-9cd8-04886b0c2220/super_small_001_cl_aln_srt_MD_IR_FX.bam \
    -knownSites \
    /scratch/tmpQhUpYD/stg05361a5b-caf1-4185-8360-2c4d0a86a3f2/dbsnp_137.b37.vcf \
    -knownSites \
    /scratch/tmpQhUpYD/stg2a3452d2-69be-4de5-ab21-8e46fd96f492/Mills_and_1000G_gold_standard.indels.b37.vcf \
    -nct \
    3 \
    --out \
    recal.matrix \
    -R \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    -rf \
    BadCigar
INFO  09:54:15,469 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:15,472 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22
INFO  09:54:15,472 HelpFormatter - Copyright (c) 2010 The Broad Institute
INFO  09:54:15,472 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk
INFO  09:54:15,476 HelpFormatter - Program Args: -T BaseRecalibrator -I /scratch/tmpQhUpYD/stgee4d7a0a-3ad2-426a-9cd8-04886b0c2220/super_small_001_cl_aln_srt_MD_IR_FX.bam -knownSites /scratch/tmpQhUpYD/stg05361a5b-caf1-4185-8360-2c4d0a86a3f2/dbsnp_137.b37.vcf -knownSites /scratch/tmpQhUpYD/stg2a3452d2-69be-4de5-ab21-8e46fd96f492/Mills_and_1000G_gold_standard.indels.b37.vcf -nct 3 --out recal.matrix -R /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta -rf BadCigar
INFO  09:54:15,481 HelpFormatter - Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13.
INFO  09:54:15,481 HelpFormatter - Date/Time: 2018/04/17 09:54:15
INFO  09:54:15,482 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:15,482 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:15,933 GenomeAnalysisEngine - Strictness is SILENT
INFO  09:54:16,026 GenomeAnalysisEngine - Downsampling Settings: No downsampling
INFO  09:54:16,034 SAMDataSource$SAMReaders - Initializing SAMRecords in serial
INFO  09:54:16,050 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.02
INFO  09:54:16,279 MicroScheduler - Running the GATK in parallel mode with 3 total threads, 3 CPU thread(s) for each of 1 data thread(s), of 32 processors available on this machine
INFO  09:54:16,342 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files
INFO  09:54:16,347 GenomeAnalysisEngine - Done preparing for traversal
INFO  09:54:16,348 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING]
INFO  09:54:16,348 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining
INFO  09:54:16,348 ProgressMeter -        Location |     reads | elapsed |     reads | completed | runtime |   runtime
INFO  09:54:16,374 BaseRecalibrator - The covariates being used here:
INFO  09:54:16,375 BaseRecalibrator - 	ReadGroupCovariate
INFO  09:54:16,375 BaseRecalibrator - 	QualityScoreCovariate
INFO  09:54:16,375 BaseRecalibrator - 	ContextCovariate
INFO  09:54:16,375 ContextCovariate - 		Context sizes: base substitution model 2, indel substitution model 3
INFO  09:54:16,375 BaseRecalibrator - 	CycleCovariate
INFO  09:54:16,377 ReadShardBalancer$1 - Loading BAM index data
INFO  09:54:16,378 ReadShardBalancer$1 - Done loading BAM index data
INFO  09:54:16,551 BaseRecalibrator - Calculating quantized quality scores...
INFO  09:54:16,577 BaseRecalibrator - Writing recalibration report...
INFO  09:54:16,835 BaseRecalibrator - ...done!
INFO  09:54:16,835 BaseRecalibrator - BaseRecalibrator was able to recalibrate 6 reads
INFO  09:54:16,838 ProgressMeter -            done         6.0     0.0 s      22.6 h       77.8%     0.0 s       0.0 s
INFO  09:54:16,838 ProgressMeter - Total runtime 0.49 secs, 0.01 min, 0.00 hours
INFO  09:54:16,838 MicroScheduler - 8 reads were filtered out during the traversal out of approximately 14 total reads (57.14%)
INFO  09:54:16,839 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter
INFO  09:54:16,839 MicroScheduler -   -> 8 reads (57.14% of total) failing DuplicateReadFilter
INFO  09:54:16,839 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter
INFO  09:54:16,839 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter
INFO  09:54:16,839 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter
INFO  09:54:16,840 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityZeroFilter
INFO  09:54:16,840 MicroScheduler -   -> 0 reads (0.00% of total) failing NotPrimaryAlignmentFilter
INFO  09:54:16,840 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter
INFO  09:54:22,664 GATKRunReport - Uploaded run statistics report to AWS S3
[job bqsr] completed success
[step bqsr] completed success
[workflow parallel_bqsr] completed success
[step parallel_bqsr] completed success
```
```
[step parallel_printreads] start
[workflow parallel_printreads] start
[step gatk_print_reads] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job gatk_print_reads] /scratch/tmp0uDExq$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx4g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    PrintReads \
    --BQSR \
    /scratch/tmpioP6j0/stg07774de0-88dd-4bcc-9cdb-f7efeaf52125/recal.matrix \
    -EOQ \
    --baq \
    RECALCULATE \
    --input_file \
    /scratch/tmpioP6j0/stge3fd49fb-2498-4ff9-ab7f-47bd754341fe/super_small_001_cl_aln_srt_MD_IR_FX.bam \
    -nct \
    8 \
    --out \
    super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    --reference_sequence \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
INFO  09:54:27,685 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:27,688 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22
INFO  09:54:27,688 HelpFormatter - Copyright (c) 2010 The Broad Institute
INFO  09:54:27,688 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk
INFO  09:54:27,692 HelpFormatter - Program Args: -T PrintReads --BQSR /scratch/tmpioP6j0/stg07774de0-88dd-4bcc-9cdb-f7efeaf52125/recal.matrix -EOQ --baq RECALCULATE --input_file /scratch/tmpioP6j0/stge3fd49fb-2498-4ff9-ab7f-47bd754341fe/super_small_001_cl_aln_srt_MD_IR_FX.bam -nct 8 --out super_small_001_cl_aln_srt_MD_IR_FX_BR.bam --reference_sequence /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
INFO  09:54:27,696 HelpFormatter - Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13.
INFO  09:54:27,697 HelpFormatter - Date/Time: 2018/04/17 09:54:27
INFO  09:54:27,698 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:27,698 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:54:30,737 GenomeAnalysisEngine - Strictness is SILENT
INFO  09:54:30,944 ContextCovariate - 		Context sizes: base substitution model 2, indel substitution model 3
INFO  09:54:30,958 GenomeAnalysisEngine - Downsampling Settings: No downsampling
INFO  09:54:30,965 SAMDataSource$SAMReaders - Initializing SAMRecords in serial
INFO  09:54:30,980 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.02
INFO  09:54:31,001 MicroScheduler - Running the GATK in parallel mode with 8 total threads, 8 CPU thread(s) for each of 1 data thread(s), of 32 processors available on this machine
INFO  09:54:31,062 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files
INFO  09:54:31,067 GenomeAnalysisEngine - Done preparing for traversal
INFO  09:54:31,068 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING]
INFO  09:54:31,068 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining
INFO  09:54:31,068 ProgressMeter -        Location |     reads | elapsed |     reads | completed | runtime |   runtime
INFO  09:54:31,076 ReadShardBalancer$1 - Loading BAM index data
INFO  09:54:31,078 ReadShardBalancer$1 - Done loading BAM index data
INFO  09:54:31,288 Walker - [REDUCE RESULT] Traversal result is: org.broadinstitute.gatk.engine.io.stubs.SAMFileWriterStub@525b9df4
INFO  09:54:31,343 ProgressMeter -            done        14.0     0.0 s       5.4 h       77.8%     0.0 s       0.0 s
INFO  09:54:31,344 ProgressMeter - Total runtime 0.28 secs, 0.00 min, 0.00 hours
INFO  09:54:31,345 MicroScheduler - 0 reads were filtered out during the traversal out of approximately 14 total reads (0.00%)
INFO  09:54:31,345 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter
INFO  09:54:34,039 GATKRunReport - Uploaded run statistics report to AWS S3
[job gatk_print_reads] completed success
[step gatk_print_reads] completed success
[workflow parallel_printreads] completed success
[step parallel_printreads] completed success
[workflow BQSR_workflow] completed success
[step BQSR_workflow] completed success
```
```
[workflow module_2] completed success
[step module_2] completed success
[step flatten_array_bams_2] start
[step flatten_array_bams_2] completed success
[workflow standard_bam_generation] completed success
[step standard_bam_generation] completed success
```
```
[step waltz_standard] start
[workflow waltz_standard] start
[step count_reads] start
[job count_reads] /scratch/tmpUqtV2M$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms4g \
    -Xmx4g \
    -cp \
    /home/johnsoni/vendor_tools/Waltz-2.0.jar \
    org.mskcc.juber.waltz.countreads.CountReads \
    /scratch/tmphm_5TR/stga08c3ad3-c4ec-4666-be9b-ba9abaf27835/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    20 \
    /scratch/tmphm_5TR/stgb4350863-e278-4d9e-b64e-86497bb256b4/juber-hg19-gene-list.bed \
    /scratch/tmphm_5TR/stgfa297d05-536b-4751-8442-fb08eb2ac998/pan-cancer-panel.sorted.bed
Scanning super_small_001_cl_aln_srt_MD_IR_FX_BR.bam
Scanning entire super_small_001_cl_aln_srt_MD_IR_FX_BR.bam
Finished processing in 1 seconds.
[job count_reads] completed success
[step count_reads] completed success
[step pileup_metrics] start
[job pileup_metrics] /scratch/tmpviL6_T$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms4g \
    -Xmx4g \
    -cp \
    /home/johnsoni/vendor_tools/Waltz-2.0.jar \
    org.mskcc.juber.waltz.Waltz \
    PileupMetrics \
    20 \
    /scratch/tmp2uMbzW/stg2769872a-828b-42ea-af48-430bd090f4a2/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    /scratch/tmp2uMbzW/stg0d57f001-58f0-4417-8163-27b089d580c0/pan-cancer-panel.sorted.bed
Y:4993943-4994063	+	copynumber_chrYp-1
Y:9993489-9993609	+	copynumber_chrYp-2
Y:13600791-13600911	+	copynumber_chrYq-1
Y:13900314-13900434	+	copynumber_chrYq-2
X:451082-451201	+	FP_rs6645103
X:39930381-39930501	+	msi_Target156
X:44918169-44918289	+	msi_Target157
X:44935788-44935908	+	msi_Target158
...
...
...
21:42867549-42867669	+	msi_Target150
21:42867790-42867910	+	msi_Target151
22:18001183-18001303	+	copynumber_chr22q-1
22:18400626-18400746	+	copynumber_chr22q-2
22:21135703-21135823	+	FP_rs165583
22:29413941-29414061	+	FP_rs2347790
22:30051654-30051774	+	msi_Target152
22:41544972-41545092	+	msi_Target153
22:41550931-41551051	+	msi_Target154
22:41551062-41551181	+	msi_Target155
Processed 15 reads total in 5.107 seconds
15 valid reads
Program finished in 5.161 seconds

[job pileup_metrics] completed success
[step pileup_metrics] completed success
```
```
[step grouped_waltz_files] start
[step grouped_waltz_files] completed success
[workflow waltz_standard] completed success
[step waltz_standard] completed success
[step group_pileups] start
[step group_pileups] completed success
```
```
[step umi_collapsing] start
[workflow umi_collapsing] start
[step first_pass] start
[job first_pass] /scratch/tmpfmNpf4$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqFirstPass \
    /scratch/tmpedXBrq/stg04ec930a-bbfe-4a78-ace7-cb07666903d1/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    /scratch/tmpedXBrq/stgeb865753-a10e-4e2a-9ff4-7f1068f902f1/super_small_001_cl_aln_srt_MD_IR_FX_BR-pileup.txt \
    1 \
    30 \
    1 \
    3 \
    90 \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    .

Marianas Loop UMI First Pass
Processing super_small_001_cl_aln_srt_MD_IR_FX_BR.bam
SlidingWindowBamReader: 13:48936937
SlidingWindowBamReader: 14:68944359
SlidingWindowBamReader: 16:2112955
Total UMI Pairs: 7
Invalid Fragments: 0 (0.0)
Valid Fragments: 7
Reads on positive strand: 7
Reads on negative strand: 0
Fragments from positive strand: 5
Fragments from negative strand: 2
Finished processing in 0 seconds.
[job first_pass] completed success
[step first_pass] completed success
```
```
[step sort_by_mate_position] start
[job sort_by_mate_position] /scratch/tmpgphqFv$ /bin/sh \
    -c \
    'sort' -S 8G -k 6,6n -k 8,8n /scratch/tmpAx1Lvt/stg859fa7be-6220-49c5-a4e8-ea947f829b0c/first-pass.txt > first-pass.mate-position-sorted.txt
[job sort_by_mate_position] completed success
[step sort_by_mate_position] completed success
```
```
[step second_pass] start
[job second_pass] /scratch/tmpNwKNUZ$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.DuplexUMIBamToCollapsedFastqSecondPass \
    /scratch/tmp_34XGN/stge3c449b3-9e79-41bf-9875-211d86c47997/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam \
    /scratch/tmp_34XGN/stgbb636d36-bf5f-4d59-bd95-dc3fed7d6e04/super_small_001_cl_aln_srt_MD_IR_FX_BR-pileup.txt \
    1 \
    30 \
    1 \
    3 \
    90 \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    .
Marianas Loop UMI Second Pass
Processing /scratch/tmpNwKNUZ/./first-pass.mate-position-sorted.txt to produce fastqs
SlidingWindowBamReader: 13:48936937
SlidingWindowBamReader: 14:68944359
SlidingWindowBamReader: 16:2112955
Total UMI Pairs: 7
Invalid Fragments: 0 (0.0)
Valid Fragments: 7
Reads on positive strand: 0
Reads on negative strand: 7
Fragments from positive strand: 5
Fragments from negative strand: 2
Total first pass clusters: 3
Filtered out: 0 (0.0)
Good clusters: 3 (1.0)
Finished processing in 0 seconds.
[job second_pass] completed success
[step second_pass] completed success
```
```
[step gzip_fastq_1] start
[job gzip_fastq_1] /scratch/tmptPZRcb$ gzip \
    -c \
    /scratch/tmpP3sDIl/stg74cef53e-acd2-40ce-a305-fa08bc735c52/collapsed_R1_.fastq > /scratch/tmptPZRcb/collapsed_R1_.fastq.gz
[job gzip_fastq_1] completed success
[step gzip_fastq_1] completed success
[step gzip_fastq_2] start
[job gzip_fastq_2] /scratch/tmpZupUz9$ gzip \
    -c \
    /scratch/tmpTMSdwa/stg94c6dcb4-d00a-4407-b957-6a7298446087/collapsed_R2_.fastq > /scratch/tmpZupUz9/collapsed_R2_.fastq.gz
[job gzip_fastq_2] completed success
[step gzip_fastq_2] completed success
```
```
[step rename_fastq_1] start
[job rename_fastq_1] /scratch/tmpHcGymZ$ /bin/sh \
    -c \
    'mv' '/scratch/tmpV2NLft/stgd7401151-3e92-4f5e-a1d9-3052617664f4/collapsed_R1_.fastq.gz' 'super_small_001_cl_aln_srt_MD_IR_FX_BR_R1_.fastq.gz'
[job rename_fastq_1] completed success
[step rename_fastq_1] completed success
[step rename_fastq_2] start
[job rename_fastq_2] /scratch/tmpU2xz0F$ /bin/sh \
    -c \
    'mv' '/scratch/tmpIEwjNB/stgd23e8014-d9ff-46ac-b259-e7b29637b24c/collapsed_R2_.fastq.gz' 'super_small_001_cl_aln_srt_MD_IR_FX_BR_R2_.fastq.gz'
[job rename_fastq_2] completed success
[step rename_fastq_2] completed success
```
```
[step post_collapsing_realignment] start
[workflow post_collapsing_realignment] start
[step bwa_mem_2] start
[job bwa_mem_2] /scratch/tmpNkuWRN$ /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa \
    mem \
    -t \
    4 \
    -PM \
    -R \
    '@RG	ID:super_small	LB:3	SM:super_small	PL:Illumina	PU:bc405-bc405	CN:BergerLab_MSKCC' \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    /scratch/tmp8VlSFL/stgc3e64e69-a09c-4eca-8dd7-3f32ec2314d8/super_small_001_cl_aln_srt_MD_IR_FX_BR_R1_.fastq.gz \
    /scratch/tmp8VlSFL/stg60a919c4-506f-4289-ba1e-a0c4d17a58f3/super_small_001_cl_aln_srt_MD_IR_FX_BR_R2_.fastq.gz > /scratch/tmpNkuWRN/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln.sam
[M::main_mem] read 6 sequences (693 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 3, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] skip orientation FR as there are not enough pairs
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::worker2@0] performed mate-SW for 0 reads
[M::worker2@1] performed mate-SW for 0 reads
[M::worker2@2] performed mate-SW for 0 reads
[M::worker2@3] performed mate-SW for 0 reads
[main] Version: 0.7.5a-r405
[main] CMD: /opt/common/CentOS_6/bwa/bwa-0.7.5a/bwa mem -t 4 -PM -R @RG	ID:super_small	LB:3	SM:super_small	PL:Illumina	PU:bc405-bc405	CN:BergerLab_MSKCC /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta /scratch/tmp8VlSFL/stgc3e64e69-a09c-4eca-8dd7-3f32ec2314d8/super_small_001_cl_aln_srt_MD_IR_FX_BR_R1_.fastq.gz /scratch/tmp8VlSFL/stg60a919c4-506f-4289-ba1e-a0c4d17a58f3/super_small_001_cl_aln_srt_MD_IR_FX_BR_R2_.fastq.gz
[main] Real time: 57.260 sec; CPU: 13.146 sec
[job bwa_mem_2] completed success
[step bwa_mem_2] completed success
```
```
[step add_or_replace_read_groups] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job add_or_replace_read_groups] /scratch/tmp4vhHC3$ /opt/common/CentOS_6/java/jdk1.7.0_75/bin/java \
    -Xmx4g \
    -jar \
    /home/johnsoni/vendor_tools/AddOrReplaceReadGroups-1.96.jar \
    RGCN=BergerLab_MSKCC \
    RGID=super_small \
    RGLB=3 \
    O=super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam \
    RGPL=Illumina \
    RGPU=bc405-bc405 \
    RGSM=super_small \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/scratch/tmpaqAcWz/stg320ece86-a0ab-47bc-a4e8-fbf7c0b631c7/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln.sam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
[Tue Apr 17 09:55:55 EDT 2018] net.sf.picard.sam.AddOrReplaceReadGroups INPUT=/scratch/tmpaqAcWz/stg320ece86-a0ab-47bc-a4e8-fbf7c0b631c7/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln.sam OUTPUT=super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam SORT_ORDER=coordinate RGID=super_small RGLB=3 RGPL=Illumina RGPU=bc405-bc405 RGSM=super_small RGCN=BergerLab_MSKCC TMP_DIR=[/tmp] VALIDATION_STRINGENCY=LENIENT COMPRESSION_LEVEL=0 CREATE_INDEX=true    VERBOSITY=INFO QUIET=false MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false
[Tue Apr 17 09:55:55 EDT 2018] Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.7.0_75-b13; Picard version: 1.96(1510)
INFO	2018-04-17 09:55:55	AddOrReplaceReadGroups	Created read group ID=super_small PL=Illumina LB=3 SM=super_small

[Tue Apr 17 09:55:55 EDT 2018] net.sf.picard.sam.AddOrReplaceReadGroups done. Elapsed time: 0.00 minutes.
Runtime.totalMemory()=2058354688
[job add_or_replace_read_groups] completed success
[step add_or_replace_read_groups] completed success
[workflow post_collapsing_realignment] completed success
[step post_collapsing_realignment] completed success
[workflow umi_collapsing] completed success
[step umi_collapsing] completed success
```
```
[step group_bams_by_patient] start
[step group_bams_by_patient] completed success
```
```
[step abra_workflow] start
[workflow abra_workflow] start
[step find_covered_intervals_2] start
[job find_covered_intervals_2] /scratch/tmpRgtF17$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx20g \
    -Djava.io.tmpdir=/tmp \
    -jar \
    /opt/common/CentOS_6/gatk/GenomeAnalysisTK-3.3-0/GenomeAnalysisTK.jar \
    -T \
    FindCoveredIntervals \
    --input_file \
    /scratch/tmpTlA8vP/stgc74af7a0-ea38-4279-8007-b0fafc5045b6/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam \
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
INFO  09:56:05,078 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:56:05,081 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22
INFO  09:56:05,081 HelpFormatter - Copyright (c) 2010 The Broad Institute
INFO  09:56:05,081 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk
INFO  09:56:05,085 HelpFormatter - Program Args: -T FindCoveredIntervals --input_file /scratch/tmpTlA8vP/stgc74af7a0-ea38-4279-8007-b0fafc5045b6/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam --intervals 14 --read_filter FailsVendorQualityCheck --reference_sequence /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta --read_filter BadMate --read_filter UnmappedRead --read_filter BadCigar --coverage_threshold 20 --minBaseQuality 20 --minMappingQuality 20 --out super_small.fci.list
INFO  09:56:05,094 HelpFormatter - Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13.
INFO  09:56:05,094 HelpFormatter - Date/Time: 2018/04/17 09:56:05
INFO  09:56:05,095 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:56:05,095 HelpFormatter - --------------------------------------------------------------------------------
INFO  09:56:06,377 GenomeAnalysisEngine - Strictness is SILENT
INFO  09:56:06,471 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 1000
INFO  09:56:06,480 SAMDataSource$SAMReaders - Initializing SAMRecords in serial
INFO  09:56:06,495 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.01
INFO  09:56:06,508 IntervalUtils - Processing 107349540 bp from intervals
INFO  09:56:06,582 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files
INFO  09:56:06,685 GenomeAnalysisEngine - Done preparing for traversal
INFO  09:56:06,685 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING]
INFO  09:56:06,686 ProgressMeter -                 |      processed |    time |         per 1M |           |   total | remaining
INFO  09:56:06,686 ProgressMeter -        Location | active regions | elapsed | active regions | completed | runtime |   runtime
INFO  09:56:37,375 ProgressMeter -     14:18299241              0.0    30.0 s           50.7 w       17.0%     2.9 m       2.4 m
INFO  09:57:07,788 ProgressMeter -     14:36617856              0.0    61.0 s          101.0 w       34.1%     3.0 m     117.0 s
INFO  09:57:37,790 ProgressMeter -     14:73185428              0.0    91.0 s          150.6 w       68.2%     2.2 m      42.0 s
INFO  09:57:47,192 FindCoveredIntervals - Found 0 intervals
INFO  09:57:47,195 ProgressMeter -            done      1.0734954E8   100.0 s            0.0 s      100.0%   100.0 s       0.0 s
INFO  09:57:47,195 ProgressMeter - Total runtime 100.51 secs, 1.68 min, 0.03 hours
INFO  09:57:47,195 MicroScheduler - 0 reads were filtered out during the traversal out of approximately 2 total reads (0.00%)
INFO  09:57:47,196 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter
INFO  09:57:47,196 MicroScheduler -   -> 0 reads (0.00% of total) failing BadMateFilter
INFO  09:57:47,196 MicroScheduler -   -> 0 reads (0.00% of total) failing DuplicateReadFilter
INFO  09:57:47,196 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter
INFO  09:57:47,197 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter
INFO  09:57:47,197 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter
INFO  09:57:47,198 MicroScheduler -   -> 0 reads (0.00% of total) failing NotPrimaryAlignmentFilter
INFO  09:57:47,198 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter
INFO  09:57:47,740 GATKRunReport - Uploaded run statistics report to AWS S3
[job find_covered_intervals_2] completed success
[step find_covered_intervals_2] completed success
```
```
[step list2bed_2] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job list2bed_2] /scratch/tmptJts4Z$ list2bed \
    --input_file \
    /scratch/tmp3UrLNC/stg8169f986-65e6-455a-b03b-81c43349e893/super_small.fci.list \
    --output_file \
    super_small.fci.bed.srt \
    --sort
Namespace(input_file='/scratch/tmp3UrLNC/stg8169f986-65e6-455a-b03b-81c43349e893/super_small.fci.list', output_file='super_small.fci.bed.srt', sort=True)
Sorting...
[job list2bed_2] completed success
[step list2bed_2] completed success
```
```
[step abra_2] start
[job abra_2] /scratch/tmpKy_YFr$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx60g \
    -Djava.io.tmpdir=/scratch \
    -jar \
    /home/johnsoni/vendor_tools/abra-0.92-SNAPSHOT-jar-with-dependencies.jar \
    --in \
    /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam \
    --kmer \
    43,53,63,83,93 \
    --mad \
    1000 \
    --out \
    super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR.bam \
    --ref \
    /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta \
    --targets \
    /scratch/tmpNX4jmZ/stg0b2fbbbb-71fe-4258-9cf5-0c2194b5871c/super_small.fci.bed.srt \
    --threads \
    12 \
    --working \
    /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_17910031
Starting 0.92 ...
input0: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
output0: super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR.bam
regions: /scratch/tmpNX4jmZ/stg0b2fbbbb-71fe-4258-9cf5-0c2194b5871c/super_small.fci.bed.srt
reference: /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
bwa index: /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
working dir: /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_17910031
num threads: 12
max unaligned reads: 50000000
kmer0: 43
kmer1: 53
kmer2: 63
kmer3: 83
kmer4: 93
minEdgeFrequency: 0
minNodeFrequncy: 2
minContigLength: -1
maxPotentialContigs: 5000
minBaseQuality: 60
minReadCandidateFraction: 0.01
maxAverageRegionDepth: 1000
minEdgeRatio: 0.02

rna: null
rna output: null
paired end: true
use intermediate bam: false
Java version: 1.8.0_31
hostname: luna.cbio.private
Loading native library from: /ifs/work/bergerm1/Innovation/sandbox/ian/abra_scratch__test__super_small_17910031/libAbra.so
Loading reference map:  /ifs/depot/resources/dmp/data/pubdata/hg-fasta/VERSIONS/hg19/Homo_sapiens_assembly19.fasta
	Chromosome: 1 length: 249250621
	Chromosome: 2 length: 243199373
	Chromosome: 3 length: 198022430
	Chromosome: 4 length: 191154276
	Chromosome: 5 length: 180915260
	Chromosome: 6 length: 171115067
	Chromosome: 7 length: 159138663
	Chromosome: 8 length: 146364022
	Chromosome: 9 length: 141213431
	Chromosome: 10 length: 135534747
	Chromosome: 11 length: 135006516
	Chromosome: 12 length: 133851895
	Chromosome: 13 length: 115169878
	Chromosome: 14 length: 107349540
	Chromosome: 15 length: 102531392
	Chromosome: 16 length: 90354753
	Chromosome: 17 length: 81195210
	Chromosome: 18 length: 78077248
	Chromosome: 19 length: 59128983
	Chromosome: 20 length: 63025520
	Chromosome: 21 length: 48129895
	Chromosome: 22 length: 51304566
	Chromosome: X length: 155270560
	Chromosome: Y length: 59373566
	Chromosome: MT length: 16569
	Chromosome: GL000207.1 length: 4262
	Chromosome: GL000226.1 length: 15008
	Chromosome: GL000229.1 length: 19913
	Chromosome: GL000231.1 length: 27386
	Chromosome: GL000210.1 length: 27682
	Chromosome: GL000239.1 length: 33824
	Chromosome: GL000235.1 length: 34474
	Chromosome: GL000201.1 length: 36148
	Chromosome: GL000247.1 length: 36422
	Chromosome: GL000245.1 length: 36651
	Chromosome: GL000197.1 length: 37175
	Chromosome: GL000203.1 length: 37498
	Chromosome: GL000246.1 length: 38154
	Chromosome: GL000249.1 length: 38502
	Chromosome: GL000196.1 length: 38914
	Chromosome: GL000248.1 length: 39786
	Chromosome: GL000244.1 length: 39929
	Chromosome: GL000238.1 length: 39939
	Chromosome: GL000202.1 length: 40103
	Chromosome: GL000234.1 length: 40531
	Chromosome: GL000232.1 length: 40652
	Chromosome: GL000206.1 length: 41001
	Chromosome: GL000240.1 length: 41933
	Chromosome: GL000236.1 length: 41934
	Chromosome: GL000241.1 length: 42152
	Chromosome: GL000243.1 length: 43341
	Chromosome: GL000242.1 length: 43523
	Chromosome: GL000230.1 length: 43691
	Chromosome: GL000237.1 length: 45867
	Chromosome: GL000233.1 length: 45941
	Chromosome: GL000204.1 length: 81310
	Chromosome: GL000198.1 length: 90085
	Chromosome: GL000208.1 length: 92689
	Chromosome: GL000191.1 length: 106433
	Chromosome: GL000227.1 length: 128374
	Chromosome: GL000228.1 length: 129120
	Chromosome: GL000214.1 length: 137718
	Chromosome: GL000221.1 length: 155397
	Chromosome: GL000209.1 length: 159169
	Chromosome: GL000218.1 length: 161147
	Chromosome: GL000220.1 length: 161802
	Chromosome: GL000213.1 length: 164239
	Chromosome: GL000211.1 length: 166566
	Chromosome: GL000199.1 length: 169874
	Chromosome: GL000217.1 length: 172149
	Chromosome: GL000216.1 length: 172294
	Chromosome: GL000215.1 length: 172545
	Chromosome: GL000205.1 length: 174588
	Chromosome: GL000219.1 length: 179198
	Chromosome: GL000224.1 length: 179693
	Chromosome: GL000223.1 length: 180455
	Chromosome: GL000195.1 length: 182896
	Chromosome: GL000212.1 length: 186858
	Chromosome: GL000222.1 length: 186861
	Chromosome: GL000200.1 length: 187035
	Chromosome: GL000193.1 length: 189789
	Chromosome: GL000194.1 length: 191469
	Chromosome: GL000225.1 length: 211173
	Chromosome: GL000192.1 length: 547496
	Chromosome: NC_007605 length: 171823
Done loading ref map.  Elapsed secs: 162
Tue Apr 17 10:00:33 EDT 2018 : Reading Input SAM Header and identifying read length
Tue Apr 17 10:00:33 EDT 2018 : Identifying header and determining read length
Min insert length: 2147483415
Max insert length: 231
Tue Apr 17 10:00:33 EDT 2018 : Max read length is: 116
Tue Apr 17 10:00:33 EDT 2018 : Min contig length: 117
Tue Apr 17 10:00:33 EDT 2018 : Read length: 116
Tue Apr 17 10:00:33 EDT 2018 : Loading target regions
Collapsed regions from 1 to 1
Num regions: 1
1	963754	963902	0
Tue Apr 17 10:00:33 EDT 2018 : Iterating over regions
Tue Apr 17 10:00:33 EDT 2018 : Waiting for all threads to complete
Tue Apr 17 10:00:33 EDT 2018 : Preprocessing original reads for alignment: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
Tue Apr 17 10:00:33 EDT 2018 : Processing region: 1_963754_963902
Tue Apr 17 10:00:33 EDT 2018 : Preprocessing: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
sam: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
Tue Apr 17 10:00:33 EDT 2018 : Done Preprocessing: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
Tue Apr 17 10:00:33 EDT 2018 : Done preprocessing original reads for alignment: /scratch/tmpNX4jmZ/stg1620c3bd-a39d-44b3-ad4d-6a523b81ff17/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt.bam
Elapsed_msecs_in_NativeAssembler	Region:	1_963754_963902	Length:	148	ReadCount:	0	Elapsed	29	Assembled	false	43
Clock time in Assembly: 0
Tue Apr 17 10:00:33 EDT 2018 : WARNING!  No contigs assembled.  Just making a copy of input converting to/from SAM/BAM as appropriate.
Done.
Elapsed seconds: 163
[job abra_2] completed success
[step abra_2] completed success
```
```
[step parallel_fixmate_2] start
[workflow parallel_fixmate_2] start
[step picard_fixmate_information_2] start
unrecognized extension field `http://commonwl.org/cwltool#generation`.  Did you include a $schemas section?
foreign properties set([])
[job picard_fixmate_information_2] /scratch/tmpangNSY$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -Xmx24g \
    -jar \
    /opt/common/CentOS_6/picard/picard-tools-1.96/FixMateInformation.jar \
    COMPRESSION_LEVEL=0 \
    CREATE_INDEX=true \
    I=/scratch/tmp2mEb1T/stga8f66baa-714d-4ea1-ad6d-f47f2f2fc7bc/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR.bam \
    O=super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam \
    SO=coordinate \
    TMP_DIR=/tmp \
    VALIDATION_STRINGENCY=LENIENT
[Tue Apr 17 10:00:34 EDT 2018] net.sf.picard.sam.FixMateInformation INPUT=[/scratch/tmp2mEb1T/stga8f66baa-714d-4ea1-ad6d-f47f2f2fc7bc/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR.bam] OUTPUT=super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam SORT_ORDER=coordinate TMP_DIR=[/tmp] VALIDATION_STRINGENCY=LENIENT COMPRESSION_LEVEL=0 CREATE_INDEX=true    VERBOSITY=INFO QUIET=false MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false
[Tue Apr 17 10:00:34 EDT 2018] Executing as johnsoni@luna.cbio.private on Linux 2.6.32-696.3.2.el6.x86_64 amd64; Java HotSpot(TM) 64-Bit Server VM 1.8.0_31-b13; Picard version: 1.96(1510)
INFO	2018-04-17 10:00:34	FixMateInformation	Sorting input into queryname order.
INFO	2018-04-17 10:00:34	FixMateInformation	Sorting by queryname complete.
INFO	2018-04-17 10:00:34	FixMateInformation	Output will be sorted by coordinate
INFO	2018-04-17 10:00:34	FixMateInformation	Traversing query name sorted records and fixing up mate pair information.
INFO	2018-04-17 10:00:34	FixMateInformation	Finished processing reads; re-sorting output file.
[Tue Apr 17 10:00:34 EDT 2018] net.sf.picard.sam.FixMateInformation done. Elapsed time: 0.00 minutes.
Runtime.totalMemory()=2058354688
[job picard_fixmate_information_2] completed success
[step picard_fixmate_information_2] completed success
[workflow parallel_fixmate_2] completed success
[step parallel_fixmate_2] completed success
[workflow abra_workflow] completed success
[step abra_workflow] completed success
```
```
[step flatten_array_bams] start
[step flatten_array_bams] completed success
```
```
[step separate_bams] start
[job separate_bams] /scratch/tmpAcobsG$ /opt/common/CentOS_6/java/jdk1.8.0_31/bin/java \
    -server \
    -Xms8g \
    -Xmx8g \
    -cp \
    /home/johnsoni/vendor_tools/Marianas-1.5.jar \
    org.mskcc.marianas.umi.duplex.postprocessing.SeparateBams \
    /scratch/tmpaCFjit/stg30156c73-ad11-4eb7-b408-694a893dbacf/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam
[job separate_bams] completed success
[step separate_bams] completed success
[workflow innovation_pipeline.cwl] completed success
```
```
{
    "standard_bams": [
        {
            "checksum": "sha1$f51d687de04f72ca73b7a89fd00e8e2abd420f39",
            "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR.bam",
            "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam",
            "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR.bam",
            "secondaryFiles": [
                {
                    "checksum": "sha1$1613df4e5006c211f004312cc2cebb7bea2a92f3",
                    "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR.bai",
                    "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR.bai",
                    "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR.bai",
                    "class": "File",
                    "size": 59488
                }
            ],
            "class": "File",
            "size": 3035
        }
    ],
    "simplex_duplex_bams": [
        {
            "checksum": "sha1$524cc7ceec580cc40f748f59d4deb4da2ed5fca2",
            "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-simplex-duplex.bam",
            "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-simplex-duplex.bam",
            "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-simplex-duplex.bam",
            "class": "File",
            "size": 1639
        }
    ],
    "unfiltered_bams": [
        {
            "checksum": "sha1$10df5f7e703c7f6fc15cb21e2cc7735dbbd9d6c7",
            "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam",
            "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam",
            "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bam",
            "secondaryFiles": [
                {
                    "checksum": "sha1$a574acd61872a7eb32c9da35bc1dd73e48cf7aaf",
                    "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bai",
                    "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bai",
                    "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX.bai",
                    "class": "File",
                    "size": 59488
                }
            ],
            "class": "File",
            "size": 5538
        }
    ],
    "duplex_bams": [
        {
            "checksum": "sha1$524cc7ceec580cc40f748f59d4deb4da2ed5fca2",
            "basename": "super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam",
            "location": "file:///home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam",
            "path": "/home/johnsoni/super_small_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam",
            "class": "File",
            "size": 1639
        }
    ]
}
Final process status is success
```