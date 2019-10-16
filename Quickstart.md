Note: replace `1.2.9` with the latest pipeline version

# Workflow: ACCESS_Pipeline.cwl

### Step 1
Ensure your environment variables are set correctly to run the pipeline
```
source /home/johnsoni/pipeline_1.1.15/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh
```

### Step 2
Modify your $PATH variable to give yourself access to the various scripts that are used to start or used during the pipeline run.
```
source /home/johnsoni/virtualenvs/pipeline_1.1.15/bin/activate
```

### Step 3
Create a title file from a sample manifest (examples in `/home/johnsoni/manifests`, or in the `test` folder)
```
create_title_file_from_manifest \
    -i /home/johnsoni/manifests/FJ_manifest.xlsx \
    -o FJ_title_file.txt
```

### Step 4
Create an inputs.yaml file from the title file, which supplies the specific inputs to the CWL workflow. 
```
create_inputs_from_title_file \
    -i ZS-msi_FJ_title_file.txt \
    -d /ifs/archive/BIC/share/bergerm1/JAX_0259_AH2LL3BBXY/Project_05500_FJ \
    -p 5500-FN_ZS-msi \
    -o inputs_ZS-msi.yaml
```

### Step 5
Submit the run
```
pipeline_submit \
    --output_location <where/you/want/the/outputs> \
    --inputs_file inputs_ZS-msi.yaml \
    --workflow /home/johnsoni/pipeline_1.1.15/ACCESS-Pipeline/workflows/ACCESS_pipeline.cwl  \
    --batch_system lsf \
    --leader_queue general \
    --log_level DEBUG
```

### Step 6:
(Once the run is finished)
You must download the QC_Results/<project_name>.pdf Report, to ensure the run was successful.

### Step 6.5 (optional)
Gather some run stats and send to Ian.
```
toil stats <jobstore_path>
```
The jobstore directory is located in the outputs folder and looks like `jobstore-XXXXXXX`

### Step 7:
Delete tmp dirs left behind by Toil
```
pipeline_postprocessing -d <outputs_folder> 
```
This cleans up the outputs (Warning, the run cannot be restarted if one of the jobs failed once you run this step, so make sure it was successful.)

### Step 8:
Test the output files to make sure all samples have correct read group information:
```
python -m python_tools.test.test_pipeline_outputs -o <path_to_outputs> -l debug
```


# Workflow: standard_bam_to_collapsed_qc.cwl

A similar series of steps can be used to run any workflow that has an associated python script to generate the inputs file (or you can manually create such a file if the workflow doesn't have such a script).
```
source /home/johnsoni/pipeline_1.1.15/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh

source /home/johnsoni/virtualenvs/pipeline_1.1.15/bin/activate

create_standard_bam_to_collapsed_qc_inputs \
    -t /ifs/work/bergerm1/ACCESS-Projects/5500-FP/metadata/EDD_ret_lane_1_title_file.txt \
    -b /ifs/work/bergerm1/ACCESS-Projects/5500-FP/5500-FP_lane_1-0.0.47/standard_bams \
    -o inputs.yaml \
    -p FP_lane_1-stdbam-tocollapsedqc

pipeline_submit \
    --output_location `pwd` \
    --inputs_file ./inputs.yaml \
    --workflow /home/johnsoni/pipeline_1.1.15/ACCESS-Pipeline/workflows/subworkflows/standard_bam_to_collapsed_qc.cwl \
    --batch_system lsf \
    --log_level DEBUG
```