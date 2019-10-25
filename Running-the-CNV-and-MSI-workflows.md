First, activate the new ACCESS conda environment:
```
source /home/johnsoni/miniconda2/bin/activate
source activate ACCESS
```
Now you should have access to the subsequent commands.

# CNV

### 1. Generate the inputs file
```
generate_copynumber_inputs \
  -o inputs_cnv.yaml 
  -t title_file.txt 
  -tb /juno/work/bergerm1/MSK-ACCESS/ACCESS-Projects/5500-FW/5500_FW_TD-dmpcfDNA-1.1.13/unfiltered_bams 
  -od `pwd`
```

### 2. Submit the run
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file inputs_cnv.yaml \
  --workflow /home/johnsoni/Innovation-Pipeline/workflows/subworkflows/call_cnv.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level DEBUG
```

# MSI

### 1. 
```
generate_msi_inputs \
  -o inputs_msi.yaml \
  -p MSI_test \
  -sb /ifs/work/bergerm1/ACCESS-Projects/all_standard_bams \
  -od `pwd`
```

### 2. 
```
pipeline_submit \
  --output_location `pwd` \
  --inputs_file inputs_msi.yaml \
  --workflow /home/johnsoni/Innovation-Pipeline/workflows/subworkflows/msi.cwl \
  --batch_system lsf \
  --leader_queue general \
  --log_level DEBUG
```