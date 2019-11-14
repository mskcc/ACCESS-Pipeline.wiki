Commands to run ACCESS snps and indels pipeline

Note: the version here `pipeline_1.2.9` will be subject to change

### 1. Activate the virtual environment, set environment variables
Note that if you are working off of your own clone of the project, you must create your own virtual environment and install the pipeline there (see steps 1-4 in the [readme](https://github.com/mskcc/access-pipeline#1-set-up-a-virtual-environment)).
```
source /home/johnsoni/virtualenvs/pipeline_1.2.9/bin/activate
```

Note: currently, the bash script that runs Vardict requires java8 be be first in PATH, so this may be necessary:
```
PATH=/opt/common/CentOS_6-dev/bin/current:$PATH
```

### 2. Generate the inputs file (three options)

Note that the Bams must have Sample IDs in their filenames, and if using matched mode, these Sample IDs must match the IDs in the `-p` pairing file.

Description of parameters: 

***

* `-o` Name of inputs file to be generated
* `-pn` Project Name

* `-dn` Default Normal - Will be used in unmatched_mode (`-m`), or if normal_id from pairing file is blank while in matched mode. Typically, this is a duplex, high-depth plasma, and is chosen from the list of curated bams (`-cbd`). 

* `-tb` Duplex Tumor Bams directory - Only tumor bams to be used in variant calling should be present here. No normals should be present here.
* `-sb` Simplex Tumor Bams directory - Each duplex tumor bam from the `-tb` directory must have an associated simplex bam in this directory. 
* `-cbd` Curated Duplex Bams - Duplex bams to be genotyped for all mutations found in the `-tb` tumor bams directory. 
* `-cbs` Curated Simplex Bams - Simplex bams which are associated 1:1 with `-cbd` curated bams. 

* `-m` Matched mode - Use this if you would like matched variant calling. Leave out if you would like to call against the `-dn` default normal.
* `-p` Pairing file - If in matched mode, this will be used for variant calling and genotyping. If in unmatched mode, this will only be used for genotyping. 
* `-nb` Normal Bams directory (if using matched variant calling or matched genotyping). Typically these are either unfiltered bams, or Impact Normal bams.

***


##### Option 1: Unmatched variant calling, unmatched genotyping:
```
generate_access_variants_inputs \
-o inputs.yaml \
-pn my_project_name \
-dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
-tb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/duplex-bams \
-sb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/simplex-bams \
-cbd /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex \
-cbs /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_simplex
```

##### Option 2: Unmatched variant calling, matched genotyping: 

Include a pairing file `-p` (see example at `/home/johnsoni/test_pairs.tsv`), and `-nb` for paired normal bams folder:
```
generate_access_variants_inputs \
-o inputs.yaml \
-pn my_project_name \
-dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
-tb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/duplex-bams \
-nb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/unfiltered-normal-bams \
-sb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/simplex-bams \
-cbd /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex \
-cbs /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_simplex \
-p /path/to/pairing_file.tsv
```

##### Option 3: Matched variant calling, matched genotyping:

Include a pairing file `-p` (see example at `/home/johnsoni/test_pairs.tsv`), `-m` for matched mode, and `-nb` for paired normal bams folder:
```
generate_access_variants_inputs \
-o inputs.yaml \
-pn my_project_name \
-dn /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex/F22_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam \
-tb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/duplex-bams \
-nb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/unfiltered-normal-bams \
-sb /ifs/work/bergerm1/Innovation/sandbox/Maysun/VariantCallingTeam/ValidationRedo/Bams/simplex-bams \
-cbd /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_duplex \
-cbs /ifs/work/bergerm1/ACCESS-Projects/hiseq_curated_simplex \
-p /path/to/pairing_file.tsv \
-m
```

##### Option 4: With SV calling using Manta
Use any of the above options, with the `--standard_bams_directory` and `--default_stdnormal_path` arguments, to include bams for SV calling. Also, instead of using 1.2.9, use the new Conda Environment.
```
source /home/johnsoni/miniconda2/bin/activate
source activate ACCESS
```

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

### 3. Submit the run:

```
pipeline_submit \
--output_location `pwd` \
--inputs_file inputs.yaml \
--workflow /home/johnsoni/pipeline_1.2.9/ACCESS-Pipeline/workflows/subworkflows/snps_and_indels.cwl \
--batch_system lsf \
--leader_queue general \
--log_level DEBUG
```

Note: If you would like to run the SV workflow, the inputs file from step 2 option 4 can also be provided to that workflow as well:
```
pipeline_submit \
--output_location `pwd` \
--inputs_file inputs.yaml \
--workflow /home/johnsoni/pipeline_1.2.9/ACCESS-Pipeline/workflows/subworkflows/manta.cwl \
--batch_system lsf \
--leader_queue general \
--log_level DEBUG
```