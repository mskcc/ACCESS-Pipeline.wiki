
# SV calling using Manta

### 1. Activate the new ACCESS Conda Environment

```
source /home/johnsoni/miniconda2/bin/activate
source activate ACCESS
```

### 2. Make sure relevant tools are available in $PATH
```
source /home/johnsoni/pipeline_1.3.19/ACCESS-Pipeline/python_tools/pipeline_kickoff/workspace_init.sh
```

### 3. Generate the inputs file

This command is the same as for the SNPs and indels workflow, but with the additional `--standard_bams_directory` and `--default_stdnormal_path` arguments, to include bams for SV calling. 

Note that the title file is also required.
```
generate_access_variants_inputs_cmo \
  -o inputs.yaml \
  -pn my_project_name \
  -t 5500-EZ-seracare-title_file.txt \
  -dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
  -tb ~/ACCESS-Projects/5500-EZ/5500-EZ-seracare-0.0.35/duplex_bams \
  -sb ~/ACCESS-Projects/5500-EZ/5500-EZ-seracare-0.0.35/simplex_bams \
  -cbd /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex \
  -cbs /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_simplex \
  -stdb ~/ACCESS-Projects/5500-EZ/5500-EZ-seracare-0.0.35/standard_bams \
  -dstdn /ifs/work/bergerm1/brannona/ACCESS_M1.8/ACCESSv1-VAL-20180018/standard/Donor-F22_cl_aln_srt_MD_IR_FX_BR.bam
```

### 4. Submit the run

Using the `manta.cwl` workflow (instead of `snps_and_indels.cwl`)

```
pipeline_submit \
--output_location `pwd` \
--inputs_file inputs.yaml \
--workflow /work/access/production/workflows/access_workflows/v1/pipeline_1.3.38/ACCESS-Pipeline/workflows/subworkflows/manta.cwl \
--batch_system lsf \
--leader_queue general \
--log_level DEBUG
```