Note: replace `<pipeline_version>` with the specific Git tag of the version of the pipeline you need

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