Note: replace `1.3.40` with the latest pipeline version

### Step 1
Ensure your environment variables are set correctly to run the pipeline
```
source /work/access/production/workflows/access_workflows/v1/pipeline_1.3.40/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh
```

### Step 2
Modify your $PATH variable to give yourself access to the various scripts that are used to start or used during the pipeline run.
```
source /home/accessbot/miniconda3/bin/activate
conda activate ACCESS_1.3.40
```
**Note:** you may need to press enter 2 or 3 times after running `conda activate ACCESS_1.3.40` due to a conda bug that makes it hang.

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
    -d <data_folder> \
    -p 5500-FN_ZS-msi \
    -o inputs_ZS-msi.yaml
```

### Step 5
Submit the run
```
pipeline_submit \
    --output_location <outputs_location> \
    --inputs_file inputs_ZS-msi.yaml \
    --workflow /work/access/production/workflows/access_workflows/v1/pipeline_1.3.40/ACCESS-Pipeline/workflows/ACCESS_pipeline.cwl  \
    --batch_system lsf \
    --leader_queue general \
    --log_level DEBUG
```

**Note:** Make sure you are on juno when submitting the job so that the correct environment variables are present.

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