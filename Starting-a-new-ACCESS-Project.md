Results for all 5 ACCESS workflows can be generated using the following steps.

### 0. Activate pipeline conda environment
```
conda activate ACCESS_1.3.26
```

Note: If on Juno, but not using accessbot user, two steps are required instead of one:
```
source /home/accessbot/miniconda3/bin/activate
conda activate ACCESS_1.3.26
```

### 1. Create a new ACCESS project directory structure

```
create_access_project \
  -p Project_12345_AA \
  -o /output_location
```

Note: currently this script has a strict requirement for the Project ID format, of the word "Project" followed by a 5-digit IGO ID, followed by a two character ID:

`Project_\d{5}_.{1,2}`

Once this command is complete, you will have five subfolders in which to generate inputs for the 5 different workflows. Use these folders to generate inputs in steps #2 and #3 below:
```
/Project_12345_AA
  /bam_qc
  /copy_number_variants
  /microsatellite_instability
  /small_variants
  /structural_variants
```

### 2. Create inputs files for collapsing workflow

```
create_title_file_from_manifest \
  -i sample_manifest.xlsx \
  -o title_file.txt

create_inputs_from_title_file \
  -i title_file.txt \
  -d /fastq/sample/folder \
  -p Project_ID \
  -o collapsing_inputs.yaml
```

### 3. Create inputs for downstream workflows

Once the collapsing has completed, the subsequent inputs can be generated for the remaining pipelines.

Note: Detailed descriptions for these commands can be found in the following pages:

https://github.com/mskcc/ACCESS-Pipeline/wiki/Quickstart

https://github.com/mskcc/ACCESS-Pipeline/wiki/Running-the-ACCESS-snps_and_indels.cwl-workflow

https://github.com/mskcc/ACCESS-Pipeline/wiki/Running-the-CNV-and-MSI-workflows

https://github.com/mskcc/ACCESS-Pipeline/wiki/Running-the-SV-workflow

##### a. CNV pipeline
```
generate_copynumber_inputs \
  -o inputs_cnv.yaml \
  -t cnv_title_file.txt \
  -tb /path/to/unfiltered_bams \
  -p Project_ID \
  -td /scratch \
  -od `pwd` \
  -alone
```

##### b. MSI pipeline
```
generate_msi_inputs \
  -td /scratch \
  -alone \
  -o msi_inputs.yaml \
  -p Project_ID \
  -sb /path/to/standard_bams \
  -od `pwd`
```

##### c. Small Variants pipeline

Note: Please see the following page for detailed arguments choices and descriptions:

https://github.com/mskcc/ACCESS-Pipeline/wiki/Running-the-ACCESS-snps_and_indels.cwl-workflow

```
generate_access_variants_inputs_cmo \
  -o vc_inputs.yaml \
  -pn Project_ID \
  -dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
  -tb /home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/duplex \
  -sb /home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/simplex \
  -cbd /home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/duplex \
  -cbs /home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/simplex 
```

##### d. SV pipeline
```
generate_access_variants_inputs_cmo \
-o \
sv_inputs.yaml \
-pn \
test \
-dn \
/ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
-tb \
/home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/duplex \
-sb \
/home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/simplex \
-cbd \
/home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/duplex \
-cbs \
/home/johnsoni/ACCESS-Pipeline/test/test_data/VC_TEST_DATA/simplex \
-stdb \
/home/johnsoni/ACCESS-Projects/5500-EZ/5500-EZ-seracare-0.0.35/standard_bams \
-dstdn \
/ifs/work/bergerm1/brannona/ACCESS_M1.8/ACCESSv1-VAL-20180018/standard/Donor-F22_cl_aln_srt_MD_IR_FX_BR.bam
```

After these inputs have been generated, you should have something similar to the following directory structure:

```
Project_12345_AA
├── bam_qc
│   ├── collapsing_inputs.yaml
│   └── XX_title_file.txt
├── copy_number_variants
│   ├── cnv_title_file.txt
│   ├── inputs_cnv.yaml
│   └── tumor_manifest.txt
├── microsatellite_instability
│   └── msi_inputs.yaml
├── small_variants
│   └── vc_inputs.yaml
└── structural_variants
    └── vc_sv_inputs.yaml
```


### 4. Submit the Runs

Each inputs file will be paired with its associated CWL workflow or subworkflow.

##### a. Collapsing pipeline
```
pipeline_submit \
  --output_location $PWD \
  --inputs_file collapsing_inputs.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/ACCESS-Pipeline/workflows/ACCESS_pipeline.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level INFO
```

##### b. Small Variants pipeline
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file vc_inputs.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/ACCESS-Pipeline/workflows/subworkflows/snps_and_indels.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level INFO
```

##### c. SV pipeline
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file vc_sv_inputs.yaml \
  --workflow  /work/access/production/workflows/access_workflows/v1/ACCESS-Pipeline/workflows/subworkflows/manta.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level INFO
```

##### d. MSI pipeline
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file msi_inputs.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/ACCESS-Pipeline/workflows/subworkflows/msi.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level INFO
```

##### e. CNV pipeline
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file inputs_cnv.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/ACCESS-Pipeline/workflows/subworkflows/call_cnv.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level INFO
```