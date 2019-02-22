Note: replace `<pipeline_version>` with the specific Git tag of the version of the pipeline you need


### ACCESS_Pipline.cwl
```
source /home/johnsoni/<pipeline_version>/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh

source /home/johnsoni/virtualenvs/<pipeline_version>/bin/activate

create_title_file_from_manifest \
    -i /home/johnsoni/manifests/FJ_manifest.xlsx \
    -o FJ_title_file.txt

create_inputs_from_title_file \
    -i ZS-msi_FJ_title_file.txt \
    -d /ifs/archive/BIC/share/bergerm1/JAX_0259_AH2LL3BBXY/Project_05500_FJ \
    -p 5500-FN_ZS-msi \
    -o inputs_ZS-msi.yaml

pipeline_submit \
    --output_location <where/you/want/the/outputs> \
    --inputs_file inputs_ZS-msi.yaml \
    --workflow /home/johnsoni/<pipeline_version>/ACCESS-Pipeline/workflows/ACCESS_pipeline.cwl  \
    --batch_system lsf \
    --log_level DEBUG
```

### standard_bam_to_collapsed_qc.cwl
```
source /home/johnsoni/pipeline_0.0.63/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh

source /home/johnsoni/virtualenvs/pipeline_0.0.63/bin/activate

create_standard_bam_to_collapsed_qc_inputs \
    -t /ifs/work/bergerm1/ACCESS-Projects/5500-FP/metadata/EDD_ret_lane_1_title_file.txt \
    -b /ifs/work/bergerm1/ACCESS-Projects/5500-FP/5500-FP_lane_1-0.0.47/standard_bams \
    -o inputs.yaml \
    -p FP_lane_1-stdbam-tocollapsedqc

pipeline_submit \
    --output_location `pwd` \
    --inputs_file ./inputs.yaml \
    --workflow /home/johnsoni/pipeline_0.0.63/ACCESS-Pipeline/workflows/subworkflows/standard_bam_to_collapsed_qc.cwl \
    --batch_system lsf \
    --log_level DEBUG
```