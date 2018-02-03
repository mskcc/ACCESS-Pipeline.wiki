### Creating test data for Innovation-Pipeline v0.0.0

We would like to subset a Bam for test purposes, but we cannot simply select random reads from the original fastqs, as there might not be enough coverage to produce any meaningful results. Here are the steps for reverse-engineering a pair of UMI-tagged fastqs, after having mapped the _R1_ and _R2_ fastqs to a Bam, and subsetting to a specific region from the Bedfile for which we know there is adequate coverage:

Copy our chosen fastq test data
```
cp ~/Innovation/CMO_fastq_raw_data_2015.12.21/JAX_0116_BHM7N7BBXX_A1/Project_05500_EF/Sample_ZS-msi-4506-pl-T01_IGO_05500_EF_41/* .
```


```
R1Fastq=/home/johnsoni/roslin/setup/examples/innovation/test-fastqs--new/ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R1_001.fastq.gz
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
samtools sort ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41.bam > ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted.bam
```

Index the Bam
```
samtools index ./ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41.bam
```

Check our bed file for a region to extract
```
head ~/resources/pan-cancer-panel.bed
```

Subset to that region (todo - fulcrum? doesn't like colons)
```
samtools view -h ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted.bam chr14:105258897-105259017 > ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017.bam
```

Subset to just the mapped reads
```
samtools view -b -F 4 ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017.bam > ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped.bam
```

Subset to just the paired reads
```
samtools view -b -f 1 ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017.bam > ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired.bam
```

Sort again (by query(-n)ame)
```
samtools sort -n ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired.bam > ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
```

Convert to fastqs
```
samtools fastq -1 reverted_R1.fastq.gz -2 reverted_R2.fastq.gz ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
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
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R1_001.fastq.gz
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R2_001.fastq.gz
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
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R1_001_cl.fastq.gz
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R1_001_cl.stats
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R1_001.fastq.gz

ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R2_001_cl.fastq.gz
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R2_001_cl.stats
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_R2_001.fastq.gz
```

After mapping with BWA mem
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41.sam
```

After comverting to bam with samtools view -S -b _ > _
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41.bam
```

After sorting with samtools sort
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted.bam
```

After indexing with samtools index
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted.bam.bai
```

After subsetting with samtools view -h & bed file
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017.bam
```

After subsetting to only mapped reads with samtools view -b -F 4
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped.bam
```

After subsetting to only mapped & paired reads with samtools view -b -f 1
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired.bam
```

After sorting again with samtools sort
```
ZS-msi-4506-pl-T01_IGO_05500_EF_41_S41_sorted--subset:14:105258897-105259017_mapped_paired_sorted.bam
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


