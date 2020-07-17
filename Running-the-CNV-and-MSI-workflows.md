First, activate the latest ACCESS conda environment:
```
source /home/accessbot/miniconda3/bin/activate
conda activate ACCESS_1.3.38
```
Now you should have access to the subsequent commands.

# CNV

### 1. Generate the inputs file
```
generate_copynumber_inputs \
  -alone \
  -p project_id \
  -o inputs_cnv.yaml \
  -t title_file.txt \
  -tb /unfiltered_tumor_bams_folder \
  -od `pwd`
```

### 2. Submit the run
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file inputs_cnv.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/pipeline_1.3.38/ACCESS-Pipeline/workflows/subworkflows/call_cnv.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level DEBUG
```

# MSI

### 1. Generate the inputs
```
generate_msi_inputs \
  -o inputs_msi.yaml \
  -p MSI_test \
  -sb /standard_bams_folder \
  -od `pwd` \
  -td /scratch \
  -alone
```

### 2. Submit the run
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file inputs_msi.yaml \
  --workflow /work/access/production/workflows/access_workflows/v1/pipeline_1.3.38/ACCESS-Pipeline/workflows/subworkflows/msi.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level DEBUG
```