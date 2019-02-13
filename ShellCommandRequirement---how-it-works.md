### Option 1: with ShellCommandRequirement and ShellQuote: false
```
requirements:
  SchemaDefRequirement:
    types:
      - $import: ../../resources/run_params/schemas/vardict.yaml
  InlineJavascriptRequirement: {}
  ShellCommandRequirement: {}
  ResourceRequirement:
    ramMin: 32000
    coresMin: 4
    outdirMax: 20000

arguments:
- /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict
- -E
- $(inputs.column_for_region_end)
- -G
- $(inputs.reference_fasta)
# Todo: Should be T|N or just T? Why?
- -N
- $(inputs.tumor_sample_name)
- -c
- $(inputs.column_for_chromosome)
- -b
- $(inputs.tumor_bam.path + '|' + inputs.normal_bam.path)
- -g
- $(inputs.column_for_gene_name)
- -f
- $(inputs.allele_freq_thres)
- -S
- $(inputs.column_for_region_start)
- -r
- $(inputs.min_num_variant_reads)
- $(inputs.bed_file)
- shellQuote: false
  valueFrom: $('|')
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R
- shellQuote: false
  valueFrom: $('|')
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl
- -N
- $(inputs.tumor_sample_name + '|' + inputs.normal_sample_name)
- -f
- $(inputs.allele_freq_thres)

stdout: $(inputs.output_file_name)
```
Results in:
```
[job vardict] /scratch/tmpYa9Kgv$ /bin/sh \
    -c \
    '/opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict' '-E' '3' '-G' '/scratch/tmpF3v8xd/stgc8d799f0-a27c-4ce4-aeb3-95b4ff419728/Homo_sapiens_assembly19.fasta' '-N' 'C-4PU567-L002-d' '-c' '1' '-b' '/scratch/tmpF3v8xd/stg0d3e7a8d-938e-40e5-b9ff-100cfd074e6b/C-4PU567-L002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam|/scratch/tmpF3v8xd/stg84a69f12-8c8c-428e-a36f-32f118a59e71/C-4PU567-N002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' '-g' '4' '-f' '0.0002' '-S' '2' '-r' '1' '/scratch/tmpF3v8xd/stgee5f90e9-bf28-4df7-984d-22c6eca943f1/MSK-ACCESS-v1_0-probe-A.sorted.no_fp_snp.bed' | '/opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R' | '/opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl' '-N' 'C-4PU567-L002-d|C-4PU567-N002-d' '-f' '0.0002' > /scratch/tmpYa9Kgv/C-4PU567-L002-d.C-4PU567-N002-d.vardict.vcf
```
This works as expected

### Option 2: With ShellCommandRequirement, without ShellQuote and ValueFrom
```

requirements:
  SchemaDefRequirement:
    types:
      - $import: ../../resources/run_params/schemas/vardict.yaml
  InlineJavascriptRequirement: {}
  ShellCommandRequirement: {}
  ResourceRequirement:
    ramMin: 32000
    coresMin: 4
    outdirMax: 20000

arguments:
- /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict
- -E
- $(inputs.column_for_region_end)
- -G
- $(inputs.reference_fasta)
# Todo: Should be T|N or just T? Why?
- -N
- $(inputs.tumor_sample_name)
- -c
- $(inputs.column_for_chromosome)
- -b
- $(inputs.tumor_bam.path + '|' + inputs.normal_bam.path)
- -g
- $(inputs.column_for_gene_name)
- -f
- $(inputs.allele_freq_thres)
- -S
- $(inputs.column_for_region_start)
- -r
- $(inputs.min_num_variant_reads)
- $(inputs.bed_file)
- |
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R
- |
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl
- -N
- $(inputs.tumor_sample_name + '|' + inputs.normal_sample_name)
- -f
- $(inputs.allele_freq_thres)

stdout: $(inputs.output_file_name)
```

Results in:
```
[job vardict] /scratch/tmpHjs4_R$ /bin/sh \
    -c \
    '/opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict' '-E' '3' '-G' '/scratch/tmppehrWJ/stg473355ab-2e14-40cc-a0fd-a432610dce72/Homo_sapiens_assembly19.fasta' '-N' 'C-4PU567-L002-d' '-c' '1' '-b' '/scratch/tmppehrWJ/stgab90e50e-671b-4f1f-8b8d-b79552b76ada/C-4PU567-L002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam|/scratch/tmppehrWJ/stg7f8dbe7b-77f4-4af1-b365-1fda16aaf99f/C-4PU567-N002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' '-g' '4' '-f' '0.0002' '-S' '2' '-r' '1' '/scratch/tmppehrWJ/stg2850ffb8-2594-4f12-8bc1-757aa5d5a96b/MSK-ACCESS-v1_0-probe-A.sorted.no_fp_snp.bed' '' '/opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R' '' '/opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl' '-N' 'C-4PU567-L002-d|C-4PU567-N002-d' '-f' '0.0002' > /scratch/tmpHjs4_R/C-4PU567-L002-d.C-4PU567-N002-d.vardict.vcf
```
This does not work, as the pipes are omitted

### Option 3: (without ShellCommandRequirement)
```

requirements:
  SchemaDefRequirement:
    types:
      - $import: ../../resources/run_params/schemas/vardict.yaml
  InlineJavascriptRequirement: {}
  ResourceRequirement:
    ramMin: 32000
    coresMin: 4
    outdirMax: 20000

arguments:
- /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict
- -E
- $(inputs.column_for_region_end)
- -G
- $(inputs.reference_fasta)
# Todo: Should be T|N or just T? Why?
- -N
- $(inputs.tumor_sample_name)
- -c
- $(inputs.column_for_chromosome)
- -b
- $(inputs.tumor_bam.path + '|' + inputs.normal_bam.path)
- -g
- $(inputs.column_for_gene_name)
- -f
- $(inputs.allele_freq_thres)
- -S
- $(inputs.column_for_region_start)
- -r
- $(inputs.min_num_variant_reads)
- $(inputs.bed_file)
- |
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R
- |
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl
- -N
- $(inputs.tumor_sample_name + '|' + inputs.normal_sample_name)
- -f
- $(inputs.allele_freq_thres)

stdout: $(inputs.output_file_name)
```
Results in:
```
[job vardict] /scratch/tmpFgPWMM$ /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict \
    -E \
    3 \
    -G \
    /scratch/tmp_l2C6d/stg2c5259e0-8751-46f0-8754-b042ace265fb/Homo_sapiens_assembly19.fasta \
    -N \
    C-4PU567-L002-d \
    -c \
    1 \
    -b \
    '/scratch/tmp_l2C6d/stgbf0faacb-e2a5-47f1-8cb1-51709543eaca/C-4PU567-L002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam|/scratch/tmp_l2C6d/stg66878e13-4c9a-42c2-b8b2-d1f8c53ff7c8/C-4PU567-N002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    -g \
    4 \
    -f \
    0.0002 \
    -S \
    2 \
    -r \
    1 \
    /scratch/tmp_l2C6d/stg31081ebf-3b2c-4a9f-9975-19d94460de33/MSK-ACCESS-v1_0-probe-A.sorted.no_fp_snp.bed \
    '' \
    /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R \
    '' \
    /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl \
    -N \
    'C-4PU567-L002-d|C-4PU567-N002-d' \
    -f \
    0.0002 > /scratch/tmpFgPWMM/C-4PU567-L002-d.C-4PU567-N002-d.vardict.vcf
```
This causes an error, as clearly the pipe does not work

### Option 3: (without ShellCommandRequirement, with quotes around pipes)
```

requirements:
  SchemaDefRequirement:
    types:
      - $import: ../../resources/run_params/schemas/vardict.yaml
  InlineJavascriptRequirement: {}
  ResourceRequirement:
    ramMin: 32000
    coresMin: 4
    outdirMax: 20000

arguments:
- /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict
- -E
- $(inputs.column_for_region_end)
- -G
- $(inputs.reference_fasta)
# Todo: Should be T|N or just T? Why?
- -N
- $(inputs.tumor_sample_name)
- -c
- $(inputs.column_for_chromosome)
- -b
- $(inputs.tumor_bam.path + '|' + inputs.normal_bam.path)
- -g
- $(inputs.column_for_gene_name)
- -f
- $(inputs.allele_freq_thres)
- -S
- $(inputs.column_for_region_start)
- -r
- $(inputs.min_num_variant_reads)
- $(inputs.bed_file)
- '|'
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R
- '|'
- /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl
- -N
- $(inputs.tumor_sample_name + '|' + inputs.normal_sample_name)
- -f
- $(inputs.allele_freq_thres)

stdout: $(inputs.output_file_name)
```
Results in:
```
[job vardict] /scratch/tmpbKz3yH$ /opt/common/CentOS_6-dev/vardict/v1.5.1/bin/VarDict \
    -E \
    3 \
    -G \
    /scratch/tmpcR4isu/stg9c4f932e-84fb-4108-99a2-627fd7aceec5/Homo_sapiens_assembly19.fasta \
    -N \
    C-4PU567-L002-d \
    -c \
    1 \
    -b \
    '/scratch/tmpcR4isu/stgeb5ea926-d425-468c-871a-1d593ae22d49/C-4PU567-L002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam|/scratch/tmpcR4isu/stgb8386cf2-387e-41b4-b999-3d9c9d60c9c1/C-4PU567-N002-d_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    -g \
    4 \
    -f \
    0.0002 \
    -S \
    2 \
    -r \
    1 \
    /scratch/tmpcR4isu/stg1e7697e8-7bd3-4e8e-a5fc-d5dea2b240f7/MSK-ACCESS-v1_0-probe-A.sorted.no_fp_snp.bed \
    | \
    /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/testsomatic.R \
    | \
    /opt/common/CentOS_6-dev/vardict/v1.5.1/vardict_328e00a/var2vcf_paired.pl \
    -N \
    'C-4PU567-L002-d|C-4PU567-N002-d' \
    -f \
    0.0002 > /scratch/tmpbKz3yH/C-4PU567-L002-d.C-4PU567-N002-d.vardict.vcf
```
Even though this looks like a valid command, it does not work. VCF is still left as a text file, which seems to suggest the pipe is not working. I do not understand why this doesn't work


### Answer:

`ShellCommandRequirement` allows us to use `/bin/sh -c` in order to pass our command as a string to a shell intrepreter. `ShellQuote:false` leaves shell metacharacters unquoted, and thus they can still be interpreted and used by a shell. 

CommandLineTool.job()
``` 

        shellcmd, _ = self.get_requirement("ShellCommandRequirement")
        if shellcmd is not None:
            cmd = []  # type: List[Text]
            for b in builder.bindings:
                arg = builder.generate_arg(b)
                if b.get("shellQuote", True):
                    arg = [shellescape.quote(a) for a in aslist(arg)]
                cmd.extend(aslist(arg))
            j.command_line = ["/bin/sh", "-c", " ".join(cmd)]
```

Without the `ShellCommandRequirement` the job will run with `subprocess.Popen(shell=False)` and thus no shell metacharacters can be used.