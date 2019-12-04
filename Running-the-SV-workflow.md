
# SV calling using Manta

### 1. Activate the new ACCESS Conda Environment

```
source /home/johnsoni/miniconda2/bin/activate
source activate ACCESS
```

### 2. Generate the inputs file

This command is the same as for the SNPs and indels workflow, but with the additional `--standard_bams_directory` and `--default_stdnormal_path` arguments, to include bams for SV calling. 
```
generate_access_variants_inputs_cmo \
-o inputs.yaml \
-pn my_project_name \
-dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
-tb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/duplex-bams \
-sb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/simplex-bams \
-cbd /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex \
-cbs /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_simplex \
-stdb /ifs/work/bergerm1/ACCESS-Projects/standard_bams \
-dstdn /ifs/work/bergerm1/brannona/ACCESS_M1.8/ACCESSv1-VAL-20180018/standard/Donor-F22_cl_aln_srt_MD_IR_FX_BR.bam
```

### 3. Submit the run

Using the `manta.cwl` workflow (instead of `snps_and_indels.cwl`)

```
pipeline_submit \
--output_location `pwd` \
--inputs_file inputs.yaml \
--workflow /home/johnsoni/pipeline_1.2.9/ACCESS-Pipeline/workflows/subworkflows/manta.cwl \
--batch_system lsf \
--leader_queue general \
--log_level DEBUG
```