### Creating test data for Innovation-Pipeline v0.0.0

In addition to the [manually generated test data](https://github.com/mskcc/Innovation-Pipeline/blob/master/test/test_data/umi/umi_R1_001.fastq.md), we would like to subset a real Bam for test purposes, but we cannot simply select random reads from the original fastqs, as there might not be enough coverage to prevent errors and provide meaningful / understandable qc results. Here are the steps for reverse-engineering a pair of UMI-tagged fastqs, after having mapped the _R1_ and _R2_ fastqs to a Bam, and subsetting to a specific region from the Bedfile for which we know there is adequate coverage:

Copy our chosen fastq test data
```
cp ~/source_of_fastqs/* .
```

```
R1Fastq=/fastq_R1_001.fastq.gz
barcode=`gunzip -c $R1Fastq | head -1 | awk '{split($0, a, ":"); print a[length(a)]}'`
```

Clip the reads
```
cmo_process_loop_umi_fastq --fastq1 $R1Fastq --umi_length 3 --output_project_folder .
```

New clipped fastqs are in a folder in the current dir, you need to cd to that folder to use them

Clip, Align, Sort/Make Bam, Mark Duplicates, Fix Mate Information
```
~/software/bin/juber-fastq-to-bam.sh clipped_fastq yes
```

Sort the Bam
```
samtools sort sample.bam > sample_sorted.bam
```

Index the Bam
```
samtools index ./sample.bam
```

Check our bed file for a region to extract
```
head ~/resources/pan-cancer-panel.bed
```

Subset to that region (todo - fulcrum? doesn't like colons)
```
samtools view -h sample.bam chr14:105258897-105259017 > sample_sorted--subset:14:105258897-105259017.bam
```

Subset to just the mapped reads
```
samtools view -b -F 4 sample_sorted--subset:14:105258897-105259017.bam > sample_sorted--subset:14:105258897-105259017_mapped.bam
```

Subset to just the paired reads
```
samtools view -b -f 1 sample_sorted--subset:14:105258897-105259017.bam > sample_sorted--subset:14:105258897-105259017_mapped_paired.bam
```

Sort again (by query(-n)ame)
```
samtools sort -n sample_sorted--subset:14:105258897-105259017_mapped_paired.bam > sample_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
```

Convert to fastqs
```
samtools fastq -1 reverted_R1.fastq.gz -2 reverted_R2.fastq.gz sample_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
```

Add the UMIs back into the reads and remove them from read names
```
python reverse_clip.py /ifs/work/bergerm1/Innovation/sandbox/ian/test-fastqs--new/test-fastqs--clipped--2/reverted_R1.fastq.gz
```

```
gzip reverted_R1_clipping-reversed.fastq
gzip reverted_R2_clipping-reversed.fastq
```

### Here are what the intermediate files should look like at each step during the process:

Original fastqs and samplesheet
```
SampleSheet.csv
sample_R1_001.fastq.gz
sample_R2_001.fastq.gz
```

After clipping with Marianas
```
composite-umi-frequencies.txt
info.txt
SampleSheet.csv
umi-frequencies.txt
```

After trimming with Trimgalore
```
sample_R1_001_cl.fastq.gz
sample_R1_001_cl.stats
sample_R1_001.fastq.gz

sample_R2_001_cl.fastq.gz
sample_R2_001_cl.stats
sample_R2_001.fastq.gz
```

After mapping with BWA mem
```
sample.sam
```

After comverting to bam with samtools view -S -b _ > _
```
sample.bam
```

After sorting with samtools sort
```
sample_sorted.bam
```

After indexing with samtools index
```
sample_sorted.bam.bai
```

After subsetting with samtools view -h & bed file
```
sample_sorted--subset:14:105258897-105259017.bam
```

After subsetting to only mapped reads with samtools view -b -F 4
```
sample_sorted--subset:14:105258897-105259017_mapped.bam
```

After subsetting to only mapped & paired reads with samtools view -b -f 1
```
sample_sorted--subset:14:105258897-105259017_mapped_paired.bam
```

After sorting again with samtools sort
```
sample_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
```

After converting back to fastqs with samtools fastq
```
reverted_R1.fastq.gz
reverted_R2.fastq.gz
```

After python reverse_clip.py
```
reverted_R1_clipping-reversed.fastq.gz
reverted_R2_clipping-reversed.fastq.gz
```


